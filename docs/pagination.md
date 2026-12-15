# База данных: пагинация

- [Введение](#introduction)
- [Основы работы](#basic-usage)
    - [Пагинация результатов запроса](#paginating-query-results)
    - [Пагинация моделей](#paginating-models)
    - [Пагинация по курсору](#cursor-pagination)
    - [Методы paginator](#paginator-methods)
    - [Настройка URL пагинации](#customizing-pagination-urls)
    - [Несколько paginator на одной странице](#multiple-paginators-per-page)
    - [Получение конкретной страницы](#fetching-a-specific-page)
    - [Создание paginator вручную](#manually-creating-a-paginator)
- [Отображение результатов пагинации](#displaying-pagination-results)
    - [Преобразование результатов в JSON](#converting-results-to-json)
    - [Рендеринг ссылок в представлениях](#rendering-links-in-views)
    - [Рендеринг ссылок с помощью Inertia](#rendering-links-with-inertia)
    - [Бесконечная прокрутка](#infinite-scroll)

<a name="introduction"></a>
## Введение

По мере роста приложения возвращать всю таблицу базы данных в одном ответе быстро становится непрактично. В Laravel paginator напрямую работает с [конструктором запросов](queries.md) и [моделями](models.md) без дополнительной настройки. Он определяет текущую страницу по параметру `page` в строке запроса, выбирает только строки этой страницы и формирует ссылки на соседние страницы. Paginator можно вернуть прямо из обработчика API, передать на страницу Inertia или отобразить его ссылки в представлении.

<a name="basic-usage"></a>
## Основы работы

<a name="paginating-query-results"></a>
### Пагинация результатов запроса

Чтобы разбить результаты запроса к базе данных на страницы, вызовите `paginate` и укажите число элементов на странице. Laravel вычисляет лимит и смещение по параметру `page` в строке запроса. Всегда явно задавайте порядок сортировки через `order_by`, чтобы при повторных запросах строки оставались на тех же страницах. Например, этот обработчик возвращает список подписчиков в формате JSON, по 15 на страницу.

```rust
use laravel::db;
use laravel::pagination::Paginator;
use laravel::prelude::*;
use serde::Serialize;

#[derive(db::FromRow, Serialize)]
pub struct Subscriber {
    id: i64,
    email: String,
}

pub async fn index() -> laravel::Result<Json<Paginator<Subscriber>>> {
    let subscribers = db::table("subscribers")
        .order_by("email")
        .paginate::<Subscriber>(15)
        .await?;

    Ok(Json(subscribers))
}
```

`Paginator` можно вернуть в формате JSON или передать в представление. Можно также обратиться к нему прямо из кода на Rust и получить записи текущей страницы, общее количество записей и URL для перехода между страницами. Полный список см. в разделе [«Методы paginator»](#paginator-methods).

```rust
let subscribers = db::table("subscribers").order_by("email").paginate::<Subscriber>(15).await?;

for subscriber in subscribers.items() {
    println!("{}", subscriber.email);
}

let page = subscribers.current_page();
let total = subscribers.total();
let next_url = subscribers.next_page_url();
```

Чтобы вычислить общее число страниц, `paginate` выполняет второй запрос и подсчитывает все строки, удовлетворяющие условиям. Если интерфейсу нужны только ссылки «Назад» и «Далее», используйте `simple_paginate`. На больших таблицах этот метод позволяет обойтись без запроса на подсчёт строк. Он возвращает `SimplePaginator`.

```rust
let subscribers = db::table("subscribers")
    .order_by("id")
    .simple_paginate::<Subscriber>(15)
    .await?;
```

<a name="paginating-models"></a>
### Пагинация моделей

Результаты запроса модели тоже можно разбить на страницы. Тип строки указывать не нужно, поскольку он уже задан моделью.

```rust
use laravel::model::model;
use laravel::pagination::Paginator;
use laravel::prelude::*;
use laravel::time::Timestamp;

#[model]
pub struct Post {
    pub id: i64,
    pub title: String,
    pub published: bool,
    pub created_at: Timestamp,
}

pub async fn index() -> laravel::Result<Json<Paginator<Post>>> {
    let posts = Post::query()
        .filter(Post::published.eq(true))
        .order_by(Post::created_at.desc())
        .order_by(Post::id.desc())
        .paginate(15)
        .await?;

    Ok(Json(posts))
}
```

При пагинации запроса модели, как и при вызове `get`, все отношения, переданные в [`with`](model-relationships.md), загружаются жадно. Если в ответе нужны только отдельные поля, вызовите `map` и верните полученный paginator в формате JSON. С той же моделью `Post` и теми же импортами обработчик будет выглядеть так:

```rust
use serde::Serialize;

#[derive(Serialize)]
pub struct PostSummary {
    id: i64,
    title: String,
}

pub async fn index() -> laravel::Result<Json<Paginator<PostSummary>>> {
    let posts = Post::query()
        .filter(Post::published.eq(true))
        .order_by(Post::created_at.desc())
        .order_by(Post::id.desc())
        .paginate(15)
        .await?
        .map(|post| PostSummary { id: post.id, title: post.title });

    Ok(Json(posts))
}
```

Каждый элемент в `data` теперь содержит только `id` и `title`. Поля пагинации, например `current_page` и `total`, остаются на верхнем уровне рядом с `data`. Ссылки пагинации тоже сохраняются.

<a name="cursor-pagination"></a>
### Пагинация по курсору

При пагинации со смещением (`paginate` и `simple_paginate`) строки пропускаются с помощью конструкции SQL `OFFSET`. На страницах с большими номерами базе данных всё равно приходится просматривать и отбрасывать каждую пропущенную строку. Если во время просмотра результатов добавятся новые записи, строки сместятся вниз, и одна и та же строка может оказаться на двух соседних страницах.

`cursor_paginate` решает обе проблемы. Метод берёт из последней строки значения столбцов, по которым идёт сортировка, и кодирует их в непрозрачное значение параметра `cursor` в строке запроса. При следующем запросе выборка продолжится сразу после этой строки. Метод возвращает `CursorPaginator`.

```rust
let posts = Post::query()
    .order_by(Post::created_at.desc())
    .order_by(Post::id.desc())
    .cursor_paginate(15)
    .await?;
```

Например, для страницы 500 вызов `paginate` заставляет базу данных просмотреть и отбросить 7485 строк.

```sql
SELECT * FROM posts ORDER BY created_at DESC, id DESC LIMIT 15 OFFSET 7485
```

`cursor_paginate` же использует индекс по столбцам сортировки и сразу выбирает строки после курсора предыдущей страницы. Метод извлекает на одну строку больше, чтобы определить, есть ли следующая страница.

```sql
SELECT * FROM posts
WHERE created_at < ? OR (created_at = ? AND id < ?)
ORDER BY created_at DESC, id DESC
LIMIT 16
```

Рекомендуем пагинацию по курсору для лент, бесконечной прокрутки и больших таблиц. При пагинации по курсору доступны только ссылки на предыдущую и следующую страницы. Если в интерфейсе нужны ссылки с номерами страниц, используйте `paginate`.

Сортируйте по набору столбцов, который однозначно определяет каждую строку. Например, сначала по метке времени, затем по первичному ключу. Запросы моделей без `order_by` по умолчанию сортируют строки по первичному ключу. Столбцы сортировки не должны допускать NULL. Запросы `db::table` должны включать эти столбцы в выборку, чтобы paginator мог сформировать курсор по последней строке.

<a name="paginator-methods"></a>
### Методы paginator

У всех трёх paginator (`Paginator`, `SimplePaginator` и `CursorPaginator`) есть следующие методы:

| Метод | Описание |
| --- | --- |
| `items()`, `into_items()` | Возвращают элементы текущей страницы в виде среза (`&[T]`) или вектора `Vec<T>`, который вызывающий код получает во владение. |
| `per_page()` | Возвращает число элементов на странице. |
| `has_more_pages()` | Показывает, есть ли страница после текущей. |
| `previous_page_url()`, `next_page_url()` | Возвращают URL предыдущей и следующей страницы соответственно. Если нужной страницы нет, возвращают `None`. |
| `map(f)` | Преобразует каждый элемент текущей страницы с помощью замыкания `f`. |
| `with_query_string()`, `appends(query)`, `with_path(path)` | Настраивают генерируемые URL пагинации. |

У обоих paginator со смещением (`Paginator` и `SimplePaginator`) также есть следующие методы:

| Метод | Описание |
| --- | --- |
| `current_page()` | Возвращает номер текущей страницы. Нумерация начинается с единицы. |
| `url(page)` | Генерирует URL страницы с указанным номером. |

У `Paginator`, который возвращает `paginate`, есть дополнительные методы, связанные с общим числом строк.

| Метод | Описание |
| --- | --- |
| `total()` | Возвращает общее число строк, удовлетворяющих условиям запроса, по всем страницам. |
| `last_page()` | Возвращает номер последней страницы. |
| `on_each_side(count)` | Задаёт, сколько ссылок на страницы будет в `links` с каждой стороны от текущей страницы. |

У `CursorPaginator`, который возвращает `cursor_paginate`, есть дополнительные helper для работы с курсором.

| Метод | Описание |
| --- | --- |
| `previous_cursor()`, `next_cursor()` | Возвращают закодированный курсор для предыдущей и следующей страницы соответственно. Если нужной страницы нет, возвращают `None`. |
| `on_first_page()` | Показывает, является ли текущая страница первой. |

<a name="customizing-pagination-urls"></a>
### Настройка URL пагинации

По умолчанию URL пагинации строятся из пути текущего запроса с добавлением только параметра `page`, например `https://example.com/users?page=2`. Остальные параметры строки запроса отбрасываются, поэтому при переходе на вторую страницу теряются действующие условия поиска или сортировки. Чтобы сохранить строку запроса целиком, вызовите `with_query_string`.

```rust
let users = User::query().order_by(User::name).paginate(15).await?.with_query_string();
```

Чтобы сохранить только нужные параметры, передайте их в `appends`. Метод принимает пары «ключ — значение», например `[("view", "grid")]`, или сериализуемую структуру, например структуру фильтров запроса. Поля со значением `None` пропускаются. С атрибутом [`#[laravel::query]`](requests.md#query-string-input) недопустимое значение параметра из закладки, например `?sort=bogus`, будет проигнорировано и не помешает загрузить страницу.

```rust
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;
use serde::Serialize;

#[laravel::query]
#[derive(Serialize)]
pub struct Filters {
    #[validate(max_length(100))]
    search: Option<String>,
    #[validate(one_of(["name", "newest"]))]
    sort: Option<String>,
}

pub async fn index(Query(filters): Query<Filters>) -> laravel::Result<Page> {
    let users = User::query()
        .filter(User::name.contains_if_some(&filters.search))
        .order_by(User::name)
        .paginate(15)
        .await?
        .appends(&filters);

    Ok(inertia::render("Users/Index", props! { users }))
}
```

Чтобы сформировать URL страниц с другим путём, например `https://example.com/admin/users?page=2`, вызовите `with_path`.

```rust
let users = User::query().order_by(User::name).paginate(15).await?.with_path("/admin/users");
```

<a name="multiple-paginators-per-page"></a>
### Несколько paginator на одной странице

Если на одной странице отображается несколько списков с пагинацией, задайте каждому списку своё имя параметра в строке запроса с помощью `page_name`, а при пагинации по курсору — с помощью `cursor_name`. Вызовите `with_query_string`, чтобы при переходе по страницам одного списка сохранялась текущая позиция в другом.

```rust
let users = User::query()
    .order_by(User::name)
    .paginate(15)
    .page_name("users")
    .await?
    .with_query_string();

let posts = Post::query()
    .order_by(Post::id.desc())
    .paginate(15)
    .page_name("posts")
    .await?
    .with_query_string();
```

<a name="fetching-a-specific-page"></a>
### Получение конкретной страницы

По умолчанию каждый paginator берёт номер страницы или курсор из строки запроса. Если номер страницы или курсор передаётся иначе, например в JSON-теле запроса, укажите его явно с помощью `page` (или `cursor` при пагинации по курсору). Оба метода принимают `Option`. Если передать `None`, они возьмут нужное значение из строки запроса.

```rust
use laravel::pagination::Paginator;
use laravel::prelude::*;

#[laravel::input]
pub struct Search {
    page: Option<u64>,
}

pub async fn search(Json(search): Json<Search>) -> laravel::Result<Json<Paginator<User>>> {
    let users = User::query().order_by(User::id).paginate(15).page(search.page).await?;

    Ok(Json(users))
}
```

<a name="manually-creating-a-paginator"></a>
### Создание paginator вручную

Иногда элементы получают в обход конструктора запросов, например напрямую через SQL или из внешнего API. Самостоятельно получите одну страницу элементов. Затем создайте `Paginator`, передав ему полученные элементы, общее число элементов, размер страницы и номер текущей страницы. Функция `pagination::current_page` читает номер текущей страницы из строки запроса.

```rust
use laravel::db;
use laravel::pagination::{self, Paginator};
use laravel::prelude::*;

pub async fn index() -> laravel::Result<Json<Paginator<Subscriber>>> {
    let page = pagination::current_page();

    let offset = (page - 1) * 15;

    let subscribers = db::query!(
        "SELECT id, email FROM subscribers ORDER BY id LIMIT 15 OFFSET {offset}"
    )
        .select_as::<Subscriber>()
        .await?;

    let total = db::query!("SELECT COUNT(*) FROM subscribers")
        .scalar::<i64>()
        .await?
        .unwrap_or(0);

    Ok(Json(Paginator::new(subscribers, total as u64, 15, page)))
}
```

<a name="displaying-pagination-results"></a>
## Отображение результатов пагинации

<a name="converting-results-to-json"></a>
### Преобразование результатов в JSON

Каждый paginator реализует `Serialize`. При сериализации элементы попадают в поле `data`, рядом с метаданными и URL пагинации. Верните paginator напрямую с помощью `Json`. Ниже показано, как сериализуется вторая страница при вызове `paginate(15)`.

```json
{
    "current_page": 2,
    "data": [{ "id": 16, "name": "Taylor" }],
    "first_page_url": "https://example.com/users?page=1",
    "from": 16,
    "last_page": 3,
    "last_page_url": "https://example.com/users?page=3",
    "links": [
        { "url": "https://example.com/users?page=1", "label": "&laquo; Previous", "page": 1, "active": false },
        { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
        { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": true },
        { "url": "https://example.com/users?page=3", "label": "3", "page": 3, "active": false },
        { "url": "https://example.com/users?page=3", "label": "Next &raquo;", "page": 3, "active": false }
    ],
    "next_page_url": "https://example.com/users?page=3",
    "path": "https://example.com/users",
    "per_page": 15,
    "prev_page_url": "https://example.com/users?page=1",
    "to": 30,
    "total": 45
}
```

Когда страниц много, в `links` попадают ссылки на первые две страницы, на три страницы с каждой стороны от текущей и на последние две страницы. Для каждого пропущенного диапазона вставляется запись `{ "url": null, "label": "...", "active": false }`. Чтобы настроить число страниц с каждой стороны от текущей, вызовите `on_each_side` у paginator.

```rust
let users = User::query()
    .order_by(User::name)
    .paginate(15)
    .await?
    .on_each_side(1);
```

Например, на странице 10 из 20 при вызове `on_each_side(1)` в массиве `links` будут записи для `1`, `2`, `...`, `9`, `10`, `11`, `...`, `19` и `20`.

```json
[
    { "url": "https://example.com/users?page=9", "label": "&laquo; Previous", "page": 9, "active": false },
    { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
    { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=9", "label": "9", "page": 9, "active": false },
    { "url": "https://example.com/users?page=10", "label": "10", "page": 10, "active": true },
    { "url": "https://example.com/users?page=11", "label": "11", "page": 11, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=19", "label": "19", "page": 19, "active": false },
    { "url": "https://example.com/users?page=20", "label": "20", "page": 20, "active": false },
    { "url": "https://example.com/users?page=11", "label": "Next &raquo;", "page": 11, "active": false }
]
```

`SimplePaginator` не включает в JSON поля `last_page`, `last_page_url`, `links` и `total`. В результат входит поле `current_page_url`. `CursorPaginator` сериализует поля `data`, `path`, `per_page`, `next_cursor`, `next_page_url`, `prev_cursor` и `prev_page_url`.

<a name="rendering-links-in-views"></a>
### Рендеринг ссылок в представлениях

В [представлении](views.md) передайте paginator в данных шаблона, например `data! { users }`, а затем переберите элементы его массива `links`. Чтобы HTML-сущности в подписях «Назад» и «Далее» отображались правильно, примените к каждой подписи фильтр `safe`.

```html
<nav>
    {% for link in users.links %}
        {% if link.url %}
            <a
                href="{{ link.url }}"
                {% if link.active %}aria-current="page"{% endif %}
            >{{ link.label | safe }}</a>
        {% else %}
            <span>{{ link.label | safe }}</span>
        {% endif %}
    {% endfor %}
</nav>
```

Если ссылки пагинации выводятся в нескольких представлениях, эту разметку можно вынести в [макрос шаблона](templates.md#components-with-macros).

```html
<!-- resources/views/components/pagination.html -->

{% macro pagination(paginator) %}
    <nav>
        {% for link in paginator.links %}
            {% if link.url %}
                <a
                    href="{{ link.url }}"
                    {% if link.active %}aria-current="page"{% endif %}
                >{{ link.label | safe }}</a>
            {% else %}
                <span>{{ link.label | safe }}</span>
            {% endif %}
        {% endfor %}
    </nav>
{% endmacro %}
```

Затем импортируйте и вызовите макрос в любом представлении.

```html
{% from "components.pagination" import pagination %}

{{ pagination(users) }}
```

<a name="rendering-links-with-inertia"></a>
### Рендеринг ссылок с помощью Inertia

Передайте paginator в props, например `props! { users }`, и выведите ссылки из его массива `links` с помощью компонента `Link` из Inertia. Подписи «Назад» и «Далее» содержат HTML-сущности, поэтому выводите их как HTML.

```tsx
import { Link } from '@inertiajs/react';

export default function Index({ users }) {
    return (
        <nav>
            {users.links.map((link, index) =>
                link.url ? (
                    <Link
                        key={index}
                        href={link.url}
                        className={link.active ? 'font-bold' : ''}
                        dangerouslySetInnerHTML={{ __html: link.label }}
                    />
                ) : (
                    <span key={index} dangerouslySetInnerHTML={{ __html: link.label }} />
                ),
            )}
        </nav>
    );
}
```

Если ссылки пагинации выводятся на нескольких страницах, вынесите их в общий компонент (например, `<Pagination links={users.links} />`), чтобы разметка и стили пагинации хранились в одном месте.

<a name="infinite-scroll"></a>
### Бесконечная прокрутка

Ленту часто удобнее читать как один длинный список, который пополняется при прокрутке, чем как набор пронумерованных страниц. Компонент `<InfiniteScroll>` из Inertia загружает следующую страницу, когда пользователь приближается к концу списка. Передайте paginator через `inertia::scroll_with`. Эта функция принимает callback, который загружает страницу.

```rust
use laravel::inertia::{self, Page, props};

pub async fn index() -> Page {
    inertia::render("Posts/Index", props! {
        posts => inertia::scroll_with(async || {
            Post::query().order_by(Post::id.desc()).cursor_paginate(15).await
        }),
        authors => inertia::lazy(async || User::query().order_by(User::name).get().await),
    })
}
```

Чтобы загрузить следующую страницу, компонент запрашивает из всех props только `posts`. Inertia вызывает замыкания только для запрошенных props. Поэтому при прокрутке выполняется запрос постов к базе данных, а запрос авторов пропускается.

`inertia::scroll(posts)` оборачивает уже полученный paginator. Значения, переданные в props напрямую, вычисляются ещё до того, как Inertia проверит, какие props запрошены. Поэтому, если у страницы есть другие props, лучше используйте `scroll_with`.

На странице оберните элементы в `<InfiniteScroll>` и укажите в `data` имя нужного поля из props. В props компонента можно также передать `loading`, чтобы показать индикатор, пока загружается следующая страница.

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll data="posts" loading={() => <div>Loading more posts...</div>}>
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

Чтобы вместо автоматической подгрузки при прокрутке показать кнопку «Загрузить ещё», добавьте в props компонента `manual`, а в `next` передайте функцию рендеринга, которая принимает `loading`, `fetch` и `hasMore`.

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll
            data="posts"
            manual
            next={({ loading, fetch, hasMore }) =>
                hasMore ? (
                    <button onClick={fetch} disabled={loading}>
                        {loading ? 'Loading...' : 'Load more'}
                    </button>
                ) : null
            }
        >
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

Дополнительные возможности, в том числе обратная прокрутка, буферы прокрутки и табличная разметка, описаны в [документации Inertia по бесконечной прокрутке](https://laravel.com/inertia/docs/infinite-scroll).
