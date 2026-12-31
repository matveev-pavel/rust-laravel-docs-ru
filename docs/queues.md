# Queues

- [Введение](#introduction)
    - [Соединения и queue](#connections-and-queues)
- [Конфигурация](#configuration)
    - [Хранилище cache для queue](#queue-cache-store)
    - [Драйверы](#drivers)
    - [Таблица job](#the-jobs-table)
    - [Redis](#redis)
    - [Amazon SQS](#amazon-sqs)
    - [Laravel Cloud](#laravel-cloud)
    - [Определение собственных соединений](#defining-your-own-connections)
- [Создание job](#creating-jobs)
    - [Модели в job](#models-in-jobs)
    - [Имена job](#job-names)
- [Отправка job](#dispatching-jobs)
    - [Соединения, queue и задержки](#connections-queues-and-delays)
    - [Транзакции базы данных](#database-transactions)
    - [Синхронная отправка](#synchronous-dispatching)
    - [Массовая отправка job](#dispatching-jobs-in-bulk)
    - [Уникальные job](#unique-jobs)
    - [Job с подавлением повторных отправок](#debounced-jobs)
- [Повторы и тайм-ауты](#job-options)
    - [Ограничение числа ошибок](#limiting-errors)
- [Внутри job](#inside-a-job)
    - [Возврат в queue, удаление и завершение с ошибкой](#releasing-deleting-and-failing)
    - [Обработка сбоев](#handling-failures)
- [Middleware для job](#job-middleware)
    - [Определение middleware](#defining-middleware)
    - [Назначение middleware для job](#assigning-middleware-to-jobs)
- [Цепочки job](#job-chains)
    - [Добавление job в цепочку](#adding-jobs-to-the-chain)
    - [Сбои цепочек](#chain-failures)
- [Batch](#job-batches)
    - [Таблицы batch](#the-batches-tables)
    - [Callback для batch](#batch-callbacks)
    - [Цепочки и batch](#chains-and-batches)
    - [Добавление job и отмена batch](#adding-jobs-and-cancelling-batches)
    - [Просмотр состояния batch](#inspecting-batches)
    - [Сбои batch](#batch-failures)
    - [Удаление старых batch](#pruning-batches)
- [Запуск worker](#running-the-worker)
    - [Опции worker](#worker-options)
    - [Конкурентное выполнение job в worker](#worker-concurrency)
    - [Запуск worker в production](#running-workers-in-production)
    - [Запуск worker в Laravel Cloud](#laravel-cloud-workers)
    - [Перезапуск worker](#restarting-workers)
    - [Приостановка queue](#pausing-queues)
    - [Подсчёт job](#counting-jobs)
- [Job, завершившиеся ошибкой](#failed-jobs)
    - [Повторный запуск job, завершившихся ошибкой](#retrying-failed-jobs)
    - [Удаление job, завершившихся ошибкой](#deleting-failed-jobs)
    - [Очистка queue](#clearing-queues)
- [События](#events)
- [Создание драйвера](#writing-a-driver)
- [Тестирование](#testing)
    - [Fake для queue](#faking-the-queue)
    - [Тестирование job](#testing-a-job)
    - [Тестирование цепочек](#testing-chains)
    - [Тестирование batch](#testing-batches)

<a name="introduction"></a>
## Введение

В веб-приложении могут быть операции, которые выполняются слишком долго, чтобы пользователь ждал их завершения. Например, перекодирование загруженного подкаста или отправка пачки писем. С queue такую операцию можно вынести в отдельный job. Приложение ответит сразу, а queue worker выполнит job в фоновом режиме в отдельном процессе.

Laravel предоставляет единый API queue для базы данных, Redis, Amazon SQS и управляемых queue Laravel Cloud. Каждый job — это структура с асинхронным методом `handle`. Его вызывает worker, запущенный командой `laravel queue:work`, когда забирает job из queue.

Если операция простая и ей не нужно переживать перезапуск, выполните её через [`task::background`](tasks.md#managed-background-work) в текущем процессе без queue. Чтобы поставить listener события в queue, используйте [listener в queue](events.md#queued-listeners).

<a name="connections-and-queues"></a>
### Соединения и queue

Прежде чем отправлять job, разберитесь, чем соединение отличается от queue. Соединение — это бэкенд, в котором хранятся job (например, база данных или сервер Redis). Queue — это именованный список job в соединении. У одного соединения может быть сколько угодно queue.

Если при отправке job не указать queue, он попадёт в queue `default` этого соединения. Разные queue позволяют расставлять приоритеты. Например, срочные job можно отправлять в queue `high` и настроить worker так, чтобы он обрабатывал её первой:

```shell
laravel queue:work --queue=high,default
```

<a name="configuration"></a>
## Конфигурация

По умолчанию Laravel использует соединение queue `database` и хранит job в таблице `jobs` в соединении с базой данных по умолчанию. Через переменные окружения можно выбрать другое соединение или изменить настройки по умолчанию:

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `QUEUE_CONNECTION` | Соединение по умолчанию | `database` |
| `DB_QUEUE_CONNECTION`, `DB_QUEUE_TABLE`, `DB_QUEUE` | Соединение с базой данных, таблицу и queue по умолчанию для соединения `database` | Соединение с базой данных по умолчанию, `jobs` и `default` |
| `REDIS_QUEUE_CONNECTION`, `REDIS_QUEUE` | Соединение с Redis и queue по умолчанию для соединения `redis` | `default` и `default` |
| `DB_QUEUE_FAILED_CONNECTION`, `DB_QUEUE_FAILED_TABLE` | Где хранятся [job, завершившиеся ошибкой](#failed-jobs) | Соединение с базой данных по умолчанию и таблица `failed_jobs` |

У соединений [Amazon SQS](#amazon-sqs) и [Laravel Cloud](#laravel-cloud) свои переменные окружения.

<a name="queue-cache-store"></a>
### Хранилище cache для queue

В [хранилище cache](cache.md) по умолчанию Laravel хранит сигналы для worker, счётчики ошибок job, блокировки уникальных job и состояние подавления повторных отправок. Если в приложении у каждого tenant свой cache, для queue можно выбрать общее хранилище, не меняя хранилище cache по умолчанию для приложения:

```rust
laravel::Application::configure().with_services(|app| {
    app.queue().use_cache("redis");
});
```

Используйте одно и то же хранилище на всех серверах, которые отправляют или выполняют job. Если несколько tenant используют общее хранилище, включите ID tenant в `unique_id` и `debounce_id`, когда job разных tenant должны быть независимы друг от друга.

<a name="drivers"></a>
### Драйверы

В Laravel есть несколько встроенных драйверов queue:

| Драйвер | Поведение |
| --- | --- |
| `database` | Хранит job в [таблице](#the-jobs-table), доступной через одно из [соединений с базой данных](database.md) |
| `redis` | Хранит job в [Redis](#redis). Требует feature `redis` |
| `sqs` | Отправляет job в queue [Amazon SQS](#amazon-sqs). Требует feature `sqs` |
| `cloud` | Отправляет job в [управляемые queue Laravel Cloud](#laravel-cloud). Требует feature `sqs` |
| `sync` | Выполняет каждый job сразу в текущем процессе. Если возникает ошибка, вызов отправки возвращает её |
| `discard` | Отбрасывает отправленные job без выполнения |

Драйвер `sync` удобен при локальной разработке, если вы не хотите запускать отдельный worker. В тестах Laravel использует этот драйвер по умолчанию. Чтобы полностью отключить выполнение job из queue, задайте `QUEUE_CONNECTION=discard`.

<a name="the-jobs-table"></a>
### Таблица job

Драйвер `database` хранит job, поставленные в queue, в таблице `jobs`, а [job, окончательно завершившиеся ошибкой](#failed-jobs), переносит в таблицу `failed_jobs`. Позже их можно просмотреть и запустить повторно. В новых приложениях обе таблицы и таблицы [batch](#job-batches) создаёт миграция `create_jobs_table`, которая содержит только макрос `queue::tables!`:

```rust
// database/migrations/0001_01_01_000002_create_jobs_table.rs
laravel::queue::tables!();
```

Запустите миграции, прежде чем отправлять job:

```shell
laravel migrate
```

Если вы меняете `DB_QUEUE_TABLE` или `DB_QUEUE_FAILED_TABLE`, замените макрос кодом миграции, в который он разворачивается, и укажите в нём соответствующие имена таблиц:

```rust
// database/migrations/0001_01_01_000002_create_jobs_table.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("jobs", |table| {
            table.id();
            table.string("queue");
            table.long_text("payload");
            table.integer("attempts").default(0);
            table.timestamp("reserved_at").nullable();
            table.timestamp("available_at");
            table.timestamp("created_at");

            table.index(["queue", "id"]);
        })
        .await?;

    tx.schema()
        .create("failed_jobs", |table| {
            table.id();
            table.string("job_id").length(36).unique();
            table.string("connection");
            table.string("queue");
            table.long_text("payload");
            table.long_text("error");
            table.timestamp("failed_at");

            table.index(["connection", "queue", "failed_at"]);
        })
        .await?;

    tx.schema()
        .create("job_batches", |table| {
            table.string("id").length(36).primary();
            table.string("name").nullable();
            table.integer("total_jobs");
            table.integer("pending_jobs");
            table.integer("failed_jobs");
            table.long_text("options");
            table.timestamp("created_at");
            table.timestamp("cancelled_at").nullable();
            table.timestamp("finished_at").nullable();
        })
        .await?;

    tx.schema()
        .create("job_batch_jobs", |table| {
            table.string("batch_id").length(36);
            table.string("job_id").length(36);
            table.string("status").length(16);

            table.primary(["batch_id", "job_id"]);
        })
        .await
}
```

Job, окончательно завершившиеся ошибкой, записываются в `failed_jobs` при любом драйвере queue, кроме управляемых queue в [Laravel Cloud](#laravel-cloud). В этом случае job сохраняются в дашборде Laravel Cloud, где их можно просмотреть, запустить повторно или удалить. Если вы хотите отбрасывать такие job, задайте для `queue.failed` значение `FailedJobs::Discard` в [конфигурации queue](#defining-your-own-connections):

```rust
use laravel::config::queue::FailedJobs;

queue.failed = FailedJobs::Discard;
```

<a name="redis"></a>
### Redis

Чтобы хранить job в Redis, включите Cargo feature `redis` для Laravel:

```shell
cargo add laravel-rust --features redis
```

Затем настройте [соединение с Redis](redis.md), а в файле `.env` задайте `QUEUE_CONNECTION=redis`.

Храните job в отдельной от [cache](cache.md) базе Redis: при очистке cache удаляются все ключи этой базы. По умолчанию соединение Redis `default` использует базу 0, а соединение `cache` — базу 1. Если в `REDIS_URL` указан номер базы, оба соединения используют её. В этом случае настройте для queue отдельное соединение с Redis. Laravel не добавляет префиксы к ключам queue, поэтому разным приложениям нужны отдельные серверы Redis.

<a name="blocking"></a>
#### Блокирующее ожидание

По умолчанию свободный worker ждёт `--sleep` секунд, прежде чем снова проверить наличие job. Если задано `block_for`, worker блокируется, ожидая job от Redis не дольше указанного времени. Как только job попадает в queue, worker его забирает. Задайте `block_for` в [конфигурации queue](#defining-your-own-connections):

```rust
use laravel::config::queue::RedisQueue;

queue.add_connection("redis", RedisQueue::from_env(env).block_for(5.seconds()));
```

В Redis Cluster опция `block_for` не поддерживается.

<a name="amazon-sqs"></a>
### Amazon SQS

Чтобы использовать queue [Amazon SQS](https://aws.amazon.com/sqs/), включите Cargo feature `sqs` для Laravel:

```shell
cargo add laravel-rust --features sqs
```

Затем в файле `.env` задайте `QUEUE_CONNECTION=sqs`. Соединение `sqs` можно настроить через следующие переменные окружения:

| Переменная | Описание | По умолчанию |
| --- | --- | --- |
| `SQS_REGION` | Регион AWS для ваших queue | `AWS_DEFAULT_REGION`, а если эта переменная не задана — регион, который определяет AWS SDK (например, по `AWS_REGION`) |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Учётные данные AWS | Учётные данные определяет AWS SDK, например по роли IAM контейнера |
| `SQS_PREFIX` | Базовый URL для queue (`https://sqs.us-east-1.amazonaws.com/123456789012`) | URL каждой queue определяется по её имени |
| `SQS_SUFFIX` | Суффикс, который добавляется к имени каждой queue (например, `-production`) | Без суффикса |
| `SQS_QUEUE` | Queue по умолчанию для соединения | `default` |
| `AWS_ENDPOINT_URL_SQS` | Собственный endpoint SQS (например, адрес локального эмулятора) | Endpoint AWS для выбранного региона |
| `SQS_OVERFLOW_ENABLED`, `SQS_OVERFLOW_STORE` | Позволяют хранить payload сверх лимитов SQS в хранилище cache | Выключено, выбрано хранилище cache по умолчанию |

Каждое имя queue напрямую соответствует queue SQS. С указанными выше префиксом и суффиксом queue `emails` получит URL `https://sqs.us-east-1.amazonaws.com/123456789012/emails-production`. Laravel не создаёт queue SQS автоматически, поэтому сначала создайте их в AWS. Чтобы свободные worker эффективно ждали новых job с помощью длительного опроса, задайте в AWS для каждой queue время ожидания при получении сообщения до 20 секунд.

Job можно отправлять с задержкой дольше 15 минут — лимита SQS. Laravel удерживает их, пока не подойдёт срок. Job из SQS, завершившиеся ошибкой, записываются в [таблицу `failed_jobs`](#the-jobs-table), поэтому драйверу `sqs` нужна feature для работы с базой данных, если вы не отбрасываете такие job.

<a name="fifo-queues"></a>
#### Queue FIFO

Любая queue с именем, оканчивающимся на `.fifo`, считается queue SQS FIFO. Job в каждой группе сообщений обрабатываются по одному в порядке отправки. Если задано `SQS_SUFFIX`, Laravel вставляет суффикс перед `.fifo`, и `orders.fifo` превращается в `orders-production.fifo`. Укажите группу сообщений через `on_group`. Все job, отправленные без указания группы, попадают в одну общую группу:

```rust
use laravel::prelude::*;

pub async fn ship(Params(order_id): Params<i64>) -> laravel::Result<Redirect> {
    let order = Order::find_or_fail(order_id).await?;

    ShipOrder { order_id }
        .dispatch()
        .on_queue("orders.fifo")
        .on_group(format!("customer-{}", order.customer_id))
        .await?;

    Ok(Redirect::back())
}
```

Queue SQS FIFO отбрасывает job, если его ID дедупликации совпадает с ID другого job, отправленного за последние пять минут. По умолчанию Laravel создаёт уникальный ID при каждой отправке, поэтому даже одинаковые job выполняются отдельно. Чтобы отсеивать дубликаты, передайте свой `deduplication_id`:

```rust
ShipOrder { order_id }
    .dispatch()
    .on_queue("orders.fifo")
    .deduplication_id(format!("ship-order-{order_id}"))
    .await?;
```

Queue SQS FIFO не поддерживают задержки для отдельных сообщений, поэтому отправляйте отложенные job в стандартную queue.

<a name="large-payloads"></a>
#### Job с большим payload

Размер сообщения SQS ограничен 1 МиБ. Попытка отправить job большего размера возвращает ошибку. Чтобы разрешить payload большего размера, задайте `SQS_OVERFLOW_ENABLED=true`. Тогда payload, превышающий лимит, будет сохраняться в хранилище [cache](cache.md), а сообщение SQS будет содержать только ключ cache. Через `SQS_OVERFLOW_STORE` можно выбрать конкретное хранилище. Если переменную не задавать, используется хранилище по умолчанию. Чтобы все worker могли прочитать payload, используйте общее хранилище, например `database` или `redis`.

<a name="laravel-cloud"></a>
### Laravel Cloud

Управляемые queue в [Laravel Cloud](https://cloud.laravel.com) предоставляют готовую инфраструктуру queue с автомасштабированием и не требуют настройки AWS. При резком наплыве job инфраструктура масштабируется автоматически, поэтому вам не нужно создавать queue SQS, управлять учётными данными IAM или рассчитывать мощности серверов queue. Приложения с управляемыми queue автоматически получают готовое соединение `cloud`. Чтобы использовать его по умолчанию, включите feature `sqs` и задайте `QUEUE_CONNECTION=cloud`.

Управляемые queue работают на SQS и поддерживают все возможности [драйвера `sqs`](#amazon-sqs), включая [queue FIFO](#fifo-queues) и [job с большим payload](#large-payloads). Хранение payload сверх лимита можно включить в настройках queue Laravel Cloud или через `CLOUD_QUEUE_OVERFLOW_ENABLED` и `CLOUD_QUEUE_OVERFLOW_STORE`. В дашборде Laravel Cloud можно отслеживать ход выполнения каждого job. Job, окончательно завершившиеся ошибкой, сохраняются прямо в дашборде, минуя таблицу `failed_jobs`. Там их можно просмотреть, запустить повторно или удалить.

<a name="defining-your-own-connections"></a>
### Определение собственных соединений

Если вам нужно дополнительное соединение (например, `reports`, которое хранит job в таблице `report_jobs` в соединении с базой данных `reporting`), создайте [файл конфигурации](configuration.md#config-files) `src/config/queue.rs`. Начните с `Queue::from_env`, чтобы унаследовать соединения по умолчанию, а затем добавьте свои. Несколько соединений могут использовать один драйвер с разными настройками:

```rust
// src/config/queue.rs
use laravel::config::queue::{DatabaseQueue, Queue};
use laravel::config::{self, Env};

#[config::section]
fn queue(env: &Env) -> Queue {
    let mut queue = Queue::from_env(env);

    queue.add_connection(
        "reports",
        DatabaseQueue::new()
            .connection("reporting")
            .table("report_jobs")
            .queue("reports"),
    );

    queue
}
```

Затем добавьте файл в `src/config/mod.rs`:

```rust
mod queue;
```

Теперь можно отправлять job в это соединение по имени, как показано в разделе [«Соединения, queue и задержки»](#connections-queues-and-delays).

<a name="creating-jobs"></a>
## Создание job

Job — это структура с derive `Queueable` и блоком impl с атрибутом `#[job]`, в котором определён метод `handle`. Job можно размещать в любом модуле (например, в `src/jobs/`). Laravel находит их автоматически, поэтому регистрировать их не нужно.

Допустим, приложение для публикации подкастов обрабатывает каждый загруженный эпизод перед публикацией. Job получает ID подкаста и при выполнении загружает модель `Podcast`:

```rust
// src/jobs/process_podcast.rs
use laravel::queue::{Queueable, job};

use crate::models::Podcast;

#[derive(Queueable)]
pub struct ProcessPodcast {
    pub podcast_id: i64,
}

#[job]
impl ProcessPodcast {
    async fn handle(self) -> laravel::Result<()> {
        let podcast = Podcast::find_or_fail(self.podcast_id).await?;

        // Process the uploaded podcast...

        Ok(())
    }
}
```

Job в queue хранятся в сериализованном виде, пока их не выполнит worker. Поэтому передавайте в job обычные данные или [модели](#models-in-jobs). Соединения с базой данных и дескрипторы открытых файлов для этого не подходят.

Метод `handle` принимает `self` по значению и возвращает `()` или `laravel::Result<()>`. Помимо `self`, он может принимать в любом порядке [сервисы](container.md) через `Inject<T>`, [секции конфигурации](configuration.md#your-own-config-sections) через `Section<T>` и данные о текущей попытке через [`&Attempt`](#inside-a-job):

```rust
use laravel::container::Inject;
use laravel::queue::job;

use crate::models::Podcast;
use crate::services::AudioProcessor;

#[job]
impl ProcessPodcast {
    async fn handle(self, processor: Inject<AudioProcessor>) -> laravel::Result<()> {
        let podcast = Podcast::find_or_fail(self.podcast_id).await?;

        processor.process(&podcast).await?;

        Ok(())
    }
}
```

Каждый job выполняется в новом [контексте приложения](context.md). Хотя HTTP-запроса и сессии нет, доступны helper `config` и `resolve`, генерация URL и helper `once`. Laravel переносит в контекст выполнения job все [значения контекста](context.md#adding-to-the-context), доступные на момент отправки, например активного tenant.

<a name="models-in-jobs"></a>
### Модели в job

Модели можно хранить прямо в полях job, чтобы не сохранять ID и не загружать записи вручную. При отправке job Laravel сериализует только первичный ключ каждой модели. Перед вызовом `handle` worker заново загружает модель из базы данных, чтобы job всегда работал с актуальными данными:

```rust
// src/jobs/process_podcast.rs
use laravel::queue::{Queueable, job};

use crate::models::Podcast;

#[derive(Queueable)]
pub struct ProcessPodcast {
    pub podcast: Podcast,
}

#[job]
impl ProcessPodcast {
    async fn handle(self) -> laravel::Result<()> {
        // Process self.podcast...

        Ok(())
    }
}
```

При отправке передавайте модель напрямую (`ProcessPodcast { podcast }.dispatch().await?`). Для полей `Option<Podcast>` и `Vec<Podcast>` Laravel тоже сохраняет ключи и заново загружает модели при выполнении job. Laravel не сериализует отношения. Загрузите те, которые нужны методу `handle`, например вызовом `self.podcast.load(Podcast::episodes).await?`.

Если к моменту выполнения job строки модели уже нет в базе данных, worker удаляет job без выполнения. Например, нет смысла обрабатывать подкаст, который автор уже удалил: повтор job всё равно не восстановит запись. Worker записывает каждое такое удаление в log на уровне `info` и указывает отсутствующую модель и её ключи. Событие [`JobProcessed`](#events) для job сообщает исход `MissingModels`. Если отсутствующие записи относятся к полю `Vec<Podcast>`, worker пропускает их и выполняет job с оставшимися моделями.

Если удалённый job входил в [цепочку](#job-chains), остальные job в цепочке не выполняются, а её [callback `catch`](#chain-failures) не вызывается, поскольку ни один job не завершился ошибкой. В [batch](#job-batches) этот job и оставшиеся job его цепочки считаются пропущенными. Batch по-прежнему может завершиться и вызвать свои callback `then`.

Если удаление записи говорит о сбое (например, счёт для job оплаты не должен исчезать или цепочка должна отменить предыдущие шаги в `catch`), добавьте `fail_when_missing_models`. В этом случае job окончательно завершится ошибкой `MissingModels`:

```rust
#[job(fail_when_missing_models)]
impl ChargeInvoice {
    // ...
}
```

Даже с `fail_when_missing_models` hook `failed` у job, завершившегося ошибкой, не вызывается: worker не может загрузить модели job, чтобы передать их в hook.

<a name="job-names"></a>
### Имена job

Laravel записывает имя job в его payload. При выполнении worker определяет тип job по этому имени. По умолчанию именем служит путь к типу в дереве модулей (`app::jobs::ProcessPodcast`). Если переименовать или переместить структуру, worker не сможет определить тип job, которые уже стоят в queue. Чтобы идентификатор job сохранялся при рефакторинге, задайте имя явно:

```rust
#[job(name = "podcasts.process")]
impl ProcessPodcast {
    // ...
}
```

Job, уже стоящие в queue, сохраняют те поля, с которыми их сериализовали. Добавляя поле, пометьте его атрибутом `#[serde(default)]`, чтобы уже отправленные job по-прежнему десериализовались. Если вы переименовываете поле, сохраните прежнее имя с помощью `#[serde(alias = "...")]`:

```rust
#[derive(Queueable)]
pub struct TranscribeEpisode {
    #[serde(alias = "podcast_id")]
    pub episode_id: i64,
    #[serde(default)]
    pub include_timestamps: bool,
}
```

Если вы добавляете в структуру job новое поле с моделью и используете `#[serde(default)]`, оберните модель в `Option` или `Vec`: у самой модели нет значения по умолчанию.

<a name="dispatching-jobs"></a>
## Отправка job

Определив job, вызовите метод `dispatch`, сгенерированный атрибутом `#[job]`, и дождитесь результата. Job при этом отправится в соединение queue по умолчанию, если не указано другое. Этот обработчик создаёт подкаст и ставит job по его обработке в queue для выполнения в фоновом режиме:

```rust
use laravel::model::create;
use laravel::prelude::*;

use crate::jobs::ProcessPodcast;

#[laravel::input]
#[validate(anyone)]
pub struct NewPodcast {
    #[validate(required, max_length(255))]
    title: String,
}

pub async fn store(Valid(form): Valid<NewPodcast>) -> laravel::Result<Redirect> {
    let podcast = create!(Podcast { title: &form.title }).await?;

    ProcessPodcast { podcast }.dispatch().await?;

    Ok(Redirect::to("/podcasts"))
}
```

Дождавшись результата `dispatch`, вы получите `Some(JobId)`, если job отправлен в queue или его отправка отложена до commit транзакции базы данных. Этот же ID возвращает `attempt.id()` и используют команды для [job, завершившихся ошибкой](#failed-jobs). Если блокировку уже удерживает экземпляр [уникального job](#unique-jobs), вы получите `None`. Отправлять job можно из обработчиков маршрутов, консольных команд, задач по расписанию, listener событий и других job.

<a name="connections-queues-and-delays"></a>
### Соединения, queue и задержки

Прежде чем дожидаться результата отправки, можно указать соединение, выбрать queue или задать задержку, после которой job станет доступен для выполнения:

```rust
ProcessPodcast { podcast }
    .dispatch()
    .on_connection("redis")
    .on_queue("podcasts")
    .delay(10.minutes())
    .await?;
```

Метод `delay` принимает промежуток времени, `Timestamp` или `ZonedDateTime`. Соединение `sync` игнорирует задержки и выполняет job сразу.

Чтобы Laravel по умолчанию отправлял каждый экземпляр job в определённую queue, задайте [опцию `queue`](#job-options) в самом job (`#[job(queue = "podcasts")]`). Вызов `on_queue` при отправке переопределяет этот выбор.

<a name="database-transactions"></a>
### Транзакции базы данных

Если вы отправляете job внутри [транзакции базы данных](database.md#transactions), Laravel ставит его в queue только после commit транзакции. При откате Laravel отбрасывает job. Так worker приступает к обработке job только после того, как его записи в базе данных станут видны:

```rust
use laravel::db;
use laravel::model::create;

db::transaction(async |_tx| {
    let podcast = create!(Podcast { title: &form.title }).await?;

    ProcessPodcast { podcast }.dispatch().await?;

    Ok(())
})
.await?;
```

Внутри транзакции `dispatch` сразу возвращает `JobId`, а job попадает в queue только после commit. Если отправка после commit завершится ошибкой, `db::transaction` вернёт эту ошибку, а изменения в базе данных уже прошли commit и останутся в силе. Подробнее об этом в разделе [«Операции после commit»](database.md#after-commit-work-from-business-logic). В таком случае повторите отправку job, не запуская транзакцию заново.

[События](events.md#database-transactions), отправленные внутри транзакции, также обрабатываются только после её commit.

<a name="synchronous-dispatching"></a>
### Синхронная отправка

Чтобы выполнить job сразу в текущем процессе, минуя queue, вызовите `dispatch_sync`:

```rust
ProcessPodcast { podcast }.dispatch_sync().await?;
```

Job проходит обычный жизненный цикл, а `dispatch_sync` возвращает любую ошибку из `handle`. В отличие от `dispatch`, этот метод запускает job сразу, даже внутри открытой транзакции базы данных. Поэтому job видит изменения этой транзакции, которые ещё не прошли commit.

<a name="dispatching-jobs-in-bulk"></a>
### Массовая отправка job

Чтобы поставить в queue сразу много job, передайте их в `queue::bulk`. Laravel отправит их за минимально возможное число запросов к бэкенду, без отдельной отправки каждого job:

```rust
use laravel::queue;

let subscriber_ids = Subscriber::query()
    .filter(Subscriber::podcast_id.eq(podcast.id))
    .pluck(Subscriber::id)
    .await?;

let jobs = subscriber_ids.into_iter().map(|subscriber_id| NotifySubscriber {
    podcast_id: podcast.id,
    subscriber_id,
});

queue::bulk(jobs).on_queue("notifications").await?;
```

Функция `queue::bulk` принимает один job, итератор job одного типа или кортеж job разных типов. Она возвращает `Vec<Option<JobId>>` в порядке передачи job. Если блокировка уникального job уже удерживается, этот job пропускается, а на его месте в векторе будет `None`. Если при отправке возникнет ошибка, первые job из группы уже могут оказаться в queue. Если нужно отслеживать группу job целиком или вызывать callback после их завершения, используйте [batch](#job-batches).

<a name="unique-jobs"></a>
### Уникальные job

Иногда нужно, чтобы в queue в каждый момент времени было не более одного экземпляра job. Добавьте `unique` в атрибут `#[job]`, чтобы предотвратить повторную отправку, пока уже отправленный экземпляр ждёт выполнения или выполняется:

```rust
use laravel::queue::{Queueable, job};

#[derive(Queueable)]
pub struct UpdateSearchIndex;

#[job(unique)]
impl UpdateSearchIndex {
    async fn handle(self) {
        // Update the search index...
    }
}
```

Пока `UpdateSearchIndex` находится в queue или выполняется, Laravel молча игнорирует повторные отправки независимо от соединения и queue. Блокировка снимается автоматически после завершения job или его окончательного сбоя.

> [!WARNING]
> Уникальные job используют [атомарные блокировки в cache](cache.md#atomic-locks), поэтому все процессы, отправляющие job, и все worker должны работать с одним и тем же [хранилищем cache для queue](#queue-cache-store), например `database` или `redis`.

<a name="unique-id-and-lock-duration"></a>
#### Уникальный ID и длительность блокировки

По умолчанию уникальность определяется только типом job. Чтобы job для разных записей могли выполняться параллельно (например, чтобы одновременно обновлять поисковые индексы разных товаров), определите метод `unique_id`. Он может возвращать значение любого типа, реализующего `Display`. Чтобы ограничить время действия блокировки, укажите `unique_for` вместо `unique`:

```rust
use laravel::queue::{Queueable, job};

#[derive(Queueable)]
pub struct UpdateSearchIndex {
    pub product_id: i64,
}

#[job(unique_for = 1.hours())]
impl UpdateSearchIndex {
    fn unique_id(&self) -> i64 {
        self.product_id
    }

    async fn handle(self) {
        // Update the product's search index...
    }
}
```

Если указать `unique_for = 1.hours()`, Laravel будет игнорировать повторные отправки для одного и того же товара до завершения job, окончательного сбоя или истечения часа. В этот час входят задержки и повторы. Ограничение по времени также защищает от бессрочной блокировки, если job потерялся или был удалён при очистке queue.

Блокировка job, отправленного в составе [цепочки](#job-chains), снимается до отправки следующего job. Если для следующего job блокировка уже взята, оставшаяся часть цепочки пропускается. Для job в [batch](#job-batches) и при прямом вызове `dispatch_sync` уникальность не проверяется. Если нужно сохранить *последний* отправленный экземпляр вместо первого, используйте [job с подавлением повторных отправок](#debounced-jobs).

<a name="debounced-jobs"></a>
### Job с подавлением повторных отправок

Если за короткое время job может отправляться несколько раз подряд, бывает достаточно выполнить только последний экземпляр. Например, если пост отредактировали трижды за несколько секунд, его поисковый индекс достаточно обновить один раз. Задайте `debounce_for` в атрибуте `#[job]` и реализуйте `debounce_id`, чтобы объединить в группы отправки, которые должны заменять друг друга:

```rust
use laravel::prelude::*;
use laravel::queue::{Queueable, job};

#[derive(Queueable)]
pub struct UpdateSearchIndex {
    pub post_id: i64,
}

#[job(debounce_for = 30.seconds())]
impl UpdateSearchIndex {
    fn debounce_id(&self) -> i64 {
        self.post_id
    }

    async fn handle(self) -> laravel::Result<()> {
        // Update the post's search index...

        Ok(())
    }
}
```

После каждой отправки job становится доступным для выполнения через 30 секунд. Когда подходит его очередь, worker отбрасывает его, если ещё ожидает выполнения более свежий экземпляр job для того же поста. Метод `debounce_id` может возвращать любой тип, реализующий `Display`. Если его не определять, каждый новый экземпляр job будет заменять ранее отправленные job того же типа.

Если правки поступают непрерывно, каждая отправка будет заново запускать отсчёт и выполнение будет откладываться бесконечно. Чтобы ограничить общую задержку, задайте `max_wait`. Как только самый ранний из ожидающих экземпляров job прождёт столько времени, следующий отправленный экземпляр выполнится сразу:

```rust
#[job(debounce_for = 30.seconds(), max_wait = 2.minutes())]
```

Laravel хранит состояние подавления повторных отправок в [хранилище cache для queue](#queue-cache-store). Используйте общее хранилище, например `database` или `redis`. Соединение `sync` выполняет job сразу, поэтому повторные отправки в нём не подавляются.

<a name="job-options"></a>
## Повторы и тайм-ауты

По умолчанию на выполнение job даётся одна попытка. Если job возвращает ошибку или паникует, он не повторяется. Повторы, backoff и тайм-ауты выполнения можно задать в атрибуте `#[job]`:

```rust
use laravel::prelude::*;
use laravel::queue::job;

#[job(
    queue = "podcasts",
    tries = 3,
    backoff = [10.seconds(), 1.minutes()],
    timeout = 2.minutes(),
)]
impl ProcessPodcast {
    // ...
}
```

С этими опциями после ошибки job ждёт 10 секунд перед второй попыткой и одну минуту перед третьей. Если третья попытка тоже завершится ошибкой, сбой будет окончательным. Если `backoff` задан списком, каждый его элемент определяет задержку перед соответствующим повтором. Для всех дальнейших повторов используется последнее значение.

| Опция | Описание | По умолчанию |
| --- | --- | --- |
| `queue = "podcasts"` | Queue по умолчанию, если при отправке не указан `on_queue` | Queue по умолчанию для соединения |
| `tries = 3` | Максимальное число попыток, включая те, после которых job возвращён в queue | `1` |
| `backoff = 30.seconds()` | Задержка до следующей попытки или список таких задержек, например `[10.seconds(), 1.minutes()]` | Без задержки |
| `timeout = 2.minutes()` | Максимальная длительность одной попытки | 60 секунд |
| `retry_for = 1.hours()` | Промежуток после отправки, в течение которого можно повторять job. Заменяет `tries` | Без ограничения |
| `max_errors = 3` | Максимальное число неудачных попыток до [прекращения повторов](#limiting-errors) | Определяется значением `tries` |
| `unique`, `unique_for` | Игнорировать повторные отправки [уникальных job](#unique-jobs) | Принимать повторные отправки |
| `debounce_for`, `max_wait` | Интервал дедупликации для [job с подавлением повторных отправок](#debounced-jobs) | Без подавления повторных отправок |
| `name = "podcasts.process"` | Стабильное [имя job](#job-names), сохраняемое в payload | Путь к типу |
| `fail_when_missing_models` | Завершает job ошибкой, если [нет строки модели](#models-in-jobs) | Job удаляется |

Опции относятся к типу job. После deploy нового кода изменения вступят в силу и для job, уже стоящих в queue.

Если job превышает свой `timeout`, worker отменяет его в ближайшей точке `.await` и завершает попытку ошибкой `JobTimedOut`. В Rust отменить future можно только в точках `.await`, поэтому выносите операции, нагружающие процессор, и блокирующие операции в [`task::spawn_blocking`](tasks.md#blocking-work).

Если попытка завершилась ошибкой и job будет повторён, worker записывает ошибку в log как предупреждение. Когда job окончательно завершается ошибкой, worker записывает его в [таблицу job, завершившихся ошибкой](#failed-jobs), вызывает его [hook `failed`](#handling-failures) и сообщает об ошибке через [обработчик ошибок](errors.md#reporting-errors). Если задано `retry_for`, сбой считается окончательным, как только выясняется, что срок повторов истечёт до следующей попытки. В записи job сохраняется ошибка последней выполненной попытки.

<a name="limiting-errors"></a>
### Ограничение числа ошибок

Если job многократно [возвращает себя в queue](#releasing-deleting-and-failing) (например, ждёт, когда внешний лимит частоты позволит продолжить работу), ему может потребоваться много попыток. При неожиданных ошибках такой job всё же должен быстро завершиться ошибкой. Используйте `retry_for` вместе с `max_errors`: тогда job сможет возвращаться в queue в пределах заданного времени и окончательно завершится ошибкой, когда наберётся указанное число ошибок:

```rust
#[job(retry_for = 1.hours(), max_errors = 3)]
impl SyncContacts {
    // ...
}
```

Все worker ведут счёт ошибок в [хранилище cache для queue](#queue-cache-store), поэтому используйте общее хранилище, например `database` или `redis`.

<a name="inside-a-job"></a>
## Внутри job

Метод `handle` может принимать `&Attempt`, чтобы получать сведения о текущем выполнении. Метод `number()` возвращает номер попытки с нумерацией от единицы, а `id()` — `JobId` этого job:

```rust
use laravel::queue::{Attempt, job};

#[job(tries = 3)]
impl ProcessPodcast {
    async fn handle(self, attempt: &Attempt) -> laravel::Result<()> {
        tracing::info!(id = %attempt.id(), run = attempt.number(), "processing podcast");

        // ...

        Ok(())
    }
}
```

Метаданные текущего job доступны через `name()`, `connection()` и `queue()`.

<a name="releasing-deleting-and-failing"></a>
### Возврат в queue, удаление и завершение с ошибкой

С помощью `Attempt` job также может управлять собственным жизненным циклом. Например, этот job удаляет себя, если подкаст отправили в архив, и возвращает себя в queue, если загрузка аудио ещё продолжается:

```rust
use laravel::prelude::*;
use laravel::queue::{Attempt, job};

#[job(retry_for = 1.hours())]
impl ProcessPodcast {
    async fn handle(self, attempt: &Attempt) -> laravel::Result<()> {
        if self.podcast.archived {
            attempt.delete();
            return Ok(());
        }

        if !self.podcast.uploaded {
            attempt.release(30.seconds());
            return Ok(());
        }

        // Process the uploaded podcast...

        Ok(())
    }
}
```

- `release(delay)` возвращает job в его queue, чтобы он выполнился снова после указанной задержки. Попытки, после которых job возвращается в queue, учитываются в `tries`. Если job часто возвращается в queue, вместо ограничения по числу попыток используйте `retry_for`, как показано в разделе [«Ограничение числа ошибок»](#limiting-errors).
- `delete()` удаляет job из queue без повтора.
- `fail(error)` окончательно завершает job ошибкой без дальнейших повторов.

Эти указания вступают в силу, когда `handle` возвращает `Ok(())`. Если `handle` возвращает ошибку, попытка завершается ошибкой, даже если вы вызвали `release`. Единственное исключение — ошибка [ограничения частоты](rate-limiting.md#outside-a-request): при возврате `TooManyAttempts` job автоматически возвращается в queue, пока лимит не позволит его выполнить.

<a name="handling-failures"></a>
### Обработка сбоев

Когда job окончательно завершается ошибкой, может понадобиться уведомить пользователя или убрать результаты частично выполненной работы. Добавьте асинхронный метод `failed` рядом с `handle`. Он принимает `&laravel::Error` и может принимать те же внедряемые аргументы, что и `handle`:

```rust
use laravel::model::update;
use laravel::queue::job;

#[job(tries = 3)]
impl ProcessPodcast {
    async fn handle(self) -> laravel::Result<()> {
        // Process the uploaded podcast...

        Ok(())
    }

    async fn failed(self, error: &laravel::Error) -> laravel::Result<()> {
        let mut podcast = self.podcast;

        update!(podcast { failure: Some(error.to_string()) }).await?;

        Ok(())
    }
}
```

Метод `failed` получает новый экземпляр job, десериализованный из сохранённого payload. Модели в полях загружаются заново, поэтому изменения в памяти, сделанные во время `handle`, не сохраняются.

<a name="job-middleware"></a>
## Middleware для job

Если в нескольких job нужны одни и те же проверки или ограничения частоты, вынесите их в middleware для job, чтобы не повторять в каждом методе `handle`. Например, так можно соблюдать лимит отправки писем у почтового провайдера или пропускать неподтверждённых пользователей. Чтобы несколько экземпляров одного job не выполнялись одновременно, создайте middleware на основе [блокировки в cache](cache.md#atomic-locks).

<a name="defining-middleware"></a>
### Определение middleware

Middleware для job — это асинхронная функция с атрибутом `#[middleware]` из `laravel::queue`. Она принимает `next`, через который доступна оставшаяся цепочка обработки, и возвращает `laravel::Result<()>`. Например, этот middleware [ограничивает частоту](rate-limiting.md#outside-a-request) job на отправку писем до 14 в секунду суммарно по всем worker. Job сверх лимита возвращаются в queue, пока лимит не позволит их выполнить:

```rust
use laravel::queue::{Next, middleware};
use laravel::rate_limit::{self, Limit};

#[middleware]
pub async fn mail_rate_limit(next: Next) -> laravel::Result<()> {
    rate_limit::attempt("mail", Limit::per_second(14)).await??;

    next.run().await
}
```

Вызов `next.run()` выполняет оставшуюся цепочку обработки и возвращает её результат. Так middleware может выполнять код до и после `handle` или вовсе пропустить его вызов. Перед `next` функция middleware может принимать любые внедряемые параметры, доступные методу `handle`, в том числе `&Attempt` для возврата job в queue, его удаления или завершения с ошибкой.

Чтобы передать в функцию middleware данные из job (например, ID пользователя), объявите соответствующие параметры после `next`. Laravel внедряет параметры до `next`, а после `next` идут параметры, значения которых вы передаёте при [назначении middleware для job](#assigning-middleware-to-jobs), например через `skip_unverified_users(self.user_id)`. Этот middleware удаляет job, если пользователь не подтвердил адрес электронной почты:

```rust
use laravel::queue::{Attempt, Next, middleware};

use crate::models::User;

#[middleware]
pub async fn skip_unverified_users(
    attempt: &Attempt,
    next: Next,
    user_id: i64,
) -> laravel::Result<()> {
    let verified = User::find(user_id)
        .await?
        .is_some_and(|user| user.email_verified_at.is_some());

    if !verified {
        attempt.delete();
        return Ok(());
    }

    next.run().await
}
```

Middleware также может перехватывать ошибки, которые возвращает job. Например, этот middleware при ошибке в `handle` возвращает job в queue и не завершает попытку ошибкой:

```rust
#[middleware]
pub async fn release_on_error(attempt: &Attempt, next: Next) -> laravel::Result<()> {
    if let Err(error) = next.run().await {
        tracing::warn!(%error, "releasing the job after an error");
        attempt.release(1.minutes());
    }

    Ok(())
}
```

<a name="assigning-middleware-to-jobs"></a>
### Назначение middleware для job

Чтобы назначить middleware для job, добавьте метод `middleware` в его блок impl с атрибутом `#[job]`. Метод принимает `&self` и возвращает один middleware или кортеж из нескольких. Аргументы из job передавайте по порядку:

```rust
use laravel::queue::{IntoMiddleware, job};

#[job(retry_for = 1.hours())]
impl SendNewsletter {
    fn middleware(&self) -> impl IntoMiddleware {
        (skip_unverified_users(self.user_id), mail_rate_limit)
    }

    async fn handle(self) -> laravel::Result<()> {
        // Send the newsletter...

        Ok(())
    }
}
```

Middleware выполняются в порядке перечисления. Здесь первым срабатывает `skip_unverified_users`: он оборачивает `mail_rate_limit`, а тот оборачивает `handle`.

Чтобы применять middleware только при выполнении условия, оберните его в `Option`. Laravel пропустит все элементы со значением `None`:

```rust
fn middleware(&self) -> impl IntoMiddleware {
    (
        skip_unverified_users(self.user_id),
        self.retry_errors.then_some(release_on_error),
    )
}
```

Чтобы использовать один и тот же набор middleware в нескольких job, вынесите его в helper, который возвращает `MiddlewareGroup`. Возвращайте результат вызова этого helper из метода `middleware` каждого job:

```rust
use laravel::queue::{IntoMiddleware, MiddlewareGroup, job};

pub fn mail() -> MiddlewareGroup {
    MiddlewareGroup::new().with(mail_rate_limit).with(release_on_error)
}

#[job]
impl SendNewsletter {
    fn middleware(&self) -> impl IntoMiddleware {
        mail()
    }

    async fn handle(self) -> laravel::Result<()> {
        // Send the newsletter...

        Ok(())
    }
}
```

[Тайм-аут `timeout`](#job-options) у job действует на middleware и метод `handle` вместе. Middleware выполняются везде, где выполняется job, в том числе в соединении `sync` и при [попытках в тестах](#testing-a-job).

<a name="job-chains"></a>
## Цепочки job

Цепочка задаёт последовательность выполнения job. Каждый job отправляется только после того, как предыдущий успешно завершится. Если один из job завершится ошибкой, остальные job цепочки не выполнятся. Передайте job в `queue::chain` кортежем и дождитесь результата:

```rust
use laravel::prelude::*;
use laravel::queue;

use crate::models::Podcast;

pub async fn publish(podcast: Podcast) -> laravel::Result<Redirect> {
    queue::chain((
        ProcessPodcast { podcast: podcast.clone() },
        OptimizePodcast { podcast_id: podcast.id },
        ReleasePodcast { podcast_id: podcast.id },
    ))
    .await?;

    Ok(Redirect::back())
}
```

В `queue::chain` также можно передать один job или итератор job одного типа. Если цепочка строится динамически, добавляйте job в её конец через `then`:

```rust
let mut chain = queue::chain(ProcessPodcast { podcast: podcast.clone() });

if !podcast.transcribed {
    chain = chain.then(TranscribePodcast { podcast_id: podcast.id });
}

chain.then(ReleasePodcast { podcast_id: podcast.id }).await?;
```

Каждый job сохраняет свои [опции](#job-options), и при ошибке повторяется только он. Цепочка продолжится после его успешного выполнения. Если job [возвращает себя в queue](#releasing-deleting-and-failing), цепочка ждёт, пока он не завершится успешно. Если job удаляет себя, цепочка продолжается. Если worker удаляет job из-за того, что [строки модели больше нет](#models-in-jobs), цепочка прекращается, а последующие job не выполняются.

По умолчанию каждый job в цепочке использует собственное соединение и queue. Чтобы отправить все job цепочки в одно соединение или одну queue, вызовите `on_connection` и `on_queue`. Вызов `delay` откладывает первый job в цепочке:

```rust
queue::chain((
    ProcessPodcast { podcast: podcast.clone() },
    OptimizePodcast { podcast_id: podcast.id },
))
.on_connection("redis")
.on_queue("podcasts")
.await?;
```

> [!NOTE]
> Каждый job в цепочке должен быть идемпотентным. Если job выполнился успешно, но worker не смог поставить в queue следующий job цепочки, он повторит уже выполненный job.

<a name="adding-jobs-to-the-chain"></a>
### Добавление job в цепочку

Выполняющийся job может добавлять job в свою цепочку через [`&Attempt`](#inside-a-job). Метод `prepend_to_chain` вставляет один или несколько job сразу после текущего, а `append_to_chain` добавляет их в конец цепочки:

```rust
use laravel::queue::{Attempt, job};

#[job]
impl ProcessPodcast {
    async fn handle(self, attempt: &Attempt) -> laravel::Result<()> {
        // ...

        // Run next...
        attempt.prepend_to_chain(TranscribePodcast { podcast_id: self.podcast.id });

        // Run at the end of the chain...
        attempt.append_to_chain((
            NotifyHosts { podcast_id: self.podcast.id },
            UpdatePodcastFeed { podcast_id: self.podcast.id },
        ));

        Ok(())
    }
}
```

Оба метода принимают один job, кортеж job разных типов или итератор job одного типа. Если в `prepend_to_chain` передать несколько job, они выполнятся в указанном порядке перед оставшимися job цепочки. Добавленные job попадут в queue, только если текущий job завершится успешно или удалит себя. Если текущий job ещё не входил в цепочку, при добавлении job создаётся новая цепочка.

<a name="chain-failures"></a>
### Сбои цепочек

Если job в цепочке окончательно завершится ошибкой, оставшиеся job не выполнятся. Чтобы обработать сбой цепочки, зарегистрируйте callback через `catch`:

```rust
queue::chain((
    ProcessPodcast { podcast: podcast.clone() },
    OptimizePodcast { podcast_id: podcast.id },
))
.catch(PodcastFailed { podcast_id: podcast.id })
.await?;
```

Как и job, callback — это структура с derive `Queueable`, поэтому Laravel может хранить его вместе с цепочкой. Пометьте блок `impl` атрибутом `#[callback]` и реализуйте асинхронный метод `catch`, который принимает ошибку, из-за которой произошёл сбой:

```rust
use laravel::model::update;
use laravel::queue::{Queueable, callback};

use crate::models::Podcast;

#[derive(Queueable)]
pub struct PodcastFailed {
    pub podcast_id: i64,
}

#[callback]
impl PodcastFailed {
    async fn catch(self, error: &laravel::Error) -> laravel::Result<()> {
        let mut podcast = Podcast::find_or_fail(self.podcast_id).await?;

        update!(podcast { failure: Some(error.to_string()) }).await?;

        Ok(())
    }
}
```

Worker вызывает `catch` сразу, перед [hook `failed`](#handling-failures) у job, завершившегося ошибкой. Callback выполняются напрямую, без queue, поэтому их выполнение не повторяется. Если callback вернёт ошибку, она поступит в обработчик ошибок. Если строку одной из моделей callback удалили, worker пропустит callback. Если добавить `fail_when_missing_models` в атрибут `#[callback]`, worker вместо этого сообщит об ошибке `MissingModels`. Если очистка занимает много времени или может потребовать повтора, отправьте job из callback.

Если позже [повторить job, завершившийся ошибкой](#failed-jobs), и он выполнится успешно, цепочка продолжится с оставшихся job.

<a name="job-batches"></a>
## Batch

В Laravel можно объединить job в batch, выполнить их параллельно и вызвать callback после завершения всего batch. Например, если пользователь загрузил CSV с 300 контактами, импорт можно разделить на три job по 100 строк, выполнить их параллельно на нескольких worker и отметить импорт завершённым, когда все три job закончат работу.

Передайте job в `queue::batch` и дождитесь результата. Здесь `ImportCsv` — job, который импортирует часть строк:

```rust
use laravel::prelude::*;
use laravel::queue;

pub async fn start(Params(import_id): Params<i64>) -> laravel::Result<Redirect> {
    let batch_id = queue::batch([
        ImportCsv { import_id, rows: 1..=100 },
        ImportCsv { import_id, rows: 101..=200 },
        ImportCsv { import_id, rows: 201..=300 },
    ])
    .name("Import CSV")
    .then(ImportFinished { import_id })
    .catch(ImportFinished { import_id })
    .await?;

    Ok(Redirect::to(format!("/imports/{import_id}/batches/{batch_id}")))
}
```

Функция `queue::batch` принимает итератор job одного типа или кортеж job разных типов. При ожидании результата все job отправляются в queue, а вызов возвращает `BatchId` этого batch. По нему можно [посмотреть ход выполнения](#inspecting-batches). Job в batch могут завершаться в любом порядке. Вызовите `on_connection` и `on_queue`, чтобы отправить все job из batch в указанное соединение и queue.

<a name="the-batches-tables"></a>
### Таблицы batch

Laravel отслеживает ход выполнения batch в двух таблицах базы данных: `job_batches` и `job_batch_jobs`. Миграция `create_jobs_table` создаёт их вместе с [таблицей job](#the-jobs-table), поэтому запустите миграции, прежде чем отправлять первый batch.

Записи о batch хранятся в соединении с базой данных по умолчанию, независимо от того, какой драйвер queue выполняет job.

<a name="batch-callbacks"></a>
### Callback для batch

Можно зарегистрировать [callback](#chain-failures) для трёх моментов жизненного цикла batch. В каждом случае worker вызывает соответствующий метод callback:

| Метод | Когда вызывается | Необязательные аргументы |
| --- | --- | --- |
| `then` | Все job в batch успешно выполнены | `&Batch` |
| `catch` | Job в batch впервые окончательно завершается ошибкой | `&Batch` и `&laravel::Error` |
| `finally` | Все job либо выполнены успешно, либо завершились ошибкой, либо пропущены | `&Batch` |

Например, этот callback отмечает импорт в модели `Import` как завершённый или записывает причину сбоя:

```rust
use laravel::model::update;
use laravel::queue::{Queueable, callback};

use crate::models::Import;

#[derive(Queueable)]
pub struct ImportFinished {
    pub import_id: i64,
}

#[callback]
impl ImportFinished {
    async fn then(self) -> laravel::Result<()> {
        let mut import = Import::find_or_fail(self.import_id).await?;

        update!(import { completed: true }).await?;

        Ok(())
    }

    async fn catch(self, error: &laravel::Error) -> laravel::Result<()> {
        let mut import = Import::find_or_fail(self.import_id).await?;

        update!(import { failure: Some(error.to_string()) }).await?;

        Ok(())
    }
}
```

Параметр `&Batch` отражает состояние batch в момент вызова callback. Методы `then`, `catch` и `finally` можно вызывать несколько раз, чтобы зарегистрировать дополнительные callback.

Если callback нужен для одного действия, можно пометить асинхронную функцию атрибутом `#[callback]`. Параметры, которые функция принимает по значению (например, `import_id`), сохраняются вместе с batch. Параметры фреймворка (например, `&Batch`) Laravel внедряет при вызове callback:

```rust
use laravel::queue::Batch;

#[callback]
async fn log_import(import_id: i64, batch: &Batch) {
    tracing::info!(
        import_id,
        jobs = batch.total_jobs(),
        failed = batch.failed_jobs(),
        "import finished",
    );
}

queue::batch(jobs).finally(log_import(import_id)).await?;
```

<a name="chains-and-batches"></a>
### Цепочки и batch

В batch могут входить [цепочки job](#job-chains). Job в каждой цепочке выполняются последовательно, а сама цепочка выполняется параллельно с остальными элементами batch:

```rust
queue::batch((
    queue::chain(ReleasePodcast { podcast_id: 1 })
        .then(SendReleaseNotification { podcast_id: 1 }),
    queue::chain(ReleasePodcast { podcast_id: 2 })
        .then(SendReleaseNotification { podcast_id: 2 }),
))
.then(ReleaseFinished)
.await?;
```

Batch тоже может быть шагом цепочки. Цепочка переходит к следующему шагу, как только завершатся все job из batch:

```rust
queue::chain(FlushPodcastCache)
    .then(queue::batch([ReleasePodcast { podcast_id: 1 }, ReleasePodcast { podcast_id: 2 }]))
    .then(queue::batch([
        SendReleaseNotification { podcast_id: 1 },
        SendReleaseNotification { podcast_id: 2 },
    ]))
    .await?;
```

Если batch отменяется (например, из-за сбоя одного из его job), внешняя цепочка тоже останавливается.

<a name="adding-jobs-and-cancelling-batches"></a>
### Добавление job и отмена batch

Job может во время выполнения добавлять новые job в свой batch через [`&Attempt`](#inside-a-job). При большом импорте обработчик может отправить один начальный job, который разделит файл в фоновом режиме. Так не придётся создавать тысячи job во время обработки HTTP-запроса:

```rust
use laravel::queue::{Attempt, Queueable, job};

#[derive(Queueable)]
pub struct SplitImport {
    pub import_id: i64,
}

#[job]
impl SplitImport {
    async fn handle(self, attempt: &Attempt) -> laravel::Result<()> {
        let import = Import::find_or_fail(self.import_id).await?;

        let jobs = (0..import.total_rows)
            .step_by(100)
            .map(|start| ImportCsv { import_id: import.id, rows: start + 1..=start + 100 });

        attempt.add_to_batch(jobs);

        Ok(())
    }
}
```

Batch остаётся открытым, пока не завершатся и все добавленные job. Чтобы отменить batch из job, вызовите `attempt.cancel_batch()`. Все worker пропустят оставшиеся job, ожидающие выполнения, а callback `then` у batch не запустятся. Вне job отменить batch можно вызовом `queue::cancel_batch(batch_id).await?`.

<a name="inspecting-batches"></a>
### Просмотр состояния batch

С помощью `queue::find_batch` можно найти batch по ID и вывести сведения о ходе его выполнения. Если batch с таким ID не найден, функция возвращает `None`:

```rust
use laravel::prelude::*;
use laravel::queue::{self, Batch, BatchId};

pub async fn show(Params(batch_id): Params<BatchId>) -> laravel::Result<Json<Batch>> {
    let batch = queue::find_batch(batch_id).await?.or_abort(404)?;

    Ok(Json(batch))
}
```

Тип `Batch` реализует trait `Serialize`, поэтому его можно вернуть напрямую в виде JSON. Он предоставляет `progress` в процентах от 0 до 100, а также `total_jobs`, `pending_jobs`, `failed_jobs`, `is_finished` и `is_cancelled`.

<a name="batch-failures"></a>
### Сбои batch

По умолчанию, если любой job в batch окончательно завершается ошибкой, Laravel отменяет batch, вызывает его callback `catch` и пропускает оставшиеся job. Чтобы продолжить обработку остальных job, даже если некоторые завершились ошибкой, вызовите `allow_failures`:

```rust
queue::batch(jobs).allow_failures().catch(ImportFinished { import_id }).await?;
```

С `allow_failures` callback `catch` вызываются при первом сбое, а callback `then` — только после того, как все job, завершившиеся ошибкой, будут успешно выполнены повторно. Повторить все такие job в batch можно командой `queue:retry-batch`. Batch без `allow_failures` отменяется при первом сбое, и повторить его job таким способом нельзя:

```shell
laravel queue:retry-batch 0199f3c2-5b8d-7f3e-9a16-2d4b8e0c7f53
```

При повторе job может добавить новые job в завершённый batch или возобновить свою цепочку. В таком случае batch остаётся открытым, пока эти job не завершатся, а затем снова вызывает callback `finally`. Поэтому callback `finally` должны быть идемпотентными.

<a name="pruning-batches"></a>
### Удаление старых batch

Записи о завершённых batch хранятся в базе данных, пока вы их не удалите. Команда `queue:prune-batches` удаляет batch, завершившиеся более 24 часов назад. Чтобы хранить их дольше, передайте `--hours`. Настройте ежедневный [запуск по расписанию](scheduling.md) в `src/console/mod.rs`:

```rust
use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.command("queue:prune-batches --hours=48").daily();
}
```

Передайте `--unfinished=N`, чтобы также удалять незавершённые batch старше `N` часов, или `--cancelled=N`, чтобы удалять отменённые batch. Удаляйте только те незавершённые batch, job которых вы больше не собираетесь запускать повторно: после удаления их callback уже не выполнятся.

<a name="running-the-worker"></a>
## Запуск worker

Запустите queue worker командой `queue:work`, чтобы начать обработку job:

```shell
laravel queue:work
```

Worker работает, пока вы его не остановите. Он выводит имя каждого job без префикса `app::`, исход и длительность выполнения:

```text
◆ jobs::ProcessPodcast  412.4ms
▲ jobs::SendInvoice retrying  18.2ms
  the payment service timed out
```

Worker — долгоживущий процесс. Он продолжает выполнять код из того же исполняемого файла до перезапуска. При локальной разработке можно использовать `npm run dev`, чтобы не держать отдельный терминал для worker. Команда одновременно запускает веб-сервер, queue worker и сервер разработки Vite. При изменении кода Rust или файла `.env` она автоматически пересобирает и перезапускает веб-сервер и worker:

```shell
npm run dev
```

<a name="worker-options"></a>
### Опции worker

По умолчанию worker обрабатывает queue по умолчанию в соединении по умолчанию. Можно указать имя конкретного соединения или перечислить несколько queue в порядке приоритета. Если указано несколько queue, worker выбирает job из менее приоритетных только после того, как более приоритетные опустеют:

```shell
laravel queue:work redis
laravel queue:work --queue=high,default
```

| Опция | Описание | По умолчанию |
| --- | --- | --- |
| `[connection]` | Соединение queue, в котором нужно обрабатывать job | Соединение по умолчанию |
| `--queue=high,default` | Queue для обработки в порядке приоритета | Queue по умолчанию для соединения |
| `--concurrency=4` | Число одновременно обрабатываемых job | `1` |
| `--sleep=3` | Сколько секунд ждать до следующего опроса, если нет доступных job | `3` |
| `--max-jobs=1000` | Завершить работу после обработки указанного числа job | Без ограничения |
| `--max-time=3600` | Завершить работу через указанное число секунд | Без ограничения |
| `--stop-when-empty` | Завершить работу, как только все отслеживаемые queue опустеют | Выключено |

Перед завершением работы worker заканчивает все job, которые уже выполняются.

[Тики](tasks.md#ticks) приложения выполняются как в queue worker, так и на HTTP-сервере. Если тик нужен только для веб-запросов (например, он сбрасывает счётчики, которые HTTP-обработчики накопили в буфере), ограничьте его выполнение через `.when(|host| host.is_server())`.

<a name="worker-concurrency"></a>
### Конкурентное выполнение job в worker

Чтобы обрабатывать несколько job одновременно в одном процессе worker, передайте `--concurrency`:

```shell
laravel queue:work --concurrency=8
```

Одновременно выполняемые job используют один и тот же процесс worker. Поэтому конкурентность особенно полезна для job, которые ждут ответа сети или базы данных. Операции, которые сильно нагружают процессор или блокируют поток (например, обработку изображений), выносите в [`task::spawn_blocking`](tasks.md#blocking-work), чтобы они не задерживали другие job. Можно также запускать несколько процессов worker на одном или нескольких серверах. Каждый job достаётся только одному worker.

<a name="running-workers-in-production"></a>
### Запуск worker в production

В production запускайте queue worker под управлением диспетчера процессов, например systemd или Supervisor, чтобы они перезапускались автоматически при завершении работы:

```ini
# /etc/systemd/system/app-worker.service
[Unit]
Description=Queue worker
After=network.target

[Service]
WorkingDirectory=/srv/app
ExecStart=/srv/app/app queue:work --concurrency=4
Restart=always
KillSignal=SIGTERM
TimeoutStopSec=150

[Install]
WantedBy=multi-user.target
```

Получив `SIGTERM`, worker перестаёт забирать новые job и ждёт завершения уже запущенных. Задайте в диспетчере процессов тайм-аут остановки, который более чем вдвое превышает значение `timeout` самого длительного job. Тогда даже если тайм-аут job истечёт на последней попытке, останется время на вызов hook `failed`.

Если worker принудительно завершить или его сервер выйдет из строя, примерно через минуту другой worker заберёт job, которые были в работе. Прерванное выполнение считается одной попыткой.

<a name="laravel-cloud-workers"></a>
### Запуск worker в Laravel Cloud

При deploy в [Laravel Cloud](https://cloud.laravel.com) с [управляемыми queue](#laravel-cloud) не нужно настраивать systemd или Supervisor и вручную подбирать размер кластера worker. Laravel Cloud непрерывно следит за queue и автоматически регулирует число одновременно выполняемых job в зависимости от длины queue, задержки выполнения и пропускной способности.

При всплесках нагрузки Laravel Cloud запускает дополнительные worker, чтобы обработать накопившиеся job, пока не выросло время ожидания. Когда queue простаивают, число worker может сократиться до нуля, поэтому вычислительные ресурсы между всплесками оплачивать не нужно. При каждом deploy все worker автоматически обновляются. В дашборде Laravel Cloud в реальном времени видны длина queue, пропускная способность и job, завершившиеся ошибкой.

<a name="restarting-workers"></a>
### Перезапуск worker

Каждый worker продолжает работать с тем исполняемым файлом, из которого был запущен, поэтому перезапускайте worker при каждом deploy. Команда `queue:restart` даёт всем работающим worker сигнал завершить текущие job и штатно остановиться. После этого диспетчер процессов сможет запустить их с новым релизом:

```shell
laravel queue:restart
```

Все worker читают сигналы перезапуска из [хранилища cache для queue](#queue-cache-store), поэтому выберите общее хранилище, например `database` или `redis`.

<a name="pausing-queues"></a>
### Приостановка queue

Приостановите queue, если нужно, чтобы worker перестали забирать из неё job, но продолжили работать (например, во время технического обслуживания). Укажите `connection:queue` или передайте только имя queue, чтобы приостановить её в соединении по умолчанию:

```shell
laravel queue:pause database:emails
laravel queue:pause emails
```

Все worker завершат уже запущенные job и не будут забирать новые из приостановленной queue, пока вы не возобновите её командой `queue:continue`:

```shell
laravel queue:continue database:emails
```

Передайте `--all` команде `queue:pause` или `queue:continue`, чтобы приостановить или возобновить все queue во всех соединениях. Все worker читают сигналы приостановки и перезапуска из одного и того же [хранилища cache для queue](#queue-cache-store).

<a name="counting-jobs"></a>
### Подсчёт job

Чтобы следить за длиной queue, вызовите `sizes` у менеджера queue (например, в health check по расписанию, который отправляет оповещение, когда в queue накапливаются job):

```rust
use laravel::queue;

if let Some(sizes) = queue::manager().sizes("database", "emails").await? {
    tracing::info!(
        pending = sizes.pending,
        running = sizes.reserved,
        total = sizes.total(),
        "emails",
    );
}
```

Поле `pending` показывает число job, готовых к выполнению, `delayed` — число job, у которых ещё не истекла задержка, а `reserved` — число job в обработке. Метод `sizes` возвращает `None` для драйверов, которые не поддерживают запрос длины queue. В SQS значения приблизительные.

<a name="failed-jobs"></a>
## Job, завершившиеся ошибкой

Не всё идёт по плану. Если job окончательно завершается ошибкой, Laravel записывает его в таблицу `failed_jobs`. Чтобы просмотреть такие job, выполните `queue:failed`. Самые свежие записи будут в начале списка:

```shell
laravel queue:failed
```

<a name="retrying-failed-jobs"></a>
### Повторный запуск job, завершившихся ошибкой

Чтобы повторить job, завершившийся ошибкой, передайте его ID команде `queue:retry`. Чтобы повторить все такие job, передайте `all`. При повторном запуске job возвращаются в исходные соединения и queue, а счётчики попыток обнуляются:

```shell
laravel queue:retry 0199f3c2-5b8d-7f3e-9a16-2d4b8e0c7f53
laravel queue:retry all
```

При повторном запуске [уникального job](#unique-jobs) Laravel заново берёт блокировку. Если её уже удерживает другой отправленный экземпляр, команда `queue:retry` оставляет запись о job, завершившемся ошибкой, на месте, чтобы его можно было повторить позже.

<a name="retrying-from-application-code"></a>
#### Повторный запуск из кода приложения

Иногда job нужно запустить повторно без доступа к оболочке. Например, на странице администрирования можно вывести список импортов, завершившихся ошибкой, и рядом с каждым показать кнопку «Повторить» для команды поддержки. В обработчике кнопки передайте ID соответствующего job в `queue::retry`. Функция вернёт `false`, если job с таким ID не числится среди завершившихся ошибкой, например если коллега уже запустил его повторно:

```rust
use laravel::queue::{self, JobId};

pub async fn retry(Params(id): Params<JobId>) -> laravel::Result<Redirect> {
    if !queue::retry(id).await? {
        return Err(laravel::abort(404));
    }

    Ok(Redirect::back())
}
```

Чтобы собрать сам список, запросите записи из таблицы `failed_jobs` с помощью [конструктора запросов](queries.md). В столбце `job_id` хранится ID, который принимает `queue::retry`.

Если повторить job не удаётся, `queue::retry` возвращает ошибку, а запись о сбое остаётся на месте. Так происходит, если блокировку уникального job удерживает другой отправленный экземпляр или если job входит в отменённый [batch](#job-batches). Любой batch без `allow_failures` отменяется, как только один из его job завершается ошибкой.

<a name="deleting-failed-jobs"></a>
### Удаление job, завершившихся ошибкой

Чтобы удалить один job, завершившийся ошибкой, передайте его ID команде `queue:forget`. Для полной очистки таблицы выполните `queue:flush` или передайте `--hours=48`, чтобы удалить только job, завершившиеся ошибкой более 48 часов назад. Команду `queue:flush` можно выполнять по расписанию, чтобы таблица не разрасталась:

```shell
laravel queue:forget 0199f3c2-5b8d-7f3e-9a16-2d4b8e0c7f53
laravel queue:flush --hours=48
```

> [!NOTE]
> При использовании [управляемых queue Laravel Cloud](#laravel-cloud) все job, окончательно завершившиеся ошибкой, хранятся в дашборде Laravel Cloud, а не в таблице `failed_jobs` вашей базы данных. Прямо в дашборде можно просмотреть сведения об ошибках и payload каждого job, повторно запустить job по одному или сразу несколько и удалить записи о таких job. Для этого не нужно выполнять команды CLI на сервере.

<a name="clearing-queues"></a>
### Очистка queue

Чтобы удалить из queue все job, ожидающие выполнения, выполните `queue:clear`:

```shell
laravel queue:clear redis --queue=emails
```

Отменить очистку нельзя, поэтому в production команда `queue:clear` запрашивает подтверждение. Чтобы пропустить запрос, передайте `--force`.

<a name="events"></a>
## События

Обрабатывая job, worker отправляет [события](events.md) из `laravel::queue::events`. Все listener выполняются в контексте job и наследуют все [значения контекста](context.md), переданные при отправке или добавленные во время выполнения.

В событиях `JobProcessed` и `JobFailed` есть поле `event.job` типа `JobInfo` со сведениями о job: `id`, `name`, `connection`, `queue` и номер попытки `attempt` с нумерацией от единицы.

Событие `JobProcessed` срабатывает после каждой попытки и содержит `event.duration` и `event.outcome`. Исход принимает одно из значений: `Succeeded`, `Released`, `Deleted`, `Debounced`, `MissingModels`, `Retrying` или `Failed`. При исходах `Retrying` и `Failed`, а также при `Released`, если job вернули в queue из-за ограничения частоты, поле `event.error` содержит `Some` с ошибкой. В остальных случаях `event.error` равно `None`. Если worker удалил job из-за того, что [строку модели удалили](#models-in-jobs), исходом будет `MissingModels`. Поэтому такие job можно подсчитывать или отправлять по ним оповещения, не завершая их ошибкой. Например, этот listener записывает предупреждение в log каждый раз, когда job выполняется дольше 30 секунд:

```rust
use laravel::event::{Event, listener};
use laravel::prelude::*;
use laravel::queue::events::JobProcessed;

#[listener]
pub async fn warn_about_slow_jobs(event: Event<JobProcessed>) -> laravel::Result<()> {
    if event.duration > 30.seconds() {
        tracing::warn!(
            job = %event.job.name,
            queue = %event.job.queue,
            duration = %event.duration,
            "slow job",
        );
    }

    Ok(())
}
```

Событие `JobFailed` срабатывает, когда job окончательно завершается ошибкой, после вызова его hook `failed`. Сведения о таких job уже поступают в [обработчик ошибок](errors.md#reporting-errors), поэтому слушайте `JobFailed`, когда нужны собственные оповещения или метрики. Помимо `event.job`, событие содержит `event.error`. Ошибку можно проверить с помощью `is::<E>()` или `downcast_ref::<E>()`:

```rust
use laravel::event::{Event, listener};
use laravel::queue::events::JobFailed;
use laravel::queue::{JobTimedOut, MissingModels};

#[listener]
pub async fn notify_on_job_failure(event: Event<JobFailed>) -> laravel::Result<()> {
    let reason = if event.error.is::<JobTimedOut>() {
        "timed out"
    } else if event.error.is::<MissingModels>() {
        "lost its models"
    } else {
        "failed"
    };

    tracing::error!(
        id = %event.job.id,
        job = %event.job.name,
        queue = %event.job.queue,
        attempt = event.job.attempt,
        error = %event.error,
        "job {reason}",
    );

    Ok(())
}
```

Вот распространённые типы ошибок, которые можно распознать в `event.error`:

| Тип ошибки | Причина |
| --- | --- |
| `laravel::queue::JobTimedOut` | Длительность попытки превысила значение `timeout` для job |
| `laravel::queue::MissingModels` | Запись в базе данных для поля с моделью удалили до выполнения job с `fail_when_missing_models` |
| `laravel::rate_limit::TooManyAttempts` | Из-за ограничения частоты job не успел выполниться до истечения срока `retry_for` |
| Ошибки приложения | Ошибка любого типа, возвращённая из `handle` или переданная в `attempt.fail(error)` |

Соединение `sync` и метод `dispatch_sync` не отправляют эти события.

<a name="writing-a-driver"></a>
## Создание драйвера

Пакеты могут поддерживать дополнительные бэкенды queue, например Cloudflare Queues, зарегистрировав собственный драйвер. Реализуйте `Driver` для постановки job в queue, резервирования и очистки queue, а `ReservedJob` — для управления lease каждого зарезервированного job и его завершением. Worker Laravel автоматически обрабатывает повторы и тайм-ауты и записывает job, завершившиеся ошибкой. Он продлевает lease зарезервированных job с интервалом `HEARTBEAT`, при этом срок lease составляет `LEASE`. Драйверу остаётся управлять только хранением и резервированием job.

Ниже пример драйвера для HTTP API Cloudflare Queues, который выдаёт сообщения по запросу. Он использует [HTTP-клиент](http-client.md) Laravel:

```rust
use std::time::Duration;

use laravel::http::client::{self, PendingRequest};
use laravel::queue::{Driver, LEASE, Reservation, ReservedJob};
use serde::Deserialize;
use serde_json::json;

#[derive(Debug, Clone)]
pub struct CloudflareSettings {
    pub account_id: String,
    pub token: String,
}

#[derive(Clone)]
pub struct CloudflareDriver {
    settings: CloudflareSettings,
}

impl CloudflareDriver {
    fn queue_api(&self, queue: &str) -> PendingRequest {
        client::base_url(format!(
            "https://api.cloudflare.com/client/v4/accounts/{}/queues/{queue}",
            self.settings.account_id
        ))
        .token(&self.settings.token)
        .accept_json()
        .ensure_successful()
    }
}

pub struct CloudflareJob {
    driver: CloudflareDriver,
    queue: String,
    payload: String,
    attempts: u32,
    lease_id: String,
}

#[derive(Deserialize)]
struct Envelope<T> {
    result: T,
}

#[derive(Deserialize)]
struct PullResult {
    messages: Vec<PulledMessage>,
}

#[derive(Deserialize)]
struct PulledMessage {
    body: String,
    attempts: u32,
    lease_id: String,
}

#[derive(Deserialize)]
#[serde(rename_all = "camelCase")]
struct AckResult {
    #[serde(default)]
    ack_count: u64,
    #[serde(default)]
    retry_count: u64,
}

impl Driver for CloudflareDriver {
    type Job = CloudflareJob;

    async fn push(
        &self,
        queue: &str,
        payload: String,
        delay: Duration,
    ) -> laravel::Result<()> {
        self.queue_api(queue)
            .post("/messages")
            .json(json!({
                "body": payload,
                "content_type": "text",
                "delay_seconds": delay.as_secs(),
            }))
            .await?;

        Ok(())
    }

    async fn reserve(&self, queues: &[String]) -> laravel::Result<Option<CloudflareJob>> {
        for queue in queues {
            let response: Envelope<PullResult> = self
                .queue_api(queue)
                .post("/messages/pull")
                .json(json!({
                    "batch_size": 1,
                    "visibility_timeout_ms": LEASE.as_millis(),
                }))
                .await?
                .json()?;

            if let Some(message) = response.result.messages.into_iter().next() {
                return Ok(Some(CloudflareJob {
                    driver: self.clone(),
                    queue: queue.clone(),
                    payload: message.body,
                    attempts: message.attempts,
                    lease_id: message.lease_id,
                }));
            }
        }

        Ok(None)
    }

    async fn clear(&self, queue: &str) -> laravel::Result<u64> {
        self.queue_api(queue)
            .post("/purge")
            .json(json!({ "delete_messages_permanently": true }))
            .await?;

        Ok(0)
    }
}

impl ReservedJob for CloudflareJob {
    fn queue(&self) -> &str {
        &self.queue
    }

    fn payload(&self) -> &str {
        &self.payload
    }

    fn attempts(&self) -> u32 {
        self.attempts
    }

    async fn renew(&self) -> laravel::Result<Reservation> {
        // Cloudflare Queues sets the visibility window on pull rather than renewing per lease...
        Ok(Reservation::Held)
    }

    async fn delete(&self) -> laravel::Result<Reservation> {
        let response: Envelope<AckResult> = self
            .driver
            .queue_api(&self.queue)
            .post("/messages/ack")
            .json(json!({ "acks": [{ "lease_id": self.lease_id }] }))
            .await?
            .json()?;

        if response.result.ack_count > 0 {
            Ok(Reservation::Held)
        } else {
            Ok(Reservation::Lost)
        }
    }

    async fn release(&self, delay: Duration) -> laravel::Result<Reservation> {
        let response: Envelope<AckResult> = self
            .driver
            .queue_api(&self.queue)
            .post("/messages/ack")
            .json(json!({
                "retries": [{
                    "lease_id": self.lease_id,
                    "delay_seconds": delay.as_secs(),
                }],
            }))
            .await?
            .json()?;

        if response.result.retry_count > 0 {
            Ok(Reservation::Held)
        } else {
            Ok(Reservation::Lost)
        }
    }
}
```

Возвращайте `Reservation::Lost` из `renew`, `delete` или `release`, если срок lease истёк и другой worker забрал job. Так текущий worker поймёт, что больше не должен выполнять операции с этим job. Можно также переопределить `Driver::bulk` для массовой отправки, `Driver::sizes` для возврата `QueueSizes` и `ReservedJob::fail`, если бэкенд сам записывает job, завершившиеся ошибкой.

Зарегистрируйте драйвер по имени в методе `register` у service provider:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

impl ServiceProvider for CloudflareQueueServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.queue().extend("cloudflare", async |_app, definition| {
            let settings = definition.settings::<CloudflareSettings>()?.clone();

            Ok(CloudflareDriver { settings })
        });
    }
}
```

Затем настройте [собственное соединение](#defining-your-own-connections), указав этот драйвер и передав все нужные ему настройки:

```rust
use laravel::config::queue::ConnectionConfig;

queue.add_connection(
    "cloudflare",
    ConnectionConfig::custom("cloudflare")
        .queue("emails-queue-id")
        .settings(CloudflareSettings {
            account_id: env.get("CLOUDFLARE_ACCOUNT_ID").unwrap_or_default(),
            token: env.get("CLOUDFLARE_API_TOKEN").unwrap_or_default(),
        }),
);
```

> [!NOTE]
> Laravel вызывает фабрику драйвера один раз для каждого настроенного соединения при его первом использовании. Созданный экземпляр сохраняется на всё время жизни приложения. Один и тот же экземпляр доступен всем worker и одновременно обрабатываемым запросам. Драйверы на протоколах поверх TCP должны сами держать пул соединений или клиент, который восстанавливает соединение. Драйверы на основе `laravel::http::client` автоматически используют общий HTTP-клиент Laravel с пулом соединений.

<a name="testing"></a>
## Тестирование

При тестировании кода, который отправляет job, обычно нужно убедиться, что нужный job попал в queue, не выполняя его, а затем отдельно протестировать логику самого job.

В тестах Laravel по умолчанию отправляет все job в соединение `sync`, даже если job, цепочка, batch или уведомление в queue указывает другое соединение. Если не включить fake для queue, отправленные job выполняются сразу. Чтобы проверить работу с реальным бэкендом queue, переопределите `QUEUE_CONNECTION` в конфигурации тестов.

<a name="faking-the-queue"></a>
### Fake для queue

Вызовите `queue::fake()`, чтобы перехватывать отправленные job без постановки в queue и выполнения. Затем проверьте результат через возвращённый fake:

```rust
use laravel::queue;
use laravel::testing::prelude::*;

#[laravel::test]
async fn uploading_a_podcast_queues_it_for_processing(app: Application) {
    let queue = queue::fake();

    app.post("/podcasts").json(json!({ "title": "Episode 1" })).await.assert_redirect();

    queue.assert_pushed::<ProcessPodcast>();
    queue.assert_pushed_times::<ProcessPodcast>(1);

    queue.assert_pushed_where::<ProcessPodcast>(|job| {
        job.podcast.title == "Episode 1" && job.queue() == "default"
    });
}
```

Предикат получает десериализованный job с методами `id()`, `connection()`, `queue()` и `delay()`. Метод `connection()` показывает, какое соединение запросили при отправке. Результат `delay()` можно напрямую сравнивать с промежутком времени (`job.delay() == 10.minutes()`). Доступны также assertion `assert_not_pushed::<T>()`, `assert_not_pushed_where` и `assert_nothing_pushed()`.

Fake учитывает транзакции базы данных и записывает job только после commit. Он также сериализует и десериализует каждый job, чтобы ошибки сериализации сразу приводили к сбою теста. Поля с моделями (например, `job.user`) сохраняются без отношений, а обращаться к ним в предикате можно без запроса к базе данных.

Чтобы включить fake только для определённых типов job или для всех типов, кроме указанных, добавьте к вызову `only` или `except`. Job без fake отправляются как обычно:

```rust
let queue = queue::fake().only::<ProcessPodcast>();
let queue = queue::fake().except::<SendInvoice>();
```

Fake отслеживает [уникальные job](#unique-jobs) и при этом не устанавливает блокировки в cache приложения. При уничтожении дескриптора удаляются fake и его блокировки.

<a name="testing-a-job"></a>
### Тестирование job

Чтобы напрямую протестировать метод `handle` у job, выполните одну попытку через `app.job(..)` и проверьте исход через assertion. Например, этот тест проверяет, что `ProcessPodcast` возвращает себя в queue, если загрузка ещё не завершилась:

```rust
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn uploading_podcasts_are_released(app: Application) -> laravel::Result<()> {
    let podcast = create!(Podcast { title: "Episode 1", uploaded: false }).await?;

    app.job(ProcessPodcast { podcast })
        .await
        .assert_released_after(30.seconds());

    Ok(())
}
```

Job проходит через свои [middleware](#job-middleware), как при выполнении в worker. Вызовите `attempt(n)`, чтобы имитировать попытку с нужным номером: его вернёт `attempt.number()`. Исход можно проверить через assertion `assert_succeeded`, `assert_released`, `assert_released_after`, `assert_deleted`, `assert_failed` и `assert_failed_with::<E>()`. Попытка в тесте выполняется один раз, без повторов и вызова `failed`.

<a name="testing-chains"></a>
### Тестирование цепочек

[Fake для queue](#faking-the-queue) записывает каждую цепочку вместе с её первым job. Чтобы проверить порядок job в цепочке, вызовите `assert_chained` с кортежем типов job:

```rust
let queue = queue::fake();

app.post("/orders/42/ship").await.assert_redirect();

queue.assert_chained::<(ShipOrder, RecordShipment, UpdateInventory)>();
```

Чтобы проверить payload следующих job в цепочке, вызовите `chain().get::<T>(index)` внутри `assert_pushed_where`:

```rust
queue.assert_pushed_where::<ShipOrder>(|job| {
    job.chain().get::<RecordShipment>(0).is_some_and(|next| next.order_id == 42)
});
```

Чтобы протестировать job, который [меняет свою цепочку во время выполнения](#adding-jobs-to-the-chain), запустите его через [`app.job(..)`](#testing-a-job) и вызовите `assert_chained` с типом job или кортежем типов job:

```rust
app.job(ProcessPodcast { podcast })
    .await
    .assert_succeeded()
    .assert_chained::<TranscribePodcast>();
```

<a name="testing-batches"></a>
### Тестирование batch

[Fake для queue](#faking-the-queue) перехватывает отправленные batch, не записывает их в таблицы batch и не выполняет их job. Проверить отправленные batch можно через `assert_batched`:

```rust
let queue = queue::fake();

app.post("/imports").json(json!({ "file": "contacts.csv" })).await.assert_redirect();

queue.assert_batched(|batch| {
    batch.name() == Some("Import CSV")
        && batch.jobs().len() == 3
        && batch.jobs().get::<ImportCsv>(0).is_some_and(|job| job.rows == (1..=100))
});
```

Внутри предиката также можно проверить `then()`, `catch()`, `finally()` и `allows_failures()`. Чтобы убедиться, что ни одного batch не отправили, вызовите `queue.assert_nothing_batched()`.

Чтобы проверить job внутри batch без обращения к `batch.jobs()` по индексу и без ручного разбора цепочек, используйте `assert_batched_job`, `assert_batched_job_times` или `assert_batched_job_where`. Эти assertion ищут job во всех отправленных batch и учитывают каждый job из цепочек по отдельности:

```rust
queue.assert_batched_job::<ImportCsv>();
queue.assert_batched_job_times::<ImportCsv>(3);

queue.assert_batched_job_where::<ImportCsv>(|job| job.rows == (1..=100));
```

Метод `batched_jobs::<T>()` возвращает все job указанного типа из отправленных batch в порядке отправки.

Fake не выполняет callback для batch. Их можно протестировать напрямую через `app.callback`. По умолчанию callback получает искусственно созданный batch из одного job. Batch можно настроить через `total_jobs`, `failed_jobs` и другие подобные методы:

```rust
app.callback(ImportFinished { import_id: 7 }).total_jobs(3).then().await?;
```

Чтобы протестировать job, который добавляет job в свой batch или отменяет его, запустите job через `app.job(..).in_batch()` и проверьте результат с помощью `added_to_batch()` или `assert_batch_cancelled()`:

```rust
let result = app.job(ImportCsv { rows: 1..=100 }).in_batch().await;

result.assert_succeeded();

assert_eq!(result.added_to_batch().len(), 1);
assert!(
    result
        .added_to_batch()
        .get::<ImportCsv>(0)
        .is_some_and(|job| job.rows == (101..=200))
);

app.job(ImportCsv { rows: 1..=0 })
    .in_batch()
    .await
    .assert_batch_cancelled();
```
