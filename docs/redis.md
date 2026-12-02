# Redis

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Кластеры](#clusters)
- [Выполнение команд](#running-commands)
    - [Выбор соединения](#choosing-a-connection)
    - [Другие команды и возвращаемые типы](#other-commands-and-return-types)
- [Конвейеры и транзакции](#pipelines-and-transactions)
    - [Скрипты Lua](#lua-scripts)
- [Публикация и подписка](#pubsub)
- [Блокирующие команды](#blocking-commands)
- [Разрывы соединений](#lost-connections)
- [Добавление соединений во время выполнения](#adding-connections-at-runtime)

<a name="introduction"></a>
## Введение

[Redis](https://redis.io) — хранилище пар «ключ — значение» с открытым исходным кодом, которое работает в оперативной памяти. Оно поддерживает строки, хеши, списки, множества и отсортированные множества и хорошо подходит для общих счётчиков, таблиц лидеров и распределённых блокировок на нескольких серверах приложения. На базе crate [`redis`](https://docs.rs/redis) Laravel предоставляет именованные соединения с Redis, которые настраиваются по тому же принципу, что и [соединения с базой данных](database.md).

За поддержку Redis отвечает Cargo feature `redis`, по умолчанию она отключена. Включите её в `Cargo.toml`.

```toml
[dependencies]
laravel-rust = { version = "0.1", features = ["redis"] }
```

Без этой feature модуль `laravel::redis` не компилируется. Если её включить, в Redis также можно хранить данные [cache](cache.md#the-redis-store), [сессий](session.md#redis-sessions) и [queue](queues.md#redis).

<a name="configuration"></a>
## Конфигурация

Настройки Redis для приложения находятся в `config.redis`. Эта конфигурация также полностью совместима с Valkey, в том числе с управляемым сервисом Laravel Valkey в [Laravel Cloud](https://laravel.com/cloud). В ней определены два соединения. `default` используется в большей части кода, а `cache` — в хранилище cache. Оба соединения используют одни и те же переменные окружения, а их значения по умолчанию рассчитаны на локальный сервер Redis.

| Соединение | URL | База данных по умолчанию |
| --- | --- | --- |
| `default` | `REDIS_URL` или `redis://127.0.0.1:6379` | `REDIS_DB` или 0 |
| `cache` | `REDIS_URL` или `redis://127.0.0.1:6379` | `REDIS_CACHE_DB` или 1 |

Для cache используется своя база данных, поэтому его очистка не удаляет данные приложения. Если указать номер базы в URL (например, `2` в `redis://redis.internal:6379/2`), оба соединения будут использовать эту базу. Указывайте номер в URL, только если хотите, чтобы база была общей.

В URL также указываются схема, хост и, при необходимости, учётные данные. Схема `redis://` задаёт соединение по TCP, `rediss://` — по TLS, а `redis+unix:///run/redis.sock` — через сокет Unix.

```ini
REDIS_URL=rediss://app:secret@redis.internal:6380
```

Используйте процентное кодирование для символов со специальным значением в URL, таких как `@`, `:`, `/` и `#`. Например, пароль `p@ss` записывается как `p%40ss`.

Если помимо `default` и `cache` вам нужно ещё одно соединение с Redis, создайте `src/config/redis.rs` ([файл конфигурации](configuration.md#config-files)). Возьмите за основу `Redis::from_env` с двумя готовыми соединениями и добавьте своё. В примере ниже добавляется соединение `reports` с базой данных 2.

```rust
// src/config/redis.rs
use laravel::config::redis::{ConnectionConfig, Redis};
use laravel::config::{self, Env};

#[config::section]
fn redis(env: &Env) -> Redis {
    let mut redis = Redis::from_env(env);

    redis.add_connection(
        "reports",
        ConnectionConfig::new("redis://reports.internal:6379").database(2),
    );

    redis
}
```

Затем подключите этот файл в `src/config/mod.rs`.

```rust
mod redis;
```

По умолчанию тайм-аут подключения составляет 1 секунду, а тайм-аут ожидания ответа — 5 секунд. Любой из них можно изменить через `ConnectionConfig`, например вызовом `.response_timeout(10.seconds())`.

> [!WARNING]
> У ключей queue, например `queues:{default}`, и у ключей, которые вы записываете сами, нет префикса приложения. Если production и стейджинг используют один сервер Redis, задайте каждому окружению свои базы данных с помощью `REDIS_DB` и `REDIS_CACHE_DB`. Иначе queue worker из одного окружения будут выполнять job из другого.

<a name="clusters"></a>
### Кластеры

Если приложение использует [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/), перечислите в `src/config/redis.rs` один или несколько узлов для первоначального подключения. По ним клиент автоматически определит остальную топологию кластера.

```rust
redis.add_connection("sessions", ConnectionConfig::cluster([
    "redis://10.0.0.1:6379",
    "redis://10.0.0.2:6379",
]));
```

Redis Cluster поддерживает только базу данных `0`. Для команд с несколькими ключами и для транзакций все задействованные ключи должны находиться в одном хеш-слоте. Поэтому группируйте связанные ключи с помощью хеш-тега, как в `{user:42}:name` и `{user:42}:email`. Соединения с кластером не поддерживают [публикацию и подписку](#pubsub) и [блокирующие команды](#blocking-commands).

<a name="running-commands"></a>
## Выполнение команд

Вызывайте часто используемые команды Redis прямо из модуля `laravel::redis`, чтобы выполнять их через соединение по умолчанию. Например, обработчик ниже увеличивает счётчик просмотров поста и возвращает новое значение.

```rust
use laravel::prelude::*;
use laravel::redis;

pub async fn view(Params(id): Params<i64>) -> laravel::Result<Json<isize>> {
    let views = redis::incr(format!("post:{id}:views"), 1).await?;

    Ok(Json(views))
}
```

Каждый helper возвращает конкретный тип Rust. Например, тип результата — `Option<String>` для `get`, `Vec<String>` для `lrange`, `isize` для `incr`, `bool` для `exists` и `HashMap<String, String>` для `hgetall`. При обращении к отсутствующему ключу вы получите `None` или пустую коллекцию вместо ошибки.

```rust
redis::set("name", "Taylor").await?;

let name = redis::get("name").await?;
let names = redis::lrange("names", 5, 10).await?;
```

На верхнем уровне есть helper для строк и ключей (`get`, `set`, `set_ex`, `set_nx`, `del`, `exists`, `expire`, `ttl`, `incr`, `decr`), хешей (`hget`, `hset`, `hdel`, `hgetall`), списков (`lpush`, `rpush`, `lpop`, `rpop`, `lrange`, `llen`), множеств (`sadd`, `srem`, `smembers`, `sismember`) и отсортированных множеств (`zadd`, `zrem`, `zrange`, `zscore`). Чтобы выполнить любую другую команду Redis через соединение по умолчанию, импортируйте `Commands` и вызовите нужный метод на соединении, полученном через `redis::default_connection()?`.

```rust
use laravel::redis::{self, Commands};

let mut redis = redis::default_connection()?;

let names = redis.mget(&["user:1:name", "user:2:name"]).await?;
let token = redis.get_del("invite:42").await?;
```

Чтобы срок действия ключа истёк автоматически, передайте длительность, например `5.minutes()`, в `set_ex` или `expire`.

```rust
redis::expire("name", 5.minutes()).await?;
```

Redis хранит значения в виде строк, поэтому значения структурированных типов Rust нужно самостоятельно сериализовать перед записью. В примере ниже обработчики сохраняют и читают настройки пользователя в формате JSON.

```rust
use laravel::prelude::*;
use laravel::redis;
use serde::Serialize;

#[laravel::input]
#[derive(Serialize)]
pub struct Preferences {
    pub theme: String,
}

pub async fn update(
    Params(id): Params<i64>,
    Json(preferences): Json<Preferences>,
) -> laravel::Result<()> {
    let json = serde_json::to_string(&preferences)?;

    redis::set(format!("user:{id}:preferences"), json).await?;

    Ok(())
}

pub async fn show(Params(id): Params<i64>) -> laravel::Result<Json<Option<Preferences>>> {
    let json = redis::get(format!("user:{id}:preferences")).await?;

    Ok(Json(json.map(|json| serde_json::from_str(&json)).transpose()?))
}
```

<a name="choosing-a-connection"></a>
### Выбор соединения

Чтобы получить соединение по умолчанию, вызовите `redis::default_connection()`. Для доступа к другому настроенному соединению вызовите `redis::connection(name)`.

```rust
use laravel::redis::{self, Commands};

let mut reports = redis::connection("reports")?;

reports.hset("report:42", "status", "done").await?;
reports.expire("report:42", 3600).await?;
```

Поиск соединения почти не требует затрат и возвращает лёгкий дескриптор общего соединения. Поэтому запрашивайте соединение там, где оно нужно, вместо того чтобы хранить его в структуре. Laravel откладывает подключение к Redis до первой команды, поэтому об ошибке подключения вы узнаете только при выполнении команды.

<a name="other-commands-and-return-types"></a>
### Другие команды и возвращаемые типы

Чтобы декодировать ответ как значение другого типа, например как набор необработанных байтов, вызовите команду через `client::AsyncCommands`.

```rust
use laravel::redis::{self, client::AsyncCommands};

let mut redis = redis::default_connection()?;

let avatar: Option<Vec<u8>> = AsyncCommands::get(&mut redis, "avatar:42").await?;
```

Если у команды нет типизированного helper, соберите её с помощью `command`, добавьте аргументы через `arg` и дождитесь результата. Укажите ожидаемый возвращаемый тип или проигнорируйте ответ с помощью `let () =`.

```rust
let info: String = redis.command("CLIENT").arg("INFO").await?;
```

<a name="pipelines-and-transactions"></a>
## Конвейеры и транзакции

Чтобы отправить в Redis сразу много команд, объедините их с помощью `pipeline`. Так вы отправите команды и получите ответы за один обмен с сервером, вместо того чтобы дожидаться ответа на каждую команду по отдельности. Redis выполняет команды конвейера по порядку, но между ними могут выполняться команды других клиентов. В примере ниже конвейер сбрасывает счётчики просмотров тысячи постов (вызов `ignore` для каждой команды отбрасывает её ответ).

```rust
use laravel::redis;

let () = redis::default_connection()?
    .pipeline(|pipe| {
        for id in 1..=1000 {
            pipe.set(format!("post:{id}:views"), 0).ignore();
        }
    })
    .await?;
```

Если команды нужно выполнить атомарно, без команд других клиентов между ними, используйте `transaction`. Этот метод отправляет все команды одним блоком `MULTI` / `EXEC` и возвращает их результаты в виде кортежа.

```rust
let (user_visits, total_visits): (i64, i64) = redis::default_connection()?
    .transaction(|tx| {
        tx.incr("user_visits", 1).incr("total_visits", 1);
    })
    .await?;
```

Redis выполняет все команды транзакции вместе после получения всего блока. Поэтому команда не может прочитать результат предыдущей команды в той же транзакции. Если дальнейшие действия зависят от промежуточных значений, используйте скрипт Lua.

<a name="lua-scripts"></a>
### Скрипты Lua

Скрипты Lua выполняются атомарно на сервере Redis. В них можно читать значения и ветвиться по результатам. Передайте скрипт в `eval`, имена ключей добавьте через `key` (в Lua они доступны как `KEYS`), а дополнительные аргументы — через `arg` (в Lua они доступны как `ARGV`). Например, скрипт ниже увеличивает первый счётчик, а если после этого его значение больше пяти, увеличивает и второй.

```rust
use laravel::redis;

let counter: i64 = redis::default_connection()?
    .eval(r#"
        local counter = redis.call("incr", KEYS[1])

        if counter > 5 then
            redis.call("incr", KEYS[2])
        end

        return counter
    "#)
    .key("first-counter")
    .key("second-counter")
    .await?;
```

Подробнее об этом можно узнать в [документации Redis по написанию скриптов Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/).

<a name="pubsub"></a>
## Публикация и подписка

Механизм публикации и подписки Redis позволяет одному процессу рассылать сообщения любому числу процессов-подписчиков. Например, при отправке заказа обработчик может опубликовать событие, и его получит каждый процесс, подписанный на канал `orders`. В `publish` можно передать любое значение, реализующее `Serialize`. Строки и числа отправляются как обычный текст, а структуры сериализуются в JSON.

```rust
use laravel::redis;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub struct OrderShipped {
    pub id: i64,
}

redis::default_connection()?.publish("orders", OrderShipped { id: 42 }).await?;
redis::default_connection()?.publish("news", "We're open").await?;
```

Вызов `subscribe` открывает выделенное соединение и возвращает асинхронный поток входящих сообщений. Подписчик ждёт новых сообщений, пока его не остановят, поэтому запускайте его внутри [консольной команды](console.md).

```rust
use laravel::redis;
use laravel::stream::StreamExt;

let mut messages = redis::default_connection()?.subscribe("orders").await?;

while let Some(message) = messages.next().await {
    let order: OrderShipped = message.json()?;

    // Handle the shipped order...
}
```

У каждого `Message` есть следующие методы.

| Метод | Что возвращает |
| --- | --- |
| `channel()` | Канал, в котором опубликовали сообщение |
| `pattern()` | При подписке по шаблону — шаблон, которому соответствует канал. В остальных случаях — `None` |
| `body()` | Байты сообщения в том виде, в каком они были опубликованы |
| `text()` | Payload сообщения в виде текста в кодировке UTF-8 |
| `json::<T>()` | Payload сообщения, десериализованный из JSON |

Чтобы подписаться сразу на несколько каналов, передайте срез, например `&["orders", "refunds"]`. Чтобы подписаться на все каналы, подходящие под glob-шаблон, вызовите `psubscribe("users.*")`. При уничтожении потока подписка отменяется автоматически.

Если соединение подписки разорвётся, Laravel будет пытаться восстановить его до 30 секунд. Если восстановить соединение не удастся, поток завершится и цикл `while let` закончится. Redis не буферизует сообщения, пока подписчик отключён, поэтому сообщения, опубликованные во время переподключения, теряются. Для гарантированной доставки используйте [queue](queues.md).

<a name="blocking-commands"></a>
## Блокирующие команды

По умолчанию для каждого именованного соединения Redis все запросы используют одно общее мультиплексированное соединение. Блокирующая команда вроде `BLPOP` на таком соединении задержит другие запросы, ожидающие ответа по нему, а `WATCH` повлияет на транзакции других запросов. Выполняйте блокирующие команды через выделенное соединение.

Например, этот worker ждёт элемент в списке `uploads` до 5 секунд. Он возвращает имя списка и сам элемент, а по истечении тайм-аута — `None`.

```rust
use laravel::redis::{self, Commands};

let mut worker = redis::default_connection()?.dedicated().await?;

let upload: Option<[String; 2]> = worker.blpop("uploads", 5.0).await?;
```

`dedicated` открывает отдельное соединение с тем же сервером и той же базой данных. У этого соединения нет тайм-аута ожидания ответа, и оно закрывается при уничтожении дескриптора. Выделенные соединения не восстанавливаются автоматически, поэтому при ошибке откройте новое.

<a name="lost-connections"></a>
## Разрывы соединений

Если Redis перезапускается или переключается на резервный узел, Laravel автоматически откроет новое соединение при следующей команде. Если соединение разорвалось в ожидании ответа на команду чтения, например `GET`, Laravel повторит её один раз. Команды записи в этом случае возвращают ошибку, потому что сервер мог уже их выполнить.

Некоторые серверы Redis и прокси закрывают неактивные соединения. Если от сервера больше пяти секунд не было ответа, Laravel перед следующей командой отправляет `PING`. Если соединение разорвано, Laravel откроет новое и затем отправит команду.

<a name="adding-connections-at-runtime"></a>
## Добавление соединений во время выполнения

Если URL для соединения с Redis становится известен только при запуске приложения, например если вы загружаете его из своей базы данных, добавляйте или заменяйте соединения в hook `booted` в `src/app.rs`.

```rust
use laravel::config::redis::ConnectionConfig;
use laravel::redis::RedisManager;

Application::configure().booted(async |app| {
    app.resolve::<RedisManager>().await?.add_connection(
        "reports",
        ConnectionConfig::new("redis://reports.internal:6379"),
    );

    Ok(())
});
```

Вы также можете вызывать `redis::manager().add_connection(..)` и `redis::manager().remove_connection(..)` напрямую из обработчиков или консольных команд. Запросы, которые уже используют заменённое или удалённое соединение, завершатся как обычно. Когда завершатся все такие запросы, старое соединение закроется. Зарегистрированные соединения остаются в памяти, пока их не удалят, поэтому обязательно вызывайте `remove_connection`, когда динамическое соединение, например с сервером отдельного tenant, больше не нужно.
