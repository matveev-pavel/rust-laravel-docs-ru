# База данных: отношения моделей

- [Введение](#introduction)
- [Объявление отношений](#declaring-relationships)
    - [Один к одному и один ко многим](#has-one-and-has-many)
    - [Обратное отношение](#belongs-to)
    - [Многие ко многим](#belongs-to-many)
    - [Одна запись из многих](#has-one-of-many)
    - [Один к одному и один ко многим через промежуточную модель](#has-many-through)
    - [Отношения с фильтром](#filtered-relationships)
- [Запросы к связанным моделям](#querying-related-models)
- [Фильтрация по связанным строкам](#filtering-by-related-rows)
    - [Фильтрация по числу связанных строк](#filtering-by-the-number-of-related-rows)
- [Жадная загрузка](#eager-loading)
    - [Вложенная жадная загрузка](#nested-eager-loading)
    - [Ограничения при жадной загрузке](#constraining-eager-loads)
    - [Подсчёт связанных строк](#counting-related-rows)
    - [Сумма, минимум, максимум, среднее и проверка наличия](#other-aggregate-functions)
    - [Загрузка отношений для уже полученных моделей](#loading-into-models-you-already-have)
    - [Чтение загруженных отношений](#reading-loaded-relationships)
- [Создание и обновление связанных моделей](#creating-related-models)
- [Добавление и синхронизация строк промежуточной таблицы](#attaching-and-syncing-join-rows)
- [Определение моделей строк промежуточной таблицы](#defining-join-row-models)
    - [Доступ к атрибутам строк промежуточной таблицы](#accessing-join-row-attributes)
    - [Прямые запросы к строкам промежуточной таблицы](#querying-join-rows-directly)
    - [Фильтрация и сортировка по столбцам промежуточной таблицы](#filtering-by-join-row-columns)
    - [Запись в столбцы промежуточной таблицы](#writing-join-row-columns)
- [Полиморфные отношения](#polymorphic-relationships)
    - [Объявление полиморфных отношений](#declaring-polymorphic-relationships)
    - [Загрузка полиморфных отношений](#loading-polymorphic-relationships)
    - [Фильтрация по модели, на которую указывает отношение](#filtering-polymorphic-relationships)
    - [Запись через полиморфные отношения](#writing-polymorphic-relationships)
    - [Полиморфные отношения «многие ко многим»](#many-to-many-polymorphic-relationships)
- [Сериализация отношений](#serializing-relationships)

<a name="introduction"></a>
## Введение

Таблицы часто связаны между собой. Например, у публикации в блоге есть автор и множество комментариев. Достаточно один раз объявить отношения в [моделях](models.md), чтобы затем загружать, фильтровать и создавать связанные модели и не писать вручную запросы с соединением таблиц.

Отношение — это поле модели с атрибутом, например `#[belongs_to]` или `#[has_many]`. В этом примере публикация `Post` принадлежит пользователю и может иметь много комментариев:

```rust
// src/models/post.rs
use laravel::model::{BelongsTo, HasMany, model};
use laravel::time::Timestamp;

use crate::models::{Comment, User};

#[model]
pub struct Post {
    pub id: i64,
    pub user_id: i64,
    pub title: String,
    #[default]
    pub votes: i64,
    pub published_at: Option<Timestamp>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,

    #[belongs_to]
    pub user: BelongsTo<User>,
    #[has_many]
    pub comments: HasMany<Comment>,
}
```

Объявленное отношение можно жадно загрузить при запросе модели:

```rust
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;

use crate::models::Post;

pub async fn show(Params(id): Params<i64>) -> laravel::Result<Page> {
    let post = Post::query()
        .with((Post::user, Post::comments))
        .find_or_fail(id)
        .await?;

    Ok(inertia::render("Posts/Show", props! { post }))
}
```

Laravel никогда не загружает отношения неявно. Заранее загрузите нужные отношения через `with` или запросите связанные модели напрямую, например методом `post.comments()`. Так случайные запросы по схеме N+1 исключены самим устройством фреймворка.

<a name="declaring-relationships"></a>
## Объявление отношений

Укажите у поля модели атрибут отношения и соответствующий тип-обёртку (`#[belongs_to]` с `BelongsTo<User>` или `#[has_many]` с `HasMany<Comment>`). Поля отношений не соответствуют столбцам базы данных. Запросы оставляют их незагруженными, пока вы явно не запросите [жадную загрузку](#eager-loading).

<a name="has-one-and-has-many"></a>
### Один к одному и один ко многим

Отношение `#[has_many]` связывает родительскую модель с любым числом дочерних записей. Например, у пользователя может быть много публикаций, и в столбце `user_id` каждой из них хранится первичный ключ пользователя. По умолчанию Laravel ожидает, что имя внешнего ключа в дочерней таблице состоит из имени родительской структуры в змеином регистре и суффикса `_id` (`user_id` для `User`, `blog_post_id` для `BlogPost`):

```rust
// src/models/user.rs
use laravel::auth::Authenticatable;
use laravel::model::{HasMany, model};

use crate::models::Post;

#[model]
#[derive(Authenticatable)]
pub struct User {
    pub id: i64,
    pub name: String,
    pub email: String,
    // Other fields...

    #[has_many]
    pub posts: HasMany<Post>,
}
```

В отношении `#[has_one]` действуют те же правила именования, но каждой родительской записи соответствует максимум одна связанная строка (например, `Profile` со столбцом `user_id`). Если связанной записи может не быть, оберните её тип в `Option` (`HasOne<Option<Profile>>`). Загрузка обязательного отношения `HasOne<Profile>` завершится ошибкой, если подходящий профиль не найдётся:

```rust
#[has_one]
pub profile: HasOne<Option<Profile>>,
```

Если столбец внешнего ключа или ключа родительской модели называется иначе, задайте имена через `foreign_key` и `local_key`. Например, это отношение выбирает публикации, у которых значение в столбце `author_email` совпадает с `email` пользователя:

```rust
#[has_many(foreign_key = "author_email", local_key = "email")]
pub authored_posts: HasMany<Post>,
```

<a name="belongs-to"></a>
### Обратное отношение

Атрибут `#[belongs_to]` задаёт обратное отношение для `#[has_one]` и `#[has_many]`. Оно связывает столбец внешнего ключа текущей модели с первичным ключом другой модели. По соглашению Laravel добавляет `_id` к имени поля, поэтому для `user` берёт значение из `user_id`:

```rust
use laravel::model::{BelongsTo, model};

use crate::models::User;

#[model]
pub struct Post {
    pub id: i64,
    pub user_id: i64,
    pub editor_id: Option<i64>,

    #[belongs_to]
    pub user: BelongsTo<User>,
    #[belongs_to]
    pub editor: BelongsTo<Option<User>>,
}
```

Используйте `BelongsTo<Option<User>>`, если внешний ключ допускает NULL (как `editor_id` в примере выше) или если связанной записи может не быть. Если родительская строка отсутствует, жадная загрузка обязательного отношения `BelongsTo<User>` вернёт ошибку.

Если столбцы в таблице называются иначе, укажите их явно. `foreign_key` задаёт столбец текущей модели, а `owner_key` — столбец связанной модели, на который он ссылается. В этом примере `author` сопоставляет значения столбцов `author_email` публикации и `email` пользователя:

```rust
#[belongs_to(foreign_key = "author_email", owner_key = "email")]
pub author: BelongsTo<User>,
```

<a name="belongs-to-many"></a>
### Многие ко многим

Отношения «многие ко многим» связывают модели в обе стороны через промежуточную таблицу. Например, у публикации может быть много тегов, а один тег может относиться ко многим публикациям:

```rust
// src/models/post.rs
use laravel::model::{BelongsToMany, model};

use crate::models::Tag;

#[model]
pub struct Post {
    pub id: i64,
    // ...

    #[belongs_to_many]
    pub tags: BelongsToMany<Tag>,
}
```

```rust
// src/models/tag.rs
use laravel::model::model;

#[model]
pub struct Tag {
    pub id: i64,
    pub name: String,
}
```

По умолчанию Laravel составляет имя промежуточной таблицы из имён обеих моделей в змеином регистре: располагает их в алфавитном порядке и соединяет подчёркиванием. Так, для `Post` и `Tag` промежуточная таблица называется `post_tag`. Laravel ожидает, что столбцы внешних ключей называются по имени соответствующей модели с суффиксом `_id` (`post_id` и `tag_id`).

Создайте промежуточную таблицу в [миграции](migrations.md) и добавьте уникальный индекс по паре внешних ключей, чтобы один тег нельзя было привязать к публикации дважды:

```rust
// database/migrations/2026_11_07_120000_create_post_tag_table.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("post_tag", |table| {
            table.foreign_id("post_id").constrained().cascade_on_delete();
            table.foreign_id("tag_id").constrained().cascade_on_delete();

            table.unique(["post_id", "tag_id"]);
        })
        .await
}
```

Чтобы задать другое имя промежуточной таблицы или её столбцов, передайте нужные имена в аргументах атрибута:

```rust
#[belongs_to_many(
    table = "role_user",
    foreign_join_key = "member_id",
    related_join_key = "role_id",
)]
pub roles: BelongsToMany<Role>,
```

<a name="has-one-of-many"></a>
### Одна запись из многих

Если у модели много связанных строк, часто нужно быстро получить одну конкретную запись, например самый свежий заказ пользователя. Объявите отношение `#[has_one(latest_of_many)]` рядом с отношением `#[has_many]`:

```rust
// src/models/user.rs
use laravel::model::{HasMany, HasOne, model};

use crate::models::Order;

#[model]
pub struct User {
    pub id: i64,
    // ...

    #[has_many]
    pub orders: HasMany<Order>,
    #[has_one(latest_of_many)]
    pub latest_order: HasOne<Option<Order>>,
}
```

`latest_of_many` выбирает заказ с наибольшим первичным ключом, а `oldest_of_many` — с наименьшим. Объявите поле с типом `HasOne<Option<Order>>`, если наличие заказа у каждого пользователя не гарантировано.

Чтобы сортировать по метке времени или другому столбцу вместо первичного ключа, передайте этот столбец в `latest_of_many` или `oldest_of_many`:

```rust
#[has_one(latest_of_many = Order::placed_at)]
pub latest_order: HasOne<Option<Order>>,
```

Чтобы выбрать запись по наибольшему или наименьшему значению в столбце (например, найти самый дорогой заказ пользователя), используйте `of_many` с `max` или `min`:

```rust
#[has_one(of_many(Order::price, max))]
pub largest_order: HasOne<Option<Order>>,
```

Если значения совпадают, `max` и `latest_of_many` выбирают строку с большим первичным ключом, а `min` и `oldest_of_many` — с меньшим. Строки со значением `NULL` в столбце сортировки не участвуют в выборе. Атрибуты `#[morph_one]` и `#[has_one_through]` поддерживают те же опции (например, `#[morph_one(Image::imageable, latest_of_many)]`).

Отношение «одна запись из многих», как и любое другое отношение `#[has_one]`, поддерживает `with`, `with_count` и `has_where`. Условия применяются только к выбранной строке. Поэтому этот запрос находит пользователей, у которых именно последний заказ в статусе ожидания, а не всех пользователей с заказом в этом статусе:

```rust
use crate::models::{Order, User};

let waiting = User::query()
    .has_where(User::latest_order, Order::status.eq("pending"))
    .with(User::latest_order)
    .get()
    .await?;
```

[Ограничения при жадной загрузке](#constraining-eager-loads) тоже применяются к уже выбранной строке. Вызов `User::latest_order.query(|orders| orders.filter(..))` сначала выбирает последний заказ и загружает его, только если он удовлетворяет условию. Чтобы выбрать последний заказ *среди* строк, которые проходят фильтр (например, только среди оплаченных заказов), задайте [`filter`](#filtered-relationships) в атрибуте отношения. Тогда Laravel применит фильтр до выбора строки.

<a name="has-many-through"></a>
### Один к одному и один ко многим через промежуточную модель

Отношение через промежуточную модель позволяет получить строки, с которыми у исходной модели нет прямого отношения. Допустим, у проекта несколько окружений и в каждом из них много deploy. Хотя `deployments` не ссылается напрямую на `projects`, все deploy проекта можно запросить через его окружения:

```rust
// src/models/project.rs
use laravel::model::{HasMany, HasManyThrough, model};

use crate::models::{Deployment, Environment};

#[model]
pub struct Project {
    pub id: i64,
    pub name: String,

    #[has_many]
    pub environments: HasMany<Environment>,
    #[has_many_through(Project::environments, Environment::deployments)]
    pub deployments: HasManyThrough<Deployment>,
}
```

```rust
// src/models/environment.rs
use laravel::model::{HasMany, model};

use crate::models::Deployment;

#[model]
pub struct Environment {
    pub id: i64,
    pub project_id: i64,
    pub name: String,

    #[has_many]
    pub deployments: HasMany<Deployment>,
}
```

В `#[has_many_through]` указываются два существующих отношения. Первое ведёт от родительской модели к промежуточной, второе — от промежуточной к целевой. На каждом из этих шагов можно использовать `#[has_one]`, `#[has_many]`, `#[morph_one]` или `#[morph_many]` (кроме [отношений, выбирающих одну запись из многих](#has-one-of-many)). Ключи наследуются от этих двух отношений, поэтому атрибуты отношений через промежуточную модель не принимают опции для ключей.

Атрибут `#[has_one_through]` работает по той же схеме, когда связанная строка может быть только одна. Например, через автомобиль механика можно получить владельца этого автомобиля:

```rust
#[has_one]
pub car: HasOne<Option<Car>>,
#[has_one_through(Mechanic::car, Car::owner)]
pub car_owner: HasOneThrough<Option<Owner>>,
```

Чтобы выбрать одну из нескольких строк через промежуточную модель (например, найти последний deploy проекта по всем окружениям), укажите опцию [`latest_of_many`](#has-one-of-many) прямо в `#[has_one_through]`. Для второго шага здесь не подходит отношение с `latest_of_many`:

```rust
#[has_one_through(
    Project::environments,
    Environment::deployments,
    latest_of_many,
)]
pub latest_deployment: HasOneThrough<Option<Deployment>>,
```

Отношение через промежуточную модель поддерживает запросы и жадную загрузку так же, как `#[has_many]` или `#[has_one]`. Поле `project.deployments` даёт доступ к загруженным deploy, вызов `project.deployments()` строит запрос, а дескриптор `Project::deployments` работает с `with`, `has` и `with_count`. Запрос присоединяет промежуточную таблицу, поэтому можно фильтровать и по её столбцам. Например, можно выбрать только deploy из окружения production:

```rust
let deployments = project
    .deployments()
    .filter(Environment::name.eq("production"))
    .get()
    .await?;
```

Отношение через промежуточную модель доступно только для чтения. По нему нельзя определить, к какому окружению относится новый deploy. Создавайте deploy через соответствующее окружение (`create!(environment.deployments() { .. })`). При попытке создать deploy через `project.deployments()` Laravel вернёт ошибку до вставки строки и укажет в сообщении `Environment::deployments`.

<a name="filtered-relationships"></a>
### Отношения с фильтром

Иногда нужно именованное отношение, которое возвращает лишь часть связанных строк, например опубликованные записи пользователя или его роли с правами администратора. Объявите такое отношение рядом с отношением без фильтра и передайте условие `filter` в атрибут:

```rust
// src/models/user.rs
use laravel::model::{HasMany, model};

use crate::models::Post;

#[model]
pub struct User {
    pub id: i64,
    // ...

    #[has_many]
    pub posts: HasMany<Post>,
    #[has_many(filter = !Post::published_at.is_null())]
    pub published_posts: HasMany<Post>,
}
```

Laravel применяет фильтр отношения при запросе, подсчёте и загрузке связанных записей. Например, `with(User::published_posts)` загружает только опубликованные записи, но возвращает и пользователей, которые ещё ничего не опубликовали.

Чтобы жадно загрузить отношение и исключить модели без связанных записей, используйте `with_required`. В этом примере Laravel возвращает только пользователей, у которых есть хотя бы одна опубликованная запись, и загружает их опубликованные записи:

```rust
use crate::models::User;

let authors = User::query()
    .with_required(User::published_posts)
    .get()
    .await?;
```

Выражение `filter`, как и `query().filter(...)`, использует типизированные столбцы. Имена столбцов и типы значений проверяются на этапе компиляции. Условия можно объединять оператором `&` или получать вызовом [scope](models.md#scopes), как в `filter = Post::published()`. Во всех атрибутах отношений, кроме `#[morph_to]`, можно задать `filter`.

#### Фильтрация по столбцам промежуточной таблицы

В `#[belongs_to_many]` опция `filter` может накладывать условия и на столбцы [строки промежуточной таблицы](#defining-join-row-models). Например, это отношение возвращает только те роли, для которых в строке `role_user`, связывающей роль с пользователем, указано `level = "admin"`:

```rust
#[belongs_to_many(filter = Membership::level.eq("admin"))]
pub admin_roles: BelongsToMany<Role, Membership>,
```

#### Создание и обновление записей через отношения с фильтром

Когда вы создаёте запись через отношение с фильтром, Laravel автоматически заполняет столбцы, для которых задано условие `eq`, чтобы вставленная строка прошла фильтр:

```rust
use laravel::model::create;

// Automatically sets `approved` to `true`...
let comment = create!(post.approved_comments() { body: "Thanks!" }).await?;

// Automatically sets `level` to `"admin"` on the join row...
user.admin_roles().attach(&role).await?;
```

Столбцы из фильтров без проверки на равенство, например `!Post::published_at.is_null()`, Laravel автоматически не заполняет. Поэтому публикация, созданная через `user.published_posts()`, останется черновиком, пока вы сами не зададите `published_at`.

В отношении `#[belongs_to_many]` с фильтром Laravel обновляет или удаляет только те строки промежуточной таблицы, которые проходят фильтр:

```rust
// Replaces only the user's admin roles, leaving non-admin roles intact...
user.admin_roles().sync(&input.role_ids).await?;
```

Каждой роли пользователя соответствует одна строка в `role_user`, поэтому вызов `attach` для роли, которая уже назначена пользователю с другим уровнем доступа, нарушит ограничение уникального индекса. Чтобы повысить уровень доступа для уже назначенной роли, обновите строку промежуточной таблицы через отношение без фильтра:

```rust
use laravel::model::joined;

user.roles()
    .update_join_row(&role, joined!(Membership { level: "admin" }))
    .await?;
```

#### Сочетание фильтров с другими отношениями

Можно сочетать `filter` с [отношениями, выбирающими одну запись из многих](#has-one-of-many), и с [отношениями через промежуточную модель](#has-many-through):

```rust
// Selects the latest published post...
#[has_one(latest_of_many, filter = !Post::published_at.is_null())]
pub latest_published_post: HasOne<Option<Post>>,

// Fetches comments only on the user's published posts...
#[has_many_through(User::published_posts, Post::comments)]
pub published_comments: HasManyThrough<Comment>,
```

[Вложенные привязки моделей к маршрутам](models.md#nested-models) через отношение с фильтром тоже находят только строки, которые проходят фильтр.

<a name="querying-related-models"></a>
## Запросы к связанным моделям

Если вызвать отношение как метод, он вернёт построитель запроса с ограничением по текущей родительской модели. Например, `user.posts()` возвращает `db::Builder<Post>`, который выбирает публикации этого пользователя и поддерживает все операции [построителя запросов](queries.md). Этот обработчик возвращает черновики вошедшего пользователя, начиная с самых свежих:

```rust
use laravel::prelude::*;

use crate::models::{Post, User};

pub async fn drafts(
    Authenticated(user): Authenticated<User>,
) -> laravel::Result<Json<Vec<Post>>> {
    let drafts = user
        .posts()
        .filter(Post::published_at.is_null())
        .order_by(Post::created_at.desc())
        .get()
        .await?;

    Ok(Json(drafts))
}
```

Точно так же можно подсчитать или удалить связанные строки:

```rust
let count = user.posts().count().await?;

user.posts().filter(Post::votes.lt(-10)).delete().await?;
```

Laravel заключает условия каждого вызова `filter` в отдельные скобки, поэтому даже при объединении условий через `|` запрос выбирает только публикации этого пользователя. Выражение `user.posts().filter(Post::votes.gt(100) | Post::title.eq("Hello"))` никогда не найдёт публикацию другого пользователя.

Для отношения `#[belongs_to_many]` метод возвращает `model::ManyToMany`. Он позволяет [изменять промежуточную таблицу](#attaching-and-syncing-join-rows) и вызывать методы вроде `get()` и `count()` напрямую. Чтобы добавить к запросу операции вроде `filter` или `order_by`, сначала вызовите `query()`:

```rust
let post = Post::find_or_fail(1).await?;

let tags = post.tags().query().order_by(Tag::name).get().await?;
```

<a name="filtering-by-related-rows"></a>
## Фильтрация по связанным строкам

Чтобы отфильтровать результаты запроса модели по наличию связанных записей, используйте `has`, `has_where`, `doesnt_have` и `doesnt_have_where`:

```rust
use crate::models::{Post, User};

let authors = User::query()
    .has(User::posts)
    .get()
    .await?;

let popular = User::query()
    .has_where(User::posts, Post::votes.gt(10))
    .get()
    .await?;

let lurkers = User::query()
    .doesnt_have(User::posts)
    .get()
    .await?;

let unrecognized = User::query()
    .doesnt_have_where(User::posts, Post::votes.gt(10))
    .get()
    .await?;
```

`User::posts.exists()` выполняет ту же проверку и возвращает условие типа `db::Condition`, которое можно комбинировать с помощью `|`, `&` и `!` или вложить в `has_where`. Первый запрос в примере находит пользователей, у которых есть публикация или адрес, оканчивающийся на `@laravel.com`, а второй — пользователей хотя бы с одной публикацией, у которой есть комментарии:

```rust
let users = User::query()
    .filter(User::posts.exists() | User::email.ends_with("@laravel.com"))
    .get()
    .await?;

let commented = User::query()
    .has_where(User::posts, Post::comments.exists())
    .get()
    .await?;
```

`exists_where` возвращает проверку `has_where` в виде условия. Его можно объединить с другими фильтрами, в том числе через `|`. Например, этот запрос находит пользователей, у которых есть публикация с более чем 10 голосами или адрес, оканчивающийся на `@laravel.com`:

```rust
let users = User::query()
    .filter(
        User::posts.exists_where(Post::votes.gt(10))
            | User::email.ends_with("@laravel.com"),
    )
    .get()
    .await?;
```

<a name="filtering-by-the-number-of-related-rows"></a>
### Фильтрация по числу связанных строк

Если проверки наличия хотя бы одной связанной строки недостаточно (например, для рейтинга авторов с тремя и более публикациями), используйте `User::posts.count()` и сравните результат с числом:

```rust
use crate::models::{Post, User};

let prolific = User::query()
    .filter(User::posts.count().ge(3))
    .get()
    .await?;
```

Чтобы подсчитать только связанные строки, которые удовлетворяют условию, используйте `count_where`. Например, этот запрос находит пользователей, у которых есть не меньше трёх публикаций с более чем 10 голосами у каждой:

```rust
let popular = User::query()
    .filter(User::posts.count_where(Post::votes.gt(10)).ge(3))
    .get()
    .await?;
```

Сравнение числа связанных строк возвращает обычное условие `db::Condition`. Его можно объединить с другими условиями через `|` или вложить в `has_where`. Первый запрос находит пользователей, у которых ровно одна публикация или адрес, оканчивающийся на `@laravel.com`, а второй — пользователей, у которых есть публикация хотя бы с пятью комментариями:

```rust
let users = User::query()
    .filter(User::posts.count().eq(1) | User::email.ends_with("@laravel.com"))
    .get()
    .await?;

let discussed = User::query()
    .has_where(User::posts, Post::comments.count().ge(5))
    .get()
    .await?;
```

Число связанных записей можно передать в `order_by`, чтобы отсортировать по нему модели. Например, этот запрос возвращает десять пользователей с наибольшим числом публикаций:

```rust
let busiest = User::query()
    .order_by(User::posts.count().desc())
    .limit(10)
    .get()
    .await?;
```

Число связанных записей можно сравнивать с целыми числами через `eq`, `ne`, `lt`, `le`, `gt`, `ge` и `between`. Модели также можно фильтровать и сортировать по [сумме, среднему, минимуму или максимуму](#other-aggregate-functions) значений в связанных строках.

<a name="eager-loading"></a>
## Жадная загрузка

Допустим, вы выводите список из 25 публикаций с именами авторов. Если запрашивать автора каждой публикации внутри цикла, получится 26 запросов: один за публикациями и по одному за автором каждой из них. Жадная загрузка сокращает их число до двух. Передайте отношение в `with`, чтобы загрузить его для всех моделей, которые вернёт запрос:

```rust
use crate::models::Post;

let posts = Post::query().with(Post::user).get().await?;

for post in &posts {
    println!("{} by {}", post.title, post.user.name);
}
```

Laravel сначала выполняет запрос к `posts`, затем одним запросом получает всех пользователей, на которых ссылаются публикации, и заполняет поле `user` каждой публикации. Чтобы жадно загрузить несколько отношений сразу, передайте их кортежем. Для каждого отношения выполнится один запрос:

```rust
let posts = Post::query()
    .with((Post::user, Post::comments))
    .get()
    .await?;
```

<a name="nested-eager-loading"></a>
### Вложенная жадная загрузка

Чтобы жадно загрузить отношения связанных моделей, вызовите `with` у дескриптора отношения. Например, этот запрос загружает публикации каждого пользователя вместе с комментариями и тегами каждой публикации:

```rust
use crate::models::{Post, User};

let users = User::query()
    .with(User::posts.with((Post::comments, Post::tags)))
    .get()
    .await?;
```

<a name="constraining-eager-loads"></a>
### Ограничения при жадной загрузке

В списке авторов могут показываться только опубликованные записи. Чтобы загрузить их для каждого пользователя, используйте `with_where`. В список авторов попадут и пользователи, которые ещё ничего не опубликовали. Список записей у них будет пустым:

```rust
use crate::models::{Post, User};

let users = User::query()
    .with_where(User::posts, Post::published_at.is_not_null())
    .get()
    .await?;
```

Чтобы вывести только пользователей, у которых есть хотя бы одна запись, используйте `with_required`. Laravel загрузит все их записи, включая черновики:

```rust
let authors = User::query().with_required(User::posts).get().await?;
```

Если в список должны попасть только авторы, у которых есть хотя бы одна опубликованная запись, используйте `with_required_where`. Laravel применяет условие и при поиске авторов, и при загрузке их записей, поэтому черновики в результат не попадут:

```rust
let authors = User::query()
    .with_required_where(User::posts, Post::published_at.is_not_null())
    .get()
    .await?;
```

Чтобы также отсортировать записи или ограничить их число, передайте замыкание в метод `query` отношения. Например, этот запрос загружает три последние опубликованные записи каждого пользователя:

```rust
let users = User::query()
    .with(User::posts.query(|posts| {
        posts
            .filter(!Post::published_at.is_null())
            .order_by(Post::published_at.desc())
            .limit(3)
    }))
    .get()
    .await?;
```

При жадной загрузке `limit` и `offset` применяются отдельно к каждой родительской записи, поэтому у каждого пользователя загрузится до трёх публикаций. Если ограничиваете число записей при жадной загрузке, всегда задавайте `order_by`, чтобы выборка была детерминированной.

Методы `with` и `query` можно вызывать в цепочке в любом порядке, а ограничения можно задавать на нескольких уровнях вложенности. Например, этот запрос загружает три последние опубликованные записи каждого пользователя и только одобренные комментарии к ним:

```rust
use crate::models::{Comment, Post, User};

let users = User::query()
    .with(
        User::posts
            .query(|posts| {
                posts
                    .filter(!Post::published_at.is_null())
                    .order_by(Post::published_at.desc())
                    .limit(3)
            })
            .with(Post::comments.query(|comments| {
                comments.filter(Comment::approved.eq(true))
            })),
    )
    .get()
    .await?;
```

<a name="counting-related-rows"></a>
### Подсчёт связанных строк

Чтобы узнать число связанных записей без их загрузки, вызовите `with_count` у запроса и прочитайте результат методом `count()` у поля отношения:

```rust
use crate::models::Post;

let posts = Post::query().with_count(Post::comments).get().await?;

for post in &posts {
    println!("{} has {} comments", post.title, post.comments.count());
}
```

Чтобы подсчитать только строки, которые удовлетворяют условию, используйте `with_count_where`. Например, этот запрос подсчитывает одобренные комментарии к каждой публикации:

```rust
use crate::models::{Comment, Post};

let posts = Post::query()
    .with_count_where(Post::comments, Comment::approved.eq(true))
    .get()
    .await?;
```

<a name="other-aggregate-functions"></a>
### Сумма, минимум, максимум, среднее и проверка наличия

Помимо подсчёта строк, Laravel может вычислять сумму, среднее, минимум и максимум по столбцам связанной модели, не загружая сами строки. Например, для списка авторов можно получить общее число голосов за публикации каждого пользователя и метку времени его последней публикации. Для этого вызовите `with_sum`, `with_max`, `with_min` или `with_avg` и прочитайте значение соответствующим методом поля отношения:

```rust
use laravel::time::Timestamp;

use crate::models::{Post, User};

let users = User::query()
    .with_sum(User::posts, Post::votes)
    .with_max(User::posts, Post::published_at)
    .get()
    .await?;

for user in &users {
    let votes: i64 = user.posts.sum(Post::votes);
    let latest: Option<Timestamp> = user.posts.max(Post::published_at);
}
```

Тип возвращаемого значения зависит от агрегатной функции и типа столбца:

| Метод | Столбцы | Возвращаемый тип |
| --- | --- | --- |
| `sum(column)` | Числовые столбцы | `i64` для целых чисел, `f64` для чисел с плавающей точкой, `Decimal` для десятичных чисел (`0`, если связанных строк нет) |
| `avg(column)` | Числовые столбцы | `Option<f64>` |
| `max(column)`, `min(column)` | Числа, текст, даты и время | `Option<T>` для внутреннего типа столбца |

Чтобы отсортировать или отфильтровать результаты запроса к родительской модели, можно также вызвать `sum`, `avg`, `min` или `max` у самого отношения. Доступны те же сравнения, что и при [фильтрации по числу связанных строк](#filtering-by-the-number-of-related-rows). Если у модели нет связанных строк, `sum` даёт `0`, а `avg`, `min` и `max` — `NULL`. Чтобы исключить такие модели, добавьте `.has(...)`:

```rust
let top_authors = User::query()
    .with_sum(User::posts, Post::votes)
    .order_by(User::posts.sum(Post::votes).desc())
    .paginate(25)
    .await?;

let admired = User::query()
    .filter(User::posts.avg(Post::votes).ge(10.0))
    .get()
    .await?;
```

Чтобы проверить наличие хотя бы одной связанной строки, используйте `with_exists` и прочитайте логическое значение через `exists()`. Как и `with_count`, этот метод принимает одно отношение или кортеж отношений:

```rust
let users = User::query()
    .with_exists((User::posts, User::profile))
    .get()
    .await?;

let writers = users
    .iter()
    .filter(|user| user.posts.exists())
    .count();
```

Все агрегатные методы принимают отношения с ограничениями. Агрегаты можно вычислять и по [столбцам промежуточной таблицы](#defining-join-row-models), например вызовом `with_max(User::roles, Membership::expires_at)`. В одном поле отношения могут одновременно храниться результаты нескольких вычислений (например, `with_count(User::posts)` и `with_sum(User::posts, Post::votes)`).

Запросы к моделям заполняют поля по всем столбцам модели, поэтому в них недоступны методы `select` и `add_select`. Агрегатных методов отношений обычно достаточно для сводных представлений. Если нужен произвольный набор столбцов или выражений, выполните запрос через [`db::table`](queries.md#retrieving-rows) и получите результат в виде структуры с derive `db::FromRow`.

<a name="loading-into-models-you-already-have"></a>
### Загрузка отношений для уже полученных моделей

Если у вас уже есть модель (например, полученная через [привязку модели к маршруту](models.md#route-model-binding)) или `Vec` моделей, вызовите `load`. Передайте ему любое отношение или кортеж, которые принимает `with`:

```rust
use laravel::inertia::{self, Page, props};

use crate::models::{Post, User};

pub async fn show(mut user: User) -> laravel::Result<Page> {
    user.load(User::posts.with(Post::comments)).await?;

    Ok(inertia::render("Users/Show", props! { user }))
}
```

```rust
let mut users = User::all().await?;

users.load((User::posts, User::profile)).await?;
```

Чтобы загрузить только опубликованные записи, вызовите `load_where` у отдельного пользователя или у списка пользователей:

```rust
users.load_where(User::posts, Post::published_at.is_not_null()).await?;
```

Чтобы также отсортировать записи или ограничить их число, передайте в `load` [отношение с ограничениями](#constraining-eager-loads):

```rust
user.load(User::posts.query(|posts| {
    posts
        .filter(Post::published_at.is_not_null())
        .order_by(Post::published_at.desc())
        .limit(5)
}))
.await?;
```

`load` всегда выполняет запрос и заменяет ранее загруженные значения. Если у части моделей отношение уже может быть загружено, используйте `load_missing`. Допустим, helper выводит публикации с их авторами, а часть вызывающего кода уже жадно загрузила `Post::user`. Тогда `load_missing` запросит только недостающих авторов. Если у всех публикаций авторы уже загружены, запроса не будет вовсе:

```rust
use laravel::inertia::{self, Page, props};

use crate::models::Post;

pub async fn render_feed(mut posts: Vec<Post>) -> laravel::Result<Page> {
    posts.load_missing(Post::user).await?;

    Ok(inertia::render("Posts/Feed", props! { posts }))
}
```

Уже загруженные отношения пропускаются на каждом уровне вложенности. В этом примере публикации загружаются только для пользователей, у которых они ещё не загружены. Затем комментарии загружаются для всех публикаций, у которых их ещё нет в памяти, включая публикации, загруженные ранее:

```rust
users.load_missing(User::posts.with(Post::comments)).await?;
```

#### Загрузка результатов подсчёта и других агрегатов

`load_count` подсчитывает связанные строки для уже полученных моделей, как `with_count` при запросе. Методы `load_exists`, `load_sum`, `load_max`, `load_min` и `load_avg` тоже работают с отдельными моделями и со срезами `Vec`. Этот обработчик выводит пользователя, полученного через привязку модели к маршруту, число его публикаций и суммарное число голосов за них:

```rust
use laravel::inertia::{self, Page, props};

use crate::models::{Post, User};

pub async fn show(mut user: User) -> laravel::Result<Page> {
    user.load_count(User::posts).await?;
    user.load_sum(User::posts, Post::votes).await?;

    Ok(inertia::render("Users/Show", props! { user }))
}
```

Эти методы можно вызывать и у поля уже загруженного отношения. Например, загрузив публикации пользователя, можно подсчитать комментарии к каждой из них:

```rust
user.load(User::posts).await?;
user.posts.load_count(Post::comments).await?;
```

Подсчёт через [`with_count`](#counting-related-rows) не помечает само отношение как загруженное, поэтому `load_missing` всё равно загрузит связанные модели. Ограничения, переданные в `load_missing`, действуют только для моделей, у которых отношение ещё не загружено. У остальных моделей загруженные записи сохранятся, пока вы не вызовете `load`.

<a name="reading-loaded-relationships"></a>
### Чтение загруженных отношений

При разыменовании загруженного поля отношения вы получаете непосредственно хранимое значение (`User` для `BelongsTo<User>`, `&[Comment]` для `HasMany<Comment>`):

```rust
let post = Post::query().with((Post::user, Post::comments)).find_or_fail(1).await?;

let author = &post.user.name;
let count = post.comments.len();

for comment in &post.comments {
    // ...
}
```

Чтение незагруженного отношения вызывает панику. Сообщение подскажет, какой вызов жадной загрузки добавить:

```text
Post::comments isn't loaded; add `.with(Post::comments)` to the query
```

Если заранее неизвестно, загружено ли отношение, проверьте это через `is_loaded()` или прочитайте его через `try_loaded()`. Этот метод возвращает `Option<&T>` без паники:

```rust
if post.user.is_loaded() {
    println!("Author: {}", post.user.name);
}

if let Some(comments) = post.comments.try_loaded() {
    println!("{} comments loaded", comments.len());
}
```

Если вы загрузили само отношение без вызовов `with_count` или `with_exists`, методы `post.comments.count()` и `post.comments.exists()` используют загруженные записи. Если прочитать любой другой агрегат (`sum`, `max`, `min` или `avg`), который вы не запросили, возникнет паника. В сообщении будет указан точный вызов, который нужно добавить (например, ``add `.with_max(User::posts, Post::votes)` to the query``).

<a name="creating-related-models"></a>
## Создание и обновление связанных моделей

Чтобы вставить дочернюю запись для существующей родительской записи, передайте запрос к отношению родительской модели в `create!`. Laravel заполнит внешний ключ (`post_id`) автоматически:

```rust
use laravel::model::create;
use laravel::prelude::*;

use crate::models::{Post, User};

pub async fn store(
    post: Post,
    Authenticated(user): Authenticated<User>,
) -> laravel::Result<Redirect> {
    create!(post.comments() { body: "First!", user: &user }).await?;

    Ok(Redirect::back())
}
```

При создании записей через отношение можно также передать [структуру для заполнения полей](models.md#fill-structs) (`create!(post.comments() { ..input })`) или список записей:

```rust
let comments = create!([
    post.comments() { body: "One", user: &user },
    post.comments() { body: "Two", user: &user },
])
.await?;
```

При создании через отношение `#[belongs_to_many]` макрос `create!` вставляет и новую связанную модель, и строку, которая привязывает её в промежуточной таблице:

```rust
let tag = create!(post.tags() { name: "Rust" }).await?;
```

Если нужно собрать запрос на вставку динамически, вызовите `post.comments().create()`. Он вернёт построитель с уже заполненными полями. Чтобы вставить список записей из построителей или структур для заполнения полей в одной транзакции, используйте `create_many`:

```rust
let comment = post
    .comments()
    .create()
    .body("Nice post!")
    .user(&user)
    .await?;

let tags = post
    .tags()
    .create_many([
        Tag::create().name("Rust"),
        Tag::create().name("Laravel"),
    ])
    .await?;
```

Родительскую запись и связанные с ней модели можно вставить одним вызовом `create!`. Для этого передайте вложенный литерал структуры в поле отношения. Все записи вставляются в одной транзакции, а поле отношения заполняется в памяти:

```rust
let post = create!(Post {
    title: "Hello",
    user: User {
        name: "Abigail",
        email: "abigail@laravel.com",
        password: "secret",
    },
})
.await?;
```

Подробнее о вложенном и пакетном создании читайте в разделе [«Совместное создание связанных моделей»](models.md#creating-related-models-together).

Чтобы сменить родительскую модель в отношении `#[belongs_to]` (например, передать публикацию другому автору), присвойте полю новую родительскую модель в `update!`:

```rust
use laravel::model::update;

update!(post { user: &user }).await?;
```

Laravel обновит `user_id` в базе данных и `post.user` в памяти, поэтому поле можно сразу прочитать без дополнительного запроса.

<a name="attaching-and-syncing-join-rows"></a>
## Добавление и синхронизация строк промежуточной таблицы

В отношениях «один ко многим» внешний ключ хранится прямо в дочерней таблице. В отношениях «многие ко многим» связи хранятся в промежуточной таблице (например, `post_tag` связывает `posts` и `tags`). У самого отношения `#[belongs_to_many]` есть helper-методы, которые избавляют от ручной вставки и удаления строк. Эти методы добавляют и удаляют связи, синхронизируют их набор, переключают наличие связи и обновляют строки промежуточной таблицы.

Чтобы связать с моделью одну или несколько записей, передайте в `attach` модель, первичный ключ либо массив, `Vec` или срез моделей или ключей:

```rust
post.tags().attach(&rust).await?;
post.tags().attach([&rust, &release]).await?;
post.tags().attach([1, 2]).await?;
```

Чтобы удалить связи из промежуточной таблицы, сохранив сами связанные модели, вызовите `detach`. Этот метод принимает те же аргументы, что и `attach`, и возвращает число удалённых строк промежуточной таблицы:

```rust
post.tags().detach(&release).await?;
post.tags().detach([1, 2]).await?;
```

Если форма передаёт полный набор записей, которые должны быть связаны с моделью, например все выбранные при редактировании публикации теги, используйте `sync`. Метод добавляет связи для ID, которых ещё нет среди связанных записей, и удаляет существующие связи с записями, которых нет в списке:

```rust
use laravel::prelude::*;

use crate::models::Post;

#[laravel::input]
#[validate(anyone)]
pub struct PostTags {
    pub tag_ids: Vec<i64>,
}

pub async fn update(post: Post, Valid(input): Valid<PostTags>) -> laravel::Result<Redirect> {
    post.tags().sync(&input.tag_ids).await?;

    Ok(Redirect::back())
}
```

Если часть нужных тегов уже может быть привязана к публикации, используйте `attach_missing`, чтобы добавить недостающие теги и сохранить все существующие связи:

```rust
post.tags().attach_missing([2, 3]).await?;
```

Чтобы переключить наличие связи для набора записей, то есть удалить существующие связи и добавить недостающие, вызовите `toggle`:

```rust
post.tags().toggle([&rust, &release]).await?;
```

Методы `attach_missing`, `sync` и `toggle` возвращают структуру `model::SyncChanges` со списками ключей в полях `attached`, `detached` и `updated`:

```rust
let changes = post.tags().sync([2, 3]).await?;

if !changes.attached.is_empty() {
    // Notify followers of the new tags...
}
```

Чтобы заполнить дополнительные столбцы при добавлении связей, передайте каждую модель или ключ в паре с `db::values!`. Методы `attach` и `toggle` записывают эти значения только в новые строки. Методы `attach_missing` и `sync` также обновляют эти столбцы в существующих строках, соответствующих переданным ключам:

```rust
use laravel::db;

post.tags()
    .attach((&rust, db::values! { pinned: true }))
    .await?;

post.tags()
    .sync([
        (&release, db::values! { pinned: true }),
        (&rust, db::values! { pinned: false }),
    ])
    .await?;
```

Чтобы обновить дополнительные столбцы существующей строки промежуточной таблицы без добавления и удаления связей, вызовите `update_join_row`:

```rust
post.tags()
    .update_join_row(&rust, db::values! { pinned: true })
    .await?;
```

Чтобы читать эти столбцы вместе со связанными моделями и проверять их имена и типы на этапе компиляции, опишите их в [модели строки промежуточной таблицы](#defining-join-row-models).

<a name="defining-join-row-models"></a>
## Определение моделей строк промежуточной таблицы

В промежуточной таблице часто хранятся и другие данные помимо двух внешних ключей. Например, срок действия роли пользователя можно хранить в столбце `expires_at` таблицы `role_user`. Чтобы читать дополнительные столбцы вместе со связанными моделями, объявите структуру с атрибутом `#[join_row]` и полем для каждого нужного столбца:

```rust
// src/models/membership.rs
use laravel::model::join_row;
use laravel::time::Timestamp;

#[join_row(table = "role_user")]
pub struct Membership {
    pub level: String,
    pub expires_at: Option<Timestamp>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}
```

Укажите только нужные столбцы промежуточной таблицы. По соглашению имя таблицы совпадает с именем структуры в змеином регистре (`role_user` для `RoleUser`). Чтобы задать другое имя таблицы, используйте `#[join_row(table = "..")]`. Типы полей, атрибуты `#[column("..")]` и `#[default]`, а также метки времени `created_at` и `updated_at` работают по тем же правилам, что и у обычной модели. Атрибут `#[join_row]` автоматически генерирует реализации trait `Clone`, `Debug` и `Serialize`, поэтому атрибуты строки [сериализуются под ключом `join`](#serializing-relationships).

При объявлении отношения укажите структуру строки промежуточной таблицы вторым параметром типа с обеих сторон отношения. Имя таблицы наследуется от этой структуры автоматически:

```rust
// src/models/user.rs
use laravel::model::{BelongsToMany, model};

use crate::models::{Membership, Role};

#[model]
pub struct User {
    pub id: i64,
    // ...

    #[belongs_to_many]
    pub roles: BelongsToMany<Role, Membership>,
}
```

```rust
// src/models/role.rs
#[model]
pub struct Role {
    pub id: i64,
    pub name: String,

    #[belongs_to_many]
    pub users: BelongsToMany<User, Membership>,
}
```

<a name="accessing-join-row-attributes"></a>
### Доступ к атрибутам строк промежуточной таблицы

При жадной загрузке каждый элемент `user.roles` имеет тип `model::Joined<Role, Membership>`. При разыменовании он даёт доступ к `Role`, а через `.join` доступны атрибуты строки промежуточной таблицы:

```rust
pub async fn show(mut user: User) -> laravel::Result<Page> {
    user.load(User::roles).await?;

    let admin_until = user
        .roles
        .iter()
        .find(|role| role.name == "admin")
        .and_then(|role| role.join.expires_at);

    Ok(inertia::render("Users/Show", props! { user, admin_until }))
}
```

Поскольку `Joined<Role, Membership>` при разыменовании даёт доступ к `Role`, к полям и методам роли можно обращаться напрямую. Ссылку `&Joined<Role, Membership>` можно передать везде, где ожидается `&Role`, а методы записи отношения принимают её напрямую:

```rust
let role = &user.roles[0];

println!("{} ({})", role.name, role.join.level);

audit_role(role); // accepts `&Role`

user.roles().detach(role).await?;
```

<a name="querying-join-rows-directly"></a>
### Прямые запросы к строкам промежуточной таблицы

Чтобы запросить роли пользователя вместе со строками промежуточной таблицы и не загружать их в `user` (например, при разбивке длинного списка на страницы), вызовите у отношения `joined()`. При необходимости дополните запрос через `query`, затем вызовите `get`, `first`, `paginate`, `simple_paginate` или `cursor`. Например, этот запрос выводит роли пользователя по 15 на страницу, сортирует их по времени назначения и возвращает каждую `Role` в паре с её строкой `Membership`:

```rust
let roles = user
    .roles()
    .joined()
    .query(|roles| roles.order_by(Membership::created_at.desc()))
    .paginate(15)
    .await?;
```

Методы `find` и `find_or_fail` получают по первичному ключу одну связанную модель вместе со строкой промежуточной таблицы. Если записи не связаны, `find` возвращает `None`:

```rust
let expires_at = user
    .roles()
    .joined()
    .find(2)
    .await?
    .and_then(|role| role.join.expires_at);
```

Прямой вызов `user.roles().get()` по-прежнему возвращает обычные модели `Role` без строк промежуточной таблицы.

<a name="filtering-by-join-row-columns"></a>
### Фильтрация и сортировка по столбцам промежуточной таблицы

Атрибут `#[join_row]` генерирует типизированные константы для столбцов (например, `Membership::expires_at`). Их можно использовать в любом запросе, который присоединяет промежуточную таблицу: в запросах через отношения, при жадной загрузке с ограничениями и в вызовах `has_where`, `doesnt_have_where` и `with_count`. Scope для повторного использования и методы экземпляра можно объявлять прямо в структуре строки промежуточной таблицы:

```rust
use laravel::db::Condition;

impl Membership {
    /// Memberships that haven't expired...
    pub fn current() -> Condition {
        Membership::expires_at.is_null() | Membership::expires_at.gt(laravel::now())
    }

    /// Whether this membership hasn't expired...
    pub fn is_current(&self) -> bool {
        self.expires_at
            .is_none_or(|expires_at| expires_at > laravel::now().timestamp())
    }
}

// Load the user's active roles, newest first...
let user = User::query()
    .with(User::roles.query(|roles| {
        roles
            .filter(Membership::current())
            .order_by(Membership::created_at.desc())
    }))
    .find_or_fail(1)
    .await?;

// Find users with an active admin role...
let admins = User::query()
    .has_where(User::roles, Role::name.eq("admin") & Membership::current())
    .get()
    .await?;

// Find users with no active roles...
let lapsed = User::query()
    .doesnt_have_where(User::roles, Membership::current())
    .get()
    .await?;
```

После загрузки `user.roles` метод `is_current` позволяет в памяти отсеять роли с истёкшим сроком действия:

```rust
let expired: Vec<&str> = user
    .roles
    .iter()
    .filter(|role| !role.join.is_current())
    .map(|role| role.name.as_str())
    .collect();
```

Чтобы проверить, есть ли у пользователя действующая роль, не загружая все его роли (например, в policy авторизации), задайте фильтр в запросе к отношению и вызовите `exists`:

```rust
let is_admin = user
    .roles()
    .query()
    .filter(Role::name.eq("admin") & Membership::current())
    .exists()
    .await?;
```

Методы `latest`, `oldest`, `pluck` и `value` тоже принимают столбцы промежуточной таблицы:

```rust
let newest: Vec<String> = user
    .roles()
    .query()
    .latest(Membership::created_at)
    .pluck(Role::name)
    .await?;
```

<a name="writing-join-row-columns"></a>
### Запись в столбцы промежуточной таблицы

Чтобы заполнить столбцы промежуточной таблицы с проверкой типов на этапе компиляции, передайте каждую связанную модель в паре со значениями из `joined!`. Здесь тоже работает стандартная сокращённая запись полей Rust:

```rust
use laravel::model::joined;
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct GrantRole {
    pub level: String,
}

pub async fn grant(
    user: User,
    role: Role,
    Valid(GrantRole { level }): Valid<GrantRole>,
) -> laravel::Result<Redirect> {
    user.roles()
        .attach((
            &role,
            joined!(Membership {
                level,
                expires_at: laravel::now().plus(30.days()),
            }),
        ))
        .await?;

    Ok(Redirect::back())
}
```

#### Синхронизация и обновление строк промежуточной таблицы

Передайте массив пар в `sync` либо передайте связанную модель и значения из `joined!` в `update_join_row`:

```rust
user.roles()
    .sync([
        (1, joined!(Membership { level: "owner", expires_at: None })),
        (
            2,
            joined!(Membership {
                level: "member",
                expires_at: laravel::now().plus(7.days()),
            }),
        ),
    ])
    .await?;

user.roles()
    .update_join_row(&role, joined!(Membership { expires_at: None }))
    .await?;
```

Если список ролей со значениями столбцов промежуточной таблицы формируется динамически, соберите пары в `Vec` и передайте его в `sync`:

```rust
let memberships: Vec<_> = input
    .roles
    .into_iter()
    .map(|role| {
        (
            role.id,
            joined!(Membership {
                level: role.level,
                expires_at: role.expires_at,
            }),
        )
    })
    .collect();

user.roles().sync(memberships).await?;
```

#### Частичное обновление со структурами для заполнения полей

Когда нужно обновить только часть полей, как в формах с методом `PATCH`, объявите для строки промежуточной таблицы [структуру для заполнения полей](models.md#fill-structs) с полями типа [`Sometimes`](models.md#updating-only-the-fields-a-request-sends). Укажите `..input` в конце `joined!`, чтобы поля, которых нет во входных данных, сохранили прежние значения:

```rust
use laravel::prelude::*;
use laravel::validation::Sometimes;

#[laravel::input(fills = Membership)]
#[validate(anyone)]
pub struct EditMembership {
    pub level: Sometimes<String>,
    pub expires_at: Sometimes<Option<Timestamp>>,
}

pub async fn update(
    user: User,
    role: Role,
    Valid(input): Valid<EditMembership>,
) -> laravel::Result<Redirect> {
    user.roles().update_join_row(&role, joined!(Membership { ..input })).await?;

    Ok(Redirect::back())
}
```

#### Динамическое формирование значений для промежуточной таблицы

Если набор записываемых столбцов определяется во время выполнения, вызовите `Membership::values()`. Этот метод вернёт построитель, у которого можно цепочкой вызывать методы для отдельных столбцов и `.fill(input)`. Построитель можно передать везде, где принимаются значения из `joined!`:

```rust
let mut values = Membership::values().fill(input);

if role.name == "admin" {
    values = values.expires_at(laravel::now().plus(30.days()));
}

user.roles().update_join_row(&role, values).await?;
```

#### Создание и привязка в одной транзакции

Чтобы атомарно создать новую роль и привязать её, заполнив столбцы промежуточной таблицы, выполните обе операции записи в одной [транзакции](database.md#transactions):

```rust
use laravel::db;
use laravel::model::create;

let role = db::transaction(async |_| {
    let role = create!(Role { name: "Billing" }).await?;

    user.roles().attach((&role, joined!(Membership { level: "owner" }))).await?;

    Ok(role)
})
.await?;
```

<a name="polymorphic-relationships"></a>
## Полиморфные отношения

Иногда одна модель может относиться к родительским моделям разных типов. Например, пользователи могут комментировать и публикации в блоге, и видео. При полиморфном отношении вместо отдельных таблиц `comments` используется одна общая таблица. Для каждого комментария в ней хранятся тип и ключ родительской записи.

В таблице `comments` есть столбцы для типа и ключа родительской записи. В построителе схемы helper `morphs` добавляет оба столбца и создаёт индекс по их паре:

```rust
tx.schema()
    .create("comments", |table| {
        table.id();
        table.text("body");
        table.morphs("commentable");
        table.timestamps();
    })
    .await?;
```

Вызов `morphs("commentable")` добавляет строковый столбец `commentable_type` и целочисленный столбец `commentable_id` типа BIGINT. Если у родительских записей ключи UUID или ULID, используйте `uuid_morphs` или `ulid_morphs`. Если родительская запись необязательна, используйте варианты с префиксом `nullable_`.

<a name="declaring-polymorphic-relationships"></a>
### Объявление полиморфных отношений

Сначала перечислите все родительские модели, к которым может относиться комментарий, в перечислении с атрибутом `#[morph]`. Каждый вариант содержит одну модель:

```rust
// src/models/comment.rs
use laravel::model::{MorphTo, MorphType, model, morph};
use laravel::time::Timestamp;

use crate::models::{Post, Video};

#[morph]
pub enum Commentable {
    Post(Post),
    Video(Video),
}

#[model]
pub struct Comment {
    pub id: i64,
    pub body: String,
    pub commentable_type: MorphType<Commentable>,
    pub commentable_id: i64,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,

    #[morph_to]
    pub commentable: MorphTo<Commentable>,
}
```

Поле с атрибутом `#[morph_to]` читает два столбца, названных по имени поля (`commentable_type` и `commentable_id`). Если родительская запись необязательна, оберните типы обоих столбцов и целевой тип отношения (`MorphTo<Option<Commentable>>`) в `Option`.

В столбце типа хранится имя полиморфного типа каждой модели. По умолчанию это имя структуры в змеином регистре (`post` для `Post`, `blog_post` для `BlogPost`). Чтобы задать другое имя (например, чтобы сохранить существующие значения в базе данных), добавьте к модели атрибут `#[model(morph = "..")]`:

```rust
#[model(morph = "clip")]
pub struct Video {
    // ...
}
```

Перечисление с атрибутом `#[morph]` задаёт полный набор допустимых родительских моделей. Тип `MorphType<Commentable>` декодирует и записывает только имена из перечисления (`post` и `clip`). У всех моделей в перечислении тип первичного ключа должен совпадать, а имена полиморфных типов должны различаться. Если позже вы переименуете структуру модели, сохраните её исходный идентификатор в базе данных с помощью `#[model(morph = "..")]`.

Затем объявите обратное отношение в каждой родительской модели. Укажите в `#[morph_many]` или `#[morph_one]` дескриптор `#[morph_to]` дочерней модели. Опечатка или ссылка на родительскую модель, которой нет в перечислении, приведёт к ошибке компиляции:

```rust
// src/models/post.rs
use laravel::model::{MorphMany, MorphOne, model};

use crate::models::{Comment, Image};

#[model]
pub struct Post {
    pub id: i64,
    pub title: String,

    #[morph_many(Comment::commentable)]
    pub comments: MorphMany<Comment>,
    #[morph_one(Image::imageable)]
    pub image: MorphOne<Option<Image>>,
}
```

Атрибуты `#[morph_many]` и `#[morph_one]` работают так же, как `#[has_many]` и `#[has_one]`, и автоматически фильтруют записи по полиморфному типу родительской модели. Поэтому комментарии к видео никогда не появятся у публикации с тем же ID:

```rust
let post = Post::query()
    .with((Post::comments, Post::image))
    .find_or_fail(id)
    .await?;

let recent = post
    .comments()
    .order_by(Comment::created_at.desc())
    .limit(10)
    .get()
    .await?;
```

Если столбец ключа родительской модели называется иначе, укажите `local_key`:

```rust
#[morph_many(Comment::commentable, local_key = "uuid")]
pub comments: MorphMany<Comment>,
```

В `#[morph_one]` также можно использовать [`latest_of_many`](#has-one-of-many) и другие опции `of_many`, чтобы выбрать одну нужную запись:

```rust
#[morph_one(Image::imageable, latest_of_many)]
pub latest_image: MorphOne<Option<Image>>,
```

<a name="loading-polymorphic-relationships"></a>
### Загрузка полиморфных отношений

Загружайте отношение `#[morph_to]` через `with` так же, как `#[belongs_to]`. При разыменовании загруженного поля вы получаете значение перечисления полиморфных типов. Чтобы обработать каждый тип родительской модели, используйте `match`:

```rust
use crate::models::{Comment, Commentable};

pub async fn index() -> laravel::Result<Page> {
    let comments = Comment::query()
        .with(Comment::commentable)
        .order_by(Comment::created_at.desc())
        .limit(50)
        .get()
        .await?;

    for comment in &comments {
        let title = match &*comment.commentable {
            Commentable::Post(post) => post.title.as_str(),
            Commentable::Video(video) => video.name.as_str(),
        };
    }

    Ok(inertia::render("Comments/Index", props! { comments }))
}
```

Загрузка обязательного отношения `MorphTo<Commentable>` завершится ошибкой, если комментарий ссылается на удалённую родительскую запись. Если такие комментарии возможны, используйте `MorphTo<Option<Commentable>>`.

Чтобы жадно загрузить нужные вложенные отношения для каждого варианта перечисления, добавьте вызов `morph_with` в цепочку для каждой целевой модели. Если отношение принадлежит модели, которой нет в перечислении полиморфных типов, код не скомпилируется. Пример ниже загружает все комментарии вместе с родительскими записями. Для публикаций он жадно загружает отношение `user`, а для видео — отношения `channel` и `tags`:

```rust
let comments = Comment::query()
    .with(
        Comment::commentable
            .morph_with(Post::user)
            .morph_with((Video::channel, Video::tags)),
    )
    .get()
    .await?;
```

Запрос для конкретного типа родительской модели можно настроить через `query::<T>`:

```rust
let comments = Comment::query()
    .with(
        Comment::commentable.query::<Post>(|posts| {
            posts.with(Post::user).with_count(Post::comments)
        }),
    )
    .get()
    .await?;
```

Для жадной загрузки отношений у уже полученных моделей методы `load` и `load_missing` принимают те же дескрипторы. Вызов `comment.commentable().first()` запрашивает родительскую запись отдельного комментария по мере необходимости:

```rust
// Eager-load missing parents (and each post's author) onto an existing collection...
comments
    .load_missing(Comment::commentable.morph_with(Post::user))
    .await?;

// Fetch a single comment's parent on demand...
match comment.commentable().first().await? {
    Some(Commentable::Post(post)) => {
        // ...
    }
    Some(Commentable::Video(video)) => {
        // ...
    }
    None => {
        // The parent was deleted or the morph columns are null...
    }
}
```

Атрибут `#[morph_to]` указывает на одну запись, поэтому передача этого отношения в `with_count` приведёт к ошибке компиляции. Используйте `has`.

<a name="filtering-polymorphic-relationships"></a>
### Фильтрация по модели, на которую указывает отношение

`has(Comment::commentable)` находит комментарии, у которых есть родительская запись, а `doesnt_have` — комментарии без неё. Чтобы фильтровать по столбцам конкретного типа родительской модели, ограничьте отношение вызовом `of::<Post>()`. И `has_where`, и `doesnt_have_where` ограничивают запрос комментариями к родительским записям этого типа. В этом примере комментарии к видео в выборку не попадут:

```rust
// Comments on posts whose title mentions Rust...
let about_rust = Comment::query()
    .has_where(Comment::commentable.of::<Post>(), Post::title.contains("Rust"))
    .get()
    .await?;

// Comments on posts whose title does not mention Rust...
let other_posts = Comment::query()
    .doesnt_have_where(Comment::commentable.of::<Post>(), Post::title.contains("Rust"))
    .get()
    .await?;
```

Чтобы одним запросом найти записи для нескольких типов родительских моделей, объедините условия `exists_where` через `|`. Пример ниже возвращает все комментарии к публикациям с `"Rust"` в заголовке или к видео с `"Rust"` в названии:

```rust
let about_rust = Comment::query()
    .filter(
        Comment::commentable.of::<Post>().exists_where(Post::title.contains("Rust"))
            | Comment::commentable.of::<Video>().exists_where(Video::name.contains("Rust")),
    )
    .get()
    .await?;
```

Чтобы отобрать комментарии к конкретному экземпляру модели, используйте `is(&post)`. Проверяются оба столбца, `commentable_type` и `commentable_id`, поэтому комментарии к видео с тем же ID не попадут в выборку:

```rust
let comments = Comment::query().filter(Comment::commentable.is(&post)).get().await?;
```

Вызов `post.comments()` запрашивает те же строки со стороны родительской модели.

Чтобы фильтровать только по типу родительской модели, не имея её экземпляра, сравните значение столбца типа с результатом `MorphType::of`:

```rust
// Comments belonging to videos...
let video_comments = Comment::query()
    .filter(Comment::commentable_type.eq(MorphType::of::<Video>()))
    .get()
    .await?;

// Comments belonging to any parent type except posts...
let non_post_comments = Comment::query()
    .filter(Comment::commentable_type.ne(MorphType::of::<Post>()))
    .get()
    .await?;
```

<a name="writing-polymorphic-relationships"></a>
### Запись через полиморфные отношения

При создании комментария через отношение родительской модели столбцы типа и ID заполняются автоматически:

```rust
use laravel::model::create;

let comment = create!(post.comments() { body: "Great post!" }).await?;
```

Любую модель из перечисления полиморфных типов можно также присвоить напрямую полю с атрибутом `#[morph_to]` в `create!` или `update!`:

```rust
use laravel::model::{create, update};

let mut comment = create!(Comment { body: "Great video!", commentable: &video }).await?;

update!(comment { commentable: &post }).await?;
```

Laravel сразу заполняет присвоенной моделью поле `comment.commentable`, поэтому прочитать это поле можно без дополнительного запроса.

Вложенное создание работает так же, как в `#[has_many]`. При создании публикации вместе с вложенными комментариями заполняются и `post.comments`, и поле `commentable` каждого комментария:

```rust
let post = create!(Post {
    title: "Hello",
    user: &user,
    comments: [Comment { body: "First!" }, Comment { body: "Second!" }],
})
.await?;
```

Модель `Post` в поле `commentable` каждого комментария не содержит собственных загруженных отношений, поэтому её поле `post.comments` остаётся незагруженным. [Вызовы `has` у фабрики](factories.md#has-one-and-has-many) тоже заполняют `commentable`. Вызов `post.comments().create()` возвращает только столбцы комментария, пока вы не загрузите `Comment::commentable`.

Полю с атрибутом `#[morph_to]` можно передать построитель `create!` или [фабрику](factories.md#parents-in-a-definition). Родительская запись вставляется первой в той же транзакции:

```rust
// Insert a new video and comment together in one transaction...
let comment = create!(Comment {
    body: "First!",
    commentable: create!(Video { name: "Premiere" }),
})
.await?;

// Or default a comment factory's parent to a new post...
#[factory(Comment)]
pub struct CommentFactory;

impl CommentFactory {
    fn definition(fake: &mut Faker) -> impl IntoCreate<Comment> {
        create!(Comment {
            body: fake.sentence(),
            commentable: Post::factory(),
        })
    }
}
```

<a name="many-to-many-polymorphic-relationships"></a>
### Полиморфные отношения «многие ко многим»

Теги — классический пример полиморфного отношения «многие ко многим». Публикации и видео могут иметь общие теги, а каждый тег можно назначить многим публикациям и видео. Все связи хранятся в одной промежуточной таблице `taggables`. Вызов `morphs("taggable")` создаёт два полиморфных столбца (`taggable_type` и `taggable_id`) рядом со столбцом `tag_id`:

```rust
tx.schema()
    .create("taggables", |table| {
        table.foreign_id("tag_id");
        table.morphs("taggable");
        table.timestamps();
    })
    .await?;
```

У промежуточной таблицы нет отдельной модели, в которой можно было бы объявить `#[morph_to]`. Поэтому её [модель строки](#defining-join-row-models) содержит поле `MorphKey<Taggable>`, которое объединяет значения столбцов `taggable_type` и `taggable_id` в одну пару `(type, id)`:

```rust
// src/models/tag.rs
use laravel::model::{MorphKey, MorphedByMany, join_row, model, morph};
use laravel::time::Timestamp;

use crate::models::{Post, Video};

#[morph]
pub enum Taggable {
    Post(Post),
    Video(Video),
}

#[join_row(table = "taggables")]
pub struct Tagging {
    pub taggable: MorphKey<Taggable>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

#[model]
pub struct Tag {
    pub id: i64,
    pub name: String,

    #[morphed_by_many(Tagging::taggable)]
    pub posts: MorphedByMany<Post>,
    #[morphed_by_many(Tagging::taggable)]
    pub videos: MorphedByMany<Video>,
}
```

В каждой модели, которой можно назначать теги, объявите `#[morph_to_many]` со ссылкой на то же поле `MorphKey`:

```rust
// src/models/post.rs
use laravel::model::{MorphToMany, model};

use crate::models::{Tag, Tagging};

#[model]
pub struct Post {
    pub id: i64,
    pub title: String,

    #[morph_to_many(Tagging::taggable)]
    pub tags: MorphToMany<Tag, Tagging>,
}
```

Отношение наследует имя промежуточной таблицы от `Tagging` и ожидает, что столбец ключа связанной модели называется `tag_id`. Чтобы задать другое имя, используйте `related_join_key` в `#[morph_to_many]` или `foreign_join_key` в `#[morphed_by_many]`. В `Tag` объявите по одному полю с атрибутом `#[morphed_by_many]` для каждого типа модели, которой можно назначать теги.

Полиморфные отношения «многие ко многим» поддерживают те же методы запросов и записи, что и [`#[belongs_to_many]`](#belongs-to-many). Каждый запрос и каждая операция записи автоматически ограничиваются по `taggable_type`, поэтому синхронизация тегов видео никогда не затрагивает теги публикаций:

```rust
use laravel::model::create;

post.tags().sync([rust.id, laravel.id]).await?;
video.tags().attach(&rust).await?;

let tag = create!(post.tags() { name: "Tutorial" }).await?;
```

Поскольку тип поля `Post::tags` включает `Tagging` (`MorphToMany<Tag, Tagging>`), строка промежуточной таблицы для каждого загруженного тега доступна через `.join`. В ней можно прочитать метки времени и значения любых дополнительных столбцов, а полиморфные тип и ключ доступны через `morph()` и `key()`:

```rust
let post = Post::query().with(Post::tags).find_or_fail(1).await?;

for tag in &post.tags {
    let name = &tag.name;
    let tagged_at = tag.join.created_at;
    let morph = tag.join.taggable.morph(); // MorphType<Taggable> ("post")
    let id = tag.join.taggable.key();      // &i64 (1)
}
```

Если при переборе тегов не нужно читать столбцы промежуточной таблицы, можно убрать `Tagging` из типа поля и указать `MorphToMany<Tag>` (или `MorphedByMany<Post>` в модели `Tag`):

```rust
#[model]
pub struct Video {
    pub id: i64,
    pub name: String,

    #[morph_to_many(Tagging::taggable)]
    pub tags: MorphToMany<Tag>,
}
```

При типе `MorphToMany<Tag>` перебор `&video.tags` возвращает обычные модели `Tag` без `.join`. Поскольку атрибут `#[morph_to_many(Tagging::taggable)]` по-прежнему указывает на `Tagging`, Laravel автоматически заполняет метки времени в промежуточной таблице и принимает значения из [`joined!`](#writing-join-row-columns) при записи в дополнительные столбцы.

<a name="serializing-relationships"></a>
## Сериализация отношений

При сериализации модели в JSON, например в ответе `Json` или в props Inertia, загруженные отношения появляются под именами своих полей. Незагруженные отношения автоматически пропускаются, поэтому ответ содержит только данные, которые вы явно загрузили:

```rust
use laravel::prelude::*;

use crate::models::User;

pub async fn show(mut user: User) -> laravel::Result<Json<User>> {
    user.load(User::posts).await?;

    Ok(Json(user))
}
```

Этот обработчик возвращает JSON-ответ с данными пользователя и загруженным массивом `posts`:

```json
{
    "id": 1,
    "name": "Taylor",
    "posts": [
        {
            "id": 1,
            "user_id": 1,
            "title": "Hello"
        }
    ]
}
```

Связанные модели подчиняются тем же [правилам сериализации](models.md#serializing-models), что и модели верхнего уровня. Поэтому поля связанной модели с атрибутами `#[serde(skip)]` или `#[serde(skip_serializing)]` тоже пропускаются в ответе. Если у модели задан атрибут `#[serde(rename_all = "camelCase")]`, регистр ключей отношений и агрегатов определяется тем же правилом (например, `blogPosts`, `blogPostsCount` и `blogPostsSumVotes`).

#### Сериализация агрегатов

Загруженные агрегаты отношений сериализуются рядом со столбцами модели. К их ключам добавляются суффиксы вроде `_count`, `_exists`, `_sum_<column>` и `_max_<column>` (например, `posts_count`, `posts_sum_votes` и `posts_max_published_at`):

```rust
let user = User::query()
    .with_count(User::posts)
    .find_or_fail(1)
    .await?;
```

```json
{
    "id": 1,
    "name": "Taylor",
    "posts_count": 1
}
```

#### Исключение загруженных отношений

Чтобы сериализовать модель без загруженных отношений и агрегатов, вызовите `without_relations()`. Метод возвращает копию, содержащую только столбцы модели:

```rust
Ok(Json(user.without_relations()))
```

```json
{
    "id": 1,
    "name": "Taylor"
}
```

#### Сериализация строк промежуточной таблицы

Если в отношении есть [строка промежуточной таблицы](#defining-join-row-models), при сериализации каждой связанной модели атрибуты этой строки помещаются под ключом `join`:

```json
{
    "id": 1,
    "name": "Taylor",
    "roles": [
        {
            "id": 2,
            "name": "admin",
            "join": {
                "level": "owner",
                "expires_at": null,
                "created_at": "2026-11-10T09:00:00Z",
                "updated_at": "2026-11-10T09:00:00Z"
            }
        }
    ]
}
```

#### Сериализация полиморфных отношений

Загруженное отношение `#[morph_to]` сериализуется непосредственно как связанная модель, без тега варианта перечисления. Значение столбца типа (`commentable_type`) указывает, какую модель представляет вложенный объект:

```rust
use laravel::prelude::*;

use crate::models::Comment;

pub async fn show(mut comment: Comment) -> laravel::Result<Json<Comment>> {
    comment.load(Comment::commentable).await?;

    Ok(Json(comment))
}
```

Если комментарий относится к `Video`, обработчик возвращает:

```json
{
    "id": 4,
    "body": "Great video!",
    "commentable_type": "video",
    "commentable_id": 1,
    "commentable": {
        "id": 1,
        "name": "Intro"
    }
}
```

Если полиморфное отношение «многие ко многим» включает строку промежуточной таблицы (например, `MorphToMany<Tag, Tagging>`), поле `MorphKey` этой строки сериализуется в объект с полями `type` и `id`:

```rust
pub async fn show(mut post: Post) -> laravel::Result<Json<Post>> {
    post.load(Post::tags).await?;

    Ok(Json(post))
}
```

```json
{
    "id": 1,
    "title": "Hello",
    "tags": [
        {
            "id": 1,
            "name": "Rust",
            "join": {
                "taggable": {
                    "type": "post",
                    "id": 1
                },
                "created_at": "2026-11-10T09:00:00Z",
                "updated_at": "2026-11-10T09:00:00Z"
            }
        }
    ]
}
```
