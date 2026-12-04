# Cache

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Хранилище в базе данных](#the-database-store)
    - [Хранилище в Redis](#the-redis-store)
    - [Переключение при сбое](#failing-over)
    - [Настройка собственных хранилищ](#defining-your-own-stores)
- [Работа с cache](#using-the-cache)
    - [Чтение записей](#retrieving-items)
    - [Чтение и сохранение](#retrieve-and-store)
    - [Выдача устаревших значений с фоновым обновлением](#stale-while-revalidate)
    - [Сохранение записей](#storing-items)
    - [Счётчики](#counters)
    - [Удаление записей](#removing-items)
    - [Мемоизация чтения](#memoizing-reads)
- [Атомарные блокировки](#atomic-locks)
    - [Управление блокировками](#managing-locks)
    - [Управление блокировками между процессами](#managing-locks-across-processes)
    - [Продление блокировок](#refreshing-locks)
- [Logging](#logging)
- [Собственные драйверы](#custom-drivers)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Некоторые операции в приложении могут занимать много времени или требовать много ресурсов. Например, на формирование отчёта может уходить несколько секунд, а внешний API может ограничивать частоту запросов. Если данные меняются не при каждом запросе, их можно на время сохранить в cache. Тогда при следующих запросах приложение прочитает сохранённое значение и не будет выполнять операцию заново.

У всех бэкендов cache в Laravel единый API. Можно начать с хранения в памяти, а затем перейти на базу данных или Redis без изменений в коде приложения. Например, этот обработчик дашборда подсчитывает пользователей не чаще одного раза в 10 минут:

```rust
use laravel::cache;
use laravel::prelude::*;

use crate::models::User;

pub async fn show() -> laravel::Result<String> {
    let users: u64 = cache::remember("users:count", 10.minutes(), async || {
        User::query().count().await
    })
    .await?;

    Ok(format!("{users} users"))
}
```

<a name="configuration"></a>
## Конфигурация

Переменная окружения `CACHE_STORE` задаёт хранилище по умолчанию для функций из `laravel::cache`. В Laravel есть несколько встроенных хранилищ:

| Хранилище | Где хранятся данные |
| --- | --- |
| `memory` | В памяти каждого процесса, пока он работает. Laravel использует это хранилище, если `CACHE_STORE` не задана. |
| `database` | В общей таблице [базы данных](database.md), настроенной для [хранилища в базе данных](#the-database-store). |
| `redis` | На общем сервере [Redis](redis.md), настроенном для [хранилища в Redis](#the-redis-store). |
| `failover` | В хранилище `database` с [переключением при сбое](#failing-over) на `memory`. |
| `discard` | Нигде. При чтении значение никогда не находится, поэтому cache фактически отключён. |

Новые приложения используют хранилище `database`, поэтому данные из cache доступны всем процессам и серверам:

```ini
CACHE_STORE=database
```

Хранилище `memory` подходит, если приложение работает на одном сервере и cache не нужно сохранять при перезапуске.

К началу каждого ключа cache добавляется `CACHE_PREFIX`, чтобы ключи разных приложений в общем хранилище не совпадали. По умолчанию префикс формируется из имени приложения, например `my_app_cache_`.

<a name="the-database-store"></a>
### Хранилище в базе данных

В хранилище `database` значения записываются в таблицу `cache`, а [атомарные блокировки](#atomic-locks) — в таблицу `cache_locks`. В новых приложениях обе таблицы создаёт миграция `create_cache_table`. В ней только макрос `cache::tables!`:

```rust
// database/migrations/0001_01_01_000001_create_cache_table.rs
laravel::cache::tables!();
```

Перед использованием хранилища `database` выполните миграции:

```shell
laravel migrate
```

Хранилище `database` использует соединение с базой данных по умолчанию. Можно задать другое соединение или таблицу через `DB_CACHE_CONNECTION` и `DB_CACHE_TABLE`, а для блокировок указать отдельные настройки через `DB_CACHE_LOCK_CONNECTION` и `DB_CACHE_LOCK_TABLE`. Если переименуете таблицу, замените макрос кодом миграции, в который он разворачивается, и укажите нужные имена таблиц:

```rust
// database/migrations/0001_01_01_000001_create_cache_table.rs
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("cache", |table| {
            table.string("key").primary();
            table.medium_text("value");
            table.timestamp("expiration").index();
        })
        .await?;

    tx.schema()
        .create("cache_locks", |table| {
            table.string("key").primary();
            table.string("owner");
            table.timestamp("expiration").index();
        })
        .await
}
```

Laravel автоматически удаляет строки с истёкшим временем жизни примерно раз в час, поэтому задача по расписанию не нужна. Чтобы удалить такие записи сразу, выполните команду `cache:prune`. Чтобы обработать только конкретное хранилище, передайте его имя:

```shell
laravel cache:prune
laravel cache:prune reports
```

> [!NOTE]
> Если запись в cache выполняется внутри [транзакции базы данных](database.md#transactions) через соединение хранилища, она становится частью транзакции и откатывается, если транзакция завершается ошибкой. Чтобы запись в cache не зависела от ваших транзакций, задайте для хранилища отдельное соединение через `DB_CACHE_CONNECTION`.

<a name="the-redis-store"></a>
### Хранилище в Redis

Хранилище `redis` использует для значений [соединение с Redis](redis.md#configuration) `cache`, а для блокировок — соединение `default`. Оно также полностью совместимо с Valkey, в том числе с управляемым сервисом Laravel Valkey в [Laravel Cloud](https://laravel.com/cloud). Включите Cargo feature `redis` для Laravel, как описано в [руководстве по Redis](redis.md), затем выберите хранилище `redis` в файле `.env`:

```ini
CACHE_STORE=redis
```

Чтобы использовать другие соединения с Redis для значений или блокировок, задайте `REDIS_CACHE_CONNECTION` и `REDIS_CACHE_LOCK_CONNECTION`. Redis сам удаляет ключи с истёкшим временем жизни, поэтому удалять старые записи не нужно.

> [!WARNING]
> Очистка хранилища `redis` удаляет все ключи из базы данных Redis, которую использует это соединение, независимо от префикса. Выделите для соединения `cache` отдельную базу данных Redis, как в конфигурации по умолчанию. Если значения и блокировки находятся в одной базе данных (например, в [кластере](redis.md#clusters)), значение в cache и блокировка с одним именем будут использовать один и тот же ключ Redis. Поэтому давайте им разные имена.

<a name="failing-over"></a>
### Переключение при сбое

Без переключения при сбое запросы, которые читают данные из cache или записывают их в него, завершатся ошибкой, если основное хранилище станет недоступно. Хранилище `failover` обращается к хранилищам по порядку и при сбое операции переходит к следующему. Встроенное хранилище `failover` сначала обращается к `database`, затем к `memory`:

```ini
CACHE_STORE=failover
```

Чтобы настроить переключение между другими хранилищами, [определите собственное хранилище `failover`](#defining-your-own-stores):

```rust
cache.add_store("failover", StoreConfig::failover(["redis", "database"]));
```

Laravel записывает предупреждение в log каждый раз, когда в хранилище начинаются сбои. При переключении значения не копируются между хранилищами, а [атомарные блокировки](#atomic-locks) никогда не переключаются на другое хранилище. Для них всегда используется первое хранилище в списке. Пока оно недоступно, попытка захвата блокировки штатно завершается ошибкой.

<a name="defining-your-own-stores"></a>
### Настройка собственных хранилищ

Большинству приложений хватает встроенных хранилищ. Если нужно дополнительное, например отдельная таблица для отчётов в cache, создайте [файл конфигурации](configuration.md#config-files) `src/config/cache.rs` на основе `Cache::from_env` и добавьте в него своё хранилище:

```rust
// src/config/cache.rs
use laravel::config::cache::{Cache, DatabaseStore};
use laravel::config::{self, Env};

#[config::section]
fn cache(env: &Env) -> Cache {
    let mut cache = Cache::from_env(env);

    cache.add_store(
        "reports",
        DatabaseStore::new()
            .connection("reporting")
            .table("report_cache"),
    );

    cache
}
```

Зарегистрируйте модуль в `src/config/mod.rs`:

```rust
mod cache;
```

После этого можно обратиться к хранилищу по имени через `cache::store("reports")`.

<a name="using-the-cache"></a>
## Работа с cache

Функции верхнего уровня из `laravel::cache` работают с хранилищем cache по умолчанию. Чтобы обратиться к другому хранилищу, передайте его имя в `cache::store`. Функция вернёт репозиторий с теми же методами:

```rust
use laravel::cache;

let report: Option<String> = cache::store("reports")?.get("monthly").await?;
```

Cache доступен из обработчиков, middleware, консольных команд, job в queue и любого другого кода приложения. Если запускаете собственную асинхронную задачу и хотите обращаться к cache из неё, используйте [`laravel::task::spawn`](tasks.md#spawned-tasks) вместо `tokio::spawn`.

<a name="retrieving-items"></a>
### Чтение записей

Чтобы получить значение нужного типа, используйте `cache::get`. Если ключа нет или его время жизни истекло, `get` возвращает `None`. Проверить наличие ключа можно через `cache::has`:

```rust
use laravel::cache;

let name: Option<String> = cache::get("user:42:name").await?;

if cache::has("user:42:name").await? {
    // ...
}
```

Чтобы получить значение и сразу удалить его из cache, используйте `cache::pull`:

```rust
let token: Option<String> = cache::pull("invite:42").await?;
```

Чтобы прочитать значения по нескольким ключам за один вызов, используйте `cache::many`. Функция возвращает значения в том же порядке, в котором вы передали ключи:

```rust
let names: Vec<Option<String>> = cache::many(["user:1:name", "user:2:name"]).await?;
```

<a name="retrieve-and-store"></a>
### Чтение и сохранение

Часто нужно прочитать значение из cache, а если его там нет — вычислить его. Обе операции можно выполнить одним вызовом `cache::remember`. Если значение есть в cache, функция вернёт его. Если его нет, она выполнит замыкание и сохранит полученное значение на заданное время. Например, этот код сохраняет в cache заголовки опубликованных постов на час:

```rust
use laravel::cache;
use laravel::prelude::*;

use crate::models::Post;

let titles: Vec<String> = cache::remember("posts:titles", 1.hour(), async || {
    Post::query()
        .filter(!Post::published_at.is_null())
        .pluck(Post::title)
        .await
})
.await?;
```

Замыкание возвращает `laravel::Result`, поэтому внутри него можно использовать `?`. Если замыкание возвращает ошибку, `remember` пробрасывает её и ничего не сохраняет в cache.

Если несколько одновременных запросов не находят значение в cache, каждый выполняет замыкание. Чтобы в каждый момент времени его выполнял только один запрос, используйте [атомарную блокировку](#atomic-locks).

<a name="stale-while-revalidate"></a>
### Выдача устаревших значений с фоновым обновлением

При использовании `remember` первый запрос, обнаруживший запись с истёкшим временем жизни, ждёт, пока замыкание заново вычислит значение. При медленных запросах к базе данных или вызовах API `cache::flexible` избавляет от этой задержки: функция сразу возвращает устаревшее значение и обновляет его в фоне. Укажите два интервала: сколько времени значение считается свежим и сколько всего времени его можно возвращать с момента записи в cache:

```rust
use laravel::cache;
use laravel::prelude::*;

use crate::models::Post;

let posts: u64 = cache::flexible("posts:count", 5.minutes(), 10.minutes(), async || {
    Post::query().count().await
})
.await?;
```

Первые 5 минут `flexible` возвращает значение из cache. С 5-й до 10-й минуты функция сразу возвращает устаревшее значение, а новое вычисляется [в управляемой фоновой задаче](tasks.md#managed-background-work), поэтому запросу не приходится ждать. Через 10 минут время жизни записи истекает, и следующий запрос вычисляет значение прямо при обработке, как при использовании `remember`.

Замыкание может выполниться уже после отправки HTTP-ответа, поэтому захватываемые данные нужно переместить или клонировать в замыкание.

<a name="storing-items"></a>
### Сохранение записей

Чтобы сохранить значение на заданное время, используйте `cache::put`. Время жизни нужно указывать для каждой записи в cache. Чем реже меняется значение, тем дольше его можно хранить:

```rust
use laravel::cache;
use laravel::prelude::*;
use serde_json::json;

cache::put("user:42:name", "Taylor", 10.minutes()).await?;

cache::put("settings", json!({ "theme": "dark" }), 1.day()).await?;
```

Значения сериализуются в JSON. Можно сохранить значение любого типа, реализующего `Serialize`, и прочитать его как значение любого типа, реализующего `Deserialize`. Если `get` находит в cache значение, которое нельзя десериализовать в запрошенный тип, функция возвращает ошибку вместо `None`. Функции `remember` и `flexible` в такой ситуации считают, что значения в cache нет, и вычисляют его заново. Поэтому deploy версии, в которой изменилось определение структуры, не нарушает работу cache.

Чтобы сохранить значение только в том случае, если ключа ещё нет, используйте `cache::add`. Проверка и запись выполняются атомарно. Функция возвращает `true`, если значение сохранено, и `false`, если другой запрос успел сделать это первым:

```rust
if cache::add("report:monthly:started", true, 10.minutes()).await? {
    // This request generates the report...
}
```

Чтобы сохранить несколько пар «ключ — значение» с одинаковым временем жизни, используйте `cache::put_many`. Чтобы продлить время жизни существующего ключа без перезаписи его значения, используйте `cache::touch`:

```rust
cache::put_many([("user:1:name", "Taylor"), ("user:2:name", "Abigail")], 10.minutes()).await?;

cache::touch("report:monthly", 30.minutes()).await?;
```

<a name="counters"></a>
### Счётчики

Функция `cache::increment_or_add` увеличивает целочисленный счётчик и возвращает его новое значение. Если счётчика ещё нет, функция создаёт его с заданным начальным значением и временем жизни. Например, этот код подсчитывает запросы клиента в пределах минутного окна:

```rust
use laravel::cache;
use laravel::prelude::*;

let hits = cache::increment_or_add("hits:203.0.113.7", 1, 1.minute()).await?;
```

Функции `cache::increment` и `cache::decrement` меняют значение существующего счётчика, а его время жизни остаётся прежним. Если ключа нет, они возвращают `None`:

```rust
let visits: Option<i64> = cache::increment("visits", 1).await?;
let remaining: Option<i64> = cache::decrement("credits", 1).await?;
```

<a name="removing-items"></a>
### Удаление записей

Чтобы удалить отдельный ключ, используйте `cache::forget`. Чтобы удалить все записи из хранилища, используйте `cache::flush`:

```rust
use laravel::cache;

cache::forget("user:42:name").await?;

cache::flush().await?;
```

Можно также использовать команду `cache:clear`. Без имени она очищает хранилище по умолчанию, а с именем — указанное хранилище:

```shell
laravel cache:clear
laravel cache:clear reports
```

У каждого запущенного процесса своё хранилище `memory`, поэтому команда `cache:clear` не может очистить cache в памяти работающего веб-сервера. Чтобы очистить хранилище `memory`, перезапустите сервер.

> [!WARNING]
> При очистке хранилища `CACHE_PREFIX` игнорируется. Очистка хранилища `database` удаляет все записи из таблицы cache, в том числе записи других приложений, которые используют эту же таблицу.

<a name="memoizing-reads"></a>
### Мемоизация чтения

Если при обработке одного запроса приложение несколько раз читает один и тот же ключ cache (например, когда значение конфигурации нужно нескольким компонентам), `cache::memo()` избавляет от повторных обращений к хранилищу. Функция возвращает обёртку над хранилищем по умолчанию, которая держит результаты чтения в памяти до конца текущего запроса:

```rust
use laravel::cache;

let cache = cache::memo()?;

let theme: Option<String> = cache.get("settings:theme").await?; // Reads the store...
let theme: Option<String> = cache.get("settings:theme").await?; // Served from memory...
```

Чтобы включить мемоизацию для другого хранилища, вызовите на нём `.memo()` (`cache::store("reports")?.memo()`). При записи или удалении ключа результат его предыдущего чтения сбрасывается, поэтому при повторном чтении в рамках того же запроса учитываются сделанные изменения.

<a name="atomic-locks"></a>
## Атомарные блокировки

Атомарные блокировки помогают согласовать работу процессов в распределённой системе: в каждый момент времени только один процесс выполняет критическую секцию. Например, это нужно, когда несколько пользователей одновременно запрашивают отчёт, на формирование которого уходит много ресурсов. Блокировки в хранилищах `database` и `redis` общие для всех процессов и серверов. Блокировки в хранилище `memory` действуют только внутри одного процесса, а хранилище `discard` не обеспечивает блокировку.

<a name="managing-locks"></a>
### Управление блокировками

Вызовите `cache::lock` с именем блокировки и максимальной длительностью её удержания. Метод `acquire` сразу пытается захватить блокировку и при успехе возвращает `true`:

```rust
use laravel::cache;
use laravel::prelude::*;

let lock = cache::lock("reports", 10.seconds())?;

if lock.acquire().await? {
    // Lock acquired for 10 seconds...

    lock.release().await?;
}
```

Можно также передать замыкание в `get`. Laravel захватит блокировку, выполнит замыкание и автоматически освободит блокировку, даже если замыкание вернёт ошибку. Если другой процесс уже удерживает блокировку, `get` вернёт `None` без выполнения замыкания:

```rust
let sent: Option<()> = cache::lock("invoices", 2.minutes())?
    .get(async || {
        // Send the invoices...

        Ok(())
    })
    .await?;
```

Если блокировка недоступна, с помощью `block` можно указать, сколько секунд Laravel будет её ждать. Если до истечения тайм-аута захватить блокировку не удастся, `block` вернёт ошибку `LockTimeout`. Если вернуть эту ошибку из обработчика, Laravel сформирует ответ `423 Locked`:

```rust
let report: String = cache::lock("reports", 10.seconds())?
    .block(5.seconds())
    .get(async || {
        // Generate the report...

        Ok(String::from("..."))
    })
    .await?;
```

Чтобы обработать тайм-аут самостоятельно, дождитесь результата самого `block` и проверьте ошибку с помощью `is::<LockTimeout>()`:

```rust
use laravel::cache::{self, LockTimeout};
use laravel::prelude::*;

let lock = cache::lock("reports", 10.seconds())?;

match lock.block(5.seconds()).await {
    Ok(()) => {
        // Lock acquired after waiting up to 5 seconds...

        lock.release().await?;
    }
    Err(error) if error.is::<LockTimeout>() => {
        // Unable to acquire the lock...
    }
    Err(error) => return Err(error),
}
```

Если блокировка защищает [транзакцию базы данных](database.md#transactions), захватите блокировку до начала транзакции. Тогда блокировка освободится только после commit транзакции.

> [!WARNING]
> Блокировки, захваченные через `acquire` или после ожидания результата `block`, нужно явно освобождать методом `release`. При уничтожении объекта блокировки или панике блокировка не освобождается и остаётся захваченной до истечения времени удержания. Задайте время удержания с запасом на всю защищённую операцию или [продлевайте](#refreshing-locks) блокировку по мере выполнения работы. Метод `get` освобождает блокировку автоматически, даже если запрос отменён.

<a name="managing-locks-across-processes"></a>
### Управление блокировками между процессами

Иногда нужно захватить блокировку в одном процессе, а освободить в другом. Например, её можно захватить в HTTP-обработчике и освободить по завершении [job в queue](queues.md). Передайте token владельца блокировки `owner` в job:

```rust
use laravel::cache;
use laravel::prelude::*;

use crate::jobs::ProcessPodcast;

pub async fn process(Params(podcast_id): Params<i64>) -> laravel::Result<Redirect> {
    let lock = cache::lock("processing", 2.minutes())?;

    if lock.acquire().await? {
        let owner = lock.owner().to_owned();

        ProcessPodcast { podcast_id, owner }.dispatch().await?;
    }

    Ok(Redirect::back())
}
```

Внутри job восстановите блокировку по token владельца и освободите её:

```rust
// src/jobs/process_podcast.rs
use laravel::cache;
use laravel::queue::{Queueable, job};

#[derive(Queueable)]
pub struct ProcessPodcast {
    pub podcast_id: i64,
    pub owner: String,
}

#[job]
impl ProcessPodcast {
    async fn handle(self) -> laravel::Result<()> {
        // Process the podcast...

        cache::restore_lock("processing", &self.owner)?.release().await?;

        Ok(())
    }
}
```

Чтобы освободить блокировку независимо от того, кто её удерживает, вызовите `force_release`.

<a name="refreshing-locks"></a>
### Продление блокировок

Для длительной задачи захватите блокировку на короткое время и продлевайте её по мере работы вместо того, чтобы заранее задавать время удержания с большим запасом. Метод `refresh` отсчитывает исходное время удержания блокировки заново от текущего момента. Если время удержания уже истекло или блокировку удерживает другой владелец, метод возвращает `false`:

```rust
use laravel::cache;
use laravel::prelude::*;

let lock = cache::lock("yearly-reports", 1.minute())?;

if lock.acquire().await? {
    for month in 1..=12 {
        // Generate the month's report...

        lock.refresh().await?;
    }

    lock.release().await?;
}
```

У восстановленной блокировки нет сведений об исходном времени удержания, поэтому для её продления используйте `refresh_for(1.minute())`.

<a name="logging"></a>
## Logging

Для каждого прочитанного, записанного или удалённого ключа cache создаёт на уровне `debug` [запись в log](logging.md#framework-log-lines) для цели `laravel::cache`. В каждой записи указаны имя хранилища и ключ без префикса. Сами значения из cache в log не попадают. Чтобы включить эти записи, повысьте детализацию log для `laravel::cache`:

```ini
LOG_LEVEL=info,laravel::cache=debug
```

| Сообщение | Когда записывается |
| --- | --- |
| `Cache hit` | При чтении найдено значение. |
| `Cache missed` | При чтении значение не найдено. |
| `Cache key written` | Значение сохранено. |
| `Cache key forgotten` | Ключ удалён. |
| `Cache flushed` | Хранилище очищено. |

<a name="custom-drivers"></a>
## Собственные драйверы

Чтобы хранить значения cache в бэкенде без встроенного драйвера, например в Memcached, реализуйте trait `laravel::cache::Store`. Драйверу достаточно сохранять и читать закодированные строки по ключу. Сериализацию в JSON, префиксы ключей, время жизни и запись в log берёт на себя Laravel:

```rust
use std::time::Duration;

use laravel::cache::Store;

pub struct MemcachedStore {
    pub server: String,
}

impl Store for MemcachedStore {
    async fn get(&self, key: &str) -> laravel::Result<Option<String>> {
        // Return the value stored under the key...
        todo!()
    }

    async fn put(&self, key: &str, value: String, ttl: Duration) -> laravel::Result<()> {
        // Store the value under the key, and expire it after the TTL...
        todo!()
    }

    async fn add(&self, key: &str, value: String, ttl: Duration) -> laravel::Result<bool> {
        // Store the value only if the key is missing, and return whether you stored it...
        todo!()
    }

    async fn increment(&self, key: &str, by: i64) -> laravel::Result<Option<i64>> {
        // Add to an existing counter and return its new value, or `None` when the key is missing...
        todo!()
    }

    async fn forget(&self, key: &str) -> laravel::Result<bool> {
        // Delete the key, and return whether it existed...
        todo!()
    }

    async fn flush(&self) -> laravel::Result<()> {
        // Delete every key...
        todo!()
    }
}
```

Поддержка атомарных блокировок и [ограничения частоты запросов](rate-limiting.md) необязательна. Для поддержки блокировок в своём хранилище реализуйте также методы `acquire_lock`, `release_lock`, `force_release_lock`, `refresh_lock` и `lock_owner` из trait `Store`. Для поддержки ограничения частоты запросов реализуйте `compare_and_swap`:

```rust
async fn acquire_lock(&self, name: &str, owner: &str, ttl: Duration) -> laravel::Result<bool> {
    // Acquire the lock for `owner` until `ttl` elapses if it is currently free...
    todo!()
}

async fn release_lock(&self, name: &str, owner: &str) -> laravel::Result<bool> {
    // Release the lock only if `owner` holds it...
    todo!()
}

async fn force_release_lock(&self, name: &str) -> laravel::Result<()> {
    // Release the lock regardless of owner...
    todo!()
}

async fn refresh_lock(&self, name: &str, owner: &str, ttl: Duration) -> laravel::Result<bool> {
    // Extend an unexpired lock held by `owner` to `ttl` from now...
    todo!()
}

async fn lock_owner(&self, name: &str) -> laravel::Result<Option<String>> {
    // Return the current owner if the lock is held and unexpired...
    todo!()
}

async fn compare_and_swap(
    &self,
    key: &str,
    current: Option<&str>,
    new: String,
    ttl: Duration,
) -> laravel::Result<bool> {
    // Atomically store `new` for `ttl` only if the current value matches `current`...
    todo!()
}
```

Зарегистрируйте драйвер по имени в `src/app.rs`. Laravel вызовет фабрику только при первом обращении приложения к хранилищу с этим драйвером:

```rust
Application::configure()
    .with_services(|app| {
        app.cache().extend("memcached", async |_app, _definition| {
            Ok(MemcachedStore {
                server: "127.0.0.1:11211".into(),
            })
        });
    })
```

Пакет может зарегистрировать свой драйвер в методе `register` своего [service provider](packages.md#service-providers). Затем [настройте хранилище](#defining-your-own-stores), указав имя своего драйвера, и выберите это хранилище в `.env`:

```rust
cache.add_store("memcached", StoreConfig::custom("memcached"));
```

```ini
CACHE_STORE=memcached
```

Если несколько хранилищ используют один драйвер с разными настройками (например, при работе с двумя серверами Memcached), задайте настройки каждого хранилища через `StoreConfig::custom("memcached").settings(..)` и прочитайте их в фабрике через `definition.settings::<T>()`.

<a name="testing"></a>
## Тестирование

По умолчанию тесты используют хранилище `memory`, как описано в разделе [о настройке тестов](testing.md#configuring-your-tests). Каждый тест выполняется с изолированным экземпляром приложения и начинает работу с пустым cache, поэтому обращаться к cache можно прямо из тестов:

```rust
use laravel::cache;
use laravel::testing::prelude::*;

#[laravel::test]
async fn reports_are_cached(app: Application) -> laravel::Result<()> {
    app.get("/reports/monthly").await.assert_ok();

    assert!(cache::has("report:monthly").await?);

    Ok(())
}
```

Время жизни записей в cache отсчитывается по часам приложения. Чтобы проверить поведение cache при истечении времени жизни записи, можно [перевести часы вперёд](testing.md#time-travel) вместо того, чтобы ждать.
