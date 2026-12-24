# База данных: конструктор запросов

- [Введение](#introduction)
- [Выполнение запросов](#running-queries)
    - [Получение строк](#retrieving-rows)
    - [Агрегатные функции](#aggregates)
    - [Обработка порциями и потоковое чтение](#chunking-and-streaming)
- [Выборка столбцов](#select-statements)
- [Условия](#conditions)
    - [Сравнение столбцов и значений](#comparing-columns-and-values)
    - [Комбинирование условий](#combining-conditions)
    - [Списки и диапазоны](#lists-and-ranges)
    - [Подзапросы и проверка существования](#subqueries-and-exists)
    - [Столбцы JSON](#json-columns)
    - [Даты](#dates)
    - [Полнотекстовый поиск](#full-text-search)
    - [Сходство векторов](#vector-similarity)
- [Сортировка, группировка, ограничение и смещение](#ordering-grouping-limit-and-offset)
- [Добавление частей запроса по условию](#conditional-clauses)
- [Соединение таблиц](#joins)
- [Объединение результатов запросов](#unions)
- [Выражения на SQL](#raw-expressions)
    - [Захват выражений](#capturing-expressions)
- [Вставка](#inserts)
    - [Вставка с обновлением](#upserts)
- [Обновление](#updates)
    - [Обновление или вставка](#update-or-insert)
    - [Обновление из другого источника](#updating-from-another-source)
- [Удаление](#deletes)
- [Соединения и транзакции](#connections-and-transactions)
    - [Пессимистическая блокировка](#pessimistic-locking)
- [Отладка](#debugging)

<a name="introduction"></a>
## Введение

Большинство операций с базой данных сводится к чтению и записи строк: получить список недавних публикаций, подсчитать заказы или отправить неактивные записи в архив. Конструктор запросов позволяет составлять такие запросы цепочками вызовов в Rust и преобразовывать полученные строки в значения нужного типа.

Laravel генерирует SQL для используемого драйвера базы данных, привязывает все значения как параметры и выполняет запросы в PostgreSQL, MySQL, MariaDB и SQLite. При этом он использует те же соединения, реплики для чтения и транзакции, что и для [запросов на SQL](database.md#raw-queries). [Модели](models.md) используют конструктор запросов, поэтому описанные на этой странице операции чтения, обновления и удаления применимы и к запросам моделей.

Чтобы составить запрос к таблице, начните с `db::table`. Эта функция возвращает конструктор запросов. Добавляйте ограничения цепочкой вызовов, а затем получите результат с помощью `get`. Например, этот обработчик возвращает десять активных пользователей, добавленных позже остальных:

```rust
use laravel::db::{self, col};
use laravel::prelude::*;
use serde::Serialize;

#[derive(db::FromRow, Serialize)]
struct User {
    id: i64,
    name: String,
    email: String,
}

pub async fn index() -> laravel::Result<Json<Vec<User>>> {
    let users: Vec<User> = db::table("users")
        .filter(col("active").eq(true) & col("votes").gt(100))
        .order_by(col("created_at").desc())
        .limit(10)
        .get()
        .await?;

    Ok(Json(users))
}
```

Запрос — обычное значение Rust. Его можно сохранить, вернуть из функции или клонировать. В базу данных ничего не отправляется, пока вы не дождётесь результата одного из методов, например `get`, `count` или `update`. При выполнении запрос лишь заимствуется, поэтому одним и тем же запросом можно сначала подсчитать строки, а затем получить их:

```rust
let active = db::table("users").filter(col("active").eq(true));

let total = active.count().await?;
let users: Vec<User> = active.order_by("id").limit(20).get().await?;
```

<a name="running-queries"></a>
## Выполнение запросов

<a name="retrieving-rows"></a>
### Получение строк

Метод `get` преобразует каждую строку с помощью [`db::FromRow`](database.md#mapping-rows-to-structs), поэтому запрос возвращает структуры, а при выборке одного столбца — отдельные значения:

| Метод | Что возвращает |
| --- | --- |
| `get::<T>()` | Все строки в виде `Vec<T>` |
| `first::<T>()` | Первую строку или `None` |
| `first_or_fail::<T>()` | Первую строку или ошибку с кодом `404`, если подходящих строк нет |
| `find::<T>(id)` | Строку, у которой значение в столбце `id` равно `id`, или `None` |
| `find_or_fail::<T>(id)` | Строку с указанным `id` или ошибку с кодом `404`, если такой строки нет |
| `sole::<T>()` | Единственную подходящую строку. Возвращает ошибку с кодом `404`, если подходящих строк нет, и с кодом `500`, если их несколько |
| `value::<T>(column)` | Значение одного столбца из первой строки или `None` |
| `pluck::<T>(column)` | Значения одного столбца из всех строк в виде `Vec<T>` |
| `exists()` | Есть ли хотя бы одна подходящая строка |

Укажите тип строки с помощью аннотации типа или turbofish (`first::<User>()`):

```rust
let user: Option<User> = db::table("users").find(42).await?;

let email: Option<String> = db::table("users")
    .filter(col("name").eq("Taylor"))
    .value("email")
    .await?;

let titles: Vec<String> = db::table("posts")
    .filter(col("featured").eq(true))
    .pluck("title")
    .await?;
```

Если странице нужна конкретная строка, найдите её по ID с помощью `find_or_fail`. Если такой строки нет, Laravel вернёт ответ с кодом `404`:

```rust
pub async fn show(Params(id): Params<i64>) -> laravel::Result<Json<User>> {
    let user: User = db::table("users").find_or_fail(id).await?;

    Ok(Json(user))
}
```

Чтобы вернуть ответ с кодом `404`, если ни одна строка не удовлетворяет другому условию, используйте `first_or_fail`:

```rust
let user: User = db::table("users")
    .filter(col("email").eq("taylor@laravel.com"))
    .first_or_fail()
    .await?;
```

Строки также можно преобразовывать в кортежи. Порядок элементов кортежа соответствует порядку выбранных столбцов. Например, можно выбрать два столбца, получить пары значений и собрать их в `HashMap`:

```rust
use std::collections::HashMap;

let titles: HashMap<String, String> = db::table("roles")
    .select(["name", "title"])
    .get::<(String, String)>()
    .await?
    .into_iter()
    .collect();
```

<a name="aggregates"></a>
### Агрегатные функции

Метод `count` возвращает `u64`, а `avg` — `Option<f64>`. Методы `min`, `max` и `sum` обобщены по типу, в который декодируется значение столбца. Они возвращают `Option<T>` для любого типа, реализующего [`db::Decode`](database.md#mapping-rows-to-structs). Если подходящих строк нет, эти методы возвращают `None`:

```rust
use laravel::numeric::Decimal;

let users: u64 = db::table("users").count().await?;

let highest: Option<i64> = db::table("users").max("votes").await?;

let revenue: Option<Decimal> = db::table("orders")
    .filter(col("status").eq("paid"))
    .sum("total")
    .await?;

let rating: Option<f64> = db::table("reviews").avg("stars").await?;
```

Результат `sum` для целых чисел декодируется в `i64` или `Decimal`, а для десятичных — в `Decimal`. Чтобы подсчитать уникальные значения, выберите `col("user_id").count_distinct()`.

<a name="chunking-and-streaming"></a>
### Обработка порциями и потоковое чтение

Когда нужно обработать тысячи строк, загружать их все в память сразу не стоит. Метод `chunk_by_id` возвращает поток страниц со строками, отсортированными по уникальному ключу, который не может принимать значение NULL. Таким ключом может быть, например, целое число, UUID, ULID или строка. Каждая следующая страница начинается после последнего ключа предыдущей. Поэтому в цикле можно обновлять или удалять прочитанные строки:

```rust
use laravel::db::{self, col, values};
use laravel::stream::TryStreamExt;

let mut pages = db::table("users")
    .filter(col("active").eq(false))
    .chunk_by_id::<User>(100, "id");

while let Some(users) = pages.try_next().await? {
    let ids: Vec<i64> = users.iter().map(|user| user.id).collect();

    db::table("users")
        .filter(col("id").is_in(&ids))
        .update(values! { archived: true })
        .await?;
}
```

Запрос должен включать ключевой столбец в выборку. Чтобы перебирать строки по убыванию ключа, передайте `col("id").desc()` вместо `"id"`. Метод `lazy_by_id` принимает те же аргументы и выдаёт по одной строке, хотя по-прежнему запрашивает по одной странице за раз:

```rust
let mut newest_first = db::table("users").lazy_by_id::<User>(500, col("id").desc());

while let Some(user) = newest_first.try_next().await? {
    println!("{}: {}", user.id, user.name);
}
```

Метод `chunk(size)` получает страницы с помощью ограничения и смещения, поэтому запрос должен содержать `order_by`. Используйте этот метод, только если в цикле состав подходящих строк не меняется. Метод `cursor` выдаёт все строки одного запроса потоком и удерживает соединение до конца потока.

<a name="select-statements"></a>
## Выборка столбцов

Из таблицы не всегда нужны все столбцы. Укажите нужные столбцы через `select`. При необходимости задайте им псевдонимы через `as`. Чтобы добавить столбцы к уже заданной выборке, используйте `add_select`. Чтобы получить только уникальные строки, используйте `distinct`:

```rust
let users = db::table("users")
    .select(["id", "users.name as author"])
    .add_select(["email"])
    .distinct();
```

Массив содержит элементы одного типа. Чтобы передать и имена столбцов, и выражения, используйте кортеж:

```rust
let totals = db::table("orders")
    .select(("user_id", col("total").sum().alias("lifetime_total")))
    .group_by(["user_id"]);
```

> [!WARNING]
> Laravel заключает имена всех таблиц и столбцов в кавычки, чтобы предотвратить SQL-инъекции. Однако если передать имя столбца из недоверенных входных данных HTTP-запроса, пользователи всё равно могут получить доступ к столбцам, которые им нельзя читать или по которым им нельзя сортировать данные. Всегда проверяйте полученные от пользователя имена столбцов по явному списку разрешённых имён, прежде чем передавать их в запрос.

<a name="conditions"></a>
## Условия

<a name="comparing-columns-and-values"></a>
### Сравнение столбцов и значений

Метод `filter` оставляет в результате запроса только строки, которые удовлетворяют условию. Чтобы задать условие, используйте `col` и метод сравнения:

```rust
db::table("users").filter(col("votes").ge(100));
```

| Метод | SQL |
| --- | --- |
| `eq`, `ne` | `=`, `<>` |
| `lt`, `le`, `gt`, `ge` | `<`, `<=`, `>`, `>=` |
| `like` | `like`, а в PostgreSQL — `ilike` |
| `starts_with`, `ends_with`, `contains` | `like` с автоматическим экранированием `%` и `_` |
| `like_case_sensitive` | `like`, а в SQLite — `glob` |
| `is_in`, `is_not_in` | `in (...)`, `not in (...)` |
| `is_null`, `is_not_null` | `is null`, `is not null` |
| `between` | `between ... and ...` |

Аргумент метода сравнения — значение. Если передать строку, она будет привязана как параметр. Чтобы сравнить два столбца, передайте имя второго столбца через `col`, как и имя первого:

```rust
db::table("posts").filter(col("updated_at").gt(col("created_at")));
```

Метод `like` ищет совпадения с шаблоном без учёта регистра, если в базе данных действуют настройки по умолчанию. Чтобы искать введённый пользователем текст как буквальный префикс, суффикс или подстроку, используйте `starts_with`, `ends_with` или `contains`. Они автоматически экранируют `%`, `_` и `\`.

Когда регистр важен (например, в кодах купонов), используйте `like_case_sensitive`. Этот метод различает `SUMMER25` и `summer25` в любой базе данных, независимо от правил сравнения строк для столбца:

```rust
db::table("coupons").filter(col("code").like_case_sensitive("SUMMER%"));
```

В SQLite шаблон нужно передавать как значение (например, строку). Ссылка на другой столбец здесь не подходит.

Методы `is_null` и `is_not_null` проверяют, отсутствует ли значение (`NULL`) или присутствует (`NOT NULL`) соответственно. Если передать в сравнение `None` (например, из поля типа `Option`), Laravel тоже сгенерирует `is null`:

```rust
db::table("users").filter(col("email_verified_at").is_not_null());
```

При выполнении SQL-запроса условие `col("team_id").ne(2)` исключает строки, в которых `team_id` равно `NULL`. Чтобы включить и эти строки, используйте `is_distinct_from`. Этот метод рассматривает `NULL` как отдельное значение:

```rust
let team_id: Option<i64> = Some(2);

db::table("users").filter(col("team_id").is_distinct_from(team_id));
```

Для операторов, специфичных для конкретной базы данных, или пользовательских операторов без отдельного метода, например оператора регулярных выражений PostgreSQL (`~*`), задайте условие через [`db::raw!`](#raw-expressions) и передайте его в `filter`:

```rust
db::table("users").filter(db::raw!("email ~* {pattern}"));
```

<a name="combining-conditions"></a>
### Комбинирование условий

Комбинируйте условия с помощью `&` для `and`, `|` для `or` и `!` для `not`. Приоритет операторов такой же, как в SQL, поэтому `a & b | c` вычисляется как `(a and b) or c`. Чтобы явно сгруппировать условия, заключите подвыражения в скобки:

```rust
use laravel::time::Timestamp;

let since: Timestamp = "2026-10-01T00:00:00Z".parse()?;

let posts = db::table("posts")
    .filter(col("published").eq(true))
    .filter(
        col("status").eq("featured")
            | (col("votes").ge(50) & col("created_at").gt(since)),
    );
```

```sql
select * from "posts"
where "published" = $1
  and ("status" = $2 or ("votes" >= $3 and "created_at" > $4))
```

Условия из нескольких вызовов `filter` объединяются через `and`. В сгенерированном SQL условия каждого вызова заключены в отдельные скобки. Поэтому `or` (`|`) внутри одного вызова `filter` не может обойти ограничения, добавленные другим вызовом `filter`.

Условие — это значение. Его можно присвоить переменной, передать в функцию или собрать в цикле. Чтобы найти строки, которые удовлетворяют хотя бы одному условию из списка, используйте `db::any`. Чтобы найти строки, которые удовлетворяют всем условиям, используйте `db::all`.

В форме поиска обычно нужно пропускать поля, которые пользователь оставил пустыми. Методы `eq_if_some` и `contains_if_some` применяют `eq` и `contains`, только если передать значение. Если передать `None`, они возвращают `None`, а `filter` его пропускает.

Например, этот обработчик берёт фильтры из [строки запроса](requests.md#query-string-input). Запрос к `/users?role=admin&name=Taylor` находит администраторов, чьи имена содержат «Taylor». Если указать и имя, и адрес электронной почты, `db::any_present` объединит эти условия через `or`. Если не указать ни имени, ни адреса, Laravel отфильтрует пользователей только по роли:

```rust
use laravel::db::{self, col};
use laravel::prelude::*;

#[laravel::query]
pub struct UserSearch {
    role: Option<String>,
    name: Option<String>,
    email: Option<String>,
}

pub async fn index(
    Query(search): Query<UserSearch>,
) -> laravel::Result<Json<Vec<User>>> {
    let users = db::table("users")
        .filter(col("role").eq_if_some(search.role))
        .filter(db::any_present([
            col("name").contains_if_some(search.name),
            col("email").contains_if_some(search.email),
        ]))
        .get()
        .await?;

    Ok(Json(users))
}
```

Пустая форма поиска показывает всех пользователей. Напротив, без условий `db::any` не находит ни одной строки. Без условий `db::all` находит все строки.

<a name="lists-and-ranges"></a>
### Списки и диапазоны

Методы `is_in` и `is_not_in` принимают массив, `Vec`, срез или ссылку на один из них. С пустым списком `is_in` не находит ни одной строки, а `is_not_in` находит все строки:

```rust
let ids = vec![3, 7, 42];

db::table("users").filter(col("id").is_in(&ids));
db::table("posts").filter(col("status").is_not_in(["draft", "archived"]));
```

Метод `between` принимает диапазон, включая обе границы. Границами могут быть значения или столбцы:

```rust
db::table("users").filter(col("votes").between(1, 100));
db::table("patients").filter(col("weight").between(col("min_weight"), col("max_weight")));
```

<a name="subqueries-and-exists"></a>
### Подзапросы и проверка существования

Чтобы отфильтровать строки по результатам подзапроса, передайте другой запрос непосредственно в `is_in`. Скалярный подзапрос можно передать везде, где метод сравнения ожидает значение:

```rust
let user_id = 42;

let following = db::table("follows")
    .select(["followed_id"])
    .filter(col("follower_id").eq(user_id));

let feed = db::table("posts").filter(col("user_id").is_in(following));

let largest = db::table("orders").select([col("total").max()]);

let biggest_orders = db::table("orders").filter(col("total").eq(largest));
```

Чтобы поставить подзапрос или обычное значение в левую часть сравнения, оберните его в `db::expr`. Например, этот запрос возвращает всех пользователей тарифа `"Pro"`:

```rust
let plan = db::table("plans")
    .select(["name"])
    .filter(col("plans.id").eq(col("users.plan_id")));

let pro_users = db::table("users").filter(db::expr(plan).eq("Pro"));
```

Чтобы включить результат подзапроса в выборку как столбец, задайте ему имя с помощью `alias`. Например, этот запрос возвращает имя каждого пользователя и общее число его публикаций в столбце `posts_count`:

```rust
let posts = db::table("posts")
    .select([col("*").count()])
    .filter(col("posts.user_id").eq(col("users.id")));

let users = db::table("users").select(("name", posts.alias("posts_count")));
```

Чтобы сохранить все столбцы таблицы и добавить к ним столбец с результатом подзапроса, передайте подзапрос в `add_select`:

```rust
let users = db::table("users").add_select([posts.alias("posts_count")]);
```

Чтобы отсортировать строки по результату подзапроса, вызовите на нём `asc` или `desc` внутри `order_by`. Например, этот запрос сортирует пользователей по времени последнего входа, начиная с тех, кто вошёл позже всех:

```rust
let last_login = db::table("logins")
    .select([col("created_at").max()])
    .filter(col("logins.user_id").eq(col("users.id")));

let users = db::table("users").order_by(last_login.desc());
```

Условие `db::exists` выполняется для тех строк внешнего запроса, для которых подзапрос возвращает хотя бы одну строку. К столбцам внешнего запроса можно обращаться из подзапроса через `col`. Например, этот запрос возвращает всех пользователей, сделавших хотя бы один заказ:

```rust
let customers = db::table("users")
    .filter(db::exists(db::table("orders").filter(col("orders.user_id").eq(col("users.id")))));
```

<a name="json-columns"></a>
### Столбцы JSON

Чтобы обратиться к значению внутри столбца JSON, используйте `->` в имени столбца. Для обращения к элементу массива используйте `[n]`:

```rust
db::table("users").filter(col("options->language").eq("en"));
db::table("users").filter(col("options->languages[0]").eq("en"));
db::table("users").filter(col("options->notifications->mentions").eq(true));
```

При сравнении учитывайте тип значения в документе: число из JSON сравнивайте с числом, а строку — со строкой. В SQLite условие `col("options->size").eq("3")` не выполняется для `{"size": 3}`.

Можно также проверять содержимое JSON-массивов и ключи объектов JSON с помощью `json_contains`, `json_has_key` и `json_length`. Как и другие условия, `json_contains` и `json_has_key` можно отрицать с помощью `!`:

```rust
db::table("users").filter(col("options->languages").json_contains("en"));
db::table("users").filter(col("options->languages").json_contains(["en", "de"]));
db::table("users").filter(!col("options->theme").json_has_key());
db::table("users").filter(col("options->languages").json_length().gt(1));
```

В PostgreSQL, MySQL и MariaDB метод `json_contains` позволяет также проверять, содержит ли JSON-объект заданный набор полей с нужными значениями, как в `col("options").json_contains(json!({ "theme": "dark" }))`. SQLite поддерживает только отдельные значения и массивы значений, поэтому передача JSON-объекта приводит к ошибке.

Если в выборку включён путь в JSON и по этому пути хранится текст, значение декодируется в `String`. PostgreSQL, MySQL и MariaDB возвращают извлечённые числа и логические значения JSON как текст, а SQLite — как числа (`1` или `0` для логических значений). Поэтому сравнивайте нетекстовые значения JSON в условиях, а не включайте их напрямую в выборку. Во всех базах данных значение JSON `null` при чтении возвращается как `NULL`. Оно декодируется в `None` и удовлетворяет условию `is_null`, а сравнение со строкой `"null"` совпадения не даёт. В MySQL и MariaDB при таком чтении функциональный индекс по выражению `json_unquote(json_extract(..))` не используется. Чтобы индексировать путь в JSON, добавьте вычисляемый столбец с индексом и фильтруйте по этому столбцу.

<a name="dates"></a>
### Даты

Методы `date`, `time`, `year`, `month` и `day` извлекают нужную часть даты или метки времени из столбца. Эту часть можно использовать в условии или включить в выборку:

```rust
use laravel::time::civil::Date;

let halloween: Date = "2026-10-31".parse()?;

db::table("orders").filter(col("created_at").date().eq(halloween));
db::table("orders").filter(col("created_at").year().eq(2026));
```

Во многих условиях даты сравниваются с текущим временем, например при поиске просроченных счетов или заказов, сделанных сегодня. Методы `is_past` и `is_future` сравнивают значение столбца с `laravel::now()`. Методы `is_today`, `is_before_today` и `is_after_today` сравнивают дату из столбца с сегодняшней:

```rust
db::table("invoices").filter(col("due_at").is_past() & col("paid_at").is_null());
db::table("orders").filter(col("created_at").is_today());
db::table("events").filter(col("starts_at").is_after_today());
```

Чтобы включить текущий момент или сегодняшний день, инвертируйте условие через `!`. Условие `!col("starts_at").is_future()` находит события, которые начинаются сейчас или начались раньше, а `!col("due_at").is_before_today()` — счета со сроком оплаты сегодня или позже. Строки со значением `NULL` в столбце даты исключаются даже при отрицании условия.

Эти helper берут текущее время в UTC с часов приложения Laravel в момент построения условия. Если нужно определить, что значит «сегодня» в часовом поясе конкретного пользователя, задайте диапазон от начала до конца суток в его часовом поясе:

```rust
use laravel::time::{Dates, ToSpan};

let start = laravel::now().in_tz("America/Chicago")?.start_of_day()?;
let end = start.plus(1.day());

db::table("orders").filter(col("created_at").ge(&start) & col("created_at").lt(&end));
```

<a name="full-text-search"></a>
### Полнотекстовый поиск

Условие `like` работает медленно на столбцах с большими объёмами текста и не умеет ранжировать совпадения. Для поля поиска по статьям или публикациям используйте полнотекстовый поиск. Условие `db::search(columns, terms)` ищет в указанных столбцах совпадения по словам, а не по точной подстроке. Полнотекстовый поиск работает в PostgreSQL, MySQL и MariaDB. Сам по себе фильтр по этому условию не сортирует результаты. Чтобы первыми шли самые релевантные совпадения, передайте то же условие в `order_by`:

```rust
let search = db::search(["title", "body"], "query builder");

let articles = db::table("articles").filter(search.clone()).order_by(search).limit(10);
```

Нужен полнотекстовый индекс ровно по тем столбцам, по которым идёт поиск. Создайте его в миграции с помощью [`table.full_text`](schema.md#creating-indexes), например так: `table.full_text(["title", "body"])`.

Настроить разбор поискового запроса базой данных можно цепочкой вызовов методов у `db::search`:

```rust
let search = db::search(["title", "body"], "\"query builder\" -legacy")
    .language("english")
    .websearch();

let articles = db::table("articles")
    .select(("title", search.relevance().alias("score")))
    .filter(search.clone())
    .order_by(search)
    .limit(10);
```

| Метод | База данных | Описание |
| --- | --- | --- |
| `websearch()` | PostgreSQL | Синтаксис поисковых систем: кавычки для фразы, оператор `or` и знак `-` для исключения слова |
| `phrase()` | PostgreSQL | Ищет слова, стоящие рядом в заданном порядке |
| `language(name)` | PostgreSQL | Задаёт конфигурацию текстового поиска (по умолчанию `english`) |
| `boolean()` | MySQL, MariaDB | Логический режим: `+` перед обязательным словом, `-` перед исключаемым, `*` после префикса |
| `expanded()` | MySQL, MariaDB | Расширяет поисковый запрос словами из наиболее релевантных совпадений |
| `relevance()` | PostgreSQL, MySQL, MariaDB | Возвращает оценку релевантности в виде выражения, которое можно включить в выборку |

Если запрос использует метод для другой базы данных, при выполнении возникнет ошибка. PostgreSQL приводит слова к общей основе, поэтому по запросу «running» найдётся «run». MySQL этого не делает, поэтому для поиска по началу слова используйте запрос `run*` с методом `boolean()`.

> [!WARNING]
> В MySQL режим `boolean()` выдаёт синтаксическую ошибку даже на обычных входных данных, например при вводе `taylor@example.com` или `C++`. Используйте этот режим только для поисковых запросов, которые формирует ваше приложение. Для текста из поля поиска используйте режим по умолчанию в MySQL или `websearch()` в PostgreSQL.

<a name="vector-similarity"></a>
### Сходство векторов

Векторный поиск находит строки по смыслу, а не по точному совпадению слов. Сохраняйте для каждой строки эмбеддинг, а при поиске выбирайте строки, чьи векторы ближе всего к целевому эмбеддингу. Векторные запросы работают в PostgreSQL с расширением [pgvector](https://github.com/pgvector/pgvector) и в MariaDB 11.7 или новее.

Если включён [AI SDK](ai.md#querying-embeddings) (feature `ai`), при вставке строк в таблицу можно передать обычную строку прямо в `db::vector`. Laravel автоматически сгенерирует эмбеддинг до выполнения запроса:

```rust
use laravel::db::{self, values};

db::table("documents")
    .insert(values! {
        title: "Napa Valley Guide",
        embedding: db::vector("Napa Valley has great wine."),
    })
    .await?;
```

Метод `similar_to(column, embedding, min_similarity)` оставляет строки, сходство которых с целевым эмбеддингом не ниже `min_similarity`. Сначала идут самые близкие совпадения. Косинусное сходство лежит в диапазоне от −1 до 1. Для сонаправленных векторов оно равно 1, для перпендикулярных — 0, для противоположно направленных — −1. Если передать обычную строку, Laravel автоматически сгенерирует эмбеддинг для поиска и сохранит его в cache:

```rust
#[derive(db::FromRow)]
pub struct Document {
    id: i64,
    title: String,
}

let documents: Vec<Document> = db::table("documents")
    .similar_to("embedding", "best wineries in Napa Valley", 0.4)
    .limit(10)
    .get()
    .await?;
```

Если у вас уже есть вектор эмбеддинга (например, `ai::Embedding`, `Vec<f32>`, `&[f32]` или прочитанный из другой строки `db::Vector`), передайте его напрямую в `db::vector` или `similar_to`:

```rust
let embedding: Vec<f32> = vec![0.12, -0.53, 0.88];

let documents: Vec<Document> = db::table("documents")
    .similar_to("embedding", &embedding, 0.4)
    .limit(10)
    .get()
    .await?;
```

Размерность эмбеддинга для поиска должна совпадать с размерностью векторов в столбце. Если нужно точнее управлять запросом, используйте `col("embedding").cosine_distance(...)`: метод принимает строку или вектор и возвращает выражение. Его можно включить в выборку, использовать в условии или сортировать по нему. О том, как генерировать эмбеддинги, сохранять их в cache и выполнять поиск по ним, читайте в [руководстве по AI SDK](ai.md#querying-embeddings).

<a name="ordering-grouping-limit-and-offset"></a>
## Сортировка, группировка, ограничение и смещение

Метод `order_by` сортирует результаты запроса по указанному столбцу. Если передать имя столбца, сортировка будет по возрастанию. Чтобы выбрать направление, передайте выражение `col` с `.asc()` или `.desc()`. Чтобы отсортировать результаты по нескольким столбцам, вызовите `order_by` несколько раз подряд:

```rust
db::table("users").order_by(col("created_at").desc()).order_by("name");
```

Методы `latest` и `oldest` сортируют по столбцу даты: первый ставит в начало самые свежие записи, второй — самые старые. Этого хватает для большинства лент и журналов активности:

```rust
db::table("logins").latest("created_at").limit(10);
```

Как и `order_by`, методы `latest` и `oldest` принимают выражения со столбцами и фрагменты SQL. Например, темы форума можно отсортировать по времени последнего ответа, а для тем без ответов использовать `created_at`:

```rust
db::table("threads").latest(db::raw!("coalesce(last_reply_at, created_at)"));
```

Чтобы отсортировать строки по заданному порядку значений, используйте `in_order_of`. Например, можно перечислить статусы обращений в том порядке, в котором их обрабатывает служба поддержки. Строки со значениями вне списка идут последними. Значениями могут быть строки, числа или перечисления с derive `Enum`:

```rust
db::table("tickets").in_order_of("status", ["escalated", "open", "pending"]).order_by("id");
```

Чтобы расположить строки в случайном порядке, используйте `db::random()`:

```rust
let quote: Option<String> = db::table("quotes").order_by(db::random()).value("body").await?;
```

Чтобы убрать из запроса все вызовы `order_by` и при необходимости задать новый порядок сортировки, вызовите `unordered`:

```rust
let query = db::table("users").order_by("name");

let unordered_users: Vec<User> = query.clone().unordered().get().await?;
let reordered_users: Vec<User> = query.unordered().order_by("email").get().await?;
```

Метод `group_by` группирует результаты запроса, а `having` фильтрует полученные группы. В `having` повторите агрегатное выражение целиком, а не ссылайтесь на его псевдоним, потому что PostgreSQL не разрешает использовать псевдонимы столбцов в `HAVING`:

```rust
let busy_days = db::table("orders")
    .select((col("created_at").date().alias("day"), col("*").count().alias("orders")))
    .group_by([col("created_at").date()])
    .having(col("*").count().gt(100));
```

Методы `limit` и `offset` позволяют ограничить число возвращаемых строк или пропустить заданное число строк. Метод `for_page(page, per_page)` задаёт оба параметра сразу. Страницы нумеруются с единицы:

```rust
db::table("users").order_by("id").for_page(3, 15); // limit 15 offset 30
```

Чтобы взять номер текущей страницы из HTTP-запроса и автоматически сгенерировать ссылки для перехода между страницами, используйте `paginate`. Подробнее об этом в [руководстве по пагинации](pagination.md).

Чтобы убрать из запроса уже заданный лимит или смещение (например, если их задал общий helper), вызовите `without_limit` или `without_offset`:

```rust
let page = db::table("users").order_by("id").for_page(3, 15);

let every_user = page.without_limit().without_offset();
```

<a name="conditional-clauses"></a>
## Добавление частей запроса по условию

Иногда часть запроса к базе данных нужно добавить только при определённом условии, например если во входящем запросе задан необязательный параметр фильтрации. Используйте `when`, чтобы добавить часть запроса, если логическое значение истинно, и `when_some`, если `Option` содержит значение:

```rust
let only_verified = true;
let per_page: Option<u64> = Some(25);

let users = db::table("users")
    .when(only_verified, |query| query.filter(!col("email_verified_at").is_null()))
    .when_some(per_page, |query, per_page| query.limit(per_page));
```

Если для нескольких запросов действуют одни и те же ограничения, вынесите их в helper, который принимает и возвращает `db::Builder`:

```rust
use laravel::db::{self, col};

fn published(query: db::Builder) -> db::Builder {
    query.filter(col("published").eq(true) & !col("published_at").is_null())
}

let posts = published(db::table("posts")).latest("published_at").limit(10);
let count = published(db::table("posts")).filter(col("user_id").eq(42)).count().await?;
```

<a name="joins"></a>
## Соединение таблиц

Чтобы присоединить к запросу другие таблицы, используйте `join`, `left_join` и `right_join`. Каждый метод принимает имя таблицы с необязательным псевдонимом и условие соединения, которое строится через тот же API, что и условие для `filter`. Например, этот запрос соединяет заказы с данными пользователей, которые их сделали, и с одобренными возвратами, если они есть:

```rust
let lines = db::table("orders as o")
    .join("users as u", col("u.id").eq(col("o.user_id")))
    .left_join(
        "refunds as r",
        col("r.order_id").eq(col("o.id")) & col("r.status").eq("approved"),
    )
    .select(["o.id", "u.email", "r.amount as refunded"]);
```

Чтобы получить декартово произведение без условия соединения, используйте `cross_join`:

```rust
let variants = db::table("sizes").cross_join("colors");
```

Можно присоединить и результат подзапроса, задав ему псевдоним через `db::sub`. Например, этот запрос сопоставляет каждому пользователю метку времени его последней публикации:

```rust
let latest = db::table("posts")
    .select(("user_id", col("created_at").max().alias("last_posted_at")))
    .group_by(["user_id"]);

let authors = db::table("users")
    .join(db::sub(latest, "latest"), col("latest.user_id").eq(col("users.id")))
    .select(["users.name", "latest.last_posted_at"]);
```

Можно также передать `db::sub` в `db::table`, чтобы выполнить запрос непосредственно к производной таблице.

<a name="unions"></a>
## Объединение результатов запросов

Результаты двух и более запросов можно объединить через `db::union` (удаляет дубликаты строк) или `db::union_all` (сохраняет все строки). Любые части запроса, добавленные к объединению (например, `order_by`, `limit` или `filter`), применяются ко всему объединённому результату:

```rust
use laravel::db::{self, col};

let no_first_name = db::table("users").filter(col("first_name").is_null());
let no_last_name = db::table("users").filter(col("last_name").is_null());

let users = db::union([no_first_name, no_last_name]).order_by("id");
```

У каждого запроса в объединении могут быть свои сортировка и ограничение числа строк. Например, этот запрос возвращает три заказа с наибольшей суммой и три с наименьшей:

```rust
let largest = db::table("orders").order_by(col("total").desc()).limit(3);
let smallest = db::table("orders").order_by("total").limit(3);

let extremes = db::union_all([largest, smallest]);
```

Запросы должны выбирать одинаковое число столбцов. При объединении запросов моделей (например, `db::union([Post::query().filter(..), Post::query().filter(..)])`) результатом будут модели.

<a name="raw-expressions"></a>
## Выражения на SQL

Иногда требуется вставить SQL-выражение, для которого в конструкторе запросов нет готового аналога, например оконную функцию или произвольное арифметическое выражение. Чтобы вставить SQL напрямую, используйте `db::raw!`. Синтаксис `{name}` безопасно привязывает переменную Rust как параметр, а `{...name}` разворачивает список. Оба варианта работают так же, как в [`db::query!`](database.md#captured-bindings). SQL-выражение можно передать везде, где конструктор ожидает условие, значение, столбец для выборки, выражение для сортировки или таблицу:

```rust
let (multiplier, minimum) = (1.5, 1000);
let seasons = [2025, 2026];

let ranked = db::table("players")
    .select(["name"])
    .add_select([db::raw!("rank() over (order by score desc)").alias("position")])
    .filter(db::raw!("score * {multiplier} > {minimum}"))
    .filter(db::raw!("season in ({...seasons})"))
    .order_by(db::raw!("score * {multiplier}").desc());
```

При сортировке по SQL-выражению по умолчанию используется порядок возрастания. Чтобы отсортировать по убыванию, добавьте вызов `.desc()` к результату `db::raw!` вместо того, чтобы писать `DESC` внутри строки SQL.

Условия, заданные через `db::raw!`, можно комбинировать с другими условиями с помощью `&`, `|` и `!`. Например, этот запрос возвращает популярные публикации, которые не являются черновиками:

```rust
let views = 1000;

let popular = db::table("posts").filter(db::raw!("views > {views}") & col("draft").eq(false));
```

<a name="capturing-expressions"></a>
### Захват выражений

Чтобы helper для функции или оператора конкретной СУБД можно было использовать повторно, не указывайте имена столбцов прямо в строке SQL. Это пригодится, например, при проверке пространственных отношений в PostGIS или при работе с оператором `ltree` в PostgreSQL. Помимо значений, привязанных как параметры, `db::raw!` может захватывать выражения запроса, например столбцы, условия, подзапросы и другие фрагменты SQL.

Пусть helper принимает аргументы типа `impl db::IntoExpr`. Преобразуйте каждый аргумент с помощью `into_expr()` и подставьте его в `db::raw!`. Laravel автоматически заключает идентификаторы столбцов в кавычки, привязывает значения как параметры и обновляет псевдонимы таблиц. Это работает как с `col(...)`, так и с типизированным столбцом [модели](models.md):

```rust
use laravel::db::{self, Condition, IntoExpr, col};

pub fn intersects(left: impl IntoExpr, right: impl IntoExpr) -> Condition {
    let (left, right) = (left.into_expr(), right.into_expr());

    db::raw!("st_intersects({left}, {right})").into()
}

let nearby = db::table("stores")
    .filter(intersects(col("stores.location"), delivery_zone))
    .get()
    .await?;

let nearby = Store::query()
    .filter(intersects(Store::location, delivery_zone))
    .get()
    .await?;
```

Если нужно динамически собрать строку SQL во время выполнения, убедитесь, что в ней нет недоверенных пользовательских данных, и оберните её в `AssertSqlSafe`. Laravel вставит строку как есть, без привязки параметров:

```rust
use laravel::db::AssertSqlSafe;

let latest = true;
let function = if latest { "max" } else { "min" };

db::table("posts").select([
    db::raw!(AssertSqlSafe(format!("{function}(created_at)"))).alias("at"),
]);
```

<a name="inserts"></a>
## Вставка

Методы записи ниже работают напрямую с таблицами базы данных через `db::table`. При работе с моделями используйте [`create!`, `insert` и `upsert`](models.md#creating-models), чтобы Laravel автоматически проверял столбцы и управлял метками времени.

Чтобы вставить в таблицу новую строку, используйте `insert` с макросом `db::values!`. Указывайте каждый столбец в виде пары `column: value`. Если имя столбца недопустимо в качестве идентификатора Rust, передавайте его как строку в кавычках:

```rust
use laravel::db::{self, values};

db::table("users")
    .insert(values! {
        name: "Taylor",
        email: "taylor@example.com",
        votes: 0,
    })
    .await?;
```

Чтобы вставить несколько строк одним SQL-оператором, передайте массив или `Vec` строк, заданных через `values!`. У всех строк должен быть один и тот же набор столбцов. Метод `insert` возвращает число вставленных строк:

```rust
db::table("users")
    .insert([
        values! { name: "Taylor", votes: 0 },
        values! { name: "Abigail", votes: 3 },
    ])
    .await?;
```

Если строки берутся из динамической коллекции вроде `Vec`, преобразуйте каждый элемент с помощью `values!` и соберите результат в `Vec`:

```rust
let emails = vec!["taylor@example.com", "abigail@example.com", "jess@example.com"];

let rows: Vec<_> = emails
    .iter()
    .map(|email| values! { email: *email, subscribed: true })
    .collect();

db::table("subscribers").insert(rows).await?;
```

Каждое значение передаётся как отдельный привязанный параметр, поэтому при вставке очень больших порций можно превысить допустимое для базы данных число параметров (65 535 в PostgreSQL и MySQL, 32 766 в SQLite). При большом импорте разбейте данные на порции (например, с помощью `emails.chunks(1_000)`) и вызовите `insert` отдельно для каждой порции.

Если в таблице есть автоинкрементный ID, используйте `insert_get_id`, чтобы вставить строку и сразу получить сгенерированный ключ. Вторым аргументом передайте имя ключевого столбца. В MySQL это должен быть автоинкрементный столбец таблицы:

```rust
let id = db::table("users").insert_get_id(values! { name: "Taylor" }, "id").await?;
```

Чтобы пропустить строки, которые нарушили бы ограничение уникальности, используйте `insert_or_ignore`:

```rust
db::table("users")
    .insert_or_ignore([
        values! { id: 1, email: "taylor@example.com" },
        values! { id: 2, email: "abigail@example.com" },
    ])
    .await?;
```

> [!WARNING]
> Метод `insert_or_ignore` может подавлять и ошибки, не связанные с дублированием ключей. Например, MySQL может заменить недопустимое значение значением по умолчанию и вставить строку. Если при недопустимых входных данных запись должна завершиться ошибкой, используйте `insert`.

Чтобы вставить строки непосредственно из результата другого запроса, используйте `insert_using`. Целевые столбцы заполняются в том же порядке, в котором столбцы перечислены в выборке подзапроса:

```rust
let inactive = db::table("users").select(["id", "email"]).filter(col("active").eq(false));

db::table("archived_users").insert_using(["user_id", "email"], inactive).await?;
```

<a name="upserts"></a>
### Вставка с обновлением

Метод `upsert` вставляет новые строки и обновляет существующие строки, для которых нашлось совпадение. Первый аргумент задаёт строки для вставки, второй перечисляет столбцы, по уникальным значениям которых определяются существующие записи, а третий — столбцы, которые нужно обновить при совпадении:

```rust
db::table("flights")
    .upsert(
        [
            values! { departure: "Oakland", destination: "San Diego", price: 99 },
            values! { departure: "Chicago", destination: "New York", price: 150 },
        ],
        ["departure", "destination"],
        ["price"],
    )
    .await?;
```

Для столбцов, по которым ищут совпадение, нужен уникальный индекс. Если вставляемая строка конфликтует с существующей по другому уникальному индексу, `upsert` завершится ошибкой нарушения уникальности.

Чтобы вычислить новые значения на основе существующей строки вместо простой замены, передайте `values!` третьим аргументом, а к значениям для вставки обращайтесь через `db::excluded(column)`. Указывайте имя таблицы перед именами столбцов существующей строки, чтобы PostgreSQL отличал их от значений для вставки. Например, эта вставка с обновлением увеличивает счётчик просмотров страницы, если запись с таким путём уже есть:

```rust
db::table("page_views")
    .upsert(
        values! { path: "/", views: 1 },
        ["path"],
        values! { views: col("page_views.views") + db::excluded("views") },
    )
    .await?;
```

<a name="updates"></a>
## Обновление

Чтобы изменить строки, соответствующие ограничениям запроса, используйте `update` с `db::values!`. Метод возвращает число затронутых строк. Каждое значение можно задать литералом или выражением со столбцом:

```rust
db::table("users")
    .filter(col("id").eq(1))
    .update(values! { votes: col("votes") + 1, name: "Taylor" })
    .await?;
```

Для обновления числовых столбцов вроде счётчиков или остатков на счёте в конструкторе запросов есть методы `increment` и `decrement`:

```rust
db::table("users").filter(col("id").eq(1)).increment("votes", 5).await?;
```

Чтобы обновить одно поле внутри столбца JSON без перезаписи остального документа, используйте синтаксис `->` в ключе столбца:

```rust
db::table("users").filter(col("id").eq(1)).update(values! { "options->theme": "dark" }).await?;
```

При обновлении и удалении строк напрямую в таблице нельзя использовать соединения таблиц, `having`, объединения результатов, сортировку и ограничения числа строк. Чтобы ограничить обновление или удаление с помощью этих частей запроса, фильтруйте строки по подзапросу (`col("id").is_in(db::table(..))`). [Запросы моделей](models.md#deleting-models) автоматически оборачивают запрос в подзапрос, поэтому в них соединения таблиц, сортировку и ограничения числа строк можно задавать напрямую.

<a name="update-or-insert"></a>
### Обновление или вставка

Чтобы обновить существующую запись или вставить её, если подходящей записи нет, используйте `update_or_insert`. Первый аргумент `values!` задаёт атрибуты для поиска существующей строки, а второй — значения для обновления или вставки:

```rust
db::table("users")
    .update_or_insert(
        values! { email: "taylor@example.com" },
        values! { name: "Taylor", votes: 2 },
    )
    .await?;
```

Метод `update_or_insert` проверяет наличие подходящей строки перед записью, поэтому два одновременных запроса могут оба выполнить вставку. Если конфликты нужно обрабатывать атомарно, используйте [`upsert`](#upserts).

<a name="updating-from-another-source"></a>
### Обновление из другого источника

Иногда для каждой строки нужно своё новое значение из другой таблицы или запроса. Например, магазин обрабатывает все возвраты за день разом и должен увеличить остаток каждого товара на количество возвращённых единиц этого товара. Чтобы обновить данные обо всех товарах одним SQL-оператором, используйте `update_from`. Передайте источник значений, условие сопоставления его строк со строками таблицы и значения, которые нужно записать:

```rust
use laravel::db::{self, col, values};

let returned = db::table("returns")
    .select(("product_id", col("quantity").sum().alias("quantity")))
    .filter(col("processed_at").is_null())
    .group_by(["product_id"]);

db::table("products")
    .update_from(
        db::sub(returned, "returned"),
        col("returned.product_id").eq(col("products.id")),
        values! { stock: col("products.stock") + col("returned.quantity") },
    )
    .await?;
```

Остатки товаров, для которых в источнике нет соответствующей строки, не меняются. Запрос читает из двух источников, поэтому при чтении каждого столбца указывайте имя его таблицы, как в `products.stock`. Каждой обновляемой строке должна соответствовать максимум одна строка источника. Если совпадений может быть больше, сначала сгруппируйте строки источника. В запросах моделей тоже есть `update_from`. Он обновляет метку времени `updated_at` модели.

Если новые значения уже есть в приложении, например количество товаров по результатам сканирования на складе, их можно передать как источник, заданный выражением SQL. В PostgreSQL функция `unnest` преобразует списки в строки:

```rust
let ids = vec![1_i64, 2, 3];
let counts = vec![40_i64, 12, 0];

let source = db::raw!(
    "unnest(array[{...ids}]::bigint[], array[{...counts}]::bigint[]) \
     as counted (id, stock)"
);

db::table("products")
    .update_from(
        source,
        col("counted.id").eq(col("products.id")),
        values! { stock: col("counted.stock") },
    )
    .await?;
```

<a name="deletes"></a>
## Удаление

Метод `delete` удаляет строки, соответствующие ограничениям запроса, и возвращает число удалённых строк. Чтобы удалить все строки таблицы и сбросить счётчик автоинкремента, вызовите `truncate`:

```rust
db::table("users").filter(col("votes").lt(10)).delete().await?;

db::table("sessions").truncate().await?;
```

Метод `truncate` всегда очищает таблицу целиком. Если вызвать его для запроса с фильтром, соединением таблиц, `having`, сортировкой, ограничением числа строк или смещением, он вернёт ошибку, и запрос не выполнится. Чтобы удалить только строки, соответствующие условиям запроса, используйте `delete`.

В PostgreSQL метод `truncate` также очищает таблицы, которые ссылаются на целевую таблицу через внешние ключи. В SQLite Laravel удаляет строки и сбрасывает счётчик в одной транзакции, поэтому срабатывают все guard, зарегистрированные через `before_starting_transaction`.

<a name="connections-and-transactions"></a>
## Соединения и транзакции

Запросы выполняются через соединение с базой данных по умолчанию, если вы не выбрали другое настроенное соединение с помощью `connection`:

```rust
let signups = db::table("events")
    .connection("reporting")
    .filter(col("kind").eq("signup"))
    .count()
    .await?;
```

Внутри callback `db::transaction` все вызовы конструктора запросов через это соединение автоматически выполняются в той же транзакции. Поэтому все операции вместе проходят commit или откатываются:

```rust
use laravel::db::{self, col, values};

let (from, to, amount) = (1_i64, 2_i64, 25_i64);

db::transaction(async |_| {
    db::table("accounts").filter(col("id").eq(from)).decrement("balance", amount).await?;
    db::table("accounts").filter(col("id").eq(to)).increment("balance", amount).await?;

    db::table("transfers").insert(values! { from_id: from, to_id: to, amount: amount }).await?;

    Ok(())
})
.await?;
```

Если для соединения настроены [реплики для чтения и записи](database.md#read-and-write-connections), запросы на чтение автоматически используют реплику. Чтобы выполнить конкретный запрос на чтение через основное соединение для записи, добавьте к запросу вызов `use_write_connection()`.

<a name="pessimistic-locking"></a>
### Пессимистическая блокировка

Когда два одновременных запроса читают и обновляют одну и ту же строку, например баланс счёта, одна запись может незаметно затереть результат другой. Чтобы избежать состояния гонки, используйте внутри транзакции `lock_for_update` (другие транзакции не смогут изменить или заблокировать выбранные строки до завершения вашей транзакции) или `shared_lock` (другие транзакции смогут читать строки, но не изменять их):

```rust
use laravel::db::{self, col};
use laravel::numeric::Decimal;

let (id, amount) = (1_i64, Decimal::from(25));

db::transaction(async |_| {
    let balance: Decimal = db::table("accounts")
        .filter(col("id").eq(id))
        .lock_for_update()
        .value("balance")
        .await?
        .or_abort(404)?;

    if balance >= amount {
        db::table("accounts").filter(col("id").eq(id)).decrement("balance", &amount).await?;
    }

    Ok(())
})
.await?;
```

Запросы с блокировкой всегда используют основное соединение для записи. SQLite не поддерживает блокировки на уровне строк, но разрешает запись только одному соединению за раз. Поэтому при конфликте транзакцию можно безопасно повторить с помощью [`db::transaction_with_attempts`](database.md#retrying-concurrency-failures).

<a name="skipping-or-failing-on-locked-rows"></a>
#### Пропуск заблокированных строк или немедленная ошибка

По умолчанию запрос с блокировкой ждёт снятия конфликтующих блокировок. Вызовите `skip_locked()`, чтобы пропустить строки, заблокированные другими транзакциями. Это удобно, когда несколько worker забирают job из общей таблицы. Чтобы запрос сразу завершился ошибкой при обнаружении заблокированной строки, вызовите `no_wait()`. В MySQL оба метода требуют версии 8.0 или новее, а в MariaDB для `skip_locked` нужна версия 10.6 или новее:

```rust
let next: Option<i64> = db::table("exports")
    .filter(col("started_at").is_null())
    .order_by("id")
    .skip_locked()
    .value("id")
    .await?;
```

<a name="locking-specific-tables"></a>
#### Блокировка отдельных таблиц

Если запрос соединяет таблицы, блокировка охватывает строки всех таблиц, из которых он читает данные. Если вы собираетесь изменить только одну из этих таблиц, передайте её имя или псевдоним в `lock_only`. Тогда другие транзакции по-прежнему смогут блокировать строки остальных таблиц. Например, этот запрос блокирует только строку заказа, а строка покупателя остаётся доступной для блокировки. В MySQL для `lock_only` нужна версия 8.0 или новее. MariaDB в любом случае блокирует строки всех таблиц:

```rust
let status: Option<String> = db::table("orders as o")
    .join("customers as c", col("c.id").eq(col("o.customer_id")))
    .filter(col("o.id").eq(42) & col("c.active").eq(true))
    .lock_for_update()
    .lock_only(["o"])
    .value("o.status")
    .await?;
```

<a name="non-key-updates"></a>
#### Обновление без изменения ключа

В PostgreSQL при `lock_for_update` другие транзакции также ждут, прежде чем вставить строку, внешний ключ которой ссылается на заблокированную строку. Например, это касается нового заказа для покупателя, чья строка заблокирована. Если вы не собираетесь менять ключ заблокированной строки или удалять её, используйте `lock_for_no_key_update`, чтобы такие вставки выполнялись без ожидания этой блокировки. В MySQL и MariaDB такого режима блокировки нет, поэтому там этот метод работает как `lock_for_update`:

```rust
let credit: Option<i64> = db::table("customers")
    .filter(col("id").eq(7))
    .lock_for_no_key_update()
    .value("credit")
    .await?;
```

<a name="debugging"></a>
## Отладка

Чтобы увидеть SQL и привязанные параметры, которые будут отправлены в базу данных, и при этом не выполнять запрос, вызовите `to_sql`:

```rust
let sql = db::table("users").filter(col("votes").gt(100)).to_sql()?;

assert_eq!(sql.text(), r#"select * from "users" where "votes" > $1"#); // On PostgreSQL.
```

Каждый выполненный запрос также отправляется вашим [listener для запросов](database.md#query-diagnostics).
