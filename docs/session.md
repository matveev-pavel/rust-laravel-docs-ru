# Сессии

- [Введение](#introduction)
    - [Конфигурация](#configuration)
    - [Таблица сессий в базе данных](#the-database-session-table)
    - [Сессии в Redis](#redis-sessions)
- [Работа с сессией](#interacting-with-the-session)
    - [Получение данных](#retrieving-data)
    - [Сохранение данных](#storing-data)
    - [Временные данные](#flash-data)
    - [Удаление данных](#deleting-data)
    - [Смена ID сессии](#regenerating-the-session-id)
- [Собственные хранилища сессий](#session-stores-of-your-own)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

HTTP не сохраняет состояние, а сессии позволяют хранить сведения о пользователе от запроса к запросу. Например, с помощью сессии можно определить, кто вошёл в приложение, запомнить выбранную пользователем цветовую тему или передать сообщение о статусе при перенаправлении.

Middleware `StartSession` в Laravel загружает сессию в начале каждого запроса и сохраняет её при отправке ответа. В [группу middleware](middleware.md#middleware-groups) `web` входит `StartSession`, поэтому сессия автоматически доступна всем маршрутам в `src/routes/web.rs`. Маршруты в `src/routes/api.rs` работают без сохранения состояния и не запускают сессию.

<a name="configuration"></a>
### Конфигурация

Переменная окружения `SESSION_DRIVER` определяет, где Laravel хранит данные сессий. В новых приложениях используется драйвер `database`. Он подходит большинству приложений, поскольку все серверы работают с одними и теми же сессиями, а при deploy сессии сохраняются.

В Laravel есть несколько встроенных драйверов сессий:

- `database` хранит сессии в [таблице](#the-database-session-table) в базе данных.
- `redis` хранит сессии в [Redis / Valkey](#redis-sessions).
- `file` хранит сессии на диске в каталоге `storage/framework/sessions`.
- `cookie` хранит сессию в зашифрованном cookie, поэтому хранилище на сервере не требуется. Этот драйвер используется по умолчанию, если переменная `SESSION_DRIVER` не задана.
- `memory` хранит сессии в памяти и удаляет их при перезапуске сервера, поэтому хорошо подходит для тестов.

Срок действия сессии истекает через `SESSION_LIFETIME` минут бездействия (по умолчанию через 120 минут). Драйвер `cookie` всегда шифрует данные сессии. Чтобы другие драйверы тоже шифровали данные сессии, задайте `SESSION_ENCRYPT=true`.

```ini
SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
```

Параметры cookie сессии можно задать следующими переменными окружения. Для большинства приложений подходят значения по умолчанию.

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `SESSION_COOKIE` | Имя cookie | имя приложения в формате `my_app_session` |
| `SESSION_DOMAIN` | Атрибут `Domain` cookie | не задан |
| `SESSION_SECURE_COOKIE` | Отправляется ли cookie только по HTTPS | да, если в `APP_URL` используется `https` |
| `SESSION_SAME_SITE` | Атрибут `SameSite` cookie | `lax` |
| `SESSION_EXPIRE_ON_CLOSE` | Завершается ли сессия при закрытии браузера | `false` |

Драйвер `cookie` подходит для сессий с небольшим объёмом данных. Браузеры игнорируют cookie размером больше 4 КБ. В этот лимит входят входные данные из предыдущего запроса и ошибки валидации, временно сохранённые после неудачной отправки формы. Поэтому одного длинного текстового поля может хватить, чтобы превысить лимит. В режиме отладки и в тестах запрос завершится ошибкой, если данные сессии превысят допустимый размер cookie. Если вы столкнулись с этим ограничением, храните меньше данных в сессии или перейдите на драйвер `database` либо `redis`.

<a name="the-database-session-table"></a>
### Таблица сессий в базе данных

Драйвер `database` хранит сессии в таблице `sessions`. В новых приложениях эту таблицу создаёт начальная миграция вместе с таблицей `users`. Если в вашем приложении такой таблицы ещё нет, добавьте [миграцию](migrations.md) с одним макросом `session::table!`. Он создаст таблицу.

```rust
// database/migrations/2026_01_01_000000_create_sessions_table.rs
laravel::session::table!();
```

Если вы хотите изменить таблицу (например, хранить в `user_id` значения UUID, когда они служат первичными ключами пользователей), замените макрос миграцией, в которую он разворачивается, и отредактируйте её. Чтобы использовать UUID, определите `user_id` с помощью `table.uuid("user_id")`.

```rust
// database/migrations/2026_01_01_000000_create_sessions_table.rs
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("sessions", |table| {
            table.string("id").primary();
            table.big_integer("user_id").nullable().index();
            table.string("ip_address").length(45).nullable();
            table.text("user_agent").nullable();
            table.long_text("payload");
            table.timestamp("last_activity").index();
        })
        .await
}
```

В каждой строке хранятся ID вошедшего пользователя, IP-адрес и строка пользовательского агента из последнего запроса в рамках сессии. По этим данным можно показать пользователям список активных устройств.

По умолчанию драйвер `database` использует основное [соединение с базой данных](database.md#configuration) и таблицу `sessions`. Чтобы выбрать другое соединение или имя таблицы, задайте `SESSION_CONNECTION` или `SESSION_TABLE`.

Создавать задачу по расписанию для очистки не нужно. Laravel автоматически удаляет строки с истёкшим сроком действия. Для этого он запускает очистку с помощью [лотереи](lottery.md) при обработке 2 запросов из каждых 100. Чтобы изменить вероятность запуска очистки, задайте поле `lottery` в `src/config/session.rs`.

```rust
// src/config/session.rs
use laravel::config::session::Session;
use laravel::config::{self, Env};
use laravel::lottery::Lottery;

#[config::section]
fn session(env: &Env) -> Session {
    Session {
        lottery: Lottery::odds(1, 50),
        ..Session::from_env(env)
    }
}
```

<a name="redis-sessions"></a>
### Сессии в Redis

Чтобы хранить сессии в Redis, включите Cargo feature `redis` для зависимости `laravel-rust` в файле `Cargo.toml`.

```toml
[dependencies]
laravel-rust = { version = "0.1", features = ["database-postgres", "redis"] }
```

Затем выберите драйвер `redis` в файле `.env`.

```ini
SESSION_DRIVER=redis
```

Драйвер использует [соединение с Redis](redis.md#configuration) по умолчанию или соединение, указанное в `SESSION_CONNECTION`. Redis автоматически удаляет сессии, срок действия которых истёк из-за бездействия. По умолчанию сессии и cache хранятся в разных базах данных Redis, поэтому при очистке cache пользователи остаются в системе.

<a name="interacting-with-the-session"></a>
## Работа с сессией

Чтобы читать или записывать данные сессии в обработчике, добавьте аргумент типа `Session`. Тип `Session` входит в [прелюдию](prelude.md).

```rust
use laravel::prelude::*;

pub async fn show(session: Session) -> String {
    let theme: Option<String> = session.get("theme");

    format!("You're using the {} theme", theme.as_deref().unwrap_or("light"))
}
```

Middleware маршрута тоже может принимать аргумент типа `Session`. Если указать аргумент `Session` на маршруте, где не выполняется `StartSession` (например, на маршруте `api`), запрос завершится ошибкой сервера. Если обработчик уже принимает аргумент типа `Request` или может выполняться на маршруте без сессии, не принимайте сессию аргументом, а вызовите `request.session()`. Этот метод возвращает `laravel::Result<&Session>`.

> [!NOTE]
> Laravel сохраняет сессию после завершения обработчика, прежде чем отправить тело ответа. Если вы возвращаете [потоковый ответ](responses.md#streamed-responses), внесите все изменения в сессию в обработчике до того, как он вернёт поток.

<a name="retrieving-data"></a>
### Получение данных

Метод `get` получает значение из сессии и десериализует его в запрошенный тип. Метод вернёт `None`, если ключ отсутствует или сохранённое значение не соответствует запрошенному типу. Чтобы прочитать вложенное значение, разделяйте ключи точками.

```rust
let theme: Option<String> = session.get("settings.theme");

let locale: String = session.get("settings.locale").unwrap_or_else(|| "en".to_owned());
```

Чтобы проверить, что значение есть и оно не равно `null`, используйте `has`. Чтобы проверить, что ключ существует, даже если его значение равно `null`, используйте `exists`.

```rust
if session.has("settings") {
    // ...
}

if session.exists("settings") {
    // ...
}
```

Чтобы получить значение из сессии и сразу удалить его, вызовите `pull`. Чтобы получить все данные сессии в виде JSON-объекта, вызовите `all`.

```rust
let coupon: Option<String> = session.pull("coupon");

let data = session.all();
```

<a name="storing-data"></a>
### Сохранение данных

Чтобы сохранить значение в сессии, передайте методу `put` ключ и любое значение, тип которого реализует `Serialize`.

```rust
session.put("theme", "dark");
```

Вложенные значения также можно записывать, разделяя ключи точками. Laravel автоматически создаст вложенный JSON-объект. Позже его можно прочитать как структуру или как `serde_json::Value` с помощью `session.get("settings")`.

```rust
#[derive(Deserialize)]
pub struct Settings {
    pub theme: String,
    pub locale: String,
}

session.put("settings.theme", "dark");
session.put("settings.locale", "fr");

let settings: Option<Settings> = session.get("settings");
```

<a name="flash-data"></a>
### Временные данные

Иногда данные нужно сохранить в сессии только для следующего запроса, например чтобы показать сообщение с подтверждением после отправки формы. Метод `flash` сохраняет данные на время текущего и следующего запросов, после чего Laravel их удаляет.

```rust
use laravel::prelude::*;

pub async fn store(session: Session) -> laravel::Result<Redirect> {
    // Create the post...

    session.flash("status", "Post published!");

    Ok(Redirect::to("/posts"))
}
```

В следующем запросе прочитайте временно сохранённое значение с помощью `session.get("status")`. Временные данные можно сохранить и прямо при перенаправлении с помощью метода [`with`](responses.md#redirecting-with-flashed-session-data).

```rust
Ok(Redirect::to("/posts").with("status", "Post published!"))
```

Чтобы оставить временные данные ещё на один запрос, вызовите `reflash` для всех временно сохранённых значений или `keep` для отдельных ключей.

```rust
session.reflash();
session.keep(["status", "error"]);
```

Чтобы временно сохранить значение только на текущий запрос, используйте `now`.

```rust
session.now("status", "Post published!");
```

<a name="deleting-data"></a>
### Удаление данных

Чтобы удалить одно значение из сессии, вызовите `forget`. Чтобы удалить все данные сессии за один раз, вызовите `flush`. Метод `flush` сохраняет [CSRF token](csrf.md) сессии, поэтому пользователь по-прежнему может отправить уже открытые формы.

```rust
session.forget("coupon");

session.flush();
```

<a name="regenerating-the-session-id"></a>
### Смена ID сессии

Смена ID защищает от атаки с фиксацией сессии, при которой злоумышленник подставляет известный ему ID сессии в браузере пользователя ещё до входа. Механизм [аутентификации](authentication.md) Laravel автоматически меняет ID сессии при входе пользователя. Если вы реализуете собственный процесс входа, вызовите `regenerate`. Все данные сессии сохранятся под новым ID.

```rust
session.regenerate()?;
```

При выходе пользователя вызовите `invalidate`, чтобы за один раз удалить все данные сессии и сгенерировать новый ID. Если вы используете встроенную аутентификацию Laravel, метод [`auth.logout()`](authentication.md#logging-out) сам вызывает `invalidate`.

```rust
session.invalidate()?;
```

Оба метода, `regenerate` и `invalidate`, также генерируют новый CSRF token. С серверным драйвером, например `database` или `redis`, прежний ID сессии сразу перестаёт действовать. Поскольку драйвер `cookie` не хранит состояние на сервере, копия прежнего cookie сессии остаётся действительной, пока не истечёт срок её действия. Если при выходе нужно отозвать сессию везде, используйте серверный драйвер.

<a name="session-stores-of-your-own"></a>
## Собственные хранилища сессий

Если нужно хранить сессии в бэкенде, который не поддерживают встроенные драйверы Laravel (например, в Memcached), реализуйте trait `SessionStore`.

```rust
use std::time::Duration;

use laravel::session::{Identity, SessionStore, Write};

pub struct MemcachedStore {
    // Your Memcached client...
}

impl SessionStore for MemcachedStore {
    async fn read(&self, id: &str, lifetime: Duration) -> laravel::Result<Option<String>> {
        // Return the payload stored under the ID...
        todo!()
    }

    async fn write(
        &self,
        id: &str,
        payload: String,
        lifetime: Duration,
        identity: &Identity,
        write: Write,
    ) -> laravel::Result<()> {
        // Store the payload under the ID, and expire it after the lifetime...
        todo!()
    }

    async fn destroy(&self, id: &str) -> laravel::Result<()> {
        // Delete the payload stored under the ID...
        todo!()
    }
}
```

Laravel сам сериализует и шифрует сессию, поэтому хранилищу достаточно сохранять каждый переданный payload и возвращать его без изменений.

- `read` возвращает payload, сохранённый под указанным ID, или `None`, если сессии нет либо она была неактивна дольше `lifetime`.
- `write` сохраняет payload. Если `write` имеет значение `Write::Existing`, обновляйте запись, только если сессия ещё существует. Так запрос не восстановит сессию, если она была удалена при выходе пользователя в ходе обработки запроса. В `identity` передаются ID пользователя, IP-адрес и строка пользовательского агента для хранилищ, которые записывают эти данные.
- `destroy` удаляет сессию (например, после смены или аннулирования её ID).

Ещё два метода необязательны. Реализуйте `collect_garbage` для удаления сессий с истёкшим сроком действия, если ваш бэкенд сам не удаляет ключи по истечении их срока действия. Если хранилище позволяет искать сессии по ID пользователя, реализуйте `destroy_others` для удаления остальных сессий пользователя при смене пароля.

После реализации хранилища зарегистрируйте его как драйвер в `src/app.rs` и задайте `SESSION_DRIVER=memcached`, чтобы выбрать этот драйвер.

```rust
use laravel::prelude::*;

Application::configure()
    .with_services(|app| {
        app.sessions().extend("memcached", |_app| async { Ok(MemcachedStore {}) });
    })
```

Фабрика получает [контейнер сервисов](container.md) и может получить из него нужный сервис, например клиент, зарегистрированный как singleton. Пакет может зарегистрировать собственный драйвер вызовом `app.sessions().extend(...)` в методе `register` своего [service provider](packages.md#service-providers).

<a name="testing"></a>
## Тестирование

В тестах по умолчанию используется драйвер сессий `memory`. Чтобы передать начальные данные сессии вместе с запросом, вызовите `with_session`. Чтобы проверить, какие данные остались в сессии после запроса, включая временные данные, используйте `assert_session_has` и `assert_session_missing`.

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn placing_an_order_uses_the_coupon(app: Application) {
    app.post("/orders")
        .with_session(json!({ "coupon": "WELCOME10" }))
        .await
        .assert_session_has("status", "Order placed!")
        .assert_session_missing("coupon");
}
```

Чтобы проверить только наличие ключа в сессии, не сравнивая его значение с ожидаемым, используйте `assert_session_present`. О том, как проверять значения в сессии с помощью собственных assertion и использовать одну сессию в нескольких запросах, читайте в разделе [о cookie и сессиях](testing.md#cookies-and-sessions) руководства по тестированию.
