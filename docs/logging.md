# Logging

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Уровни log](#log-levels)
    - [Форматы](#formats)
    - [Каналы](#channels)
    - [Уровни и форматы каналов](#channel-levels-and-formats)
- [Запись сообщений в log](#writing-log-messages)
    - [Структурированные поля](#structured-fields)
- [Контекст запроса](#request-context)
    - [Идентификаторы запросов](#request-ids)
    - [Команды, job и задачи по расписанию](#command-context)
    - [Добавление контекста](#adding-context)
- [Ошибки и паники](#errors-and-panics)
- [Записи фреймворка в log](#framework-log-lines)
- [Отправка записей из log во внешние сервисы](#sending-logs-elsewhere)
    - [Sentry](#sentry)

<a name="introduction"></a>
## Введение

Чтобы при сбое было проще понять, что происходит внутри приложения, в Laravel встроен структурированный logging. Сообщения можно записывать в стандартный поток ошибок, в ежедневные файлы log или сразу в оба места, в виде обычного текста или JSON. Laravel автоматически добавляет к каждой записи сведения о запросе, команде или job, в ходе которых она появилась. Так можно проследить отдельную операцию даже в большом потоке записей в production.

Для записи сообщений используйте макросы из crate [`tracing`](https://docs.rs/tracing). В Laravel logging построен на `tracing`, поэтому все crate в дереве зависимостей, которые используют `tracing`, в том числе пакеты и драйверы баз данных, пишут в одни и те же каналы в одном формате.

<a name="configuration"></a>
## Конфигурация

Файл `.env` нового приложения настроен так, чтобы Laravel записывал сообщения уровня `info` и выше в стандартный поток ошибок. Запись в файлы log начнётся, только если включить канал `daily`.

```ini
LOG_CHANNEL=stderr
LOG_LEVEL=info
```

При настройке logging Laravel читает следующие переменные окружения:

| Переменная | Что задаёт | Значение по умолчанию |
| --- | --- | --- |
| `LOG_LEVEL` или `RUST_LOG` | [Уровень](#log-levels) записываемых сообщений | `info` |
| `LOG_FORMAT` | [Формат](#formats): `text` или `json` | `text` |
| `LOG_CHANNEL` | [Каналы](#channels) для записи (например, `stderr,daily`) | `stderr` |
| `LOG_DAILY_LEVEL`, `LOG_STDERR_LEVEL`, `LOG_STDOUT_LEVEL` | [Уровень отдельного канала](#channel-levels-and-formats) | `LOG_LEVEL` |
| `LOG_DAILY_DAYS` | За сколько дней канал `daily` хранит файлы. Значение `0` сохраняет все файлы | `14` |

<a name="log-levels"></a>
### Уровни log

Уровень log определяет, какие сообщения записывает Laravel: `trace`, `debug`, `info`, `warn` или `error`. Laravel записывает сообщения заданного уровня и выше. Например, при уровне `info` в log попадут сообщения уровней `info`, `warn` и `error`. Чтобы полностью отключить logging, установите уровень `off`.

Синтаксис фильтров `tracing` позволяет задать свой уровень для каждого модуля. Например, этот фильтр включает запись в log на уровне `debug` для вашего приложения, а для сообщений HTTP-клиента оставляет уровень `warn`:

```ini
LOG_LEVEL=info,app=debug,hyper=warn
```

Переменная `RUST_LOG` поддерживает тот же синтаксис фильтров. Если заданы обе переменные, приоритет у `RUST_LOG`. Поэтому значение `RUST_LOG`, экспортированное в оболочке, переопределяет `LOG_LEVEL` из файла `.env`.

<a name="formats"></a>
### Форматы

В формате `text` каждое сообщение занимает одну строку, которую удобно читать в терминале при локальной разработке. В формате `json` в каждой строке записывается один объект JSON. Этот формат удобен в production, когда поля собирает и индексирует агрегатор log:

```ini
LOG_FORMAT=json
```

В формате JSON каждая запись в log занимает одну строку. В начале идут время записи `time` в UTC, уровень `level` (`trace`, `debug`, `info`, `warning` или `error`), сообщение `message` и источник `target` — модуль, который создал запись. За ними следует отдельный объект (`request`, `job` и т. д.) со сведениями о запросе, команде, задаче по расписанию, тике, job или workflow, породивших запись. Поэтому агрегатор log может искать по таким путям, как `request.path`, `job.queue` или `workflow.step`. Собственные поля записи находятся в `fields`, а добавленные вами [значения контекста](#adding-context) — в `context`. Для удобства чтения запись в примере разбита на несколько строк:

```json
{
    "time": "2026-11-25T15:02:58.476885Z",
    "level": "info",
    "message": "Order shipped",
    "target": "app::orders",
    "request": {
        "id": "4bf92f…",
        "method": "POST",
        "path": "/orders/42/ship",
        "route": "/orders/{order}/ship"
    },
    "fields": {
        "order.id": 42
    }
}
```

Имя команды, задачи по расписанию, тика, job или workflow указывается в поле `name`, например `"job": {"name": "podcasts.process", "queue": "podcasts", …}` или `"workflow": {"name": "orders.fulfil", "run": "…", "step": "charge", "attempt": 1}`. В [Laravel Cloud](https://laravel.com/cloud) канал `laravel-cloud-socket` отправляет те же строки на страницу Logs, а в объекте запроса также есть поле с его идентификатором в Laravel Cloud — `cloud_request_id`. Если включена [трассировка OpenTelemetry](tracing.md), строки JSON также содержат `trace_id` и `span_id`.

<a name="channels"></a>
### Каналы

Каналы определяют, куда Laravel записывает сообщения:

| Канал | Куда идут записи |
| --- | --- |
| `stderr` | Стандартный поток ошибок, из которого записи собирают менеджеры процессов и контейнеры. Канал по умолчанию. |
| `stdout` | Стандартный поток вывода. |
| `daily` | Каждый день записи идут в новый файл в каталоге `storage/logs` (например, `laravel.2026-10-04.log`). |

Чтобы писать сразу в несколько каналов, перечислите их имена через запятую в `LOG_CHANNEL`.

<a name="channel-levels-and-formats"></a>
### Уровни и форматы каналов

По умолчанию `LOG_LEVEL` и `LOG_FORMAT` действуют для всех каналов. Чтобы задать отдельному каналу другой минимальный уровень, используйте `LOG_DAILY_LEVEL`, `LOG_STDERR_LEVEL` или `LOG_STDOUT_LEVEL`.

Если хотите хранить локальную копию предупреждений и ошибок, добавьте `daily` в `LOG_CHANNEL` в файле `.env`. С такой конфигурацией сообщения уровня `info` и выше по-прежнему идут в стандартный поток ошибок, а на диск записываются только предупреждения и ошибки:

```ini
LOG_CHANNEL=stderr,daily
LOG_LEVEL=info
LOG_DAILY_LEVEL=warn
```

Чтобы задать каналу собственный формат, настройте каналы в [файле конфигурации](configuration.md#config-files) `src/config/logging.rs`. Например, с этой конфигурацией `stderr` сохраняет текстовый формат, а ежедневные файлы записываются в JSON:

```rust
// src/config/logging.rs
use laravel::config::logging::{LogChannel, LogFormat, Logging};
use laravel::config::{self, Env};

#[config::section]
fn logging(env: &Env) -> Logging {
    Logging {
        channels: vec![
            LogChannel::stderr(),
            LogChannel::daily().level("warn").format(LogFormat::Json),
        ],
        ..Logging::from_env(env)
    }
}
```

Объявите модуль в `src/config/mod.rs` с помощью `mod logging;`. Каналы, заданные в коде, заменяют каналы из `LOG_CHANNEL` и не учитывают переменные `LOG_<CHANNEL>_LEVEL`. Поэтому задайте уровень каждого канала с помощью `.level(...)`, как в примере выше.

<a name="writing-log-messages"></a>
## Запись сообщений в log

Макросы `tracing` позволяют писать сообщения в log из любой части приложения. Для каждого уровня есть свой макрос:

```rust
tracing::trace!("Checking the post's tags");
tracing::debug!("Looking up the user");
tracing::info!("Post published");
tracing::warn!("The mail provider is slow");
tracing::error!("The welcome email couldn't be sent");
```

В каждое сообщение автоматически включается [контекст](#request-context) текущего запроса, команды или job. Идентификатор или путь запроса вручную записывать не нужно.

<a name="structured-fields"></a>
### Структурированные поля

Если сообщение в log относится к конкретной записи, например к посту или пользователю, передавайте идентификаторы отдельными структурированными полями, без подстановки в текст сообщения. Например, этот обработчик записывает в log каждую публикацию поста пользователем:

```rust
use laravel::model::update;
use laravel::prelude::*;

use crate::models::{Post, User};

pub async fn publish(
    Authenticated(user): Authenticated<User>,
    mut post: Post,
) -> laravel::Result<Redirect> {
    update!(post { published_at: laravel::now() }).await?;

    tracing::info!(post.id = post.id, user.id = user.id, "Post published");

    Ok(Redirect::back())
}
```

В формате `text` поля идут после сообщения. В формате `json` каждое поле становится ключом объекта `fields` в записи. Так агрегатор log может найти все события, связанные с постом `42`:

```text
INFO request{id=4bf92f… method=POST path=/posts/42/publish route=/posts/{post}/publish}: app::http::handlers::posts: Post published post.id=42 user.id=7
```

В структурированные поля можно напрямую передавать числа, строки и логические значения. Чтобы записать значение другого типа через реализацию `Display` или `Debug`, поставьте перед полем префикс `%` (для `Display`) или `?` (для `Debug`). Без префикса код со значениями таких типов, как `Timestamp`, не скомпилируется:

```rust
tracing::warn!(%user.email, ?user.email_verified_at, "The welcome email bounced");
```

<a name="request-context"></a>
## Контекст запроса

Приложение обрабатывает много запросов параллельно, поэтому записи от разных запросов перемешиваются. Чтобы отдельный запрос было проще проследить, Laravel выполняет каждый запрос в span `request`. В нём хранятся поля запроса `id`, `method`, `path` и `route`. Все записи в log, созданные во время этого запроса, наследуют эти поля, откуда бы они ни поступали — из приложения или из пакета:

```text
INFO request{id=4bf92f3577b34da6a3ce929d0e0e4736 method=GET path=/users/1 route=/users/{user}}: app::users: Looking up the user
```

Когда запрос завершается, Laravel также пишет итоговую строку с [кодом состояния и длительностью](#framework-log-lines). Для [потокового ответа](responses.md#streamed-responses), скачивания файла или [потока событий](responses.md#event-streams) Laravel записывает эту строку после отправки последней части, чтобы длительность учитывала передачу ответа целиком. Если клиент отключится до конца передачи, Laravel запишет код `499`.

<a name="request-ids"></a>
### Идентификаторы запросов

Каждый ответ содержит идентификатор запроса в заголовке `X-Request-Id`. Если пользователь сообщит об ошибке, по этому идентификатору можно найти записи в log. Если запрос уже пришёл с заголовком `X-Request-Id`, например от балансировщика нагрузки, Laravel сохраняет его. Чтобы получить идентификатор запроса внутри обработчика, объявите аргумент типа `RequestId`:

```rust
use laravel::http::RequestId;

pub async fn show(id: RequestId) -> String {
    format!("Your request was {id}")
}
```

<a name="command-context"></a>
### Команды, job и задачи по расписанию

Для операций вне HTTP-запроса тоже создаются span. Каждая консольная команда выполняется в span `command`, где записывается её имя:

```text
INFO command{command=reports:generate}: app::reports: Generating the monthly report
```

У [длительно работающих команд](console.md#long-running-commands), таких как `serve`, `schedule:work` и `queue:work`, нет единого span `command` на всё время жизни команды. Каждый запрос, каждая [задача по расписанию](scheduling.md) и каждый [job в queue](queues.md), которые они выполняют, получают собственный span. В span `scheduled_task` записывается описание задачи, а в span `job` — идентификатор этого job, его имя, соединение, queue и номер попытки.

<a name="adding-context"></a>
### Добавление контекста

Иногда во все записи в log за время обработки запроса нужно включить общие сведения, например о текущем tenant в мультитенантном приложении. Любое значение контекста, добавленное через [`laravel::context::add`](context.md#adding-to-the-context), автоматически попадает во все последующие записи в log для этого запроса, в том числе в сообщения об ошибках. В формате `text` поля контекста идут после полей сообщения. В формате `json` они находятся в объекте `context` записи:

```text
INFO request{id=4bf92f… method=POST path=/posts/42/publish route=/posts/{post}/publish}: app::http::handlers::posts: Post published post.id=42 user.id=7 tenant="acme"
```

Чтобы сохранить значение контекста без записи в log, воспользуйтесь [`add_hidden`](context.md#hidden-values).

<a name="errors-and-panics"></a>
## Ошибки и паники

[Обработчик ошибок](errors.md) записывает в log каждый сбой сервера с кодом `5xx` на уровне `error`. Текстом записи служит сообщение самой ошибки. В полях указываются тип ошибки, место в исходном коде и контекст запроса, а также цепочка причин, если она есть. Если в обработчике возникает паника, в запись попадают файл и строка, где она произошла:

```text
ERROR request{id=… method=GET path=/reports}: laravel::errors: No such file or directory (os error 2) type="core::io::error::Error" location=src/http/handlers/reports.rs:42:31
ERROR request{id=… method=GET path=/reports}: laravel::errors: panic at src/http/handlers/reports.rs:42:9: the disk is full type="laravel::errors::panic::Panic" location=src/http/handlers/reports.rs:42:9
```

В формате `json` тип ошибки, место в коде и причины находятся в объекте `error` записи, а не в `fields`:

```json
{"time": "2026-11-25T15:02:58.476885Z", "level": "error", "message": "the report couldn't be read", "target": "laravel::errors", "error": {"type": "core::io::error::Error", "location": "src/http/handlers/reports.rs:42:31", "causes": ["No such file or directory (os error 2)"]}, "request": {"id": "4bf92f…", "method": "GET", "path": "/reports", "route": "/reports"}}
```

Обработчик ошибок записывает в log только сбои с кодом `5xx`. Ошибки клиента, например `404` или ошибки валидации, считаются ожидаемым результатом и не создают записей уровня `error`. Чтобы исключить из log и конкретную серверную ошибку, [укажите, что её тип нужно игнорировать](errors.md#ignoring-errors-by-type).

<a name="framework-log-lines"></a>
## Записи фреймворка в log

Для записей о своей работе Laravel использует источники с префиксом `laravel::`. Большинство этих записей имеет уровень `debug` и при уровне `info` по умолчанию в log не попадает. Чтобы увидеть такие записи, увеличьте подробность log для нужного источника в `LOG_LEVEL`. Например, этот фильтр записывает каждую операцию с cache и каждый исходящий HTTP-запрос:

```ini
LOG_LEVEL=info,laravel::cache=debug,laravel::http::client=debug
```

| Источник | Уровень | Что записывает |
| --- | --- | --- |
| `laravel::request` | `info` локально, `debug` в остальных окружениях | Каждый завершённый запрос, включая `status` и `duration_ms` |
| `laravel::console` | `debug` | Каждую завершившуюся [консольную команду](console.md), включая `exit_code` и `duration_ms` |
| `laravel::queue` | `debug` | Каждый обработанный [job](queues.md), включая `outcome` и `duration_ms` |
| `laravel::workflow` | `warn` | Каждую неудачную попытку выполнить шаг [workflow](workflows.md), за которой последует повтор, включая `run`, `step` и `error` |
| `laravel::http::client` | `debug` | Каждый завершённый [исходящий запрос](http-client.md), включая `status` или `error`, а также `duration_ms` |
| `laravel::cache` | `debug` | Каждый ключ, который [cache](cache.md#logging) читает, записывает или удаляет |
| `laravel::redis` | `debug` | Каждую команду [Redis](redis.md) без её аргументов |
| `laravel::mail` | `debug` | Каждое письмо, которое отправляет [mailer](mail.md#tracing-and-logging) |
| `laravel::view` | `debug` | Каждое отрендеренное [представление](views.md), включая `duration_ms` |

Записи о запросах идут на уровне `info`, только если `APP_ENV` имеет значение `local`. Так при разработке можно следить за запросами в терминале. В production хостинг-платформа обычно уже пишет каждый запрос в свой log доступа. Чтобы запросы не записывались дважды, Laravel использует для этих записей уровень `debug`. Если ни один компонент перед вашим приложением не ведёт log доступа, вы можете снова включить записи о запросах:

```ini
LOG_LEVEL=info,laravel::request=debug
```

<a name="sending-logs-elsewhere"></a>
## Отправка записей из log во внешние сервисы

Каналы пишут в стандартный поток вывода или в локальные файлы. Ошибки также можно пересылать во внешний сервис отслеживания ошибок, чтобы ваша команда получала уведомления. Любой сервис, интегрированный с `tracing`, может получать записи из log через слой `tracing`, зарегистрированный с помощью `with_logging` в `src/app.rs`. По умолчанию пользовательские слои получают события всех уровней, поэтому подключите фильтр с помощью `with_filter` из `tracing_subscriber`.

[Service provider](packages.md#service-providers) также может зарегистрировать слой через `app.logging()` в своём методе `register`. Подробнее о регистрации слоёв из пакета см. в разделе [о logging](packages.md#logging) в руководстве по разработке пакетов. Если вы хотите экспортировать распределённые trace вместо записей из log, см. [руководство по трассировке](tracing.md).

<a name="sentry"></a>
### Sentry

Чтобы отправлять ошибки, trace и записи из log в [Sentry](https://sentry.io), добавьте в `Cargo.toml` crate `sentry` с feature `tracing` и crate `tracing-subscriber`:

```toml
[dependencies]
sentry = { version = "0.49", features = ["tracing"] }
tracing-subscriber = "0.3"
```

Затем зарегистрируйте слои `tracing` для Sentry и инициализируйте Sentry в hook загрузки в `src/app.rs`:

```rust
// src/app.rs
use laravel::prelude::*;
use sentry::integrations::tracing::{ErrorLayer, LogLayer, SpanLayer};
use tracing_subscriber::Layer;
use tracing_subscriber::filter::LevelFilter;

Application::configure()
    .with_logging(|logging, _| {
        logging
            .layer(SpanLayer::new().with_filter(LevelFilter::DEBUG))
            .layer(LogLayer::new().with_filter(LevelFilter::INFO))
            .layer(ErrorLayer::new().with_filter(LevelFilter::ERROR));
    })
    .with_services(|app| {
        app.singleton(|_| async {
            Ok(sentry::init(sentry::ClientOptions::new().traces_sample_rate(1.0)))
        });
    })
    .booted(|app| async move { app.resolve::<sentry::ClientInitGuard>().await.map(drop) })
```

Каждый слой обрабатывает свой тип сигналов:

- `SpanLayer` записывает каждый запрос, консольную команду и job в queue как отдельный trace. Имя trace определяется маршрутом, например `GET /users/{user}`. Запросы к базе данных, операции с cache и исходящие HTTP-запросы становятся дочерними span. Фильтр `DEBUG` включает span для базы данных, cache и Redis.
- `LogLayer` пересылает в log Sentry записи уровня `info` и выше и связывает их с активным trace.
- `ErrorLayer` создаёт в Sentry карточку ошибки для каждой строки log уровня `error`. Так Sentry получает и необработанные сбои сервера, и ошибки, которые вы сами записываете в log.

При `traces_sample_rate`, равном `1.0`, Sentry собирает все trace. Чтобы ограничить объём данных в production, уменьшите это значение (например, `0.1` соответствует 10%).

Инициализируйте Sentry в hook загрузки, а не в `main`. Laravel загружает переменные из файла `.env` в окружение процесса прямо перед загрузкой приложения, поэтому `sentry::init` получает заданное там значение `SENTRY_DSN`. Если хранить `ClientInitGuard` в контейнере сервисов, Sentry при завершении приложения отправит все накопившиеся события. Так ошибки из консольных команд, которые быстро завершаются, не потеряются.

Учтите, что слои Sentry не включают автоматически значения, которые вы [добавили в контекст запроса](#adding-context). Чтобы включить в сообщения эти значения контекста или пересылать сведения о сбоях в сервис без такого слоя, зарегистрируйте [функцию, которая сообщает об ошибках](errors.md#reporting-errors), и считывайте эти значения с помощью `context::all()`.
