# Трассировка

- [Введение](#introduction)
- [Экспорт trace](#exporting-traces)
    - [Sentry](#sentry)
    - [Выборка trace](#sampling)
- [Что попадает в trace](#whats-traced)
- [Собственные span](#your-own-spans)
- [Trace в нескольких сервисах](#traces-across-services)
- [Другие способы экспорта](#exporting-another-way)

<a name="introduction"></a>
## Введение

Если страница или endpoint API отвечает медленно, trace показывает, на что именно ушло время. Для каждого запроса строится временная шкала со span, по которым видно, сколько занял каждый запрос к базе данных, каждое обращение к cache и каждый исходящий HTTP-запрос. Так проще найти узкие места. Laravel использует [OpenTelemetry](https://opentelemetry.io) для экспорта trace в любой инструмент, который принимает данные по OTLP, например в Sentry или Grafana.

Чтобы начать, не нужно вручную добавлять трассировку в код приложения. Запросы, консольные команды, job в queue, запросы к базе данных и остальные операции из раздела [«Что попадает в trace»](#whats-traced) уже создают span. Сразу после включения экспортёра начнут поступать trace.

<a name="exporting-traces"></a>
## Экспорт trace

Чтобы экспортировать trace, добавьте feature `opentelemetry` для Laravel к зависимости `laravel-rust` в файле `Cargo.toml`:

```toml
[dependencies]
laravel-rust = { version = "0.1", features = ["database-postgres", "opentelemetry"] }
```

Затем задайте стандартные переменные окружения OpenTelemetry в файле `.env`. Laravel начнёт экспортировать trace, как только вы укажете endpoint:

```ini
OTEL_SERVICE_NAME=storefront
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

Чтобы попробовать трассировку локально, можно запустить [Jaeger](https://www.jaegertracing.io) в Docker. Он принимает trace на указанном выше endpoint, а его интерфейс доступен по адресу `http://localhost:16686`:

```shell
docker run --rm -p 4318:4318 -p 16686:16686 jaegertracing/jaeger
```

В большинстве приложений настраивают следующие переменные окружения:

| Переменная | Назначение |
| --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Базовый URL для отправки trace. Laravel добавляет к нему `/v1/traces`. |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | Полный URL для отправки trace. Вместо того чтобы добавлять `/v1/traces` к базовому URL, Laravel использует этот URL целиком. |
| `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_TRACES_HEADERS` | Заголовки, которые нужно добавить в запрос, например заголовок с ключом API (`x-api-key=secret`). |
| `OTEL_SERVICE_NAME` | Имя сервиса, по которому инструмент трассировки группирует trace. По умолчанию используется `APP_NAME`. |
| `OTEL_RESOURCE_ATTRIBUTES` | Дополнительные атрибуты сервиса (например, `deployment.environment.name=production`). |
| `OTEL_SDK_DISABLED` | Установите значение `true`, чтобы отключить экспорт, не удаляя настройки endpoint. |

Laravel объединяет span в пакеты и экспортирует их в фоне, поэтому обработка входящих запросов никогда не ждёт ответа от инструмента трассировки. Если коллектор недоступен, приложение продолжает работать и записывает ошибку в log. Перед завершением консольной команды или остановкой сервера Laravel отправляет все span, оставшиеся в буфере.

<a name="sentry"></a>
### Sentry

[Sentry](https://sentry.io) принимает trace по OTLP. В настройках проекта откройте раздел **Client Keys (DSN)**, найдите endpoint для приёма trace по OTLP и открытый ключ проекта, затем добавьте их в `.env`:

```ini
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://o123456.ingest.us.sentry.io/api/7891011/integration/otlp/v1/traces
OTEL_EXPORTER_OTLP_TRACES_HEADERS="x-sentry-auth=sentry sentry_key=your-public-key"
```

Если предпочитаете отправлять trace, ошибки и записи log через SDK самого Sentry без включения feature `opentelemetry`, прочитайте раздел о [Sentry](logging.md#sentry) в руководстве по logging.

<a name="sampling"></a>
### Выборка trace

По умолчанию Laravel экспортирует все trace. В production под высокой нагрузкой экспорт 100% trace может обойтись дорого. Можно настроить выборку так, чтобы сохранялась только заданная доля trace:

```ini
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

При таких настройках Laravel сохраняет 10% trace, которые начинаются в вашем сервисе. Если запрос продолжает существующий trace из другого сервиса, Laravel следует решению о выборке, принятому выше по цепочке. Поэтому ни один trace не разрывается пополам.

`OTEL_TRACES_SAMPLER` принимает значения `always_on`, `always_off`, `traceidratio`, `parentbased_always_on` (по умолчанию), `parentbased_always_off` и `parentbased_traceidratio`.

<a name="whats-traced"></a>
## Что попадает в trace

Laravel даёт каждому span имя и добавляет к нему атрибуты по семантическим соглашениям OpenTelemetry:

| Span | Имя |
| --- | --- |
| Каждый HTTP-запрос, кроме запросов к [маршруту health check](routing.md#the-health-route) | Метод и маршрут (`GET /users/{user}`). Обозначение `HTTP` заменяет имена нестандартных методов, например `PURGE` |
| Каждая [консольная команда](console.md), кроме [долгоживущих команд](console.md#long-running-commands) | Имя команды (`reports:generate`) |
| Каждая попытка выполнить [job в queue](queues.md) | Имя job |
| Каждая [запланированная задача](scheduling.md) | Описание задачи |
| Каждый [тик](tasks.md#ticks) | Имя тика |
| Каждая [фоновая задача](tasks.md#managed-background-work), запущенная через `task::background` | `background` |
| Каждое продвижение [run в workflow](workflows.md#events) | `workflow` и имя workflow (`workflow users.onboard`) |
| Каждая попытка выполнить [шаг workflow](workflows.md#steps) | `step` и имя шага (`step charge card`) |
| Каждая попытка отправить [исходящий HTTP-запрос](http-client.md) | HTTP-метод (`GET`) или `HTTP` для нестандартного метода |
| Каждый запрос к [базе данных](database.md) | SQL-операция и таблица (`SELECT orders`) или только операция, если таблица не задействована |
| Начало, commit или откат каждой [транзакции базы данных](database.md#transactions) | `BEGIN`, `COMMIT` или `ROLLBACK`, а для вложенной транзакции `SAVEPOINT` или `RELEASE` |
| Каждая операция с [cache](cache.md) | Имя операции (`cache.get`) |
| Каждая команда или конвейер команд [Redis](redis.md) | Имя команды (`GET`) или `PIPELINE` |
| Рендеринг и отправка каждого [письма](mail.md#tracing-and-logging) | `mail.render` или `mail.send` |
| Отправка каждого [SMS](notifications.md#sms-notifications) | `sms.send` |

Laravel помечает span как завершившийся с ошибкой, если запрос возвращает код состояния `5xx` или консольная команда завершается ошибкой. То же происходит, если ошибкой заканчивается попытка выполнить job, запланированная задача, тик, фоновая задача, run или шаг workflow. Span также получает эту отметку при сбое запроса к базе данных, операции с cache, команды Redis, исходящего запроса, отправки письма или SMS.

Если операция завершилась ошибкой в вашем коде (например, обработчик вернул `laravel::Error::msg("the payment gateway timed out")`), span содержит текст этой ошибки, чтобы в инструменте трассировки была видна причина сбоя. Для ошибок Laravel в span попадает краткое описание, поскольку полный текст ошибки может содержать данные пользователей. Так, если PostgreSQL указывает в ошибке значение, которое не удалось привести к нужному типу, в span будет `database error 22P02`. При отклонении исходящего запроса в span будет `HTTP 404` без тела ответа. Если Resend отклонит письмо, в span будет `Resend rejected the email with HTTP 422` без текста сообщения от Resend. Если Laravel не удалось декодировать значение из JSON или закодировать его в JSON, в span будет `JSON error` без самого значения. Краткое описание используется даже тогда, когда ваш код добавляет к ошибке Laravel контекст. В каждом span с ошибкой также записывается `error.type` (`22P02`, `404` или `timeout`). По этому атрибуту можно группировать сбои в инструменте трассировки. В log и отчёты об ошибках по-прежнему попадает полная информация об ошибке.

В span никогда не попадают значения привязанных параметров SQL-запросов, аргументы команд Redis, номера телефонов, адреса электронной почты, темы и тексты писем. Laravel заменяет каждый литерал в SQL-запросе на `?`, поэтому `where email = 'taylor@laravel.com'` экспортируется как `where email = ?`. В URL исходящего запроса сохраняются имена параметров строки запроса, а их значения заменяются на `REDACTED`. У запросов, отправленных с [`redact_url`](http-client.md#authentication) (в том числе запросов к webhook Slack и ответов на взаимодействия), в URL остаются только схема и хост.

Когда HTTP-клиент повторяет запрос, для каждой попытки создаётся отдельный span. При каждом повторе записывается `http.request.resend_count`. Запрос, который сначала получил ответ с кодом `503`, а затем прошёл успешно, отображается как span с ошибкой, за которым следует span без ошибки.

> [!WARNING]
> Laravel экспортирует как есть путь запроса (например, `/reset-password/8f2c...`), каждый ключ cache и сообщения, которые вы записываете в log внутри span. Не помещайте секреты в пути, ключи cache и свои сообщения для log.

Когда трассировка OpenTelemetry включена, записи в log в формате JSON также содержат `trace_id` и `span_id` активного span. По ним инструменты работы с log могут давать прямую ссылку на trace.

<a name="your-own-spans"></a>
## Собственные span

По встроенным span Laravel видно, какой запрос выполнялся медленно, но не видно, какой участок вашего кода его вызвал. Чтобы увидеть в trace свои функции, оберните их в собственные span с помощью crate [`tracing`](https://docs.rs/tracing), от которого ваше приложение уже зависит. Ваш span станет дочерним по отношению к активному span запроса или команды, а запросы к базе данных и исходящие запросы внутри вашего span станут его дочерними span.

Атрибут `#[tracing::instrument]` создаёт span на всё время выполнения функции и даёт ему имя этой функции. Например, эта функция находит самые популярные посты пользователя для еженедельной рассылки с дайджестом:

```rust
use laravel::prelude::*;

use crate::models::{Post, User};

#[tracing::instrument(skip_all, fields(user.id = user.id))]
pub async fn popular_posts(user: &User) -> laravel::Result<Vec<Post>> {
    let posts = Post::query()
        .filter(Post::user_id.eq(user.id) & Post::votes.gt(100))
        .order_by(Post::votes.desc())
        .limit(5)
        .get()
        .await?;

    Ok(posts)
}
```

По умолчанию `#[tracing::instrument]` записывает каждый аргумент функции как атрибут span. Параметр `skip_all` не даст записать в trace конфиденциальные поля, например адрес электронной почты пользователя, а `fields(user.id = user.id)` запишет только его ID.

Чтобы обернуть в span отдельную future, а не всю функцию, импортируйте `tracing::Instrument` и вызовите `.instrument(...)`:

```rust
use tracing::Instrument;

let posts = load_posts(&user)
    .instrument(tracing::info_span!("popular_posts", user.id = user.id))
    .await?;
```

Laravel экспортирует span уровня `debug` и выше, поэтому span `trace_span!` в экспортируемые trace не попадают. Все сообщения, которые вы [записываете в log](logging.md) внутри span на настроенном уровне log или выше, добавляются к span как события. Из собственных записей Laravel добавляет только идентификаторы, значения счётчиков, длительности и имена. Запись об ошибке, как и span с ошибкой, содержит краткое описание ошибки. Записи с предпросмотром сообщений от mailer `log` и отправителя SMS остаются в локальном log. Там же остаются записи других библиотек, например необработанные отладочные записи драйверов.

Фоновая задача, запущенная через [`task::spawn`](tasks.md#spawned-tasks), автоматически наследует активный span. Задача, запущенная через `tokio::spawn`, его не наследует, поэтому её запросы попадают в отдельные trace.

<a name="traces-across-services"></a>
## Trace в нескольких сервисах

Когда один сервис обращается к другому, Laravel автоматически передаёт контекст трассировки через заголовки W3C Trace Context. Входящий запрос с заголовком `traceparent` продолжает trace вызывающего сервиса. Каждый [исходящий HTTP-запрос](http-client.md) передаёт заголовок `traceparent`, чтобы сервисы, которые его получат, могли продолжить ваш trace.

Если ваше приложение принимает запросы напрямую от недоверенных клиентов и не должно использовать присланные ими заголовки `traceparent` или `tracestate` (иначе клиенты смогут задавать идентификаторы trace, влиять на решение о выборке при использовании `parentbased_*` или передавать `tracestate` дальше по цепочке сервисов), отключите продолжение trace из входящих запросов внутри `with_logging` в файле `src/app.rs`:

```rust
Application::configure()
    .with_logging(|logging, _| {
        logging.continue_incoming_traces(false);
    })
```

[Job в queue](queues.md) также продолжает trace запроса или команды, которые его отправили, даже если worker на другом сервере обрабатывает этот job. Когда [планировщик](scheduling.md) запускает запланированную консольную команду, Laravel делает span команды дочерним по отношению к span запланированной задачи. Поэтому всё выполнение `schedule:run` видно в одном trace. Laravel передаёт контекст трассировки через переменные окружения `TRACEPARENT` и `TRACESTATE`. Внешние программы, запущенные через `exec` или `shell`, автоматически продолжают тот же trace, если считывают эти переменные.

<a name="exporting-another-way"></a>
## Другие способы экспорта

Переменные окружения `OTEL_*` настраивают экспортёр OTLP поверх HTTP. Если нужен другой экспортёр, например из crate поставщика или пишущий в стандартный поток вывода для локальной отладки, создайте собственный провайдер трассировщиков OpenTelemetry. Сначала добавьте нужные crate OpenTelemetry в `Cargo.toml`. Укажите ту же версию, которую использует Laravel, чтобы тип провайдера соответствовал типу, который ожидает `tracer_provider`:

```toml
opentelemetry_sdk = "0.33"
opentelemetry-stdout = "0.33"
```

Затем зарегистрируйте провайдер с помощью `tracer_provider` внутри `with_logging` в файле `src/app.rs`. Например, этот провайдер выводит каждый span в терминал, где можно локально изучить его атрибуты:

```rust
use laravel::prelude::*;
use opentelemetry_sdk::trace::SdkTracerProvider;

Application::configure()
    .with_logging(|logging, _| {
        let provider = SdkTracerProvider::builder()
            .with_batch_exporter(opentelemetry_stdout::SpanExporter::default())
            .build();

        logging.tracer_provider(provider);
    })
```

Если зарегистрирован собственный провайдер, Laravel использует его вместо экспортёра, настроенного через `OTEL_*`, и корректно останавливает его при завершении приложения. Laravel устанавливает провайдер до запуска runtime Tokio. Поэтому экспортёры, которым уже при инициализации нужен работающий runtime Tokio, например экспортёры OTLP поверх gRPC, вызовут панику.
