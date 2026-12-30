# База данных: модели

- [Введение](#introduction)
- [Объявление моделей](#declaring-models)
    - [Имена таблиц и столбцов](#table-and-column-names)
    - [Первичные ключи](#primary-keys)
    - [Определение полей](#defining-fields)
    - [Метки времени](#timestamps)
    - [Столбцы с перечислениями](#enum-columns)
    - [Столбцы JSON](#json-columns)
    - [Значения из нескольких столбцов](#values-over-several-columns)
- [Получение моделей](#retrieving-models)
    - [Фильтрация по типизированным столбцам](#filtering-with-typed-columns)
    - [Агрегатные методы](#aggregates)
    - [Сравнение с результатами подзапросов](#comparing-with-subqueries)
    - [Разбиение результатов на страницы](#paginating-results)
    - [Scope](#scopes)
    - [Пакетная и потоковая обработка](#chunking-and-streaming)
    - [Сортировка результатов](#ordering-results)
    - [Сравнение моделей](#comparing-models)
- [Привязка модели к маршруту](#route-model-binding)
    - [Выбор ключа привязки](#customizing-the-key)
    - [Вложенные модели](#nested-models)
- [Создание моделей](#creating-models)
    - [Структуры для заполнения моделей](#fill-structs)
    - [Обязательные столбцы](#required-columns)
    - [Совместное создание связанных моделей](#creating-related-models-together)
    - [Пошаговое создание модели](#building-a-create-in-steps)
    - [Поиск или создание моделей](#finding-or-creating-models)
    - [Массовая вставка строк](#inserting-many-rows)
    - [Копирование моделей](#replicating-models)
- [Обновление моделей](#updating-models)
    - [Обновление только полей, переданных в запросе](#updating-only-the-fields-a-request-sends)
    - [Увеличение значения столбца](#incrementing-a-column)
    - [Пошаговое построение обновления](#building-an-update-in-steps)
    - [Массовое обновление строк](#updating-many-rows)
    - [Повторная загрузка из базы данных](#reloading-from-the-database)
- [Удаление моделей](#deleting-models)
- [Сериализация моделей](#serializing-models)
- [Hook](#hooks)
- [События](#events)
    - [Отключение событий](#muting-events)
    - [При каких операциях срабатывают hook и отправляются события](#which-writes-run-hooks-and-events)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

В Laravel встроен механизм объектно-реляционного отображения (ORM) для работы с базой данных через типизированные структуры Rust. Каждой таблице базы данных соответствует модель, через которую можно читать, вставлять, обновлять и удалять записи. Имена столбцов, отношения и типы проверяются на этапе компиляции.

Модель — это структура Rust с атрибутом `#[model]`. Каждое её поле соответствует столбцу, а каждый экземпляр представляет строку таблицы. Модели используют тот же [построитель запросов](queries.md), что и запросы напрямую к таблицам, а для безопасной записи изменений служат макросы `create!` и `update!`.

Перед началом работы [настройте соединение с базой данных](database.md#configuration) и создайте таблицу модели с помощью [миграции](migrations.md). Модели хранятся в `src/models/` рядом с моделью `User`, которая уже есть в приложении. Для каждой модели предусмотрен свой файл.

```rust
// src/models/post.rs
use laravel::model::{BelongsTo, model};
use laravel::time::Timestamp;

use crate::models::User;

#[model]
pub struct Post {
    pub id: i64,
    pub user_id: i64,
    pub title: String,
    pub body: Option<String>,
    #[default]
    pub votes: i64,
    #[default]
    pub views: i64,
    pub published_at: Option<Timestamp>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,

    #[belongs_to]
    pub user: BelongsTo<User>,
}
```

Атрибут `#[default]` отмечает столбцы, для которых в базе данных задано значение по умолчанию (например, `votes` и `views`). Такие поля можно опустить в `create!`. Возвращённая модель будет содержать значения, присвоенные базой данных. Поле `user` задаёт [отношение](model-relationships.md#belongs-to) с автором поста и не соответствует столбцу базы данных.

Запрос к модели можно выполнить прямо из обработчика маршрута.

```rust
use laravel::inertia::{self, Page, props};

use crate::models::Post;

pub async fn index() -> laravel::Result<Page> {
    let posts = Post::query()
        .filter(Post::votes.gt(100) & Post::published_at.is_not_null())
        .order_by(Post::published_at.desc())
        .get()
        .await?;

    Ok(inertia::render("Posts/Index", props! { posts }))
}
```

`Post::votes` и `Post::published_at` — [типизированные столбцы](#filtering-with-typed-columns). У каждого столбца есть тип Rust, поэтому ошибка при сравнении `Post::votes` со строкой обнаружится уже на этапе компиляции, до выполнения программы.

<a name="declaring-models"></a>
## Объявление моделей

Добавьте `#[model]` к структуре с именованными [полями](#defining-fields). Тип поля в Rust определяет, как читать и записывать соответствующий столбец. Для столбцов, допускающих NULL, используется `Option<T>`.

Макрос `#[model]` автоматически генерирует реализации trait `Clone`, `Debug` и `Serialize`, поэтому отдельный derive для них не нужен. О том, как выбирать поля для ответов JSON и Inertia, читайте в разделе [«Сериализация моделей»](#serializing-models).

<a name="table-and-column-names"></a>
### Имена таблиц и столбцов

Laravel определяет имена таблицы, первичного ключа и столбцов по соглашениям. Для большинства моделей их не нужно переопределять.

| Что настраивается | Правило | Как переопределить |
| --- | --- | --- |
| Соединение | Соединение по умолчанию | `#[model(connection = "directory")]` |
| Таблица | Имя структуры в snake_case и во множественном числе. Для `BlogPost` это `blog_posts`, для `Category` — `categories` | `#[model(table = "people")]` |
| Первичный ключ | Поле `id` | Атрибут `#[key]` на другом поле |
| Столбец | Имя поля | Атрибут `#[column("is_admin")]` на поле |
| Ключ маршрута | Первичный ключ | `#[model(route_key = "slug")]` |

```rust
use laravel::model::model;
use laravel::str::Uuid;

#[model(table = "people", connection = "directory", route_key = "slug")]
pub struct Person {
    #[key]
    pub uuid: Uuid,
    pub slug: String,
    #[column("is_admin")]
    pub admin: bool,
}
```

Атрибут `#[model]` генерирует ассоциированные функции и методы, например `query`, `find`, `create`, `update` и `delete`. Эти имена нельзя использовать для полей структуры. Если в таблице есть столбец `query`, дайте полю Rust другое имя и добавьте атрибут `#[column("query")]`.

<a name="primary-keys"></a>
### Первичные ключи

Laravel определяет способ генерации новых первичных ключей по типу поля ключа. В большинстве таблиц используется автоинкрементный ключ типа `i64`, который присваивает база данных.

| Тип ключа | Как получают новые ключи |
| --- | --- |
| `i64`, `i32` и другие целочисленные типы | Ключ присваивает база данных, например за счёт автоинкремента в столбце, созданном с помощью `table.id()` |
| `Uuid` | `create` генерирует UUID версии 7, упорядоченный по времени |
| `Ulid` | `create` генерирует ULID |
| `String` | Ключ нужно явно указать при создании модели |

<a name="defining-fields"></a>
### Определение полей

Каждое поле структуры модели соответствует столбцу таблицы. Оборачивайте типы полей для столбцов, допускающих NULL, в `Option<T>`. Для столбцов со значением по умолчанию в базе данных указывайте `#[default]`, чтобы их можно было опустить при создании записей.

Например, модель `Invoice` может сочетать числа, точные десятичные числа, календарные даты, IP-адреса и метки времени.

```rust
use std::net::IpAddr;

use laravel::model::model;
use laravel::numeric::Decimal;
use laravel::str::Uuid;
use laravel::time::{Timestamp, civil::Date};

#[model]
pub struct Invoice {
    pub id: Uuid,
    pub number: String,
    pub subtotal: Decimal,
    #[default]
    pub paid: bool,
    pub due_on: Option<Date>,
    pub billed_from: Option<IpAddr>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}
```

Laravel поддерживает следующие типы полей без дополнительной настройки. Любой из них можно обернуть в `Option<T>` для столбца, допускающего NULL.

| Тип Rust | Откуда импортировать | Что хранится в столбце |
| --- | --- | --- |
| `i8`, `i16`, `i32`, `i64` | Прелюдия | Знаковые целые числа |
| `u8`, `u16`, `u32`, `u64`, `usize` | Прелюдия | Беззнаковые целые числа |
| `f32`, `f64` | Прелюдия | Числа с плавающей точкой |
| `Decimal` | `laravel::numeric::Decimal` | Точные [десятичные числа](database.md#decimals) (денежные суммы, ставки) |
| `bool` | Прелюдия | Логические значения |
| `String` | Прелюдия | Текст / `VARCHAR` |
| `Vec<u8>` | Прелюдия | Двоичные данные / `BLOB` / `BYTEA` |
| `Timestamp` | `laravel::time::Timestamp` | Метки времени (`TIMESTAMPTZ` / `TIMESTAMP`) |
| `civil::Date`, `civil::Time`, `civil::DateTime` | `laravel::time::civil` | Календарные даты, время суток и их сочетания |
| `Uuid`, `Ulid` | `laravel::str` | UUID и ULID |
| `IpAddr`, `Ipv4Addr`, `Ipv6Addr` | `std::net` | IP-адреса |
| `Json<T>`, `serde_json::Value`, `#[derive(db::Json)]` | `laravel::db` | [Столбцы JSON](#json-columns) |
| `#[derive(Enum)]` | Прелюдия | [Столбцы с перечислениями](#enum-columns) |
| `Vector` | `laravel::db::Vector` | Векторные представления (`pgvector` / MariaDB) |
| `Encrypted<T>` | `laravel::crypt::Encrypted` | [Зашифрованные столбцы](encryption.md#encrypting-model-columns) |
| `PasswordHash` | `laravel::hash::PasswordHash` | Хеши паролей |
| `RememberToken` | `laravel::auth::RememberToken` | Token для запоминания входа |

<a name="timestamps"></a>
### Метки времени

Если в модели есть поля `created_at` и `updated_at` типа `Timestamp` или `Option<Timestamp>`, соответствующие столбцам из [`table.timestamps()`](schema.md#column-types), Laravel автоматически заполняет оба поля при вызове `create!` и меняет `updated_at` при каждом обновлении. Если при создании или обновлении явно передать метку времени, Laravel сохранит это значение. Это удобно при импорте старых записей. Laravel усекает метки времени модели до [точности времени](database.md#time-precision) соединения, чтобы они совпадали со значениями в базе данных.

Методы запросов к моделям (`update`, `increment` и `decrement`) тоже обновляют `updated_at`. При массовой вставке через `insert` и запросах напрямую к таблице через [`db::table`](queries.md) метки времени автоматически не проставляются. При необходимости задайте их явно.

<a name="enum-columns"></a>
### Столбцы с перечислениями

Чтобы хранить перечисление Rust в текстовом столбце, добавьте `Enum` в derive вместе с `Clone`, `Debug`, `Serialize` и `Deserialize`. Laravel сохраняет каждый вариант под его именем в Serde (`"pro"` с атрибутом `#[serde(rename_all = "snake_case")]`).

```rust
// src/models/customer.rs
use laravel::prelude::*;
use laravel::model::model;
use serde::{Deserialize, Serialize};

#[derive(Clone, Copy, Debug, PartialEq, Serialize, Deserialize, Enum)]
#[serde(rename_all = "snake_case")]
pub enum Plan {
    Free,
    Pro,
}

#[model]
pub struct Customer {
    pub id: i64,
    pub email: String,
    pub plan: Plan,
}
```

Столбцы с перечислениями поддерживают типизированные запросы и операции записи, в том числе `Customer::plan.eq(Plan::Pro)` и `update!(customer { plan: Plan::Pro })`. Если варианты перечисления содержат данные, добавьте в derive [`db::Json`](#json-columns) и храните перечисление в столбце JSON.

<a name="json-columns"></a>
### Столбцы JSON

Когда в столбце хранятся структурированные данные JSON, например предпочтения пользователя или настройки интеграции, опишите их форму структурой Rust и добавьте `db::Json` в её derive вместе с `Clone`, `Debug`, `Serialize` и `Deserialize`. В миграции создайте столбец с помощью `table.json(..)` или `table.jsonb(..)`.

```rust
// src/models/user.rs
use laravel::db;
use laravel::model::model;
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, db::Json)]
pub struct Preferences {
    pub theme: String,
    pub notifications: bool,
}

#[model]
pub struct User {
    pub id: i64,
    pub email: String,
    pub preferences: Preferences,
}
```

Если отдельная структура не нужна, для поля подойдут также `Json<Vec<T>>`, `Json<HashMap<K, V>>` или `serde_json::Value`. Значение `T` или ссылку `&T` можно передать напрямую для столбца `Json<T>` в `create!`, `update!` и структурах для заполнения моделей. Например, поле формы `tags: Vec<String>`, проверенное с помощью `each(..)`, заполняет столбец `tags: Json<Vec<String>>`.

Чтобы заполнять столбец JSON данными из формы, отметьте соответствующую структуру атрибутом `#[laravel::input]` вместо derive `Deserialize`. Тогда для каждого поля можно задать свои [правила валидации](validation.md#nested-objects).

```rust
#[laravel::input]
#[derive(Clone, Debug, PartialEq, Serialize, db::Json)]
pub struct Preferences {
    #[validate(one_of(["light", "dark"]))]
    pub theme: String,
    pub notifications: bool,
}
```

При создании модели с полем `db::Json` передайте в `create!` переменную или заключите литерал структуры в круглые скобки, чтобы макрос не принял его за вложенную [связанную модель](#creating-related-models-together).

```rust
use laravel::model::create;

let preferences = Preferences {
    theme: "light".into(),
    notifications: true,
};

let mut user = create!(User { email: "taylor@laravel.com", preferences }).await?;
```

Чтобы заменить значение JSON целиком, передайте обновлённую структуру в `update!`.

```rust
use laravel::model::update;

let mut preferences = user.preferences.clone();
preferences.theme = "dark".into();

update!(user { preferences }).await?;
```

Чтобы изменить один вложенный ключ без замены всего документа JSON, вызовите `update_values` с `db::values!` и укажите путь через стрелку (`column->key`). При вызове `update_values` на модели Laravel записывает изменение через SQL и заново загружает данные в тот же экземпляр. При вызове на запросе Laravel обновляет все подходящие строки одним оператором.

```rust
use laravel::db::values;

user.update_values(values! { "preferences->theme": "dark" }).await?;

User::query()
    .filter(User::id.eq(user.id))
    .update_values(values! { "preferences->notifications": false })
    .await?;
```

Модели можно фильтровать по ключам JSON. Для этого вызовите `path` прямо на типизированном столбце, разделяя вложенные ключи через `->` и указывая индекс массива как `[n]`. Наличие элемента в массиве JSON и длину массива можно проверить с помощью `json_contains` и `json_length`.

```rust
let dark_mode_users = User::query()
    .filter(User::preferences.path("theme").eq("dark"))
    .get()
    .await?;

let email_subscribers = User::query()
    .filter(User::preferences.path("notifications->email").eq(true))
    .filter(User::preferences.path("languages[0]").eq("en"))
    .get()
    .await?;
```

Подробнее о выражениях для путей JSON, `json_contains` и `json_length` читайте в [разделе о столбцах JSON](queries.md#json-columns) в руководстве по построителю запросов.

<a name="values-over-several-columns"></a>
### Значения из нескольких столбцов

Если значение хранится в нескольких столбцах, опишите их в структуре, добавьте `db::Embed` в её derive и отметьте поле модели атрибутом `#[embed]`. Например, цену можно хранить как сумму и валюту в разных столбцах, чтобы суммировать и индексировать значения по отдельным столбцам.

```rust
// src/models/order.rs
use laravel::db;
use laravel::model::model;
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, db::Embed)]
pub struct Money {
    pub amount: i64,
    pub currency: String,
}

#[model]
pub struct Order {
    pub id: i64,
    #[embed]
    pub total: Money,
    #[embed(prefix = "refunded")]
    pub refunded: Money,
}
```

По умолчанию Laravel использует имя поля модели как префикс каждого столбца вложенной структуры. Так, полю `total` соответствуют `total_amount` и `total_currency`, а полю `refunded` — `refunded_amount` и `refunded_currency`. Чтобы использовать имена полей вложенной структуры без префикса, укажите `#[embed(prefix = "")]`. В derive вложенной структуры укажите `Clone`, `Debug`, `Serialize` и `Deserialize` вместе с `db::Embed`. У каждого её поля должен быть допустимый тип столбца.

Одно значение `Money` заполняет все соответствующие ему столбцы при использовании `create!`, `update!`, [структур для заполнения моделей](#fill-structs) и обновлений через запрос. Литерал структуры внутри `create!` заключайте в круглые скобки, чтобы макрос не принял его за вложенную связанную модель.

```rust
use laravel::model::{create, update};

let usd = |amount| Money { amount, currency: "USD".into() };

let mut order = create!(Order {
    total: usd(1500),
    refunded: (Money { amount: 0, currency: "USD".into() }),
})
.await?;

update!(order { refunded: usd(500) }).await?;
```

Через `Order::total` можно обратиться к типизированному столбцу каждого вложенного поля. По отдельным столбцам можно фильтровать записи и выбирать их значения, а с помощью `eq` и `ne` можно сравнивать вложенное значение целиком.

```rust
let large_orders = Order::query()
    .filter(Order::total.amount.gt(1000))
    .get()
    .await?;

let currencies = Order::query()
    .pluck(Order::total.currency)
    .await?;

let price = Money { amount: 1500, currency: "USD".into() };

let matching = Order::query().filter(Order::total.eq(&price)).get().await?;
let others = Order::query().filter(Order::total.ne(&price)).get().await?;
```

При обновлении записываются все столбцы, соответствующие каждому вложенному полю, для которого вы задали значение. При сериализации в JSON поле представлено вложенным объектом (`"total": { "amount": 1500, "currency": "USD" }`).

<a name="retrieving-models"></a>
## Получение моделей

Объявив модель и создав её таблицу миграцией, вы можете получить все записи таблицы через `all`.

```rust
use crate::models::Post;

let posts = Post::all().await?;
```

Для фильтрации, сортировки, ограничения числа записей или [разбиения на страницы](pagination.md) начните запрос с `Post::query()` и завершите вызовом `get`. Первый метод возвращает обёртку над [построителем запросов](queries.md) для таблицы модели.

```rust
let posts = Post::query()
    .filter(Post::published_at.is_not_null())
    .order_by(Post::published_at.desc())
    .limit(10)
    .get()
    .await?;
```

Чтобы получить одну модель по первичному ключу, вызовите `find`. Он возвращает `Option<Post>`.

```rust
let post: Option<Post> = Post::find(1).await?;
```

Если при отсутствии подходящей строки нужен ответ с кодом `404`, используйте `find_or_fail`. Он возвращает ошибку `ModelNotFound`, которую Laravel автоматически преобразует в ответ с кодом `404`. Клиенты JSON получают сообщение ``No query results for model `Post` with the key `1`.``, а браузеры — страницу ошибки 404.

```rust
use laravel::prelude::*;

use crate::models::Post;

pub async fn show(Params(id): Params<i64>) -> laravel::Result<Json<Post>> {
    // Returns a 404 response automatically if no post has this ID...
    let post = Post::find_or_fail(id).await?;

    Ok(Json(post))
}
```

Когда ID модели берётся прямо из параметра маршрута, как в примере выше, обычно используют [привязку модели к маршруту](#route-model-binding). Она сама загружает модель и при необходимости возвращает ответ с кодом `404`.

Чтобы получить несколько моделей по первичным ключам одним запросом, передайте список ключей в `find_many`.

```rust
let posts = Post::find_many([1, 2, 3]).await?;
```

Чтобы получить первую модель, подходящую под условие, используйте `first_where` либо добавьте к запросу вызов `first` или `first_or_fail`. Как и `find_or_fail`, метод `first_or_fail` возвращает ответ с кодом `404`, если подходящей строки нет.

```rust
let post = Post::first_where(Post::title.eq("Hello")).await?;

let post = Post::query()
    .filter(Post::votes.gt(100))
    .order_by(Post::published_at.desc())
    .first()
    .await?;

let post = Post::query()
    .filter(Post::slug.eq(slug))
    .first_or_fail()
    .await?;
```

Если коллекция моделей уже загружена и нужны их первичные ключи, вызовите `keys()` на срезе или `Vec`. Метод вернёт ключи в том же порядке.

```rust
let users = User::query()
    .order_by(User::name)
    .limit(10)
    .get()
    .await?;

let posts = Post::query()
    .filter(Post::user_id.is_in(users.keys()))
    .get()
    .await?;
```

Чтобы получить значения одного столбца без создания экземпляров моделей, передайте типизированный столбец в `pluck` (возвращает `Vec<T>`) или `value` (возвращает `Option<T>`). Оба метода автоматически определяют точный тип столбца в Rust.

```rust
let titles = Post::query()
    .order_by(Post::title)
    .pluck(Post::title)
    .await?;

let title = Post::query()
    .filter(Post::id.eq(1))
    .value(Post::title)
    .await?;
```

> [!NOTE]
> Для создания экземпляра модели нужны все столбцы. Поэтому запросы к моделям всегда выбирают их целиком и не поддерживают `select` и `add_select`. Чтобы включить вычисленные значения по связанным записям, например число комментариев к каждому посту, используйте [`with_count` и другие агрегатные методы для отношений](model-relationships.md#counting-related-rows). Чтобы выбрать только часть столбцов в собственную структуру, используйте [`db::table`](queries.md#retrieving-rows).

<a name="filtering-with-typed-columns"></a>
### Фильтрация по типизированным столбцам

Атрибут `#[model]` создаёт константу типизированного столбца для каждого поля структуры (например, `Post::title` и `Post::votes`). У каждого столбца есть методы сравнения с проверкой типов, такие как `eq`, `ne`, `lt`, `gt`, `is_in` и `is_null`. Сравнение со значением неподходящего типа вызовет ошибку на этапе компиляции.

```rust
let posts = Post::query()
    .filter(Post::user_id.eq(user.id))
    .filter(Post::votes.ge(10))
    .filter(Post::published_at.is_not_null())
    .get()
    .await?;

let selected = Post::query()
    .filter(Post::id.is_in([1, 2, 3]))
    .filter(Post::title.ne("Draft"))
    .get()
    .await?;
```

В каждый метод сравнения можно передать значение во владение, ссылку или другой столбец того же типа. Столбцы типа `String` также принимают `&str`, а столбцы типа `Option<T>` принимают `T`. Объединяйте условия с помощью `&`, `|` и `!`.

```rust
let posts = Post::query()
    .filter(Post::title.starts_with("Laravel") & Post::votes.ge(10))
    .filter(Post::updated_at.gt(Post::created_at))
    .order_by(Post::votes.desc())
    .get()
    .await?;
```

В таблице перечислены все методы сравнения и сортировки для типизированных столбцов.

| Метод | Столбцы | SQL |
| --- | --- | --- |
| `eq`, `ne`, `lt`, `le`, `gt`, `ge` | Любой столбец | `=`, `<>`, `<`, `<=`, `>`, `>=` |
| `is_distinct_from(value)` | Любой столбец | Аналог `<>`, в котором NULL считается равным только NULL, например `is distinct from` в PostgreSQL |
| `is_in(values)`, `is_not_in(values)` | Любой столбец | `in (...)`, `not in (...)`. С пустым списком `is_in` не находит ни одной строки, а `is_not_in` находит все. При использовании [подзапроса](#comparing-with-subqueries) условие проверяется по строкам, которые он возвращает |
| `between(low, high)` | Любой столбец | `between ... and ...` |
| `is_null()`, `is_not_null()` | Столбцы типа `Option<T>` | `is null`, `is not null` |
| `like(pattern)` | Столбцы типа `String` и `Option<String>` | `like`, где `%` и `_` — подстановочные знаки |
| `like_case_sensitive(pattern)` | Столбцы типа `String` и `Option<String>` | `like` с учётом регистра во всех базах данных |
| `starts_with`, `ends_with`, `contains` | Столбцы типа `String` и `Option<String>` | `like`, где `%` и `_` в тексте совпадают только с такими же символами |
| `is_past()`, `is_future()` | Столбцы типа `Timestamp` и `Option<Timestamp>` | Значение раньше (`<`) или позже (`>`) [текущего времени](queries.md#dates) |
| `is_today()`, `is_before_today()`, `is_after_today()` | Столбцы типа `Timestamp` и `Option<Timestamp>` | Дата в столбце совпадает (`=`) с сегодняшней датой по UTC, предшествует ей (`<`) или следует за ней (`>`) |
| `asc()`, `desc()` | Любой столбец | Порядок сортировки |

Типизированные столбцы можно передавать везде, где построитель запросов ожидает столбец, в том числе в `order_by`, `pluck` и `group_by([Post::user_id])`.

Если нужное условие SQL нельзя выразить через типизированные столбцы, используйте их вместе с `db::raw!`.

```rust
use laravel::db;

let posts = Post::query()
    .filter(Post::votes.gt(100) & db::raw!("extract(dow from created_at) = 1"))
    .get()
    .await?;
```

<a name="aggregates"></a>
### Агрегатные методы

Запросы к моделям поддерживают те же агрегатные методы, что и [`db::table`](queries.md#aggregates), в том числе `count`, `exists`, `sum`, `avg`, `min` и `max`.

```rust
let published = Post::query()
    .filter(Post::published_at.is_not_null())
    .count()
    .await?;

let has_drafts = Post::query()
    .filter(Post::published_at.is_null())
    .exists()
    .await?;

let total_votes: Option<i64> = Post::query().sum(Post::votes).await?;
let average_votes: Option<f64> = Post::query().avg(Post::votes).await?;
let top_votes: Option<i64> = Post::query().max(Post::votes).await?;
```

<a name="comparing-with-subqueries"></a>
### Сравнение с результатами подзапросов

Иногда значение для сравнения хранится в другой таблице или вычисляется по нескольким строкам. Например, может понадобиться список постов от всех авторов, оставивших комментарий к выделенному посту, или список постов с числом голосов выше среднего по сайту. Чтобы не загружать эти значения заранее, вызовите `select_column` на запросе к модели и выберите один столбец или агрегатное выражение. Затем передайте этот запрос в `is_in` или в любой метод сравнения, и база данных выполнит его как подзапрос.

```rust
let commented = Comment::query()
    .join("posts", Post::id.eq(Comment::post_id))
    .filter(Post::featured.eq(true))
    .select_column(Comment::user_id);

let posts = Post::query()
    .filter(Post::user_id.is_in(commented))
    .get()
    .await?;

let average = Post::query().select_column(Post::votes.avg());

let popular = Post::query()
    .filter(Post::votes.gt(average))
    .get()
    .await?;
```

Можно передать любой типизированный столбец, агрегатное выражение по столбцу (`count`, `count_distinct`, `sum`, `avg`, `min`, `max`) или запрос `db::table`, выбирающий один столбец.

<a name="paginating-results"></a>
### Разбиение результатов на страницы

При выводе длинного списка моделей вызовите `paginate` на запросе. Метод вернёт записи одной страницы, ссылки на страницы и данные об общем числе результатов.

```rust
let posts = Post::query()
    .filter(Post::published_at.is_not_null())
    .order_by(Post::published_at.desc())
    .paginate(15)
    .await?;
```

Для навигации «назад» и «вперёд» без отдельного запроса на подсчёт всех записей используйте `simple_paginate`. Для больших наборов данных подойдёт `cursor_paginate`, который разбивает результаты на страницы по курсору. Об отрисовке ссылок на страницы, бесконечной прокрутке и настройке URL страниц читайте в [руководстве по разбиению на страницы](pagination.md).

<a name="scopes"></a>
### Scope

Если один и тот же фильтр нужен в нескольких запросах, например для отбора популярных или опубликованных постов, можно определить scope как ассоциированную функцию модели, которая возвращает `db::Condition`. Затем передайте её результат в `filter`.

```rust
use laravel::db::Condition;

impl Post {
    pub fn popular() -> Condition {
        Post::votes.gt(100)
    }

    pub fn is_published() -> Condition {
        Post::published_at.is_not_null()
    }
}

let posts = Post::query()
    .filter(Post::popular() & Post::is_published())
    .get()
    .await?;
```

Атрибут `#[model]` создаёт константу типизированного столбца для каждого поля, поэтому выбирайте для scope имена, которые отличаются от имён полей, соответствующих столбцам (`is_published` вместо `published_at`).

В scope можно передавать параметры, например чтобы отбирать посты определённого автора.

```rust
impl Post {
    pub fn by(user: &User) -> Condition {
        Post::user_id.eq(user.id)
    }
}

let posts = Post::query()
    .filter(Post::by(&user) & Post::is_published())
    .get()
    .await?;
```

Если scope должен также задавать сортировку, ограничивать число записей или жадно загружать отношения, пусть его функция принимает и возвращает `Builder<Self>`. Тогда его можно применить к любому запросу через `scope`.

```rust
use laravel::db::Builder;

impl Post {
    pub fn trending(query: Builder<Post>) -> Builder<Post> {
        query.filter(Post::votes.gt(10)).order_by(Post::votes.desc()).limit(10)
    }
}

let posts = Post::query()
    .filter(Post::is_published())
    .scope(Post::trending)
    .get()
    .await?;
```

<a name="chunking-and-streaming"></a>
### Пакетная и потоковая обработка

Если в консольной команде или фоновом job нужно обработать десятки тысяч моделей, загружать их все сразу в память непрактично. Получайте модели страницами с помощью `chunk_by_id`. Метод разбивает результаты на страницы по первичному ключу, поэтому обход остаётся корректным, даже если в цикле обновлять или удалять строки.

```rust
use laravel::stream::TryStreamExt;

let mut pages = Post::query().filter(Post::votes.eq(0)).chunk_by_id(100);

while let Some(posts) = pages.try_next().await? {
    for post in posts {
        post.delete().await?;
    }
}
```

Метод `lazy_by_id` так же получает результаты страницами, но выдаёт модели по одной. Метод `chunk` разбивает результаты на страницы с учётом сортировки `order_by` текущего запроса. Для обхода первичных ключей от большего к меньшему используйте `chunk_by_id_desc` или `lazy_by_id_desc`. Все эти методы жадно загружают для каждой страницы [отношения](model-relationships.md#eager-loading), запрошенные через `with`. Метод `cursor` выдаёт отдельные строки из одного запроса, поэтому жадная загрузка отношений ему недоступна.

<a name="ordering-results"></a>
### Сортировка результатов

Чтобы отсортировать результаты запроса к модели, передайте типизированный столбец в `order_by`. По умолчанию сортировка идёт по возрастанию. Для сортировки по убыванию вызовите `.desc()`. Если вызвать `order_by` несколько раз, каждый следующий столбец уточнит порядок строк с одинаковыми значениями в предыдущих.

```rust
let posts = Post::query()
    .order_by(Post::votes.desc())
    .order_by(Post::title)
    .get()
    .await?;
```

Для сортировки по столбцу с метками времени используйте `latest`, чтобы получить сначала самые новые записи, или `oldest`, чтобы получить сначала самые старые.

```rust
let posts = Post::query().latest(Post::created_at).limit(10).get().await?;
```

Иногда строки нужно упорядочить по правилам предметной области, которые отличаются от сортировки по алфавиту или по числовому значению. Например, в очереди поддержки срочные обращения должны идти перед обращениями с высоким приоритетом, хотя по алфавиту `"urgent"` идёт после `"high"`.

```rust
// src/models/ticket.rs
use laravel::prelude::*;
use laravel::model::model;
use laravel::time::Timestamp;
use serde::{Deserialize, Serialize};

#[derive(Clone, Copy, Debug, Serialize, Deserialize, Enum)]
#[serde(rename_all = "snake_case")]
pub enum Priority {
    Low,
    Medium,
    High,
    Urgent,
}

#[model]
pub struct Ticket {
    pub id: i64,
    pub priority: Priority,
    pub created_at: Timestamp,
}
```

Метод `in_order_of` сортирует строки по позиции значения столбца в заданном списке. Строки со значениями, которых нет в списке, идут в конце.

```rust
use crate::models::{Priority, Ticket};

let tickets = Ticket::query()
    .in_order_of(Ticket::priority, [Priority::Urgent, Priority::High])
    .order_by(Ticket::created_at)
    .get()
    .await?;
```

Запрос вернёт сначала срочные обращения, затем обращения с высоким приоритетом, а после них — все обращения с низким и средним приоритетом одной группой. Внутри каждой группы сначала идут самые старые обращения. Метод `in_order_of` проверяет тип значений по типу столбца, поэтому вызов с `[Priority::Urgent]` скомпилируется, а с `["urgent"]` — нет.

<a name="comparing-models"></a>
### Сравнение моделей

Чтобы проверить, соответствуют ли два экземпляра модели одной и той же записи в базе данных (например, один ли автор у комментария и поста), вызовите `is` или `is_not`. Оба метода доступны напрямую у загруженных отношений `#[belongs_to]` и `#[has_one]`.

```rust
let post = Post::query()
    .with(Post::user)
    .with(Post::comments.with(Comment::user))
    .find_or_fail(id)
    .await?;

for comment in &post.comments {
    let from_author = comment.user.is(&post.user);
}
```

Метод `is` сравнивает только первичные ключи моделей и их соединения с базой данных. Поэтому пользователь из соединения `archive` отличается от пользователя с тем же ключом в соединении по умолчанию, а модель с изменёнными значениями других столбцов по-прежнему соответствует исходной записи. Чтобы сравнить значения всех полей, например в тестах, добавьте `PartialEq` в derive и используйте `==`. Если отношение `#[belongs_to]` не загружено, сравните внешний ключ напрямую (`post.user_id == user.id`).

<a name="route-model-binding"></a>
## Привязка модели к маршруту

В URL маршрута для чтения или изменения модели обычно есть её ключ, например `/posts/42`. Объявите модель параметром обработчика, и Laravel загрузит её без явного запроса к базе данных. Имя параметра маршрута должно совпадать с именем структуры в snake_case: `{post}` для `Post`, `{blog_post}` для `BlogPost`.

```rust
// src/routes/web.rs
route.get("/posts/{post}", posts::show);
```

```rust
use laravel::inertia::{self, Page, props};

use crate::models::Post;

pub async fn show(post: Post) -> Page {
    inertia::render("Posts/Show", props! { post })
}
```

Laravel ищет модель по первичному ключу или по настроенному `route_key`. Если записи нет или значение параметра не удаётся разобрать (например, `/posts/hello` при ключе типа `i64`), Laravel автоматически возвращает ответ с кодом `404`.

В `route!` и `redirect!` можно передать саму модель вместо значения её ключа.

```rust
// "/posts/42", or "/posts/hello-world" with route_key = "slug"
Ok(redirect!(posts::show, &post))
```

Если маршрут привязывает два параметра к моделям одного типа (например, `/users/{user}/friends/{friend}`), объявите один из них в обработчике как `user: User`, а по второму загрузите модель через `request.model::<User>("friend").await?`.

<a name="customizing-the-key"></a>
### Выбор ключа привязки

Иногда для отдельного маршрута модель нужно искать по другому столбцу. Например, публичный маршрут блога может искать посты по `slug`, а маршруты администрирования могут по-прежнему использовать первичный ключ. Укажите имя столбца после двоеточия в параметре маршрута и по-прежнему принимайте `post: Post` в обработчике.

```rust
// src/routes/web.rs
route.get("/blog/{post:slug}", blog::show);
route.get("/admin/posts/{post}", admin::posts::show);
```

Laravel разбирает сегмент маршрута согласно типу столбца в Rust. Допустимы текст, целое число, UUID и ULID. Если указанного поля нет в модели, Laravel вернёт ошибку с кодом `500` и именем неизвестного поля.

При генерации URL Laravel автоматически учитывает синтаксис параметров каждого маршрута. Один и тот же `Post` даёт правильный URL для обоих маршрутов.

```rust
route!(blog::show, &post)?;         // "http://localhost/blog/hello-world"
route!(admin::posts::show, &post)?; // "http://localhost/admin/posts/42"
```

Если модель нужно привязывать по одному и тому же столбцу во всех маршрутах, задайте `route_key` в атрибуте `#[model]`, как показано в разделе [«Имена таблиц и столбцов»](#table-and-column-names).

<a name="nested-models"></a>
### Вложенные модели

Одну модель можно вложить в другую прямо в маршруте, например `/users/{user}/blog/{post:slug}`. Если для дочернего параметра указан [собственный ключ привязки](#customizing-the-key), как в `{post:slug}`, Laravel автоматически ищет пост только среди записей этого пользователя. Запрос поста другого пользователя вернёт `404`, поэтому два пользователя могут иметь по посту с одинаковым slug `hello-world`.

```rust
route.get("/users/{user}/blog/{post:slug}", blog::show);

pub async fn show(user: User, post: Post) -> Page {
    inertia::render("Posts/Show", props! { user, post })
}
```

Если дочерний параметр привязывается по первичному ключу (`/users/{user}/posts/{post}`), Laravel по умолчанию привязывает его независимо от родительского. Чтобы дочерняя модель обязательно принадлежала родительской, вызовите `scope_bindings` на маршруте или вложенном [`resource!`](routing.md#nested-resources).

```rust
route.get("/users/{user}/posts/{post}", posts::show).scope_bindings();

resource!(users::posts).scope_bindings();
```

Чтобы ограничить привязку дочерних моделей родительскими для всей группы маршрутов, вызовите `scope_bindings` перед `group`.

```rust
route.scope_bindings().group(|route| {
    route.get("/users/{user}/posts/{post}", posts::show);
    route.get("/teams/{team}/members/{user}", members::show);
});
```

Laravel загружает дочернюю модель через [отношение](model-relationships.md) между двумя моделями. Сначала он ищет у родительской модели отношение с именем дочернего параметра во множественном числе (`User::posts` для `{post}`). Поддерживаются `#[has_one]`, `#[has_many]`, `#[belongs_to_many]` и [отношения через промежуточную модель](model-relationships.md#has-many-through). При использовании `scope_bindings` маршрут `/teams/{team}/members/{user}` находит только участников указанной команды, а `/projects/{project}/deployments/{deployment}` — только те deploy, которые относятся к окружениям указанного проекта. Если у родителя нет отношения с подходящим именем, Laravel использует отношение `#[belongs_to]` от дочерней модели к родительской или единственное отношение между двумя моделями. [Отношения «один из многих»](model-relationships.md#has-one-of-many) вроде `latest_order` никогда не используются для ограничения привязки. При привязке [отношение с фильтром](model-relationships.md#filtered-relationships), например `admins`, никогда не перекрывает отношение без фильтра, например `members`.

Родительский параметр стоит непосредственно перед дочерним и называется по имени своей модели (`{user}` для `User`). Родительский параметр также можно назвать по отношению `#[belongs_to]` дочерней модели. Например, подойдёт `{author}`, если в `Post` объявлено отношение `author`.

```rust
use laravel::model::{BelongsTo, model};

#[model]
pub struct Post {
    pub id: i64,
    pub author_id: i64,
    pub title: String,
    #[belongs_to]
    pub author: BelongsTo<User>,
}
```

```rust
route.get("/authors/{author}/posts/{post}", posts::show).scope_bindings();
```

В этом обработчике примите `post: Post` и загрузите автора с помощью `request.model::<User>("author").await?`. Если имя родительского параметра не совпадает ни с именем параметра, соответствующим родительской модели, ни с именем отношения `#[belongs_to]` у дочерней модели, Laravel не сможет сопоставить модели и привяжет дочернюю модель без ограничения по родительской.

Если между двумя привязанными моделями есть несколько отношений и ни одно не совпадает с именами параметров, Laravel возвращает ошибку с кодом `500` и перечисляет отношения, между которыми не удалось выбрать. Если обработчик привязывает обе модели, а между ними нет отношения, Laravel также возвращает ошибку с кодом `500` вместо привязки записи, которая не принадлежит родительской модели. Если перед дочерним параметром стоит обычный параметр маршрута без привязки к модели, как в `/locales/{locale}/posts/{post}`, дочерняя модель привязывается без ограничения по родительской.

Чтобы отключить автоматическое ограничение привязки для маршрута с собственным ключом привязки, вызовите `without_scoped_bindings` на маршруте или группе.

```rust
route.get("/users/{user}/blog/{post:slug}", blog::show).without_scoped_bindings();
```

Настройка маршрута имеет приоритет над настройкой группы. Поэтому в группе с `scope_bindings` отдельный маршрут может отключить ограничение через `without_scoped_bindings`, а в группе с отключённым ограничением — включить его.

<a name="creating-models"></a>
## Создание моделей

Макрос `create!` вставляет строку и возвращает сохранённую модель со сгенерированным ключом, [метками времени](#timestamps) и значениями по умолчанию из базы данных. В примере обработчик создаёт пост для вошедшего пользователя.

```rust
use laravel::model::create;
use laravel::prelude::*;

use crate::models::{Post, User};

pub async fn store(Authenticated(user): Authenticated<User>) -> laravel::Result<Redirect> {
    let post = create!(Post { title: "My first post", user: &user }).await?;

    Ok(redirect!(posts::show, &post))
}
```

Каждое поле задаёт значение одноимённого столбца. Пропущенные столбцы получают `NULL` или значение по умолчанию из базы данных. Сокращённая запись полей работает как в обычных литералах структур Rust. [Отношение `#[belongs_to]`](model-relationships.md#belongs-to) принимает связанную модель, поэтому `user: &user` заполняет `user_id`.

Каждое поле принимает значение типа своего столбца или ссылку, по которой значение можно клонировать. Поддерживаются и распространённые преобразования. Для `&str` целевой тип — `String`, для `T` — `Option<T>`, для `laravel::now()` — `Timestamp`. Для пароля открытым текстом или [`Password`](hashing.md#password-fields) целевой тип — `PasswordHash`. Перед сохранением Laravel хеширует пароль с помощью [`hash::make`](hashing.md). Если значение не подходит столбцу, компилятор перечислит допустимые типы в сообщении об ошибке.

<a name="fill-structs"></a>
### Структуры для заполнения моделей

При создании моделей из входных данных запроса учитывайте, что клиент может передать поля, которых не было в форме. Если разрешить заполнять произвольные поля модели, злоумышленник сможет отправить `is_admin=1` и повысить свои права.

Структура для заполнения модели явно перечисляет столбцы, в которые можно писать из запроса. Отметьте её атрибутом `#[laravel::input(fills = Post)]`: он указывает целевую модель и генерирует реализации `Deserialize`, [`Validate`](validation.md) и `Fill`. Затем поставьте `..input` в конце списка полей в `create!`.

```rust
use laravel::model::create;
use laravel::prelude::*;

use crate::models::{Post, User};

#[laravel::input(fills = Post)]
#[validate(authenticated)]
pub struct NewPost {
    #[validate(required, max_length(255))]
    pub title: String,
    #[validate(required)]
    pub body: String,
}

pub async fn store(
    Authenticated(user): Authenticated<User>,
    Valid(input): Valid<NewPost>,
) -> laravel::Result<Redirect> {
    let post = create!(Post { user: &user, ..input }).await?;

    Ok(redirect!(posts::show, &post))
}
```

Через структуру для заполнения модели записываются только объявленные в ней поля, поэтому клиент не может подменить значение таких столбцов, как `user_id`. Для каждой формы определяйте отдельную структуру, содержащую только поля, которые этой форме разрешено изменять. Поля, явно указанные перед `..input`, переопределяют значения из `input` по тем же правилам, что и при обновлении структур в Rust.

То, как поле формы сопоставляется со столбцом модели, можно настроить двумя атрибутами.

- `#[fill(column = "nickname")]` сопоставляет поле формы со столбцом модели с другим именем.
- `#[fill(skip)]` исключает поле из операции записи модели. Это удобно для дополнительных полей, таких как `tag_ids`, которые обрабатываются отдельно.

Если после создания модели вам ещё понадобится `input`, например для чтения поля с атрибутом `#[fill(skip)]`, заимствуйте его с помощью `..&input`. В примере обработчик создаёт пост, а затем привязывает к нему теги через [отношение `#[belongs_to_many]`](model-relationships.md#belongs-to-many).

```rust
use crate::models::Tag;

#[laravel::input(fills = Post)]
#[validate(authenticated)]
pub struct NewPost {
    #[validate(required, max_length(255))]
    pub title: String,
    #[fill(skip)]
    #[serde(default)]
    #[validate(max_items(10), each(exists(Tag::id)))]
    pub tag_ids: Vec<i64>,
}

pub async fn store(
    Authenticated(user): Authenticated<User>,
    Valid(input): Valid<NewPost>,
) -> laravel::Result<Redirect> {
    let post = create!(Post { user: &user, ..&input }).await?;

    post.tags().attach(&input.tag_ids).await?;

    Ok(redirect!(posts::show, &post))
}
```

Макрос `update!(post { ..&input })` и метод `fill(&input)` построителя тоже поддерживают заимствование по ссылке.

Если endpoint частичного обновления получает только изменённые поля, оборачивайте необязательные поля формы в `Sometimes<T>`. Подробнее в разделе [«Обновление только полей, переданных в запросе»](#updating-only-the-fields-a-request-sends).

О структурах с атрибутом `#[laravel::input]`, правилах валидации, авторизации и собственных сообщениях об ошибках читайте в [руководстве по валидации](validation.md#validation-quickstart).

<a name="fill-structs-outside-a-request"></a>
#### Структуры для заполнения моделей вне запроса

Если вы заполняете модель вне HTTP-запроса, например из структуры предметной области в консольной команде или фоновом job, добавьте `Fill` напрямую в derive структуры и укажите `#[fills(Post)]`. Добавьте также `Validate`, если хотите валидировать поля через [`validate`](validation.md#validating-outside-a-request).

```rust
use laravel::model::{Fill, create};
use laravel::validation::Validate;

use crate::models::{Post, User};

#[derive(Validate, Fill)]
#[fills(Post)]
pub struct PublishPost {
    #[validate(required, max_length(255))]
    pub title: String,
    #[validate(required)]
    pub body: String,
}

pub async fn publish(author: &User, input: PublishPost) -> laravel::Result<Post> {
    input.validate().await?;

    create!(Post {
        user: author,
        ..input
    })
    .await
}
```

<a name="required-columns"></a>
### Обязательные столбцы

Каждый столбец, который не допускает NULL, обязателен, кроме столбцов с `#[default]`, генерируемого первичного ключа и автоматически заполняемых меток времени. Если пропустить обязательный столбец в `create!`, компиляция завершится ошибкой со списком недостающих полей.

```text
error[E0080]: evaluation panicked: can't create a `Post` without `user` (or `user_id`) and `title`
```

Если значение обязательного столбца передаётся динамически через структуру для заполнения модели, [hook `creating`](#hooks) или построитель запроса по отношению (например, `user.posts()`), Laravel откладывает проверку до этапа выполнения. Если чего-то не хватает, он вернёт ошибку до вставки. Чтобы явно отключить проверку на этапе компиляции, добавьте `..` в конце списка полей, как показано в примере с [`first_or_create`](#finding-or-creating-models).

<a name="creating-related-models-together"></a>
### Совместное создание связанных моделей

Если передать в `create!` литерал структуры для поля отношения, Laravel автоматически вставит связанную запись. Родительские записи `#[belongs_to]` вставляются до основной строки, а записи `#[has_one]`, `#[has_many]`, `#[belongs_to_many]` и их [полиморфные](model-relationships.md#polymorphic-relationships) аналоги — после неё.

```rust
use laravel::model::create;

use crate::models::{Post, User};

let post = create!(Post {
    title: "Hello",
    user: User { name: "Abigail", email: "abigail@laravel.com", password: "secret" },
})
.await?;
```

Чтобы вставить сразу несколько моделей одного типа, передайте в `create!` список в квадратных скобках. Макрос вернёт `Vec` с созданными моделями в порядке списка.

```rust
let posts = create!([
    Post { title: "One", user: &user },
    Post { title: "Two", user: &user },
])
.await?;
```

В обоих вариантах все вставки выполняются в одной транзакции. При любой ошибке все изменения откатываются. В возвращённых моделях только что созданные отношения уже загружены в память. В примере выше чтение `post.user` обходится без дополнительного запроса, а дочерние модели, созданные вместе с родительской, уже содержат её в поле `#[belongs_to]` или `#[morph_to]`.

<a name="building-a-create-in-steps"></a>
### Пошаговое создание модели

Если набор заполняемых столбцов определяется во время выполнения, используйте построитель, который возвращает `Post::create()`, вместо макроса `create!`. У него есть метод установки значения для каждого столбца и отношения, а вызов `.fill(input)` соответствует записи `..input` в макросе. Эта версия обработчика `store` публикует пост сразу, если адрес электронной почты автора подтверждён.

```rust
use laravel::prelude::*;

use crate::models::{Post, User};

pub async fn store(
    Authenticated(user): Authenticated<User>,
    Valid(input): Valid<NewPost>,
) -> laravel::Result<Redirect> {
    let mut create = Post::create().user(&user).fill(input);

    if user.email_verified_at.is_some() {
        create = create.published_at(laravel::now());
    }

    let post = create.await?;

    Ok(redirect!(posts::show, &post))
}
```

<a name="finding-or-creating-models"></a>
### Поиск или создание моделей

Иногда нужно получить запись, подходящую под условие, или создать её, если такой записи ещё нет. Например, так можно искать пользователя по адресу электронной почты и при необходимости создавать его. Передайте условие и выражение `create!` или структуру для заполнения модели в `first_or_create`.

```rust
use laravel::model::create;

use crate::models::User;

let user = User::first_or_create(
    User::email.eq(email),
    create!(User { name, password, .. }),
)
.await?;
```

При вставке новой строки Laravel автоматически берёт из условия поиска значения сравнений `eq`, объединённых через `&`. Поэтому повторять `email` внутри `create!` не нужно. Завершающее `..` сообщает `create!`, что это значение задаётся условием. Части условия, отличные от проверок на равенство, такие как `gt` или `|`, используются только для поиска.

Метод `update_or_create` принимает те же аргументы. Если подходящая строка уже есть, он обновляет её переданными значениями, а не возвращает без изменений.

```rust
let user = User::update_or_create(
    User::email.eq("taylor@laravel.com"),
    create!(User { name: "Taylor Otwell", password: "secret", .. }),
)
.await?;
```

Чтобы узнать, создалась ли новая запись или нашлась существующая, добавьте вызов `.found_or_created()` перед тем, как дождаться результата. Это позволяет, например, отправить приветственное письмо только при создании. В результате вы получите `FoundOrCreated::Created(model)` или `FoundOrCreated::Found(model)`.

```rust
use laravel::mail;
use laravel::model::FoundOrCreated;

use crate::mail::Welcome;

let user = User::first_or_create(User::email.eq(email), create!(User { name, password, .. }))
    .found_or_created()
    .await?;

if let FoundOrCreated::Created(user) = &user {
    mail::to(user).queue(Welcome::new(user)?).await?;
}

let user = user.into_model();
```

Если другой одновременный запрос вставит строку между поиском и попыткой вставки, запрос, который не успел вставить строку, получит `Found`. Приветственное письмо уйдёт только один раз.

Создайте уникальный индекс по столбцам, по которым идёт поиск (например, по `email`), чтобы одновременные запросы не могли вставить дубликаты. При наличии уникального индекса Laravel перехватывает ошибку нарушения ограничения при повторной вставке и автоматически загружает уже вставленную строку.

<a name="inserting-many-rows"></a>
### Массовая вставка строк

При импорте большого пакета записей вставлять их по одной через `create!` медленно, а возвращать все загруженные модели обычно не нужно. Используйте `insert` с макросом `row!` или передайте список [структур для заполнения моделей](#fill-structs). Все строки будут записаны одним оператором SQL, а результатом будет число вставленных строк.

```rust
use laravel::model::row;

use crate::models::User;

let inserted = User::insert(row!([
    User { email: "taylor@laravel.com", name: "Taylor", password: "secret" },
    User { email: "abigail@laravel.com", name: "Abigail", password: "secret" },
]))
.await?;
```

При вставке записей из динамически сформированного списка, например строк, прочитанных из CSV, преобразуйте каждый элемент в отдельную строку с помощью `row!(User { .. })`.

```rust
let rows = imports.into_iter().map(|item| {
    row!(User {
        email: item.email,
        name: item.name,
        password: item.password,
    })
});

let inserted = User::insert(rows).await?;
```

Метод `insert` по-прежнему автоматически проставляет метки времени и хеширует значения для столбцов типа `PasswordHash`. Макрос `row!` проверяет наличие обязательных столбцов на этапе компиляции, а структуры для заполнения моделей проверяются перед выполнением оператора.

<a name="upserts"></a>
Если часть входных строк уже может быть в таблице, используйте `upsert`, чтобы одним оператором вставить новые строки и обновить существующие. Передайте строки, столбцы, по которым однозначно определяются существующие записи, и столбцы, которые нужно обновить при конфликте.

```rust
let rows = row!([
    User { email: "taylor@laravel.com", name: "Taylor Otwell", password: "secret" },
    User { email: "jess@laravel.com", name: "Jess", password: "secret" },
]);

let affected = User::upsert(rows, [User::email], [User::name]).await?;
```

У типизированных столбцов есть тип Rust, поэтому в одном массиве Rust могут быть только столбцы одного типа. Если для поиска совпадений или обновления нужны столбцы разных типов (например, `String` и `Option<Timestamp>`), передайте кортеж.

```rust
// Same column types (`i64` and `i64`): pass an array...
Post::upsert(posts, [Post::id], [Post::votes, Post::views]).await?;

// Mixed column types (`String` and `Option<Timestamp>`): pass a tuple...
User::upsert(users, [User::email], (User::name, User::email_verified_at)).await?;
```

Если пользователь с таким адресом электронной почты уже существует, `upsert` обновляет только `name` и `updated_at`, а остальные столбцы оставляет без изменений. Для столбцов, определяющих запись, нужен уникальный индекс, как и для [`upsert` в построителе запросов](queries.md#upserts).

Методы `insert` и `upsert` записывают строки без создания экземпляров моделей. Поэтому они не вызывают [hook](#hooks), не отправляют [события](#events) и не создают вложенные связанные модели. Чтобы указать родителя, передайте уже существующую модель, например `user: &user`.

<a name="replicating-models"></a>
### Копирование моделей

Чтобы скопировать в новую запись большинство атрибутов существующей модели, добавьте `..shipping.replicate()` в конец списка полей в `create!` и переопределите только отличающиеся поля. Например, так можно использовать адрес доставки как платёжный адрес.

```rust
use laravel::model::create;

use crate::models::Address;

let shipping = create!(Address {
    kind: "shipping",
    line_1: "123 Example Street",
    city: "Victorville",
    state: "CA",
    postcode: "90001",
})
.await?;

let billing = create!(Address { kind: "billing", ..shipping.replicate() }).await?;
```

Новая строка получает новый первичный ключ и новые метки времени. Поля перед `..shipping.replicate()` переопределяют скопированные значения. Загруженные отношения `shipping` не копируются, поскольку связанные строки, например заказы, остаются привязанными к исходной строке. При необходимости [загрузите их](model-relationships.md#loading-into-models-you-already-have) для новой модели. В построитель создания модели копию можно передать через `.fill(shipping.replicate())`.

Чтобы исключить отдельные столбцы из копии и получить для них значения по умолчанию из базы данных или `NULL`, добавьте вызов `.except(...)`. Для столбцов одного типа передайте массив, для столбцов разных типов — кортеж. В примере обработчик копирует запись о рейсе без времени последнего полёта и без сведений о пилоте.

```rust
use laravel::model::create;
use laravel::prelude::*;

use crate::models::Flight;

pub async fn duplicate(flight: Flight) -> laravel::Result<Redirect> {
    let copy = create!(Flight {
        ..flight.replicate().except((Flight::last_flown_at, Flight::last_pilot_id))
    })
    .await?;

    Ok(redirect!(flights::show, &copy))
}
```

<a name="updating-models"></a>
## Обновление моделей

Макрос `update!` изменяет существующую модель и записывает столбцы, значения которых вы задали, вместе с `updated_at`. В примере обработчик получает пост через [привязку модели к маршруту](#route-model-binding) и обновляет его данными формы, прошедшими валидацию.

```rust
use laravel::model::update;
use laravel::prelude::*;

use crate::models::Post;

#[laravel::input(fills = Post)]
#[validate(anyone)]
pub struct EditPost {
    #[validate(required, max_length(255))]
    pub title: String,
}

pub async fn update(
    mut post: Post,
    Valid(input): Valid<EditPost>,
) -> laravel::Result<Redirect> {
    update!(post { published_at: laravel::now(), ..input }).await?;

    Ok(redirect!(posts::show, &post))
}
```

Значения полям присваиваются по тем же правилам, что и в `create!`. Передача `None` очищает столбец типа `Option`, а передача связанной модели в поле с атрибутом `#[belongs_to]` (`user: &other`) обновляет `user_id`. Когда операция завершается, `post` в памяти содержит обновлённые значения. Если ни для одного поля не задано значение (например, если в запросе отсутствуют все [поля типа `Sometimes`](#updating-only-the-fields-a-request-sends)), Laravel не выполняет запрос к базе данных, не вызывает hook и не отправляет события.

Чтобы обновить несколько записей одним запросом, см. раздел [«Массовое обновление строк»](#updating-many-rows).

<a name="updating-only-the-fields-a-request-sends"></a>
### Обновление только полей, переданных в запросе

Если поле типа `Option` отсутствует в запросе, в столбец записывается `NULL`. Это соответствует поведению HTML-форм, которые отправляют все поля, передавая пустые текстовые поля как `null`. Запрос `PATCH` с телом JSON или форма Inertia, отправляющая только изменённые поля, пропускает поля без изменений, поэтому `Option` в таком случае очистил бы соответствующие столбцы.

Чтобы отличать пропущенные поля от явно переданного `null`, объявляйте их с типом `Sometimes<T>`. Пропущенные поля декодируются как `Sometimes::Missing`, и `..input` оставляет значения их столбцов прежними. Переданные поля декодируются как `Sometimes::Present`. У поля типа `Sometimes<Option<T>>` явно переданное значение `null` декодируется как `Present(None)` и очищает столбец. Допустим, в таблице `users` есть столбец `bio`, допускающий NULL.

```rust
use laravel::model::update;
use laravel::prelude::*;
use laravel::validation::Sometimes;

use crate::models::User;

#[laravel::input(fills = User)]
#[validate(authenticated)]
pub struct EditProfile {
    #[validate(required, max_length(255))]
    pub name: Sometimes<String>,
    #[validate(max_length(1000))]
    pub bio: Sometimes<Option<String>>,
}

pub async fn update(
    Authenticated(mut user): Authenticated<User>,
    Valid(input): Valid<EditProfile>,
) -> laravel::Result<Redirect> {
    update!(user { ..input }).await?;

    Ok(Redirect::back())
}
```

Если отправить через эту форму `{"name": "Taylor"}`, изменится `name`, а `bio` сохранится. Если отправить `{"bio": null}`, очистится `bio`, а `name` сохранится.

При валидации пропускаются все поля типа `Sometimes`, которых нет в запросе. Поэтому правило `required` для `name` требует непустого значения, только если поле передано. О правилах валидации и доступных helper, включая `present()`, читайте в разделе [«Поля, которые можно опустить в запросе»](validation.md#fields-a-request-may-leave-out).

Макрос `create!` тоже пропускает отсутствующие поля типа `Sometimes`, и их столбцы получают значения по умолчанию из базы данных. Не используйте `Sometimes` для полей, которые форма создания должна передавать всегда.

<a name="incrementing-a-column"></a>
### Увеличение значения столбца

Одновременные запросы часто обновляют одни и те же счётчики, например число просмотров поста. С `+=` или `-=` внутри `update!` база данных обновляет значение атомарно (`views = views + 1`). Поэтому одновременные прибавления никогда не перезаписывают друг друга. После операции обновляется и модель в памяти.

```rust
update!(post { views += 1 }).await?;
update!(post { votes -= 1 }).await?;
```

Операторы `+=` и `-=` работают со столбцами целочисленных типов, типов с плавающей точкой и типа `Decimal`. Можно также напрямую вызвать `post.increment(Post::views, 1)` или `post.decrement(Post::votes, 1)`.

<a name="building-an-update-in-steps"></a>
### Пошаговое построение обновления

Операцию обновления можно собрать так же, как операцию вставки через `Post::create()`. Метод `post.update()` возвращает построитель с методом установки значения для каждого столбца и методами `fill`, `increment` и `decrement`. В примере код обновляет пост данными из формы и очищает `published_at`, если пост сохраняется как черновик.

```rust
use laravel::time::Timestamp;

let mut update = post.update().fill(&input);

if input.draft {
    update = update.published_at(None::<Timestamp>);
}

update.await?;
```

Метод установки значения столбца типа `Option` принимает необязательные значения разных типов, поэтому у `None` нужно явно указать внутренний тип (`None::<Timestamp>`).

<a name="updating-many-rows"></a>
### Массовое обновление строк

Если нужно применить одно и то же изменение ко всем записям, которые подходят под запрос (например, опубликовать все черновики пользователя), передайте в `update!` запрос вместо отдельной модели. Laravel выполнит один оператор массового обновления `UPDATE` без загрузки строк в память.

```rust
use laravel::model::update;
use laravel::prelude::*;

use crate::models::{Post, User};

pub async fn publish_drafts(
    Authenticated(user): Authenticated<User>,
) -> laravel::Result<Redirect> {
    update!(user.posts().filter(Post::published_at.is_null()) {
        published_at: laravel::now(),
    })
    .await?;

    Ok(Redirect::back())
}
```

Макрос `update!` возвращает число затронутых строк. Для полей действуют те же правила, что и при обновлении одной модели. Опечатки в именах столбцов и несовпадения типов вызывают ошибки компиляции, а записи `views += 1`, `..input` и `user: &editor` работают как обычно. Laravel также автоматически обновляет `updated_at`, если вы не задали это значение явно.

```rust
update!(Post::query().filter(Post::user_id.eq(old_author.id)) {
    user: &new_author,
})
.await?;

update!(Post::query().filter(!Post::published_at.is_null()) {
    views += 1,
})
.await?;
```

При массовом обновлении через запрос экземпляры моделей не создаются, поэтому Laravel не вызывает [hook](#hooks) и не отправляет [события](#events). Если listener должен получать событие для каждой изменённой записи, загрузите модели и обновите их по одной.

В `update!` можно также передать запрос по отношению, в том числе `#[belongs_to_many]`. Массовое обновление можно собрать и динамически с помощью `update()`, `increment` и `decrement`.

```rust
update!(post.tags() { featured: true }).await?;

Post::query()
    .filter(Post::published_at.is_null())
    .update()
    .published_at(laravel::now())
    .await?;

Post::query()
    .filter(!Post::published_at.is_null())
    .increment(Post::views, 1)
    .await?;
```

Для операций записи, которые нельзя выразить типизированными методами установки значений, вызовите `update_values` с `db::values!`. Так можно, например, обновить значение по одному пути JSON или вычислить в SQL значение одного столбца на основе другого. Фильтры запроса, таблица, соединение и метка времени `updated_at` по-прежнему учитываются. Имена столбцов и типы значений при этом не проверяются на этапе компиляции.

```rust
use laravel::db::{col, values};

Post::query()
    .filter(Post::votes.gt(100))
    .update_values(values! { "options->theme": "dark", score: col("votes") * 2 })
    .await?;
```

У моделей тоже есть метод `update_values`. Он обновляет строку и заново загружает её, как [`refresh`](#reloading-from-the-database), чтобы модель получила значения столбцов, записанные базой данных.

```rust
post.update_values(values! { "options->theme": "dark" }).await?;
```

<a name="reloading-from-the-database"></a>
### Повторная загрузка из базы данных

Если другой запрос, listener или массовый запрос изменил запись после её загрузки, вызовите `fresh`, чтобы получить из базы данных новую копию модели в виде `Option<Post>`. Если строка удалена, метод вернёт `None`. Чтобы заново загрузить данные в существующий экземпляр модели вместе со всеми [загруженными отношениями](model-relationships.md#eager-loading), вызовите `refresh`.

```rust
let latest: Option<Post> = post.fresh().await?;

post.refresh().await?;
```

<a name="deleting-models"></a>
## Удаление моделей

Вызовите `delete` на модели, чтобы удалить её строку из базы данных. Метод `delete` забирает модель во владение, поэтому Rust не даст случайно использовать удалённую модель после вызова.

```rust
post.delete().await?;
```

Если первичные ключи удаляемых записей уже известны (например, ID записей, выбранных для массовой операции), передайте их в `destroy`. Метод загружает каждую модель перед удалением, поэтому [hook](#hooks) срабатывают и [события](#events) отправляются. Результат вызова — число удалённых записей.

```rust
let deleted = Post::destroy([1, 2, 3]).await?;
```

Чтобы удалить подходящие строки напрямую через SQL без их загрузки, вызовите `delete` на запросе. Метод возвращает число удалённых строк и, как при [массовом обновлении](#updating-many-rows), пропускает hook и события.

```rust
let deleted = Post::query()
    .filter(Post::votes.eq(0))
    .delete()
    .await?;
```

Вызов `post.tags().delete()` для отношения `#[belongs_to_many]` удаляет сами строки `Tag`. Чтобы только отвязать теги от поста, вызовите [`detach`](model-relationships.md#attaching-and-syncing-join-rows).

При удалении через запрос к модели также можно использовать `order_by` и `limit`, чтобы удалять старые строки пакетами ограниченного размера. Например, этот запрос удаляет 1 000 самых старых постов.

```rust
let deleted = Post::query().oldest(Post::created_at).limit(1000).delete().await?;
```

[Массовые обновления](#updating-many-rows) тоже поддерживают `order_by` и `limit`. Например, этот запрос публикует десять самых старых черновиков.

```rust
let drafts = Post::query()
    .filter(Post::published_at.is_null())
    .oldest(Post::created_at)
    .limit(10);

update!(drafts { published_at: laravel::now() }).await?;
```

<a name="serializing-models"></a>
## Сериализация моделей

Атрибут `#[model]` автоматически генерирует реализацию `Serialize`, поэтому модели можно возвращать прямо из endpoint с ответом JSON (`Json(post)`) или передавать на страницы Inertia (`props! { post }`) и в представления (`data! { post }`). По умолчанию в результат сериализации попадают все столбцы структуры.

Чтобы скрыть при сериализации отдельный столбец, например внутреннюю заметку или платёжный идентификатор, отметьте его атрибутом `#[serde(skip)]`. Если для модели также используется derive `Deserialize`, укажите вместо него `#[serde(skip_serializing)]`.

```rust
use laravel::auth::RememberToken;
use laravel::crypt::Encrypted;
use laravel::hash::PasswordHash;
use laravel::model::model;

#[model]
pub struct User {
    pub id: i64,
    pub name: String,
    pub email: String,
    #[serde(skip)]
    pub password: PasswordHash,
    #[serde(skip)]
    pub remember_token: Option<RememberToken>,
    #[serde(skip)]
    pub api_secret: Option<Encrypted<String>>,
    #[serde(skip)]
    pub internal_notes: Option<String>,
}
```

Типы-обёртки для конфиденциальных данных (`PasswordHash`, `RememberToken` и `Encrypted<T>`) намеренно не реализуют `Serialize`. Атрибут `#[model]` выдаёт ошибку на этапе компиляции, если поля этих типов не отмечены `#[serde(skip)]`. Это защищает от случайной передачи секретов на фронтенд.

Некоторые поля пропускаются автоматически, без атрибутов.

- **Незагруженные отношения:** `BelongsTo`, `HasOne`, `HasMany` и другие поля отношений не попадают в JSON, если их не загрузить жадно с помощью `with`. Агрегатные значения по отношениям, такие как `posts_count`, включаются в JSON только по запросу через `with_count`.
- **Метаданные фреймворка:** внутренние поля, добавленные `#[model]`, всегда пропускаются. Пример такого поля — соединение с базой данных, через которое загрузили запись.

Стандартные атрибуты Serde тоже работают с моделями. Чтобы переименовать столбец, укажите `#[serde(rename = "...")]` на соответствующем поле. Атрибут `#[serde(rename_all = "camelCase")]` на структуре переименовывает столбцы, загруженные отношения и их агрегатные значения. Атрибут `#[serde(skip_serializing_if = "Option::is_none")]` позволяет пропускать значения `None`. Добавляйте `Deserialize` в derive модели, только если её нужно десериализовать из JSON. Это понадобится, например, если модель хранится в [cache](cache.md).

Если для ответа endpoint нужна другая структура JSON (например, чтобы показывать дополнительные поля только администраторам или включать вычисляемые свойства), определите отдельную структуру ответа с derive `Serialize` и верните её через `Json`.

```rust
use laravel::prelude::*;
use serde::Serialize;

use crate::models::User;

#[derive(Serialize)]
pub struct PublicProfile {
    pub id: i64,
    pub name: String,
}

impl From<User> for PublicProfile {
    fn from(user: User) -> Self {
        Self {
            id: user.id,
            name: user.name,
        }
    }
}

pub async fn show(user: User) -> Json<PublicProfile> {
    Json(user.into())
}
```

<a name="hooks"></a>
## Hook

Некоторые правила должны соблюдаться при каждой записи модели, где бы она ни выполнялась. Например, slug статьи должен соответствовать её заголовку, а заблокированные статьи нельзя редактировать. Перед записью модели срабатывают её hook. Они могут изменить подготовленные значения или вернуть ошибку, чтобы прервать операцию. Отметьте модель атрибутом `#[model(hooks)]` и реализуйте `Hooks`. По умолчанию методы ничего не делают, поэтому достаточно реализовать нужные hook.

```rust
use laravel::model::{Changes, Draft, Hooks, model};
use laravel::str::Str;

#[model(hooks)]
pub struct Article {
    pub id: i64,
    pub title: String,
    pub slug: String,
    pub locked: bool,
}

impl Hooks for Article {
    async fn creating(article: &mut Draft<Self>) -> laravel::Result<()> {
        if let Some(slug) = article.get(Article::title).map(|title| title.slug()) {
            article.set(Article::slug, slug);
        }

        Ok(())
    }

    async fn updating(&mut self, changes: &Changes<Self>) -> laravel::Result<()> {
        if changes.has(Article::title) {
            laravel::abort_if(self.locked, 409)?;

            self.slug = self.title.slug();
        }

        Ok(())
    }

    async fn deleting(&self) -> laravel::Result<()> {
        laravel::abort_if(self.locked, 409)
    }
}
```

| Hook | Что получает | Когда срабатывает |
| --- | --- | --- |
| `creating` | `Draft` со значениями столбцов для вставки | Перед вставкой |
| `updating` | Модель с внесёнными изменениями и `Changes` | Перед обновлением. При обновлении также записываются изменения, которые hook вносит в модель |
| `deleting` | Модель | Перед удалением |

До вставки экземпляра модели ещё нет, поэтому `creating` получает `Draft` вместо `&mut Self`. Чтобы посмотреть подготовленное значение столбца, вызовите `draft.get(column)`, который возвращает `Option`. Чтобы изменить значение, вызовите `draft.set(column, value)`. Реализуйте и `creating`, и `updating`, чтобы `slug` соответствовал заголовку при вставке записи и при каждом изменении заголовка.

<a name="events"></a>
## События

После каждой операции записи отдельной модели Laravel отправляет [событие](events.md) `Created<M>`, `Updated<M>` или `Deleted<M>` из `laravel::model`. Зарегистрируйте listener, чтобы реагировать на запись модели без привязки побочных эффектов к обработчикам. Так можно, например, отправлять приветственное письмо при каждой регистрации нового пользователя.

```rust
// src/listeners/send_welcome_email.rs
use laravel::event::{Event, listener};
use laravel::model::Created;

use crate::models::User;

#[listener]
async fn send_welcome_email(event: Event<Created<User>>) -> laravel::Result<()> {
    let user = &event.model;

    // Send the welcome email to user.email...

    Ok(())
}
```

В каждом событии модели затронутая запись доступна через `event.model`. При записи внутри [транзакции](database.md#transactions) все listener событий модели ждут её commit. При откате они не запускаются, поэтому после неудачной регистрации письма не отправляются. Чтобы listener срабатывал синхронно внутри транзакции и его операции записи в базу данных откатывались вместе с ней, отметьте его [`#[listener(at_dispatch)]`](events.md#running-listeners-in-the-transaction).

События `Updated` также содержат `event.changes` со сведениями о том, какие столбцы изменились при обновлении.

```rust
use laravel::event::{Event, listener};
use laravel::model::Updated;

#[listener]
async fn verify_new_email(event: Event<Updated<User>>) -> laravel::Result<()> {
    if event.changes.has(User::email) {
        let previous: &str = event.changes.old(User::email);

        // Notify the previous address about the change...
    }

    Ok(())
}
```

Вызовите `changes.new(column)`, чтобы посмотреть новое значение, или переберите `changes`, чтобы получить имя каждого изменившегося столбца, его предыдущее и новое значения. Это удобно для записей в журнале аудита.

Чтобы обработать событие асинхронно на queue worker, отметьте listener атрибутом [`#[listener(queued)]`](events.md#queued-listeners). Laravel сериализует только ключ модели и заново загружает запись при выполнении job. У listener в queue `changes` содержит только имена изменённых столбцов без значений. Проверяйте их через `changes.has(column)` или `changes.columns()`. Такие listener не могут подписаться на `Deleted`, поскольку записи уже нет в базе данных. [Job в queue](queues.md#models-in-jobs) сериализует и повторно загружает модели по ключу таким же способом.

<a name="muting-events"></a>
### Отключение событий

Чтобы выполнить запись без отправки событий модели, например в seeder, который не должен отправлять письма, добавьте вызов `quietly()` к операции создания или обновления либо вызовите `delete_quietly()`.

```rust
create!(Post { title: "Hello", user: &user }).quietly().await?;
update!(post { views += 1 }).quietly().await?;
post.delete_quietly().await?;
```

Чтобы отключить события моделей для нескольких операций, оберните асинхронный блок в `model::without_events`. Внутри блока hook моделей по-прежнему срабатывают, так что производные поля, в том числе поля со slug, заполняются как обычно.

```rust
use laravel::model::{self, create};

model::without_events(async {
    create!(User { name: "Taylor", email: "taylor@laravel.com", password: "secret" }).await?;
    create!(User { name: "Abigail", email: "abigail@laravel.com", password: "secret" }).await?;

    Ok::<_, laravel::Error>(())
})
.await?;
```

<a name="which-writes-run-hooks-and-events"></a>
### При каких операциях срабатывают hook и отправляются события

Только операции записи, которые работают с экземплярами моделей, вызывают hook и отправляют события. Массовые операции записи через запрос, `insert` и `upsert` изменяют строки напрямую через SQL без создания экземпляров моделей. Они пропускают и hook, и события.

| Операция записи | Hook | Событие |
| --- | --- | --- |
| `create!`, `create`, создание по списку, создание связанных моделей и создание через отношение | `creating` для каждой строки | `Created` для каждой строки |
| `first_or_create` и `update_or_create` | `creating` при вставке, `updating` при обновлении | `Created` при вставке, `Updated` при обновлении |
| `update!`, `update`, `increment` и `decrement` | `updating` | `Updated` |
| `delete` и `destroy` | `deleting` | `Deleted` для каждой модели |
| `insert`, `upsert`, `update_values`, а также `update!`, `update` и `delete` на запросе | Нет | Нет |

<a name="testing"></a>
## Тестирование

В тестах создавайте записи с помощью [фабрик](factories.md), вызывайте маршруты и проверяйте состояние базы данных через [assertion для базы данных](testing.md#database-assertions). Включите [`refresh_database`](testing.md#refreshing-the-database), чтобы каждый тест выполнялся на чистой схеме с применёнными миграциями.

```rust
// tests/posts.rs
use laravel::testing::prelude::*;

use app::models::{Post, User};

#[laravel::test]
async fn users_can_delete_their_posts(app: Application) -> laravel::Result<()> {
    let user = User::factory().create().await?;
    let post = Post::factory().for_(Post::user, &user).create().await?;

    app.delete(&format!("/posts/{}", post.id)).acting_as(&user).await.assert_redirect();

    app.assert_model_missing(&post).await;

    Ok(())
}
```

Последовательности автоинкремента продолжают расти от теста к тесту, поэтому в assertion используйте ключи, возвращённые созданными моделями, вместо фиксированных ID вроде `1`.

Об assertion для базы данных, пересоздании и заполнении тестовых баз данных, а также о тестировании событий моделей читайте в [разделе о тестировании базы данных](testing.md#testing-the-database) в руководстве по тестированию.
