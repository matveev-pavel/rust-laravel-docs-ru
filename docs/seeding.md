# База данных: заполнение

- [Введение](#introduction)
- [Написание seeder](#writing-seeders)
    - [Где находятся seeder](#where-seeders-live)
    - [Использование фабрик моделей](#using-model-factories)
    - [Вызов дополнительных seeder](#calling-additional-seeders)
    - [Отключение событий моделей](#muting-model-events)
    - [Повторный запуск seeder](#seeders-you-can-run-again)
- [Запуск seeder](#running-seeders)
    - [Заполнение базы данных после миграций](#seeding-after-migrating)
    - [Выбор соединения](#choosing-a-connection)
    - [Принудительный запуск seeder в production](#forcing-seeding-production)
- [Заполнение базы данных в тестах](#seeding-in-tests)

<a name="introduction"></a>
## Введение

Laravel позволяет заполнить базу данных тестовыми данными с помощью функций seeder. Так сразу после выполнения миграций у вас будут тестовая учётная запись, примеры записей и базовый набор справочных данных.

Seeder — это асинхронная функция с атрибутом `#[seeder]`. В новых приложениях seeder размещаются в каталоге `database/seeders`. Команда `db:seed` запускает seeder по умолчанию `database`, если не указать другой.

```rust
// database/seeders/mod.rs
use laravel::db::seeder;
use laravel::model::create;

use crate::models::User;

/// Seed the application's database.
#[seeder(default, without_events)]
pub async fn database() -> laravel::Result<()> {
    // User::factory().count(10).create().await?;

    create!(User::factory() {
        name: "Test User",
        email: "test@example.com",
    })
    .await?;

    Ok(())
}
```

Чтобы заполнить базу данных с помощью seeder по умолчанию, выполните команду `db:seed`.

```shell
laravel db:seed
```

<a name="writing-seeders"></a>
## Написание seeder

Seeder не принимает параметров и возвращает `laravel::Result<()>`. Внутри seeder можно вставлять записи с помощью [`create!`](models.md#creating-models), [построителя запросов](queries.md), чистого SQL или [фабрик моделей](factories.md). В CLI seeder вызывается по имени функции. В примере ниже seeder создаёт роли приложения по умолчанию.

```rust
// database/seeders/roles.rs
use laravel::db::seeder;
use laravel::model::row;

use crate::models::Role;

#[seeder]
pub async fn roles() -> laravel::Result<()> {
    let roles = ["admin", "editor", "viewer"].map(|name| row!(Role { name }));

    Role::upsert(roles, [Role::name], [Role::name]).await?;

    Ok(())
}
```

`upsert` сопоставляет роли по `name` (при условии, что для `name` есть уникальный индекс), поэтому при повторном запуске этот seeder не вставит дублирующиеся строки.

Все seeder, как и [консольные команды](console.md), выполняются в контексте приложения, поэтому в них доступны `config()`, `laravel::resolve` и модели приложения.

```rust
let importer = laravel::resolve::<CatalogImporter>().await?;
```

<a name="where-seeders-live"></a>
### Где находятся seeder

В новых приложениях каталог `database/seeders` подключается в `src/lib.rs` как модуль `seeders`.

```rust
// src/lib.rs
#[path = "../database/seeders/mod.rs"]
pub mod seeders;
```

Laravel автоматически обнаруживает все функции с атрибутом `#[seeder]`, скомпилированные в составе вашего crate. Поэтому, чтобы добавить новый seeder, достаточно объявить его модуль в `database/seeders/mod.rs`. Реэкспортируйте и саму функцию, чтобы её могли вызывать другие seeder и тесты.

```rust
// database/seeders/mod.rs
mod posts;
mod roles;

pub use posts::posts;
pub use roles::roles;
```

<a name="using-model-factories"></a>
### Использование фабрик моделей

Вручную задавать значения столбцов для десятков записей быстро надоедает. Чтобы получить реалистичные тестовые данные, используйте в своих seeder [фабрики моделей](factories.md). Например, этот seeder создаёт десять пользователей, у каждого из которых по пять опубликованных постов.

```rust
// database/seeders/posts.rs
use laravel::db::seeder;

use crate::models::{Post, User};

#[seeder]
pub async fn posts() -> laravel::Result<()> {
    User::factory()
        .count(10)
        .has(User::posts, Post::factory().published().count(5))
        .create()
        .await?;

    Ok(())
}
```

Если нужно вставить тысячи строк и получать их обратно в виде экземпляров моделей не требуется, вызовите у фабрики [`insert`](factories.md#inserting-many-rows) вместо `create`. Так строки будут вставляться пакетами, без отдельной операции вставки для каждой записи.

<a name="calling-additional-seeders"></a>
### Вызов дополнительных seeder

Когда данных для заполнения базы становится больше, распределите их по отдельным функциям seeder в зависимости от назначения. Вызывайте эти функции по порядку из seeder по умолчанию `database`.

```rust
#[seeder(default, without_events)]
pub async fn database() -> laravel::Result<()> {
    roles().await?;
    posts().await?;
    comments().await?;

    Ok(())
}
```

За один запуск `db:seed` каждый seeder выполняется не более одного раза, даже если его вызывают несколько seeder. Поэтому seeder может вызывать те seeder, от которых зависит, без риска создать дублирующиеся записи. Например, `comments` вызывает `super::posts()`, чтобы посты для комментариев появились даже при отдельном запуске `db:seed comments`.

```rust
// database/seeders/comments.rs
use laravel::db::seeder;

use crate::models::{Comment, Post, User};

#[seeder]
pub async fn comments() -> laravel::Result<()> {
    super::posts().await?;

    let users = User::all().await?;
    let posts = Post::all().await?;

    Comment::factory()
        .count(300)
        .recycle(&users)
        .recycle(&posts)
        .insert()
        .await?;

    Ok(())
}
```

Если нужен helper, который можно вызывать несколько раз с разными аргументами, например, чтобы создать две команды разного размера, напишите обычную функцию `async fn` вместо функции с атрибутом `#[seeder]` и вызывайте её из своих seeder.

<a name="muting-model-events"></a>
### Отключение событий моделей

При заполнении базы данных для разработки побочные эффекты событий моделей, например отправка приветственных писем, обычно не нужны. Укажите `without_events`, как в `#[seeder(without_events)]`, чтобы отключить [события моделей](models.md#muting-events) для этого seeder и всех seeder, которые он вызывает. Такие listener, как `Created<User>`, при этом не сработают.

```rust
// database/seeders/users.rs
use laravel::db::seeder;

use crate::models::User;

#[seeder(without_events)]
pub async fn users() -> laravel::Result<()> {
    User::factory().count(50).create().await?;

    Ok(())
}
```

Все hook моделей продолжают выполняться, поэтому hook `creating` по-прежнему заполняет поля, например поля со slug. В seeder по умолчанию `database` параметр `without_events` уже включён.

<a name="seeders-you-can-run-again"></a>
### Повторный запуск seeder

Повторный запуск seeder по умолчанию завершится ошибкой. Тестовый пользователь уже существует, а уникальный индекс по столбцу `email` не допускает дубликатов. При локальной разработке этой ошибки можно избежать с помощью `migrate:fresh --seed`, поскольку команда начинает с пустой базы данных. Если seeder должен работать в production, например добавлять роли по умолчанию, сделайте его идемпотентным с помощью [`first_or_create`](models.md#finding-or-creating-models), `update_or_create` или `upsert` (как в seeder `roles` выше).

Передавая фабрику в `first_or_create`, укажите в атрибутах фабрики и значения столбцов, по которым идёт поиск.

```rust
User::first_or_create(
    User::email.eq("test@example.com"),
    create!(User::factory() { name: "Test User", email: "test@example.com" }),
)
.await?;
```

Если не переопределить `email` в фабрике, при каждом запуске она будет генерировать случайный адрес электронной почты, и в базе данных появится ещё одна запись о том же пользователе.

Если приложению нужны справочные данные ещё до начала обработки запросов, добавьте их в [миграцию](migrations.md). При каждом deploy она выполняется один раз для каждой базы данных.

<a name="running-seeders"></a>
## Запуск seeder

Выполните `db:seed`, чтобы запустить seeder по умолчанию. Чтобы запустить только один конкретный seeder, передайте его имя.

```shell
laravel db:seed
laravel db:seed posts
```

Команда `db:seed` выводит имя каждого завершившего работу seeder и длительность его выполнения.

```text
◆ roles  2.1ms
◆ posts  118.0ms
◆ comments  41.6ms
◆ database  163.2ms
◆ Database seeded.
```

Laravel выполняет каждый вызов `db:seed` в одной транзакции. Если хотя бы один seeder завершится ошибкой, Laravel откатит все изменения. В MySQL и MariaDB такие операторы, как `TRUNCATE` или `CREATE TABLE`, вызывают неявный commit транзакции, поэтому вставленные до них строки сохраняются.

Если из-за ограничений внешних ключей трудно подобрать порядок вставки, оберните операцию вызовом [`without_foreign_key_constraints`](schema.md#turning-foreign-key-checks-off) (в PostgreSQL это действует только для внешних ключей, объявленных с помощью `.deferrable()`).

<a name="seeding-after-migrating"></a>
### Заполнение базы данных после миграций

Чтобы одной командой пересоздать и заполнить базу данных для разработки, передайте опцию `--seed` команде `migrate:fresh` (или `--seeder=posts`, чтобы запустить конкретный seeder). Команда `migrate` принимает те же опции.

```shell
laravel migrate:fresh --seed
laravel migrate:fresh --seeder=posts
```

<a name="choosing-a-connection"></a>
### Выбор соединения

Все seeder используют соединение по умолчанию, если не указать другое с помощью `--database`. На время выполнения команды указанное соединение становится соединением по умолчанию, поэтому модели и запросы автоматически используют его.

```shell
laravel db:seed --database=reporting
```

<a name="forcing-seeding-production"></a>
### Принудительный запуск seeder в production

Заполнение базы может изменить или перезаписать данные, поэтому в production команда `db:seed` запрашивает подтверждение. Чтобы запустить её без запроса подтверждения, например из скрипта для deploy, передайте опцию `--force`.

```shell
./app db:seed roles --force
```

<a name="seeding-in-tests"></a>
## Заполнение базы данных в тестах

Как запускать seeder в наборе тестов (в отдельном тесте, перед каждым тестом или один раз для каждой тестовой базы данных), описано в [разделе о заполнении базы данных в руководстве по тестированию](testing.md#seeding-the-database).
