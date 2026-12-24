# База данных: миграции

- [Введение](#introduction)
- [Создание миграций](#generating-migrations)
- [Структура миграции](#migration-structure)
    - [Таблицы фреймворка](#framework-tables)
    - [Изменение выполненной миграции](#changing-a-migration-that-has-run)
    - [Выполнение миграции без транзакции](#running-a-migration-without-a-transaction)
    - [Поддержка нескольких СУБД](#supporting-several-databases)
- [Выполнение миграций](#running-migrations)
    - [Создание базы данных, если её ещё нет](#creating-a-missing-database)
    - [Проверка статуса миграций](#checking-which-migrations-have-run)
    - [Пересоздание базы данных](#rebuilding-the-database)
    - [Выбор соединения](#choosing-a-connection)
    - [Выполнение миграций в production](#running-migrations-in-production)
- [Регистрация миграций](#registering-migrations)
    - [Повторная сборка после добавления миграции](#rebuilding-after-adding-a-migration)
    - [Миграции пакетов](#package-migrations)
- [Объединение миграций](#squashing-migrations)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Миграции работают как система контроля версий для базы данных. Они позволяют команде описывать схему в коде и делиться ею. Если вам приходилось просить коллегу добавить столбец в локальную базу данных после того, как он подтянул ваши изменения, вы уже сталкивались с проблемой, которую решают миграции.

Каждая миграция — это файл Rust в каталоге `database/migrations`, который меняет схему с помощью [конструктора схемы](schema.md) или SQL. Laravel записывает сведения о каждой выполненной миграции в таблицу `migrations`, поэтому команда `migrate` выполняет только те миграции, которые ещё не применялись к этой базе данных. Миграции входят в собранный исполняемый файл приложения, поэтому на сервере они выполняются без исходных файлов.

<a name="generating-migrations"></a>
## Создание миграций

Создать миграцию можно командой `make:migration`. Она создаёт файл в каталоге `database/migrations` и ставит в начало его имени текущую метку времени в UTC. Так миграции выполняются в порядке создания.

```shell
laravel make:migration create_posts_table
```

По имени миграции `make:migration` определяет таблицу и операцию. Для таких имён, как `create_posts_table` или `create_posts`, команда создаёт заготовку для новой таблицы `posts` со столбцом `id` и метками времени. Для имён по образцу `add_slug_to_posts_table` команда создаёт заготовку с блоком `alter("posts", ..)`, а имя таблицы берёт из части имени миграции после последнего `_to_`, `_from_` или `_in_`.

Если имя таблицы определить не удаётся, команда создаёт пустую миграцию. Таблицу можно также указать явно: `--create=posts` для новой таблицы или `--table=posts` для существующей.

<a name="migration-structure"></a>
## Структура миграции

В каждой миграции определена одна публичная функция `migrate`, которую Laravel выполняет один раз для каждой базы данных. В примере ниже миграция создаёт таблицу `posts` с помощью [конструктора схемы](schema.md), который автоматически генерирует подходящий SQL для PostgreSQL, MySQL, MariaDB или SQLite.

```rust
// database/migrations/2026_10_27_143000_create_posts_table.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("posts", |table| {
            table.id();
            table.foreign_id("user_id").constrained().cascade_on_delete();
            table.string("title");
            table.timestamp("published_at").nullable();
            table.timestamps();

            table.index(["user_id", "published_at"]);
        })
        .await
}
```

Все типы столбцов, индексы и ограничения, доступные при описании таблицы, перечислены в руководстве [«Конструктор схемы»](schema.md). В миграциях можно также выполнять запросы через тот же [API запросов](database.md#raw-queries), что и в остальном приложении (например, заполнить новый столбец в существующих строках с помощью `db::query!`). Функция `migrate` выполняется в контексте приложения, поэтому ей также доступны `config()` и сервисы из контейнера.

Если `migrate` принимает `&mut Transaction<'_>`, Laravel выполняет миграцию и добавляет запись о ней в таблицу `migrations` в одной транзакции. В PostgreSQL и SQLite при сбое миграция полностью откатывается и не оставляет частичных изменений схемы, поэтому можно исправить файл и снова запустить `migrate`. Любой запрос через соединение, которое использует миграция, автоматически выполняется в той же транзакции.

В MySQL и MariaDB выполнение DDL-оператора вроде `CREATE TABLE` вызывает неявный commit транзакции. Поэтому при сбое миграции в этих СУБД изменения, внесённые предыдущими операторами, могут сохраниться. Чтобы миграции в MySQL и MariaDB не применялись частично, выносите каждое изменение таблицы в отдельный файл миграции.

<a name="framework-tables"></a>
### Таблицы фреймворка

Некоторые драйверы Laravel хранят свои данные в таблицах, которые редко приходится менять. Например, хранилище cache `database` использует таблицу `cache`, а драйвер queue `database` — таблицу `jobs`. Такие таблицы можно создать миграцией, которая содержит только макрос драйвера. Копировать схему каждого драйвера в приложение не нужно.

```rust
// database/migrations/0001_01_01_000001_create_cache_table.rs
laravel::cache::tables!();
```

| Макрос | Какие таблицы создаёт |
| --- | --- |
| `laravel::auth::tokens_table!()` | Таблицу [персональных token доступа](api-authentication.md#the-tokens-table) |
| `laravel::cache::tables!()` | Таблицы `cache` и `cache_locks` [хранилища cache](cache.md#the-database-store) |
| `laravel::feature::table!()` | Таблицу `features` [хранилища feature flag](feature-flags.md#the-features-table) |
| `laravel::queue::tables!()` | Таблицы `jobs`, `failed_jobs`, `job_batches` и `job_batch_jobs` для [queue](queues.md#the-jobs-table) |
| `laravel::session::table!()` | Таблицу `sessions` [драйвера сессий](session.md#the-database-session-table) |
| `laravel::workflow::tables!()` | Пять таблиц `workflow_*` [хранилища workflow](workflows.md#the-workflow-tables) |

Каждый макрос определяет функцию миграции `migrate` и выполняет её в транзакции. Чтобы позже изменить одну из этих таблиц (например, переименовать её или добавить столбец), замените макрос миграцией из соответствующего руководства и внесите в неё нужные изменения. Уже выполненная миграция повторно не запускается, поэтому для изменения существующей таблицы нужна новая миграция.

<a name="changing-a-migration-that-has-run"></a>
### Изменение выполненной миграции

Миграции выполняются только вперёд. Функции `down` и команды отката нет. Откатывать изменения схемы в production часто небезопасно, потому что при удалении таблиц или столбцов можно потерять рабочие данные. Поэтому изменения предыдущей миграции в работающем приложении исправляют или отменяют новой миграцией. Например, можно удалить столбец, добавленный ранее:

```rust
// database/migrations/2026_11_02_090000_drop_posts_published_at.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .alter("posts", |table| {
            table.drop_column("published_at");
        })
        .await
}
```

Laravel отслеживает миграции по именам файлов (без `.rs`). Если миграция уже выполнена в общем окружении или в production, никогда не редактируйте и не переименовывайте её. Если её отредактировать, она не выполнится повторно, а если переименовать — выполнится второй раз.

> [!NOTE]
> При локальной разработке, пока приложение ещё не запущено в эксплуатацию (или новая миграция ещё не выложена), можно напрямую изменить существующую миграцию таблицы и пересоздать локальную базу данных с нуля командой [`migrate:fresh`](#rebuilding-the-database).

<a name="running-a-migration-without-a-transaction"></a>
### Выполнение миграции без транзакции

Некоторые операции нельзя выполнять внутри транзакции. Одна из них — конкурентное построение индекса в PostgreSQL ([`online`](schema.md#changing-large-tables)). Когда нужно заполнить много существующих строк, часто приходится делать отдельный commit для каждой партии изменений, чтобы не держать одну долгую транзакцию. Чтобы отключить автоматическую транзакцию, укажите в сигнатуре функции `&Connection` вместо `&mut Transaction<'_>`.

```rust
// database/migrations/2026_10_27_160000_index_posts_slug.rs
use laravel::db::Connection;

pub async fn migrate(db: &Connection) -> laravel::Result<()> {
    // A failed concurrent build leaves an invalid index behind, so drop it before trying again.
    db.query("DROP INDEX CONCURRENTLY IF EXISTS posts_slug_index").statement().await?;

    db.schema()
        .alter("posts", |table| {
            table.index("slug").online();
        })
        .await?;

    Ok(())
}
```

После каждого оператора сразу происходит commit, а Laravel отмечает миграцию как выполненную, когда `migrate` возвращает `Ok(())`. При сбое во время миграции без транзакции изменения от уже выполненных операторов сохранятся. При следующем запуске `migrate` выполнение миграции начнётся с начала файла. Поэтому такие миграции должны быть идемпотентными (например, используйте `IF EXISTS`, как показано выше).

<a name="supporting-several-databases"></a>
### Поддержка нескольких СУБД

Большинство приложений рассчитаны на одну СУБД, но пакеты часто поставляются с миграциями, которые должны работать в любой СУБД, используемой приложением. Конструктор схемы преобразует переносимые описания схемы в SQL для нужной СУБД. SQL, написанный вручную, передаётся без изменений. Если миграции требуется SQL для конкретной СУБД, выполняйте ветвление по `tx.driver()`.

```rust
// database/migrations/2026_10_28_090000_index_published_posts.rs
use laravel::db::{Transaction, Driver};

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    // MySQL and MariaDB have no partial indexes, so they index every row...
    let sql = match tx.driver() {
        Driver::Postgres | Driver::Sqlite => {
            "CREATE INDEX posts_published_at_index ON posts (published_at) WHERE published_at IS NOT NULL"
        }
        Driver::MySql | Driver::MariaDb => {
            "CREATE INDEX posts_published_at_index ON posts (published_at)"
        }
    };

    tx.query(sql).statement().await?;

    Ok(())
}
```

<a name="running-migrations"></a>
## Выполнение миграций

Чтобы выполнить все миграции, которые ещё не применялись, запустите команду `migrate`.

```shell
laravel migrate
```

При первом запуске `migrate` создаёт таблицу `migrations`, а затем применяет ещё не выполненные миграции в порядке имён файлов. Если миграция завершится ошибкой, `migrate` остановится и выведет сообщение об ошибке от базы данных вместе с SQL, который её вызвал. Миграции, выполненные до неё, останутся применёнными. Исправьте миграцию с ошибкой и снова запустите `migrate`, чтобы выполнить остальные.

<a name="creating-a-missing-database"></a>
### Создание базы данных, если её ещё нет

На новой машине в конфигурации может быть указана база данных, которой ещё нет. В PostgreSQL, MySQL и MariaDB команды `migrate` и `migrate:fresh` предложат создать её автоматически. Чтобы создать её без подтверждения, передайте `--force`. У пользователя базы данных, указанного в конфигурации, должно быть право создавать базы данных.

SQLite создаёт файл базы данных сам, если URL соединения заканчивается на `?mode=rwc`. Пример приведён в [руководстве по работе с базой данных](database.md#sqlite).

<a name="checking-which-migrations-have-run"></a>
### Проверка статуса миграций

Команда `migrate:status` выводит список всех миграций и показывает, какие из них уже выполнены. Все миграции, выполненные за один запуск `migrate`, получают один и тот же номер пакета.

```text
Migration                                  Batch  Status
2026_09_01_120000_create_audits_table      1      ran, not registered
2026_10_20_090000_create_teams_table       1      ran
2026_10_21_110000_add_team_to_users               pending, out of order
2026_10_27_143000_create_posts_table       2      ran
2026_10_28_101500_create_comments_table           pending
```

Статус `pending, out of order` означает, что миграция ещё не выполнена, но её метка времени раньше, чем у одной из уже выполненных миграций (например, если она появилась при слиянии с другой веткой). Команда `migrate` всё равно выполнит её. Статус `ran, not registered` означает, что миграция записана в базе данных, но её больше нет в приложении. Обычно так бывает, если файл переименовали или удалили.

После [объединения миграций](#squashing-migrations) у миграций, вошедших в дамп схемы, больше нет отдельных файлов. Команда `migrate:status` не включает их в список, а указывает их число отдельной строкой под ним, например `42 migrations are squashed into the schema dump.`

<a name="rebuilding-the-database"></a>
### Пересоздание базы данных

При локальной разработке иногда нужно пересоздать базу данных с нуля. Команда `migrate:fresh` удаляет все таблицы и представления в базе данных, а затем выполняет все миграции с начала.

```shell
laravel migrate:fresh
```

Команда `migrate:fresh` удаляет все таблицы в базе данных, включая те, что были созданы вне миграций Laravel. Поэтому не запускайте её для базы, которую использует и другое приложение. В PostgreSQL она также удаляет материализованные представления, внешние таблицы, функции, процедуры, агрегатные функции, пользовательские типы (в том числе перечисления), домены и последовательности из схем, указанных в пути поиска. Установленные расширения вроде `citext` или PostGIS и их объекты сохраняются.

Чтобы сразу после пересоздания заполнить базу данных, передайте `--seed` для запуска [seeder по умолчанию](seeding.md) или `--seeder=posts` для запуска конкретного seeder.

```shell
laravel migrate:fresh --seed
```

<a name="choosing-a-connection"></a>
### Выбор соединения

Миграции выполняются через соединение по умолчанию, если не передать опцию `--database` команде `migrate`, `migrate:fresh` или `migrate:status`. Указанное соединение становится соединением по умолчанию на время выполнения команды, поэтому вызовы `db::query!` с SQL, написанным вручную, внутри миграций автоматически используют то же соединение.

```shell
laravel migrate --database reporting
```

<a name="running-migrations-in-production"></a>
### Выполнение миграций в production

Миграции могут изменить или удалить данные в production, поэтому команды `migrate` и `migrate:fresh` запрашивают подтверждение, если `APP_ENV` имеет значение `production` или не задана. Чтобы запустить миграции без подтверждения, передайте `--force`, например в скрипте для deploy (на сервере запускайте собранный исполняемый файл приложения напрямую, минуя `laravel`).

```shell
./app migrate --force
```

При deploy на нескольких серверах запускайте `migrate` с одного сервера или на одном шаге deploy. Команда `migrate` не захватывает распределённую блокировку, поэтому при параллельном запуске из нескольких экземпляров приложения два сервера могут одновременно выполнить одну и ту же миграцию.

> [!NOTE]
> В [Laravel Cloud](https://laravel.com/cloud) команды для deploy автоматически выполняются один раз за deploy, поэтому координировать их запуск самостоятельно не нужно.

<a name="registering-migrations"></a>
## Регистрация миграций

В новых приложениях каталог `database/migrations` зарегистрирован в `src/app.rs`, поэтому все миграции, которые вы туда добавите, будут выполняться автоматически.

```rust
use laravel::Application;
use laravel::foundation::ApplicationBuilder;

laravel::db::migrations!(fn migrations = "database/migrations");

pub fn configure() -> ApplicationBuilder {
    Application::configure()
        .with_migrations(migrations())
        // ...
}
```

На этапе компиляции макрос `migrations!` читает этот каталог, встраивает все файлы `.rs`, лежащие непосредственно в нём, и определяет функцию `migrations`, которая возвращает эти миграции. Макрос не просматривает подкаталоги, поэтому храните все файлы миграций непосредственно в `database/migrations`.

<a name="rebuilding-after-adding-a-migration"></a>
### Повторная сборка после добавления миграции

Cargo автоматически перекомпилирует приложение при изменении существующей миграции, но сам по себе не обнаруживает добавление или удаление файлов. Файл `build.rs` вашего приложения указывает Cargo отслеживать изменения в каталоге миграций.

```rust
// build.rs
fn main() {
    println!("cargo::rerun-if-changed=database/migrations");
}
```

Если вы перенесёте миграции в другой каталог, обновите путь и в `src/app.rs`, и в `build.rs`.

<a name="package-migrations"></a>
### Миграции пакетов

Пакеты могут поставляться со своими миграциями и регистрировать их в методе `register` своего [service provider](packages.md#service-providers). Laravel выполняет миграции пакетов вместе с миграциями приложения в порядке имён файлов.

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

laravel::db::migrations!(fn migrations = "database/migrations");

impl ServiceProvider for InspireServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.migrations().add(migrations());
    }
}
```

Путь указывается относительно файла `Cargo.toml` пакета. В пакете нужен файл `build.rs`, который указывает Cargo отслеживать каталог `database/migrations`, как описано в [руководстве по разработке пакетов](packages.md#migrations).

<a name="squashing-migrations"></a>
## Объединение миграций

По мере разработки приложения миграций становится всё больше. В каталоге `database/migrations` могут накопиться сотни миграций, и для каждой новой базы данных, в том числе тестовой, придётся выполнить их все. При желании можно объединить миграции в один SQL-файл. Для этого запустите команду `schema:dump`.

```shell
laravel schema:dump

# Dump the current database schema and prune all existing migrations...
laravel schema:dump --prune
```

При выполнении этой команды Laravel записывает файл схемы в каталог приложения `database/schema`. В названии файла используется имя соединения с базой данных. Пример — `database/schema/postgres-schema.sql`. В файл попадают таблицы, индексы и другие объекты базы данных, а следом за ними — сохранённые строки из таблицы `migrations`. Передайте `--path`, чтобы записать файл в другое место, или `--without-migration-data`, чтобы сохранить только схему без строк таблицы `migrations`.

Опция `--prune` удаляет файлы миграций `.rs` в каталоге `database/migrations`. Миграции пакетов сохраняются.

При миграции базы данных, в которой ещё нет записей о выполненных миграциях, Laravel сначала выполняет SQL-операторы из файла схемы для выбранного соединения, а затем применяет оставшиеся миграции, добавленные после создания дампа. Команда `migrate:fresh` делает то же самое после удаления таблиц. Передайте `--schema-path`, чтобы загрузить другой файл, или `--schema-only`, чтобы загрузить схему без выполнения оставшихся миграций.

```shell
laravel migrate:fresh --schema-path=database/schema/archive-schema.sql
```

Новые приложения встраивают содержимое каталога `database/schema` в исполняемый файл вместе с миграциями. Поэтому сервер может создать новую базу данных после удаления файлов миграций, даже если на нём есть только исполняемый файл. Оба каталога зарегистрированы в `src/app.rs`, а их изменения отслеживаются через `build.rs`.

```rust
// src/app.rs
laravel::db::migrations!(fn migrations = "database/migrations");

pub fn configure() -> ApplicationBuilder {
    Application::configure()
        .with_migrations(migrations())
        .with_schema(laravel::db::schema!("database/schema"))
        // ...
}

// build.rs
fn main() {
    println!("cargo::rerun-if-changed=database/migrations");
    println!("cargo::rerun-if-changed=database/schema");
}
```

Если для соединения нет встроенного файла схемы, Laravel читает с диска `database/schema/<connection>-schema.sql`.

Если тесты приложения используют другое соединение с базой данных, чем при локальной разработке, выгрузите схему и для этого соединения. Тогда тесты смогут создать свою базу данных из этого файла.

```shell
laravel schema:dump
laravel schema:dump --database=testing --prune
```

Сделайте commit файлов схемы в систему контроля версий, чтобы другие разработчики команды могли быстро создать исходную структуру базы данных приложения.

> [!WARNING]
> Объединение миграций поддерживается в PostgreSQL, MySQL, MariaDB и SQLite. Для работы нужен клиент командной строки СУБД (`pg_dump` и `psql`, `mysqldump` и `mysql` или `sqlite3`). Установите клиент на всех машинах, где выгружается или загружается схема, включая серверы CI и серверы в production. Тестовые базы SQLite в памяти загружают файл схемы напрямую, без клиента.

<a name="testing"></a>
## Тестирование

Чтобы миграции автоматически выполнялись перед каждым тестом, вызовите [`refresh_database`](testing.md#refreshing-the-database) при создании тестового приложения. Laravel сохраняет схему после выполнения миграций и запускает их повторно, если меняется файл миграции. Если вы [объединили миграции](#squashing-migrations), Laravel сначала загружает файл схемы, а затем выполняет миграции, добавленные после создания этого файла.
