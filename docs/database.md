# База данных

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Драйверы](#drivers)
    - [SQLite](#sqlite)
    - [Настройка дополнительных соединений](#defining-more-connections)
    - [Точность времени](#time-precision)
    - [Параметры соединения и инициализация сессии](#typed-options-and-session-policy)
    - [Пароли с коротким сроком действия](#short-lived-passwords)
- [Выполнение запросов](#raw-queries)
    - [Выполнение запроса на выборку](#running-a-select-query)
    - [Выполнение операторов вставки, обновления и удаления](#running-insert-update-and-delete-statements)
    - [Привязка значений](#captured-bindings)
    - [Преобразование строк в структуры](#mapping-rows-to-structs)
    - [Возврат ID после вставки и получение строк целиком](#typed-and-bulk-returning-writes)
    - [Столбцы JSON](#json-collections-and-identifiers)
    - [UUID и ULID](#uuids-and-ulids)
    - [Перечисления](#enums)
    - [IP-адреса](#ip-addresses)
    - [Даты и метки времени](#dates-and-timestamps)
    - [Десятичные числа](#decimals)
    - [Пользовательские типы базы данных](#custom-database-types)
    - [Потоковая обработка результатов](#scalars-streaming-and-multiple-results)
    - [Обработка ошибок](#metadata-errors-and-escaping)
- [Транзакции](#transactions)
    - [Обработка взаимных блокировок](#retrying-concurrency-failures)
    - [Действия после commit](#after-commit-work-from-business-logic)
    - [Отслеживание исхода транзакции](#observing-a-transaction)
    - [Ручное управление транзакцией](#managing-a-transaction-yourself)
- [Работа с несколькими соединениями](#driver-neutral-connections)
    - [Временная смена соединения по умолчанию](#scoped-default-connections)
    - [Добавление соединений во время выполнения](#laziness-and-dynamic-connections)
- [Соединения для чтения и записи](#read-and-write-connections)
    - [Защита от чтения устаревших данных в следующих запросах](#preventing-stale-database-reads)
- [Отслеживание запросов](#query-diagnostics)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Почти каждое современное веб-приложение работает с базой данных. Laravel штатно поддерживает PostgreSQL, MySQL, MariaDB и SQLite. С этими базами данных можно работать напрямую на SQL через `db::query!`, через [построитель запросов](queries.md) с цепочками методов или через [модели](models.md).

Большинство запросов приложения выполняется через модели и построитель запросов. Из этого руководства вы узнаете, как настроить соединения с базой данных, работать с транзакциями и репликами для чтения и писать запросы напрямую на SQL, когда так их проще понять. Как создавать и изменять таблицы, описано в разделе [«Миграции»](migrations.md).

<a name="configuration"></a>
## Конфигурация

Настройки базы данных находятся в `src/config/database.rs`. В новых приложениях по умолчанию задано одно соединение `postgres`. Имя соединения по умолчанию задайте в `DB_CONNECTION`, а строку соединения — в `DATABASE_URL`:

```ini
DB_CONNECTION=postgres
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

Laravel выбирает драйвер по схеме URL: `postgres://`, `mysql://`, `mariadb://` или `sqlite:`. MySQL и MariaDB используют один сетевой протокол, но их синтаксис SQL местами различается. Для серверов MariaDB указывайте `mariadb://`, чтобы построитель запросов генерировал совместимый с MariaDB SQL.

<a name="drivers"></a>
### Драйверы

Каждый драйвер базы данных включается через Cargo feature у зависимости `laravel-rust`, поэтому приложение компилирует только те драйверы, которыми пользуется. В новых приложениях feature `database-postgres` включена в `Cargo.toml`. Чтобы сменить драйвер или добавить другую СУБД, измените список feature в `Cargo.toml`:

```toml
[dependencies]
laravel-rust = { version = "0.1", features = ["database-postgres", "database-sqlite"] }
```

| Feature | Базы данных |
| --- | --- |
| `database-postgres` | PostgreSQL |
| `database-mysql` | MySQL и MariaDB |
| `database-sqlite` | SQLite |

Если не включить ни одной feature драйвера, модуль `laravel::db` будет недоступен, а драйверы сессий, cache и queue, которые работают через базу данных, не смогут запуститься.

<a name="sqlite"></a>
### SQLite

SQLite хранит всю базу данных в одном файле, и запускать отдельный сервер не нужно. Это удобно для локальной разработки и небольших приложений. Чтобы использовать SQLite вместо PostgreSQL, замените `database-postgres` на `database-sqlite` в `Cargo.toml`, затем настройте файл `.env`:

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

Путь задаётся относительно корневого каталога приложения. В режиме `mode=rwc` файл создаётся при первом обращении, если родительский каталог уже существует.

Для SQLite в URL также можно задать [`journal_mode`](https://www.sqlite.org/pragma.html#pragma_journal_mode), [`synchronous`](https://www.sqlite.org/pragma.html#pragma_synchronous) и `busy_timeout` (в миллисекундах). Неуказанные параметры сохраняют значения по умолчанию. Например, в режиме `wal` чтение может продолжаться, пока другое соединение выполняет запись:

```ini
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc&journal_mode=wal&synchronous=normal
```

Чтобы открыть файл через определённую [VFS SQLite](https://www.sqlite.org/vfs.html), укажите её имя в параметре `vfs`. Можно выбрать VFS, которая входит в SQLite, например `unix-dotfile`, или ту, которую приложение регистрирует до подключения:

```ini
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc&vfs=unix-dotfile
```

<a name="defining-more-connections"></a>
### Настройка дополнительных соединений

Если приложение работает с несколькими базами данных, например использует отдельную базу для отчётов, зарегистрируйте дополнительные именованные соединения в `src/config/database.rs`. Начните с `Database::from_env(env)`, чтобы соединение по умолчанию по-прежнему читало из окружения `DB_CONNECTION`, `DATABASE_URL`, `DB_MAX_CONNECTIONS`, `DB_TIME_PRECISION` и переменные для [чтения и записи](#read-and-write-connections):

```rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::config::{self, Env};

#[config::section]
fn database(env: &Env) -> Database {
    let mut database = Database::from_env(env);

    database.add_connection(
        "reporting",
        ConnectionConfig::new(env.get::<String>("REPORTING_DATABASE_URL").unwrap_or_default())
            .max_connections(20),
    );

    database
}
```

По умолчанию пул каждого соединения вмещает до 10 открытых соединений. Если запросов много и они выполняются одновременно, размер пула для соединения по умолчанию можно увеличить через `DB_MAX_CONNECTIONS`. Следите, чтобы общее число соединений всех экземпляров приложения было ниже лимита сервера базы данных:

```ini
DB_MAX_CONNECTIONS=20
```

Для дополнительных соединений вызовите `max_connections` в цепочке методов `ConnectionConfig`, как в примере с `reporting` выше. Если получить соединение из пула за 30 секунд не удаётся, запрос завершается ошибкой. Тайм-ауты пула можно настроить методами `acquire_timeout`, `idle_timeout` или `max_lifetime` у `ConnectionConfig` (например, `.acquire_timeout(5.seconds())`).

Laravel открывает пулы соединений только при первом запросе. Поэтому недоступная база данных не мешает загрузке приложения, если ваши hook загрузки к ней не обращаются.

Как выполнять запросы через именованное соединение, описано в разделе [«Работа с несколькими соединениями»](#driver-neutral-connections).

<a name="time-precision"></a>
### Точность времени

По умолчанию каждое соединение с базой данных сохраняет метки времени, значения даты со временем и значения времени суток с точностью до микросекунд (6 цифр в дробной части секунды). Это максимальная точность PostgreSQL и MySQL. Перед отправкой значения времени в базу данных Laravel сам усекает его до точности соединения, чтобы база данных его не округляла. Столбцы для времени в [построителе схемы](schema.md#column-types) по умолчанию имеют ту же точность. Поэтому строка, записанная в момент `laravel::now()`, не получит из-за округления метку времени из будущего, и запрос записей с меткой времени не позже `laravel::now()` всегда найдёт эту строку.

Чтобы хранить время в целых секундах или задать другую точность от `0` до `6`, укажите `DB_TIME_PRECISION` в файле `.env`:

```ini
DB_TIME_PRECISION=0
```

Для дополнительных соединений вызовите `time_precision` в цепочке методов `ConnectionConfig` в `src/config/database.rs`:

```rust
database.add_connection(
    "legacy",
    ConnectionConfig::new("mysql://app@10.0.0.5/legacy").time_precision(0),
);
```

Если в миграции вы настраиваете столбец через `.precision(n)`, задайте точность не ниже точности соединения. Если точность столбца ниже, база данных округлит поступившие значения вместо усечения. Если она выше, в столбец всё равно будут поступать значения, усечённые до точности соединения.

> [!NOTE]
> Если вы меняете `DB_TIME_PRECISION` в приложении, где уже выполнялись миграции, напишите новую миграцию, чтобы обновить существующие столбцы для времени через `.precision(n).change()`.

<a name="typed-options-and-session-policy"></a>
### Параметры соединения и инициализация сессии

Настраивайте TLS, тайм-ауты и параметры конкретного драйвера через параметры строки запроса в URL (например, `sslmode=require` для PostgreSQL, `ssl-mode=REQUIRED` для MySQL или `journal_mode=wal` и `busy_timeout=5000` для SQLite). Если нужно выполнять SQL-операторы каждый раз, когда пул открывает новое физическое соединение, вызовите `initialize` в `src/config/database.rs`:

```rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::config::{self, Env};

#[config::section]
fn database(env: &Env) -> Database {
    let mut database = Database::from_env(env);

    let postgres = ConnectionConfig::new(env.require::<String>("DATABASE_URL"))
        .initialize("SET search_path TO app, public");

    database.add_connection("postgres", postgres);

    database
}
```

Если при замене соединения по умолчанию в коде стандартные значения не подходят, задайте нужные значения для `max_connections`, `time_precision` и других полей в `ConnectionConfig`.

В PostgreSQL сохраняется значение `plan_cache_mode` по умолчанию (`auto`). При первых пяти выполнениях подготовленного оператора PostgreSQL использует индивидуальные планы, а затем переходит на общий план, если считает, что тот обходится не дороже. Эта настройка подходит большинству приложений. Если после нескольких выполнений запрос начинает работать медленнее и в нём задействован столбец с сильно неравномерным распределением значений, частичный индекс или условие `LIKE` с префиксом, можно принудительно включить индивидуальные планы для конкретного соединения через `initialize("SET plan_cache_mode = 'force_custom_plan'")`. Если вы подключаетесь через PgBouncer или другой диспетчер пула соединений в режиме транзакций, добавьте `statement_cache_capacity=0` в URL соединения (или вызовите `.statement_cache_capacity(0)` у `PostgresOptions`), чтобы Laravel использовал безымянные операторы.

<a name="short-lived-passwords"></a>
### Пароли с коротким сроком действия

Для входа в некоторые базы данных используется пароль с ограниченным сроком действия. Это может быть [token аутентификации IAM](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html) для Amazon RDS или Aurora, который действует 15 минут, или пароль, который обновляет менеджер секретов. Оставьте `DATABASE_URL` без пароля и задайте для соединения `password_provider`. При каждом открытии физического соединения пул вызывает провайдер и передаёт ему хост, порт и имя пользователя для этого соединения. Для входа пул использует пароль, который вернул провайдер:

```rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::config::{self, Env};

#[config::section]
fn database(env: &Env) -> Database {
    let mut database = Database::from_env(env);

    let postgres = ConnectionConfig::new(env.require::<String>("DATABASE_URL"))
        .password_provider(|request| async move {
            // Retrieve the password from AWS RDS IAM auth, a secrets manager, etc...
            let password = fetch_password(
                &request.host,
                request.port,
                &request.username,
            )
            .await?;

            Ok(password)
        });

    database.add_connection("postgres", postgres).apply_env(env);

    database
}
```

Провайдер вызывается только при открытии соединения, поэтому уже открытое соединение продолжает работать и после истечения срока действия пароля. Пул по-прежнему заменяет соединения по истечении `max_lifetime` (по умолчанию 30 минут) и при каждой замене запрашивает новый пароль. Время работы провайдера входит в `acquire_timeout`. Если провайдер возвращает ошибку, операция получения соединения завершается той же ошибкой. Для каждого хоста чтения или записи провайдер получает отдельный запрос, поэтому token, подписанный для одного хоста, не используется для другого. При создании и загрузке дампа схемы пароль от провайдера также передаётся утилитам `pg_dump`, `psql`, `mysqldump` и `mysql`. У соединений SQLite нет пароля, и для них нельзя задать провайдер.

Для аутентификации IAM в RDS и Aurora подписывайте каждый token внутри провайдера (например, с помощью `aws-sdk-rds`), оставьте `DATABASE_URL` без пароля и сделайте TLS обязательным:

```ini
DATABASE_URL=postgres://app@my-db.abc123.us-east-1.rds.amazonaws.com/app?sslmode=verify-full&sslrootcert=/etc/ssl/rds-global-bundle.pem
```

Для аутентификации IAM в MySQL или Aurora MySQL добавьте в URL соединения `enable_cleartext_plugin=true` вместе с режимом TLS, который шифрует соединение (`ssl-mode=require`, `verify-ca` или `verify-full`), либо вызовите `.enable_cleartext_plugin(true)` у `MySqlOptions`:

```ini
DATABASE_URL=mysql://app@my-db.abc123.us-east-1.rds.amazonaws.com/app?ssl-mode=verify-full&ssl-ca=/etc/ssl/rds-global-bundle.pem&enable_cleartext_plugin=true
```

<a name="raw-queries"></a>
## Выполнение запросов

После настройки соединения выполняйте запросы через макрос `db::query!`. Пишите SQL как обычно, а переменные Rust заключайте в фигурные скобки. Макрос привязывает каждую переменную как параметр запроса, поэтому через неё нельзя внедрить SQL-код. Этот обработчик ищет пользователя по ID из URL и возвращает ответ с кодом `404`, если такого пользователя нет:

```rust
use laravel::db;
use laravel::prelude::*;

pub async fn show(Params(id): Params<i64>) -> laravel::Result<String> {
    let user = db::query!("SELECT id, name FROM users WHERE id = {id}")
        .select_one()
        .await?
        .or_abort(404)?;

    let name: String = user.try_get("name")?;

    Ok(name)
}
```

Макрос выполняет запрос через соединение по умолчанию. При компиляции он не сверяет SQL со схемой базы данных, поэтому опечатка в имени столбца приведёт к ошибке только при выполнении запроса.

<a name="running-a-select-query"></a>
### Выполнение запроса на выборку

`select` возвращает все подходящие строки, а `select_one` — первую, если она есть. Читайте значения столбцов через `try_get` по имени или позиции с отсчётом от нуля:

```rust
use laravel::db;

let active = true;

let users = db::query!("SELECT id, name FROM users WHERE active = {active}")
    .select()
    .await?;

for user in users {
    let name: String = user.try_get("name")?;
}
```

Чаще всего строки удобно получить в виде структур, как показано в разделе [«Преобразование строк в структуры»](#mapping-rows-to-structs). Если запрос даёт одно значение (например, число строк), `scalar` возвращает само значение. Если строк нет, он вернёт `None`:

```rust
let count = db::query!("SELECT COUNT(*) FROM users").scalar::<i64>().await?.unwrap_or(0);
```

Если хранимая процедура возвращает несколько наборов результатов, получите их по порядку через `select_result_sets` и прочитайте поле `rows` каждого набора:

```rust
let account_id = 42;

let sets = db::query!("CALL account_summary({account_id})")
    .select_result_sets()
    .await?;

for row in &sets[0].rows {
    let balance: i64 = row.try_get("balance")?;
}

for row in &sets[1].rows {
    let invoice_id: i64 = row.try_get("id")?;
}
```

<a name="running-insert-update-and-delete-statements"></a>
### Выполнение операторов вставки, обновления и удаления

Выполняйте операторы записи в базу данных методами `insert`, `update` и `delete`. Методы `update` и `delete` возвращают число строк, затронутых запросом:

```rust
use laravel::db;

let (name, email) = ("Taylor", "taylor@example.com");

db::query!("INSERT INTO users (name, email) VALUES ({name}, {email})")
    .insert()
    .await?;

let updated = db::query!("UPDATE users SET votes = 100 WHERE name = {name}")
    .update()
    .await?;

let deleted = db::query!("DELETE FROM users WHERE votes < 10").delete().await?;
```

Как получить ID новой строки, описано в разделе [«Возврат ID после вставки и получение строк целиком»](#typed-and-bulk-returning-writes). Если оператор не возвращает результата (как `DROP TABLE`), используйте `statement`:

```rust
db::query!("DROP TABLE users").statement().await?;
```

Чтобы выполнить несколько операторов, разделённых точкой с запятой, используйте `unprepared`. Этот метод отправляет SQL как есть, без подготовки запроса, поэтому он не может привязать значения и вернёт ошибку, если в запросе есть захваченные переменные:

```rust
db::query!(
    "CREATE TABLE audit_logs (id INTEGER PRIMARY KEY, message TEXT);
     CREATE INDEX audit_logs_message_index ON audit_logs (message);"
)
.unprepared()
.await?;
```

<a name="captured-bindings"></a>
### Привязка значений

В выражении захвата можно указать переменную или поле (`{email}`, `{user.id}` или `{form.address.city}`). Макрос заимствует каждое такое значение, поэтому переменными можно пользоваться и после вызова. Макрос принимает только имена переменных и поля, поэтому результат любого другого выражения (например, вызова метода) сначала сохраните в переменную.

Чтобы проверить вхождение в список, разверните `Vec`, массив или срез с помощью `{...name}`. Каждому элементу будет соответствовать отдельный параметр:

```rust
use laravel::db;

let roles = vec!["admin", "editor"];

let users = db::query!("SELECT * FROM users WHERE role IN ({...roles})")
    .select()
    .await?;
```

Если список пуст, возвращается ошибка, а запрос не выполняется. Проверяйте список заранее, если он получен из входных данных. Не используйте захват внутри кавычек и комментариев SQL. Чтобы записать фигурную скобку как обычный символ, используйте `{{` или `}}`.

> [!NOTE]
> При привязке строк, значений `Ulid`, JSON и `Vector` SQL-тип определяет сама PostgreSQL. Поэтому встроенные перечисления PostgreSQL, `citext` и индексы по `char(n)` работают без приведения типов. Если в SQL-выражении нет столбца или оператора, по которому PostgreSQL может определить тип (например, в `concat('%', {search}, '%')` или `({status} IS NULL OR status = {status})`), явно приведите параметр к нужному типу в SQL:
>
> ```rust
> let search = "taylor";
>
> let users = db::query!(
>     "SELECT * FROM users WHERE name ILIKE concat('%', {search}::text, '%')"
> )
> .select()
> .await?;
> ```

<a name="bulk-row-expansion"></a>
#### Вставка нескольких строк

Чтобы вставить коллекцию одним оператором, разверните её с помощью `{...users(name, email)}`. Для каждого элемента получится одна строка в круглых скобках, а перечисленные поля будут привязаны как параметры:

```rust
use laravel::db;

struct NewUser {
    name: String,
    email: String,
}

let users = vec![
    NewUser { name: "Taylor".into(), email: "taylor@example.com".into() },
    NewUser { name: "Jess".into(), email: "jess@example.com".into() },
];

let inserted = db::query!("INSERT INTO users (name, email) VALUES {...users(name, email)}")
    .insert()
    .await?;

let count = inserted.rows_affected();
```

Указывайте выражение для разворачивания сразу после `VALUES`, без дополнительных круглых скобок. Каждое поле становится отдельным параметром. PostgreSQL и MySQL допускают 65 535 параметров в одном запросе, а SQLite — 32 766. Если коллекция превышает этот предел, вставляйте её частями.

<a name="mapping-rows-to-structs"></a>
### Преобразование строк в структуры

Чтобы преобразовать строки в собственные структуры, добавьте derive `db::FromRow` и вызовите `select_as` или `select_one_as`. Поля сопоставляются со столбцами по имени. Чтобы сопоставить поле со столбцом с другим именем, используйте `#[db(rename = "...")]`:

```rust
use laravel::db;

#[derive(Debug, db::FromRow)]
struct Subscriber {
    id: i64,
    #[db(rename = "email_address")]
    email: String,
    nickname: Option<String>,
}

let id = 42;

let subscriber: Option<Subscriber> =
    db::query!("SELECT id, email_address, nickname FROM subscribers WHERE id = {id}")
        .select_one_as()
        .await?;

let subscribers = db::query!("SELECT id, email_address, nickname FROM subscribers")
    .select_as::<Subscriber>()
    .await?;
```

Лишние столбцы при преобразовании игнорируются. Если нужного столбца нет или значение SQL NULL попадает в поле с типом, отличным от `Option`, возвращается ошибка. Чтобы прочитать один столбец из каждой строки, преобразуйте каждую строку в тип этого столбца:

```rust
let ids = db::query!("SELECT id FROM users WHERE active").select_as::<i64>().await?;
```

Атрибут `#[db(json)]` декодирует значение столбца JSON в поле любого типа, который реализует `Deserialize`. В поле типа `Option` и SQL NULL, и JSON `null` читаются как `None`:

```rust
#[derive(db::FromRow)]
struct User {
    id: i64,
    #[db(json)]
    roles: Vec<String>,
    #[db(json)]
    preferences: Option<serde_json::Value>,
}
```

Чтобы преобразовать значение столбца в структуру-обёртку с одним полем, добавьте derive `Newtype`, который импортируется из [прелюдии](prelude.md). Такая структура привязывается и декодируется так же, как значение внутри неё. Поэтому её можно использовать как тип поля структуры с derive `FromRow` и как тип столбца [модели](models.md):

```rust
use laravel::db;
use laravel::prelude::*;

#[derive(Debug, Newtype)]
struct Email(String);

#[derive(Debug, db::FromRow)]
struct Subscriber {
    id: i64,
    email: Email,
}
```

Для собственных преобразований, например чтобы прочитать имя часового пояса IANA из текстового столбца и преобразовать его в `TimeZone`, реализуйте `db::Decode`. Аргумент `index` — позиция столбца в строке с отсчётом от нуля. Передайте её в `row.try_get`, чтобы прочитать исходное значение из базы данных:

```rust
use laravel::db::{Decode, Row};
use laravel::time::tz::TimeZone;

struct UserTimeZone(TimeZone);

impl Decode for UserTimeZone {
    fn decode(row: &Row, index: usize) -> laravel::Result<Self> {
        let name: String = row.try_get(index)?;

        Ok(Self(TimeZone::get(&name)?))
    }
}
```

<a name="typed-and-bulk-returning-writes"></a>
### Возврат ID после вставки и получение строк целиком

Чтобы получить ID только что вставленной строки, вызовите `insert_returning_id`. В PostgreSQL и SQLite добавьте конструкцию `RETURNING id`. В MySQL и MariaDB опустите её, и Laravel автоматически получит автоинкрементный ID:

```rust
use laravel::db;

let name = "Taylor";

let id: Option<i64> = db::query!("INSERT INTO users (name) VALUES ({name}) RETURNING id")
    .insert_returning_id()
    .await?;
```

Чтобы получить строки целиком после операции записи, добавьте конструкцию `RETURNING` и вызовите один из методов, возвращающих строки. Методы с суффиксом `_as` преобразуют строки с помощью `db::FromRow`:

```rust
#[derive(db::FromRow)]
struct User {
    id: i64,
    name: String,
}

let (id, name) = (42, "Taylor Otwell");

let user = db::query!("UPDATE users SET name = {name} WHERE id = {id} RETURNING id, name")
    .update_returning_as::<User>()
    .await?;
```

| Оператор | Первая строка как `Option<T>` | Все строки как `Vec<T>` |
| --- | --- | --- |
| `INSERT` | `insert_returning_as` | `insert_returning_all_as` |
| `UPDATE` | `update_returning_as` | `update_returning_all_as` |
| `DELETE` | `delete_returning_as` | `delete_returning_all_as` |

У каждого метода есть вариант без преобразования строк в структуры и без суффикса `_as` (`insert_returning` или `update_returning_all`). Такие методы возвращают значения `Row`, которые можно читать через `try_get`:

```rust
if let Some(row) = db::query!(
    "UPDATE users SET name = {name} WHERE id = {id} RETURNING id, name"
)
.update_returning()
.await?
{
    let updated_name: String = row.try_get("name")?;
}
```

PostgreSQL и SQLite поддерживают `RETURNING` в операторах `INSERT`, `UPDATE` и `DELETE`, а MariaDB — в `INSERT` и `DELETE`. MySQL не поддерживает `RETURNING`.

<a name="json-collections-and-identifiers"></a>
### Столбцы JSON

Чтобы хранить значения собственного типа Rust в виде JSON, укажите в derive `db::Json` вместе с trait Serde. В запросах привязывайте такое значение как обычный параметр. Прочитать его можно через `try_get` или как поле структуры с derive `FromRow`:

```rust
use laravel::db;
use laravel::prelude::*;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, db::Json)]
struct Preferences {
    theme: String,
    notifications: bool,
}

let id = 42;
let preferences = Preferences { theme: "dark".into(), notifications: true };

db::query!("UPDATE users SET preferences = {preferences} WHERE id = {id}")
    .update()
    .await?;

let row = db::query!("SELECT preferences FROM users WHERE id = {id}")
    .select_one()
    .await?
    .or_abort(404)?;

let preferences: Preferences = row.try_get("preferences")?;
```

Коллекция типа `Vec` или другого типа, захваченная как `{roles}`, привязывается как одно значение JSON. Конструкция `{...roles}` разворачивает коллекцию так, что на каждый элемент приходится отдельный параметр. PostgreSQL и MySQL хранят JSON в столбцах встроенного типа JSON, а SQLite — как текст.

<a name="uuids-and-ulids"></a>
### UUID и ULID

Для UUID и ULID используйте `laravel::str::Uuid` и `laravel::str::Ulid`. В PostgreSQL `Uuid` привязывается как значение встроенного типа UUID, а в других базах данных — как текст. `Ulid` всегда привязывается как текст:

```rust
use laravel::db;
use laravel::str::{self, Ulid, Uuid};

let id: Uuid = str::uuid();
let trace_id: Ulid = str::ulid();

db::query!("INSERT INTO logins (id, trace_id) VALUES ({id}, {trace_id})")
    .insert()
    .await?;
```

<a name="enums"></a>
### Перечисления

Чтобы хранить перечисление без полей в виде текста, укажите в derive `Enum`, который импортируется из [прелюдии](prelude.md). Этот derive использует те же имена вариантов, что и Serde, поэтому сохраняемые строки определяются атрибутами `#[serde(rename_all)]` и `#[serde(rename)]`:

```rust
use laravel::db;
use laravel::prelude::*;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Enum)]
#[serde(rename_all = "snake_case")]
enum Status {
    PendingReview,
    Active,
}

let id = 42;
let status = Status::PendingReview;

db::query!("UPDATE posts SET status = {status} WHERE id = {id}")
    .update()
    .await?;
```

В этом примере сохраняется строка `pending_review`. Если прочитанная строка не соответствует ни одному варианту, возникнет ошибка. Если варианты перечисления содержат данные, укажите в derive `db::Json` и храните значения в столбце JSON (`table.json("payment_method")` или `table.jsonb("payment_method")`):

```rust
use laravel::db;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, db::Json)]
enum PaymentMethod {
    Card { last4: String },
    BankTransfer,
}

let id = 42;
let method = PaymentMethod::Card { last4: "4242".into() };

db::query!("UPDATE orders SET payment_method = {method} WHERE id = {id}")
    .update()
    .await?;
```

<a name="ip-addresses"></a>
### IP-адреса

Используйте `std::net::IpAddr` (или `Ipv4Addr` и `Ipv6Addr`), чтобы читать и записывать значения столбцов `ip_address`. Это работает и со встроенным типом PostgreSQL `inet`, и при хранении адресов в виде текста:

```rust
use std::net::IpAddr;

use laravel::db;

let ip_address: IpAddr = "203.0.113.7".parse()?;

db::query!("INSERT INTO logins (ip_address) VALUES ({ip_address})")
    .insert()
    .await?;
```

<a name="dates-and-timestamps"></a>
### Даты и метки времени

Для дат и времени используются типы из [`laravel::time`](time.md):

```rust
use laravel::db;
use laravel::prelude::*;
use laravel::time::Timestamp;
use laravel::time::civil::Date;

let id = 42;
let ships_on: Date = "2026-11-20".parse()?;
let paid_at = laravel::now().timestamp();

db::query!("UPDATE orders SET ships_on = {ships_on}, paid_at = {paid_at} WHERE id = {id}")
    .update()
    .await?;

let order = db::query!("SELECT ships_on, paid_at FROM orders WHERE id = {id}")
    .select_one()
    .await?
    .or_abort(404)?;

let paid_at: Option<Timestamp> = order.try_get("paid_at")?;
```

| Тип Rust | Что хранит | PostgreSQL | MySQL | SQLite |
| --- | --- | --- | --- | --- |
| `time::civil::Date` | Календарная дата | `DATE` | `DATE` | Текст |
| `time::civil::Time` | Время суток | `TIME` | `TIME` | Текст |
| `time::civil::DateTime` | Дата и время без часового пояса | `TIMESTAMP` | `DATETIME` | Текст |
| `time::Timestamp` | Момент времени | `TIMESTAMPTZ` или `TIMESTAMP` | `TIMESTAMP` или `DATETIME` | Текст |

Laravel хранит время в UTC. Поэтому в поле типа `Timestamp` можно прочитать значения из столбцов, которые построитель схемы создаёт через `timestamps()`, в любой базе данных, даже если у некоторых из этих столбцов нет часового пояса.

<a name="decimals"></a>
### Десятичные числа

Для точных десятичных значений, например цен или остатков на счетах, используйте `laravel::numeric::Decimal` вместо чисел с плавающей точкой:

```rust
use laravel::db;
use laravel::numeric::Decimal;
use laravel::prelude::*;

let id = 42;
let subtotal: Decimal = "149.99".parse()?;
let tax: Decimal = "12.37".parse()?;
let total = (&subtotal + &tax).round(2);

db::query!("UPDATE orders SET total = {total} WHERE id = {id}")
    .update()
    .await?;

let order = db::query!("SELECT total FROM orders WHERE id = {id}")
    .select_one()
    .await?
    .or_abort(404)?;

let total: Decimal = order.try_get("total")?;
```

Тип `Decimal` поддерживает обычные арифметические операции (`+`, `-`, `*`, `/`), сравнения и helper для округления, например `.round(2)` и `.with_scale(2)`. Если операнды понадобятся позже, заимствуйте их, как в `&subtotal + &tax`.

Типу `Decimal` соответствует `NUMERIC` в PostgreSQL, `DECIMAL` в MySQL и `NUMERIC` или текст в SQLite. Чтобы сохранить все цифры, создавайте десятичные значения из строк, а не из чисел с плавающей точкой. В SQLite нет собственного типа для точных десятичных чисел, а дробные значения `NUMERIC` хранятся как числа с плавающей точкой с точностью примерно до 15 значащих цифр. Если нужна более высокая точность, храните десятичные числа в текстовом столбце SQLite.

<a name="custom-database-types"></a>
### Пользовательские типы базы данных

В базе данных могут быть типы столбцов, для которых Laravel не предоставляет соответствующих типов Rust. Такие типы встречаются, в частности, в расширениях PostgreSQL. Расширение PostgreSQL `ltree` хранит положение категории в дереве в виде пути, например `books.science`, и позволяет одним условием найти все категории ниже `books`. Чтобы использовать такой столбец в запросах и моделях, определите для него тип Rust.

Сначала создайте столбец в миграции. Метод `raw_column` принимает тип столбца в том виде, в каком он записывается в SQL:

```rust
tx.query("CREATE EXTENSION IF NOT EXISTS ltree").statement().await?;

tx.schema()
    .create("categories", |table| {
        table.id();
        table.string("name");
        table.raw_column("path", "ltree").unique();
    })
    .await?;
```

Затем определите тип Rust и реализуйте `db::Decode`, чтобы читать значения этого типа. Метод `row.raw` возвращает байты столбца в `bytes` и имя его типа в `type_name`. По имени можно проверить тип столбца и вернуть ошибку при несовпадении. PostgreSQL передаёт значения каждого типа в своём двоичном формате. Значение `ltree` начинается с номера версии (всегда `1`), за которым следует текст пути:

```rust
use laravel::db::{Decode, Row, Value};
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, Deserialize, PartialEq, Serialize)]
pub struct CategoryPath(pub String);

impl Decode for CategoryPath {
    fn decode(row: &Row, index: usize) -> laravel::Result<Self> {
        let column = row.raw(index)?;

        match (column.type_name, column.bytes) {
            ("ltree", [1, path @ ..]) => {
                Ok(Self(std::str::from_utf8(path)?.to_owned()))
            }
            (name, _) => Err(laravel::Error::msg(format!(
                "can't read `{name}` as a category path"
            ))),
        }
    }
}
```

Наконец, реализуйте преобразование своего типа в `db::Value`, чтобы сохранять значения этого типа и использовать их в условиях. PostgreSQL сам преобразует текст в тип столбца, поэтому возвращайте текстовое представление значения в том виде, в каком записали бы его в SQL:

```rust
impl From<&CategoryPath> for Value<'_> {
    fn from(path: &CategoryPath) -> Self {
        path.0.clone().into()
    }
}

impl From<CategoryPath> for Value<'_> {
    fn from(path: CategoryPath) -> Self {
        path.0.into()
    }
}
```

Теперь `CategoryPath` можно использовать как тип поля [модели](models.md) или структуры с derive `db::FromRow`:

```rust
#[model]
pub struct Category {
    pub id: i64,
    pub name: String,
    pub path: CategoryPath,
}

let science = CategoryPath("books.science".into());

let category = Category::first_where(Category::path.eq(science)).await?;
```

Если столбец допускает NULL, реализуйте также `db::Nullable`, чтобы сохранять `Option<CategoryPath>`:

```rust
use laravel::db::Nullable;

impl Nullable for CategoryPath {
    fn null() -> Value<'static> {
        Value::Text(None)
    }
}
```

<a name="scalars-streaming-and-multiple-results"></a>
### Потоковая обработка результатов

Метод `select` загружает в память сразу все подходящие строки, поэтому при обработке большой таблицы (например, полного списка подписчиков) памяти может не хватить. Чтобы обрабатывать строки по одной, вызовите `each` с асинхронным замыканием. Перебор остановится сразу при первой ошибке:

```rust
use laravel::db;

db::query!("SELECT email FROM subscribers").each(async |row| {
    let email: String = row.try_get("email")?;

    // Send the newsletter...

    Ok(())
}).await?;
```

Метод `each` удерживает соединение из пула до конца работы, поэтому не выполняйте в замыкании долгие операции. Замыкание не может изменять внешние переменные. Если нужно собрать строки, вести подсчёт по ходу обработки или остановиться досрочно, используйте `cursor`, который возвращает поток строк:

```rust
use laravel::db;
use laravel::stream::TryStreamExt;

let mut cursor = db::query!("SELECT id, email FROM subscribers ORDER BY id").cursor();
let mut sent = 0;

while let Some(row) = cursor.try_next().await? {
    let email: String = row.try_get("email")?;

    // Send the newsletter...

    sent += 1;
}
```

Чтобы преобразовать каждую строку из потока сразу в структуру с derive `db::FromRow`, используйте `cursor_as`:

```rust
use laravel::db;
use laravel::stream::TryStreamExt;

#[derive(db::FromRow)]
struct Subscriber {
    id: i64,
    email: String,
}

let mut cursor = db::query!("SELECT id, email FROM subscribers ORDER BY id")
    .cursor_as::<Subscriber>();

while let Some(subscriber) = cursor.try_next().await? {
    tracing::info!(id = subscriber.id, email = %subscriber.email, "Processing subscriber");
}
```

<a name="metadata-errors-and-escaping"></a>
### Обработка ошибок

При сбое запроса возвращается стандартная ошибка `laravel::Error`. Если пробросить её из обработчика через `?`, приложение вернёт ответ с кодом `500`. В каждом сообщении об ошибке есть ошибка базы данных, имя соединения, драйвер и SQL-запрос (например, `no such table: subscribers (Connection: primary, Driver: SQLite, SQL: INSERT INTO subscribers (email) VALUES (?))`). Привязанные значения в сообщение не попадают, а ошибка сохраняет место вызова, где был построен запрос. Чтобы отдельно обработать нарушение ограничения (например, попытку записать уже существующий адрес электронной почты), проверьте ошибку с помощью `db::is_unique_violation`:

```rust
use laravel::db;
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct Subscribe {
    #[validate(required, email)]
    email: String,
}

pub async fn subscribe(
    Valid(Subscribe { email }): Valid<Subscribe>,
) -> laravel::Result<Redirect> {
    match db::query!("INSERT INTO subscribers (email) VALUES ({email})").insert().await {
        Ok(_) => {}
        Err(error) if db::is_unique_violation(&error) => {
            // Already subscribed...
        }
        Err(error) => return Err(error),
    }

    Ok(Redirect::back())
}
```

В Laravel доступны helper для распознавания распространённых ошибок PostgreSQL, MySQL, MariaDB и SQLite:

| Helper | Что распознаёт |
| --- | --- |
| `db::is_unique_violation(&error)` | Нарушение ограничения уникальности или ограничения первичного ключа |
| `db::is_foreign_key_violation(&error)` | Нарушение ограничения внешнего ключа |
| `db::is_check_violation(&error)` | Нарушение ограничения `CHECK` |
| `db::is_lost_connection(&error)` | Разрыв соединения, перезапуск сервера или переход прежней основной базы в режим только для чтения после аварийного переключения |

Если во время выполнения запроса Laravel теряет соединение, он подключается заново и повторяет запрос один раз. Это относится к запросам на чтение и запись, за исключением курсоров и запросов внутри транзакции.

Если база данных выполнила commit операции записи до разрыва соединения, повтор запроса может привести к тому, что операция выполнится дважды. Например, чтобы избежать дублирования заказов, присвойте каждому заказу уникальный идентификатор и задайте для этого поля уникальный индекс.

<a name="transactions"></a>
## Транзакции

При переводе денег между двумя счетами нужно либо применить оба обновления, либо отменить оба. Чтобы выполнить асинхронное замыкание в транзакции на соединении по умолчанию, используйте `db::transaction`. Если замыкание возвращает `Ok`, Laravel автоматически выполняет commit транзакции, а при ошибке откатывает её:

```rust
use laravel::db;

let (from, to, amount) = (1_i64, 2_i64, 25_i64);

db::transaction(async |tx| {
    db::query!(tx, "UPDATE accounts SET balance = balance - {amount} WHERE id = {from}")
        .update()
        .await?;

    db::query!(tx, "UPDATE accounts SET balance = balance + {amount} WHERE id = {to}")
        .update()
        .await?;

    Ok(())
})
.await?;
```

Замыкание может заимствовать ваши переменные и вернуть значение. Функция `db::transaction` вернёт это значение после commit транзакции:

```rust
let order_id: i64 = db::transaction(async |tx| {
    let order_id = db::query!(
        tx,
        "INSERT INTO orders (user_id, total) VALUES ({user_id}, {total}) RETURNING id"
    )
        .insert_returning_id()
        .await?
        .expect("inserted order ID");

    db::query!(tx, "INSERT INTO order_items (order_id, sku) VALUES ({order_id}, {sku})")
        .insert()
        .await?;

    Ok(order_id)
})
.await?;
```

Чтобы выполнить транзакцию на другом соединении, вызовите для него `transaction`: `db::connection("reporting")?.transaction(async |tx| { .. })`.

Внутри замыкания все запросы через соединение транзакции выполняются в той же транзакции, даже если они идут в обход `tx`. Helper может вызвать обычный `db::query!` или выполнить запрос через модель и всё равно увидит строки, которые ещё не прошли commit, а при откате его операции записи отменятся вместе с вашими. В активной транзакции также участвуют хранилища сессий, cache и queue на базе данных, [правила валидации](validation.md#database-records) `unique` и `exists` и listener, завершения которых вы дожидаетесь.

Вызов `db::transaction` внутри замыкания другой транзакции создаёт точку сохранения. Если внутреннее замыкание завершается ошибкой, откатываются только его операции записи, а внешняя транзакция продолжается. Функция может обернуть свои операции записи в `db::transaction` и будет работать одинаково и внутри вашей транзакции, и вне её.

Чтобы проверить, открыта ли транзакция на соединении по умолчанию, вызовите `db::in_transaction()`. Чтобы проверить другое соединение, вызовите у него `in_transaction()`.

Некоторые запросы внутри транзакции ведут себя иначе:

- Запрос из задачи, запущенной через `task::spawn`, завершается ошибкой, потому что задача может продолжить работу после завершения транзакции. Вместо этого дождитесь выполнения работы внутри транзакции или запустите задачу после commit.
- Чтобы запись в журнале аудита сохранилась даже при откате транзакции, добавьте её через `db::default_connection()?.outside_transaction()`. В SQLite добавляйте запись до начала транзакции или после её завершения. На соединении SQLite, открытом для записи, Laravel захватывает блокировку на запись, как только начинается транзакция.
- В MySQL и SQLite запрос внутри замыкания `each` завершается ошибкой, потому что курсор удерживает соединение транзакции. Сначала прочитайте строки через `select`.
- MySQL выполняет commit транзакции при выполнении оператора, который изменяет таблицу (например, `CREATE TABLE`). Поэтому меняйте схему вне транзакций.

<a name="retrying-concurrency-failures"></a>
### Обработка взаимных блокировок

Когда много транзакций выполняется одновременно, две из них могут заблокировать друг друга, и база данных прервёт одну из них. Метод `transaction_with_attempts` автоматически повторяет вызов замыкания при взаимной блокировке или тайм-ауте ожидания блокировки в MySQL или SQLite. Общее число попыток ограничено заданным значением:

```rust
use laravel::db;

let id = 42_i64;

db::transaction_with_attempts(3, async |tx| {
    db::query!(tx, "UPDATE accounts SET balance = balance + 1 WHERE id = {id}")
        .update()
        .await?;

    Ok(())
})
.await?;
```

Для каждой попытки создаётся новая копия замыкания, поэтому оно должно реализовывать `Clone`. Замыкание может заимствовать ваши переменные, но не может их менять. При других ошибках (например, при нарушении ограничения) повторной попытки не будет. Вынесите из замыкания побочные эффекты, которые нельзя допустить дважды, в том числе отправку письма. Зарегистрируйте их как [действия после commit](#after-commit-work-from-business-logic).

<a name="after-commit-work-from-business-logic"></a>
### Действия после commit

Некоторые действия нужно выполнять только после того, как связанные с ними данные прошли commit, например отправлять подтверждение заказа. Функция `db::after_commit` регистрирует такое действие из любого места внутри транзакции, поэтому передавать саму транзакцию не нужно. Следующая функция сохраняет заказ и после commit пишет о нём в log:

```rust
use laravel::db;

pub async fn place_order(user_id: i64, total: i64) -> laravel::Result<()> {
    db::query!("INSERT INTO orders (user_id, total) VALUES ({user_id}, {total})")
        .insert()
        .await?;

    db::after_commit(async move || {
        tracing::info!(user_id, "Order placed");

        Ok(())
    })
    .await
}

db::transaction(async |_| place_order(1, 4_999).await).await?;
```

Если активной транзакции нет, callback выполняется сразу. Если транзакция откатывается, Laravel отбрасывает callback. Callback, зарегистрированный внутри вложенной точки сохранения, ждёт commit самой внешней транзакции.

Callback выполняется после освобождения соединения, поэтому из него можно читать данные, которые уже прошли commit. Замыкание должно владеть захваченными значениями, поэтому в примере используется `async move`. Если callback завершается ошибкой, `db::transaction` возвращает `AfterCommitError`, а данные, которые прошли commit, остаются в базе.

Callback, которые должны выполниться после commit, хранятся в памяти. Если процесс остановится до их выполнения, они потеряются. Чтобы действие пережило остановку процесса, [отправьте job в queue](queues.md). Job, отправленные внутри транзакции, автоматически ждут её commit. То же касается [событий](events.md#database-transactions). Исключение составляют listener, помеченные `at_dispatch`.

<a name="observing-a-transaction"></a>
### Отслеживание исхода транзакции

Иногда нужно узнать, выполнила ли транзакция commit или откатилась, например для сбора метрик или записи в журнал аудита. Вызовите `db::observe_transaction()` внутри транзакции, чтобы получить `TransactionObserver`. Дождаться результата можно в [фоновой задаче](tasks.md#managed-background-work):

```rust
use laravel::db::{self, TransactionOutcome};
use laravel::task;

pub fn track_order_outcome(order_id: i64) -> laravel::Result<()> {
    let Some(observer) = db::observe_transaction() else {
        return Ok(());
    };

    task::background(async move {
        match observer.wait().await {
            TransactionOutcome::Committed => {
                tracing::info!(order_id, "Order committed");
            }
            TransactionOutcome::RolledBack => {
                tracing::warn!(order_id, "Order rolled back");
            }
            TransactionOutcome::Unknown => {
                tracing::warn!(order_id, "Order outcome unknown");
            }
        }

        Ok(())
    })
}
```

`db::observe_transaction()` возвращает `None` вне транзакции. Если вы [управляете транзакцией вручную](#managing-a-transaction-yourself), вызовите `transaction.observe()` напрямую.

`observer.wait().await` возвращает результат, когда транзакция завершается и её соединение возвращается в пул. Вы получите `Committed`, если самая внешняя транзакция выполнила commit, `RolledBack`, если она откатилась или была уничтожена, и `Unknown`, если соединение разорвалось до ответа базы данных. Не вызывайте `observer.wait().await` внутри отслеживаемой транзакции. Пока выполняется её замыкание, транзакция остаётся открытой.

Чтобы без ожидания проверить, завершилась ли транзакция, вызовите `observer.outcome()`:

```rust
if let Some(outcome) = observer.outcome() {
    // The transaction has already finished...
}
```

<a name="managing-a-transaction-yourself"></a>
### Ручное управление транзакцией

Для большинства задач подходит `db::transaction`, который сам выполняет commit транзакции или откатывает её. Если нужно самим решать, когда выполнять commit или откат транзакции, вызовите `db::begin` или метод `begin` у соединения. Вызов `begin` у транзакции создаёт точку сохранения:

```rust
use laravel::db;

let mut transaction = db::begin().await?;

db::query!(transaction, "INSERT INTO notes (body) VALUES ('Keep this note')")
    .insert()
    .await?;

let mut savepoint = transaction.begin().await?;

db::query!(savepoint, "INSERT INTO notes (body) VALUES ('Discard this note')")
    .insert()
    .await?;

savepoint.rollback().await?;

transaction.commit().await?;
```

Если уничтожить транзакцию до commit, она откатится. Запросы, которые выполняются в обход транзакции, и `db::after_commit` присоединяются к ней только внутри `transaction.scope(async |tx| { .. })`.

<a name="driver-neutral-connections"></a>
## Работа с несколькими соединениями

Макрос `db::query!` выполняет запросы через соединение по умолчанию. Чтобы выполнить запрос через другое соединение, найдите его по имени с помощью `db::connection` и передайте перед текстом SQL:

```rust
use laravel::db;

let reporting = db::connection("reporting")?;
let month = "2026-10";

let totals = db::query!(
    reporting,
    "SELECT region, SUM(total) FROM sales WHERE month = {month} GROUP BY region"
)
.select()
.await?;
```

Функция `db::default_connection()` возвращает соединение по умолчанию. Дескрипторы соединений дёшево клонировать, и они не открывают пул до первого запроса. Laravel не адаптирует SQL, написанный вручную, под разные СУБД. Если вам нужен SQL для конкретной СУБД, выберите нужную ветку по `connection.driver()`:

```rust
use laravel::db::{self, Driver};

let connection = db::default_connection()?;

let version = match connection.driver() {
    Driver::Postgres => db::query!(connection, "SELECT version()")
        .scalar::<String>()
        .await?,
    Driver::MySql | Driver::MariaDb => db::query!(connection, "SELECT VERSION()")
        .scalar::<String>()
        .await?,
    Driver::Sqlite => db::query!(connection, "SELECT sqlite_version()")
        .scalar::<String>()
        .await?,
};
```

<a name="scoped-default-connections"></a>
### Временная смена соединения по умолчанию

В некоторых приложениях у каждого tenant своя база данных, поэтому все запросы к базе данных при обработке HTTP-запроса должны идти через соединение этого tenant. Функция `db::using_connection` меняет соединение по умолчанию на время выполнения future для всех запросов внутри неё, в том числе запросов через построитель и модели:

```rust
use laravel::db;

db::using_connection("tenant_42", async {
    let count = db::query!("SELECT COUNT(*) FROM projects").scalar::<i64>().await?;

    // ...

    Ok::<_, laravel::Error>(())
})
.await?;
```

Когда future завершится, снова будет действовать прежнее соединение по умолчанию. Задачи, запущенные через `task::spawn`, наследуют это переопределение, а задачи, запущенные напрямую через Tokio, — нет.

<a name="laziness-and-dynamic-connections"></a>
### Добавление соединений во время выполнения

Чтобы регистрировать и удалять именованные соединения во время выполнения, внедрите `DatabaseManager`. Метод `add_connection` регистрирует соединение, но не открывает его пул до первого запроса. Метод `remove_connection` снимает соединение с регистрации и закрывает пул, когда завершатся активные запросы:

```rust
use laravel::config::database::ConnectionConfig;
use laravel::container::Inject;
use laravel::db::DatabaseManager;

pub async fn connect_shard(database: Inject<DatabaseManager>, shard: &str, url: String) {
    database.add_connection(shard, ConnectionConfig::new(url));
}

pub async fn disconnect_shard(database: Inject<DatabaseManager>, shard: &str) {
    database.remove_connection(shard);
}
```

Соединения остаются зарегистрированными в `DatabaseManager`, пока вы их не удалите, поэтому ограничивайте число именованных соединений. Для разовых или временных соединений, например при импорте из базы данных, которую предоставил клиент, вызовите `database.connect`. Он создаст соединение без регистрации, пул которого закроется автоматически при уничтожении дескриптора:

```rust
use laravel::config::database::ConnectionConfig;
use laravel::container::Inject;
use laravel::db::{self, DatabaseManager};

pub async fn import_from(
    database: Inject<DatabaseManager>,
    url: String,
) -> laravel::Result<i64> {
    let external = database.connect(ConnectionConfig::new(url))?;

    let count = db::query!(external, "SELECT COUNT(*) FROM customers")
        .scalar::<i64>()
        .await?
        .unwrap_or(0);

    Ok(count)
}
```

<a name="read-and-write-connections"></a>
## Соединения для чтения и записи

С ростом нагрузки можно направлять операторы `SELECT` на реплики для чтения, а все операции записи — в основную базу данных. Перечислите хосты реплик через запятую в `DB_READ_HOSTS`:

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,replica-2.internal:5433
```

Для соединения с каждой репликой Laravel берёт из `DATABASE_URL` учётные данные, имя базы данных и параметры. Меняется только хост и, если указан, порт. Для каждого нового соединения Laravel выбирает реплику случайно.

Иногда реплике нужны собственные учётные данные (например, для пользователя с правом только на чтение) или другое имя базы данных. Вместо хоста такой реплики укажите её полный URL, и Laravel использует его без изменений. В одном списке можно сочетать оба формата:

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,postgres://reader:secret@replica-2.internal/app
```

Если провайдер выделяет основной базе собственный URL (например, адрес endpoint для записи, который при сбое переключается на новую основную базу), укажите его в `DB_WRITE_URL`. Тогда операции записи и транзакции будут использовать `DB_WRITE_URL`, а для реплик, заданных только хостом, учётные данные, имя базы данных и параметры по-прежнему будут браться из `DATABASE_URL`:

```ini
DATABASE_URL=postgres://app:secret@db.internal/app
DB_WRITE_URL=postgres://app:secret@writer.db.internal/app
DB_READ_HOSTS=reader-1.db.internal,reader-2.db.internal
```

Все URL одного соединения должны использовать один драйвер базы данных. Например, нельзя использовать PostgreSQL для записи и MySQL для реплик. Тесты, которые сбрасывают состояние базы данных, по-прежнему создают свои базы по `DATABASE_URL`.

Эти переменные настраивают соединение по умолчанию. Чтобы добавить реплики к другому соединению или настроить их в коде, задайте для соединения endpoint для чтения `read` и при необходимости endpoint для записи `write` в `src/config/database.rs`:

```rust
use laravel::config::database::{ConnectionConfig, Endpoint};

database.add_connection(
    "reporting",
    ConnectionConfig::new("postgres://app:password@reporting/app")
        .read(Endpoint::hosts(["reporting-replica-1", "reporting-replica-2"])),
);
```

Метод `Endpoint::hosts` сохраняет учётные данные, имя базы данных и параметры соединения и меняет только хост. Чтобы подключиться с другими учётными данными, используйте `Endpoint::new(url)`. Чтобы прочитать из своей переменной список в формате `DB_READ_HOSTS`, используйте `env.get::<Endpoint>("REPORTING_READ_HOSTS")`.

Если настроить соединение по умолчанию в коде и вызвать `apply_env`, каждая заданная переменная заменит соответствующую настройку. Если переменная не задана, сохранится значение из кода.

Laravel направляет запрос в зависимости от метода, которым он выполняется. Методы `select` и `select_one`, метод `scalar` и курсоры читают с реплики. Операции записи, в том числе с возвратом результата, и все запросы в транзакции идут в основную базу данных по `DB_WRITE_URL`, если эта переменная задана, или по `DATABASE_URL` в остальных случаях. Эти правила действуют для запросов напрямую на SQL, через построитель и через модели.

Реплики могут ненадолго отставать от основной базы данных. Поэтому после записи через соединение все последующие чтения до конца того же HTTP-запроса, job в queue или консольной команды идут в основную базу. Так HTTP-запрос, job или команда всегда видят собственные изменения. Чтобы оставить эти операции чтения на репликах, задайте для `DB_STICKY` значение `false` или вызовите `.sticky(false)` у соединения, которое настраиваете в коде. Чтобы направить отдельный запрос к базе данных в основную базу (например, прочитать строку, которую записал другой HTTP-запрос), вызовите `use_write_connection`:

```rust
use laravel::db;

let id = 42_i64;

let order = db::query!("SELECT * FROM orders WHERE id = {id}")
    .use_write_connection()
    .select_one()
    .await?;
```

Чтобы до конца HTTP-запроса направлять все чтения в основную базу данных, вызовите `use_write_connection_when_reading(true)` у соединения.

<a name="preventing-stale-database-reads"></a>
### Защита от чтения устаревших данных в следующих запросах

Если пользователь изменит пост и перезагрузит страницу, реплика для чтения может всё ещё показывать старый заголовок. Опция `sticky` перестаёт действовать, когда запрос на обновление заканчивается. Чтобы направлять следующие запросы пользователя в основную базу, пока реплики не догонят её, добавьте `PreventStaleDatabaseReads` в конец группы middleware `web` в `src/app.rs`:

```rust
use laravel::http::middleware::PreventStaleDatabaseReads;

.with_middleware(|middleware, _| {
    middleware.web(|web| {
        web.append(PreventStaleDatabaseReads::default());
    });
})
```

В течение двух секунд после записи через соединение по умолчанию middleware направляет операции чтения через это соединение в основную базу данных, если запросы относятся к той же сессии. Если репликам нужно больше времени, задайте длительность явно:

```rust
use laravel::time::ToSpan;

web.append(PreventStaleDatabaseReads::new(5.seconds()));
```

Этот middleware должен выполняться после `StartSession`. Если используется драйвер сессий на базе данных, Laravel загружает сессию из основной базы ещё до запуска middleware. Маршрутизация операций чтения для других сессий и через другие соединения остаётся прежней.

<a name="query-diagnostics"></a>
## Отслеживание запросов

Чтобы отслеживать все запросы приложения (например, записывать медленные запросы в log), зарегистрируйте listener через `db::listen`. Сделайте это в callback `booted` в `src/app.rs` или в методе `boot` у service provider:

```rust
use laravel::db;
use laravel::time::ToSpan;

.booted(async |_| {
    db::listen(|query| {
        if query.elapsed > 500.milliseconds() {
            let types: Vec<_> = query
                .bindings
                .iter()
                .map(|binding| binding.type_name)
                .collect();

            tracing::warn!(
                connection = %query.connection,
                sql = %query.sql,
                bindings = ?types,
                elapsed = %query.elapsed,
                location = %query.location,
                "Slow query",
            );
        }
    });
})
```

Listener получает `QueryInfo` для каждого успешного запроса на любом соединении, включая операции в [транзакциях](#transactions) (начало, commit, откат и создание точек сохранения). В этой структуре доступны поля `connection`, `sql`, `elapsed`, `location` и `bindings`. У каждого элемента `query.bindings` поле `type_name` содержит имя типа параметра в Rust, а поле `value` по умолчанию имеет значение `None`, чтобы пароли и token не попадали в log.

<a name="testing"></a>
## Тестирование

Тестам, которые обращаются к базе данных, нужны таблицы для запросов и чистое состояние базы перед каждым запуском. В новых приложениях функция [`refresh_database`](testing.md#refreshing-the-database) вызывается в `src/testing.rs`, поэтому каждый тест начинается с состояния, заданного миграциями, а в конце его изменения откатываются. Полный обзор assertion для базы данных, запуска seeder и сброса состояния базы в тестах см. в разделе [«Тестирование базы данных»](testing.md#testing-the-database).
