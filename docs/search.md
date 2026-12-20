# Поиск

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Поисковые движки](#search-engines)
    - [Создание индексов](#creating-indexes)
- [Подключение поиска по моделям](#making-models-searchable)
    - [Разметка полей](#marking-fields)
    - [Особенности поисковых движков](#engine-specific-behavior)
    - [Имя индекса](#naming-the-index)
    - [Выбор строк для поиска](#choosing-which-rows-are-searchable)
- [Выполнение поиска](#searching)
    - [Фильтрация и сортировка](#filtering-and-ordering)
    - [Загрузка отношений](#loading-relationships)
    - [Пагинация](#pagination)
    - [Опции поискового движка](#engine-options)
- [Семантический поиск](#semantic-search)
    - [Эмбеддинги моделей](#embedding-your-models)
    - [Поиск по смыслу](#searching-by-meaning)
    - [Гибридный поиск](#hybrid-search)
    - [Генерация эмбеддингов на стороне поискового движка](#letting-the-engine-embed)
- [Синхронизация индекса](#keeping-the-index-in-sync)
    - [Синхронизация через queue](#queueing-syncs)
    - [Операции записи без событий модели](#writes-that-skip-model-events)
    - [Приостановка синхронизации](#pausing-syncing)
    - [Импорт и очистка индекса](#importing-and-flushing)
- [Собственные поисковые движки](#custom-engines)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

В Laravel можно добавить полнотекстовый и семантический поиск по [моделям](models.md). Например, читатели блога могут искать по заголовкам и текстам постов и видеть в результатах только опубликованные посты. Отметьте в модели поля для поиска. Вызов `Post::search("rust")` вернёт подходящие посты. Их можно фильтровать, сортировать и разбивать на страницы, как в любом запросе к модели:

```rust
use laravel::model::model;
use laravel::search::Searchable;
use laravel::time::Timestamp;

#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search]
    pub title: String,
    #[search(full_text)]
    pub body: String,
    #[search(filterable)]
    pub published: bool,
    #[search(filterable, sortable)]
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

impl Searchable for Post {}
```

Чтобы получить подходящие посты, обработчик передаёт поисковый запрос читателя в `Post::search`:

```rust
let posts = Post::search(terms)
    .filter(Post::published.eq(true))
    .limit(15)
    .get()
    .await?;
```

По умолчанию Laravel использует движок `database`. Он ищет прямо в таблице модели с помощью условий `LIKE` и полнотекстовых индексов базы данных. С него удобно начать: отдельный сервис и копия данных не нужны.

Если приложению уже не хватает поиска по базе данных (например, читатели рассчитывают, что поиск сработает и с опечатками, или в таблице миллионы строк), можно переключиться на [Meilisearch](#meilisearch), [Typesense](#typesense) или [Turbopuffer](#turbopuffer), изменив переменные окружения. Эти сервисы хранят отдельный индекс строк, по которым ведётся поиск. При изменении моделей Laravel [синхронизирует индекс](#keeping-the-index-in-sync). Определения моделей и поисковые запросы остаются одинаковыми для всех движков.

<a name="configuration"></a>
## Конфигурация

Поиск подключается через необязательную Cargo feature. Включите `search` для `laravel-rust` в файле `Cargo.toml` приложения:

```toml
[dependencies]
laravel-rust = { version = "1", features = ["database-postgres", "search"] }
```

Laravel читает настройки поиска из переменных окружения. Значения по умолчанию подходят большинству приложений:

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `SEARCH_ENGINE` | `database` | Выбирает поисковый движок: `database`, `meilisearch`, `typesense`, `turbopuffer` или `discard`. |
| `SEARCH_QUEUE` | `false` | Синхронизирует индекс через [job в queue](#queueing-syncs), а не во время обработки запроса. |
| `SEARCH_PREFIX` | Без префикса | Добавляет префикс (например, `staging_`) к имени каждого индекса и ключу каждой блокировки синхронизации, чтобы приложения могли использовать общий поисковый сервис или cache без конфликтов. |

<a name="search-engines"></a>
### Поисковые движки

Движок `database` ищет напрямую в PostgreSQL, MySQL, MariaDB и SQLite. Дополнительные переменные окружения ему не нужны. Чтобы отключить индексацию и поиск (например, на сервере для предрелизных проверок, который использует ту же базу данных, что и production), задайте `SEARCH_ENGINE=discard`. Движок `discard` ничего не хранит, ничего не находит и никогда не вызывает ваш [генератор эмбеддингов](#embedding-your-models).

Чтобы использовать выделенный поисковый сервис, задайте `SEARCH_ENGINE` и учётные данные сервиса в файле `.env`.

<a name="meilisearch"></a>
#### Meilisearch

[Meilisearch](https://www.meilisearch.com) — поисковый движок с открытым исходным кодом. Его можно запустить на своём сервере или в Meilisearch Cloud. Задайте `SEARCH_ENGINE`, URL сервера и мастер-ключ или ключ API:

```ini
SEARCH_ENGINE=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

Значение `MEILISEARCH_HOST` по умолчанию — `http://localhost:7700`. Если локальный сервер запущен без мастер-ключа, `MEILISEARCH_KEY` можно не задавать.

<a name="typesense"></a>
#### Typesense

[Typesense](https://typesense.org) — поисковый движок с открытым исходным кодом. Его можно запустить на своём сервере или в Typesense Cloud. Задайте `SEARCH_ENGINE`, хост, порт, протокол и ключ API сервера:

```ini
SEARCH_ENGINE=typesense
TYPESENSE_HOST=localhost
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_API_KEY=xyz
```

Значения по умолчанию: `TYPESENSE_HOST` — `localhost`, `TYPESENSE_PORT` — `8108`, `TYPESENSE_PROTOCOL` — `http`.

<a name="turbopuffer"></a>
#### Turbopuffer

[Turbopuffer](https://turbopuffer.com) — поисковый движок на основе объектного хранилища, доступный как сервис. Задайте `SEARCH_ENGINE`, ключ API и регион, если он отличается от региона по умолчанию `gcp-us-central1`:

```ini
SEARCH_ENGINE=turbopuffer
TURBOPUFFER_API_KEY=your-api-key
TURBOPUFFER_REGION=gcp-us-central1
```

<a name="creating-indexes"></a>
### Создание индексов

Выделенные поисковые движки хранят настройки индексов, которые определяются [разметкой полей](#marking-fields). Например, в настройках указано, по каким полям можно искать, фильтровать и сортировать. Чтобы создать недостающие индексы и передать движку настройки, запустите `search:index`:

```shell
laravel search:index
```

Необходимость заранее запускать `search:index` зависит от движка:

- **Meilisearch** требует запустить `search:index` перед фильтрацией, сортировкой или использованием генераторов эмбеддингов. Пока движок не получит настройки, он отклоняет фильтры и сортировку. Laravel дожидается обновления настроек, чтобы они применялись к поисковым запросам сразу после deploy.
- **Typesense** автоматически создаёт отсутствующую коллекцию при первой записи, поэтому `search:index` нужна только при добавлении новых размеченных полей в существующую коллекцию.
- **Turbopuffer** автоматически создаёт пространство имён и применяет схему при каждой записи. Записывать документы можно сразу, без предварительного запуска `search:index` (запуск команды передаёт изменения схемы до следующей записи).
- **`database` и `discard`** не хранят отдельных индексов, поэтому команды `search:index` и `search:delete-index` сообщают, что выполнять нечего.

Typesense и Turbopuffer не умеют менять тип существующего поля. Если вы изменили тип Rust у размеченного поля, пересоздайте индекс командами `search:delete-index`, `search:index` и `search:import`. Если изменений нет, повторный запуск `search:index` безопасен, поэтому команду всё равно можно включить в скрипт для deploy перед `search:import`.

Чтобы создать или обновить индекс одной модели, передайте имя её структуры или индекса (с префиксом `SEARCH_PREFIX` или без него: при префиксе `staging_` имена `staging_posts` и `posts` соответствуют модели `Post`):

```shell
laravel search:index Post
```

Поиск по индексу, которого ещё нет, завершается успешно и возвращает пустой результат (и `null` для `raw`). Поэтому страницы работают и до первого импорта. Если поиск на новом сервере совсем ничего не находит, проверьте, совпадает ли `SEARCH_PREFIX` с префиксом, который использовали при создании индексов.

Чтобы удалить индекс вместе со всеми документами и настройками (например, после переименования индекса через `searchable(index = "..")`), запустите `search:delete-index` с именем модели или индекса. Префикс `SEARCH_PREFIX` добавляется автоматически, если имя ещё не начинается с него:

```shell
laravel search:delete-index Post
laravel search:delete-index old_posts
```

Если индекса нет, команда сообщает, что удалять нечего, и завершается успешно. Это верно для любого движка и любого имени, поэтому скрипт для deploy, который удаляет старый индекс, можно запускать повторно.

<a name="making-models-searchable"></a>
## Подключение поиска по моделям

Чтобы включить поиск по модели, добавьте `searchable` в её атрибут `#[model(..)]`, отметьте поля для поиска атрибутом `#[search]` и реализуйте `Searchable`. У всех методов `Searchable` есть реализации по умолчанию, поэтому для начала достаточно пустого блока:

```rust
// src/models/post.rs
use laravel::model::model;
use laravel::search::Searchable;

#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search]
    pub title: String,
    #[search(filterable)]
    pub published: bool,
}

impl Searchable for Post {}
```

<a name="marking-fields"></a>
### Разметка полей

Поиск учитывает только размеченные поля. Остальные столбцы, например `stripe_customer_id`, в индекс не попадают. Атрибут `#[search]` без параметров включает текстовый поиск по полю. Чтобы совпадения в одном текстовом поле поднимались выше совпадений в другом, укажите `weight` (если движок поддерживает веса полей):

```rust
use laravel::model::model;
use laravel::search::Searchable;

#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search(weight = 3)]
    pub title: String,
    #[search]
    pub body: String,
}

impl Searchable for Post {}
```

Для фильтрации и сортировки тоже нужна разметка: они работают только по полям, которые учитывает индекс. Чтобы фильтровать результаты по полю, укажите `filterable`, а чтобы сортировать по нему — `sortable`. У одного поля могут быть обе отметки:

```rust
#[search(filterable, sortable)]
pub created_at: Timestamp,
```

По текстовому полю можно также фильтровать или сортировать результаты. Укажите `text` рядом с `filterable` или `sortable`, если поле должно участвовать и в текстовом поиске, и в фильтрации. Например, читатель может ввести название категории в поле поиска или выбрать её в выпадающем списке, чтобы отфильтровать результаты:

```rust
#[search(text, filterable)]
pub category: String,
```

Каждая отметка определяет, как индекс использует поле:

| Отметка | Назначение |
| --- | --- |
| `#[search]` или `#[search(text)]` | Включает текстовый поиск по полю. |
| `#[search(weight = 3)]` | Ставит совпадения в этом текстовом поле выше совпадений в полях с меньшим весом, если движок поддерживает веса. |
| `#[search(filterable)]` | Позволяет фильтровать результаты по полю. |
| `#[search(sortable)]` | Позволяет сортировать результаты по полю. |

Отметки для текстового поиска применяются к полям типа `String`. Отметки `filterable` и `sortable` подходят для любого скалярного столбца. Первичный ключ модели индексируется всегда. По нему можно фильтровать и сортировать без отметки. Разметить первичный ключ для текстового поиска нельзя. Если в поисковом запросе может прийти идентификатор, найдите строку по первичному ключу в обработчике.

<a name="engine-specific-behavior"></a>
### Особенности поисковых движков

Определения моделей и поисковые запросы одинаковы для всех движков, но у каждого движка свои сильные стороны и особенности сопоставления текста, индексации полей и сортировки результатов. Учитывайте их при выборе или смене движка.

<a name="database-engine"></a>
#### База данных

В движке `database` атрибут `#[search]` без параметров ищет подстроку без учёта регистра через `LIKE` (`%terms%`), а `weight` игнорируется. Чтобы ускорить запросы к базе данных или точнее ограничить совпадения, можно использовать ещё две отметки для текстовых полей:

- `#[search(prefix)]` ищет по префиксу через `LIKE` (`terms%`). Такой поиск может использовать обычный индекс и подходит, например, для адресов электронной почты или slug.
- `#[search(full_text)]` запускает полнотекстовый поиск по словам и сортирует результаты по релевантности. Он подходит для длинных текстов, например биографий или статей.

```rust
use laravel::model::model;
use laravel::search::Searchable;

#[model(searchable)]
pub struct User {
    pub id: i64,
    #[search]
    pub name: String,
    #[search(prefix)]
    pub email: String,
    #[search(full_text)]
    pub bio: String,
}

impl Searchable for User {}
```

Выделенные поисковые движки обрабатывают `prefix` и `full_text` так же, как `#[search]`, поскольку автоматически разбивают текст на отдельные token, ищут по префиксам и ведут полнотекстовые индексы.

В PostgreSQL, MySQL и MariaDB для поля `full_text` нужен полнотекстовый индекс. Создайте его в миграции таблицы с помощью [`table.full_text`](schema.md#creating-indexes):

```rust
table.text("body");
table.full_text(["body"]);
```

<a name="meilisearch-and-typesense"></a>
#### Meilisearch и Typesense

Meilisearch и Typesense ищут по целым словам и их префиксам и допускают опечатки. По произвольным подстрокам они не ищут, поэтому `onara` не найдёт «Editorial Carbonara», а `otw` найдёт «Taylor Otwell».

Typesense хранит первичные ключи как текст, поэтому по ним нельзя сортировать результаты или фильтровать их через `lt`, `le`, `gt` или `ge` (доступны только `eq`, `ne`, `is_in` и `is_not_in`).

<a name="turbopuffer-engine"></a>
#### Turbopuffer

Turbopuffer ищет по целым словам, а последнее слово поискового запроса считает префиксом. Если поисковый запрос содержит текст, Turbopuffer не поддерживает сортировку. Поэтому `order_by`, `latest` и `oldest` завершаются в нём ошибкой, если поисковый запрос не пуст.

<a name="naming-the-index"></a>
### Имя индекса

По умолчанию индекс каждой модели, доступной для поиска, получает имя её таблицы с префиксом `SEARCH_PREFIX`. В движке `database` индексом служит сама таблица. Если индексу нужно другое имя (например, когда две модели используют одну таблицу), передайте `index` в `searchable`:

```rust
#[model(searchable(index = "articles"))]
pub struct Post {
    // ...
}
```

<a name="choosing-which-rows-are-searchable"></a>
### Выбор строк для поиска

По умолчанию поиск охватывает все строки таблицы модели. Если в результаты должны попадать только определённые строки (например, опубликованные посты, но никогда черновики), реализуйте метод `indexed` из trait `Searchable`. Он принимает запрос к модели и ограничивает выборку. Поиск, синхронизация и импорт каждый раз используют запрос, который возвращает этот метод:

```rust
use laravel::db::Builder;
use laravel::search::Searchable;

impl Searchable for Post {
    fn indexed(query: Builder<Self>) -> Builder<Self> {
        query.filter(Post::published.eq(true))
    }
}
```

Метод `indexed` работает с обычным запросом к модели, поэтому поддерживает любые условия, в том числе по отношениям, и жадную загрузку через `with`. Например, на форуме можно включить в поиск только темы хотя бы с одним ответом. Условие `exists` для отношения определено в trait `Relation`. Импортируйте этот trait в файле модели:

```rust
use laravel::db::Builder;
use laravel::model::Relation;
use laravel::search::Searchable;

impl Searchable for Post {
    fn indexed(query: Builder<Self>) -> Builder<Self> {
        query.filter(Post::comments.exists())
    }
}
```

<a name="searching"></a>
## Выполнение поиска

Если добавить `searchable` в атрибут модели, как в `#[model(searchable)]`, у модели появится метод `search`. Передайте поисковый запрос в `Post::search` и вызовите `get`, чтобы получить подходящие модели. По умолчанию результаты отсортированы по релевантности. Например, этот обработчик считывает параметр строки запроса `q` с помощью структуры с атрибутом [`#[laravel::query]`](requests.md#query-string-input) и возвращает подходящие посты в формате JSON:

```rust
use laravel::prelude::*;

use crate::models::Post;

#[laravel::query]
pub struct PostSearch {
    #[default]
    q: String,
}

pub async fn index(
    Query(search): Query<PostSearch>,
) -> laravel::Result<Json<Vec<Post>>> {
    let posts = Post::search(&search.q).get().await?;

    Ok(Json(posts))
}
```

Помимо `get`, можно получить только наиболее релевантный результат, ограничить число результатов или получить только первичные ключи подходящих строк без загрузки моделей:

```rust
let post = Post::search("rust").first().await?;

let posts = Post::search("rust").limit(5).get().await?;

let ids = Post::search("rust").keys().await?;
```

Метод `first` возвращает `Option<Post>`. Если ни одна строка не подходит, результатом будет `None`.

Метод `Post::search` возвращает значение типа `laravel::search::Query<Post>`. Если несколько обработчиков применяют к поиску одни и те же фильтры (например, на общедоступной странице поиска и на странице администратора ищут только по опубликованным постам), можно вынести фильтрацию в функцию, которая принимает и возвращает значение этого типа:

```rust
use laravel::search::Query;

use crate::models::Post;

fn published(search: Query<Post>) -> Query<Post> {
    search.filter(Post::published.eq(true))
}
```

<a name="filtering-and-ordering"></a>
### Фильтрация и сортировка

В поисковом запросе работают те же условия фильтрации, что и в запросе к модели. Например, поиск по блогу можно ограничить опубликованными постами:

```rust
let posts = Post::search(terms)
    .filter(Post::published.eq(true))
    .get()
    .await?;
```

По умолчанию результаты отсортированы по релевантности. Если на странице поиска пользователи могут менять порядок, например выводить сначала свежие посты или сортировать товары по цене, вызовите `order_by`, `latest` или `oldest`:

```rust
let posts = Post::search(terms)
    .filter(Post::published.eq(true))
    .latest(Post::created_at)
    .get()
    .await?;
```

Некоторые фильтры применяются, только когда их выбирает читатель. Например, он может выбрать категорию в выпадающем списке рядом с полем поиска. Чтобы не строить поисковый запрос в несколько шагов, передайте необязательное значение в `when_some`. Laravel применит фильтр, только если получит `Some`, и передаст фильтру значение из него. Если у модели `Post` поле `category` отмечено `#[search(filterable)]`, обработчик может фильтровать результаты по параметру `category`, только когда он есть в строке запроса:

```rust
use laravel::prelude::*;

use crate::models::Post;

#[laravel::query]
pub struct PostSearch {
    #[default]
    q: String,
    category: Option<String>,
}

pub async fn index(
    Query(search): Query<PostSearch>,
) -> laravel::Result<Json<Vec<Post>>> {
    let posts = Post::search(&search.q)
        .when_some(search.category, |query, category| {
            query.filter(Post::category.eq(category))
        })
        .get()
        .await?;

    Ok(Json(posts))
}
```

Метод `when` делает то же для `bool`: `.when(only_published, |search| search.filter(Post::published.eq(true)))`.

Каждый вызов `filter` сравнивает одно поле со значением через `eq`, `ne`, `lt`, `le`, `gt` или `ge` либо со списком значений через `is_in` или `is_not_in`. В выдачу попадают только строки, которые проходят все добавленные фильтры. Чтобы найти строки с любым из нескольких значений одного поля (например, посты из двух указанных категорий), используйте `is_in`:

```rust
let posts = Post::search(terms)
    .filter(Post::published.eq(true))
    .filter(Post::category.is_in(["go", "rust"]))
    .get()
    .await?;
```

Фильтровать можно по полю с отметкой `filterable` или по первичному ключу модели. Сортировать можно по полю с отметкой `sortable` или по первичному ключу.

Поисковые запросы не поддерживают составные условия (`&`, `|`, `!`) и условия, доступные только в SQL (`like`, `has` для отношений, `db::raw!`). Задавайте ограничения, доступные только в SQL, в [`indexed`](#choosing-which-rows-are-searchable).

<a name="loading-relationships"></a>
### Загрузка отношений

Если вместе с результатами поиска нужны связанные модели, например автор каждого поста, вызовите `with`. Метод [жадно загружает отношения](model-relationships.md#eager-loading) для найденных моделей, как и `with` в запросе к модели:

```rust
let posts = Post::search(terms)
    .with(Post::author)
    .get()
    .await?;
```

Чтобы жадно загружать отношение при каждом поиске по модели, вызовите `with` внутри [`indexed`](#choosing-which-rows-are-searchable).

<a name="pagination"></a>
### Пагинация

Чтобы разбить результаты поиска на страницы, вызовите `paginate` или `simple_paginate`. Оба метода возвращают те же [paginator](pagination.md), что и запрос к модели. В ссылках на страницы сохраняется вся строка запроса, поэтому ссылка на вторую страницу результатов для `/posts?q=rust` ведёт на `/posts?q=rust&page=2`:

```rust
use laravel::pagination::Paginator;
use laravel::prelude::*;

use crate::models::Post;

#[laravel::query]
pub struct PostSearch {
    #[default]
    q: String,
}

pub async fn index(
    Query(search): Query<PostSearch>,
) -> laravel::Result<Json<Paginator<Post>>> {
    let posts = Post::search(&search.q)
        .filter(Post::published.eq(true))
        .paginate(15)
        .await?;

    Ok(Json(posts))
}
```

Метод `paginate` подсчитывает все подходящие строки, чтобы отобразить общее число страниц. Если нужны только ссылки на предыдущую и следующую страницы, вызовите `simple_paginate`, чтобы пропустить подсчёт.

<a name="engine-options"></a>
### Опции поискового движка

У каждого поискового сервиса есть настройки, для которых в Laravel нет отдельных методов, например `matchingStrategy` у Meilisearch или `num_typos` у Typesense. Передайте их в `options` в формате JSON, и Laravel добавит их к исходящему запросу. Движок `database` не отправляет запросов к поисковому сервису, поэтому поиск с `options` или `raw` завершается ошибкой:

```rust
use serde_json::json;

let posts = Post::search(terms)
    .options(json!({ "matchingStrategy": "all" }))
    .get()
    .await?;
```

Если помимо загруженных моделей вам нужны другие данные из ответа движка (например, фрагменты с подсветкой совпадений в Meilisearch), вызовите `raw` вместо `get`. Метод возвращает полный JSON-ответ движка в виде `serde_json::Value`. По умолчанию Laravel запрашивает у Meilisearch и Typesense только первичный ключ каждого документа. Чтобы получить дополнительные поля в исходном ответе, передайте `attributesToRetrieve` для Meilisearch (или `include_fields` для Typesense):

```rust
use serde_json::json;

let response = Post::search(terms)
    .options(json!({
        "attributesToRetrieve": ["id", "title"],
        "attributesToHighlight": ["title"],
    }))
    .raw()
    .await?;

if let Some(hits) = response["hits"].as_array() {
    for hit in hits {
        let id = hit["id"].as_i64();
        let highlighted = hit["_formatted"]["title"].as_str();
        // ...
    }
}
```

Если имя опции совпадает с именем параметра, который отправляет Laravel, опция заменяет значение Laravel. Например, `filter` в Meilisearch заменяет фильтры, сформированные Laravel, а `limit` переопределяет размер страницы.

Через опцию фильтра самого движка можно также задать условие `OR` для разных полей. Эта опция заменяет все фильтры Laravel (включая фильтры по tenant, например `team_id`), поэтому включите в выражение все необходимые условия. Вот пример для Meilisearch, где поля `team_id`, `shared` и `user_id` отмечены как `filterable`:

```rust
let filter = format!(
    "team_id = {} AND (shared = true OR user_id = {})",
    user.team_id, user.id
);

let posts = Post::search(terms)
    .options(json!({ "filter": filter }))
    .get()
    .await?;
```

<a name="semantic-search"></a>
## Семантический поиск

Текстовый поиск находит посты, в которых встречаются слова из запроса, но читатели часто описывают то, что ищут, другими словами. Читатель, который вводит «рецепты пасты», хочет найти ваш пост «Как я готовлю карбонару», хотя в нём ни разу не встречается слово «паста».

Семантический поиск находит посты по смыслу. Модель эмбеддингов преобразует текст каждого поста в эмбеддинг — список чисел. Близким по смыслу текстам соответствуют близкие эмбеддинги. При каждом поиске запрос читателя сравнивается с сохранёнными эмбеддингами.

<a name="embedding-your-models"></a>
### Эмбеддинги моделей

Чтобы включить поиск по смыслу, объявите эмбеддинги в `#[model(..)]` и укажите размерность векторов, которые выдаёт модель эмбеддингов. Например, для модели OpenAI `text-embedding-3-small` размерность равна 1536:

```rust
use laravel::model::model;
use laravel::search::Searchable;

#[model(searchable(embedding(dimensions = 1536)))]
pub struct Post {
    pub id: i64,
    #[search(weight = 3)]
    pub title: String,
    #[search(full_text)]
    pub body: String,
}

impl Searchable for Post {}
```

Способ хранения векторов зависит от поискового движка:

- **Meilisearch, Typesense и Turbopuffer** хранят эмбеддинг каждой модели прямо в поисковом индексе вместе с остальными полями. Столбец `embedding` в базе данных не нужен. Добавив `embedding(...)`, запустите `search:index` (для Meilisearch и Typesense), чтобы добавить векторное поле в индекс, затем запустите [`search:import`](#importing-and-flushing), чтобы сгенерировать эмбеддинги для существующих строк.
- **`database`** хранит эмбеддинг каждой модели в векторном столбце `embedding` в таблице модели. Это поддерживается в PostgreSQL с pgvector и в MariaDB 11.7 и новее.

<a name="storing-embeddings-in-your-database"></a>
#### Хранение эмбеддингов в базе данных

Если вы используете движок `database`, добавьте в миграции векторный столбец `embedding` той же размерности, допускающий NULL. Добавлять соответствующее поле в структуру модели не нужно:

```rust
table.vector("embedding", 1536).nullable();
```

В PostgreSQL можно добавить вызов `.index()`, чтобы создать векторный индекс HNSW и ускорить семантический поиск по большим таблицам. Подробнее см. [раздел о векторных столбцах в руководстве по построителю схемы](schema.md#vector-columns):

```rust
table.vector("embedding", 1536).nullable().index();
```

<a name="registering-an-embedder"></a>
#### Регистрация генератора эмбеддингов

Если [AI SDK](ai.md#embeddings) включён через feature `ai`, Laravel автоматически генерирует эмбеддинги, используя провайдера из `AI_EMBEDDINGS_PROVIDER` и размерность, указанную в модели. Laravel сам передаёт подсказки для документов и поисковых запросов и управляет cache эмбеддингов. Дополнительная настройка в `src/app.rs` не нужна.

Если вы не используете feature `ai` или хотите заменить генератор эмбеддингов для поиска (например, чтобы указать другого провайдера или другую модель), зарегистрируйте функцию генерации эмбеддингов через `app.search().embed_with` в `src/app.rs`. Функция получает `Vec<String>` и возвращает по одному `laravel::db::Vector` на каждый входной текст в том же порядке:

```rust
// src/app.rs
use laravel::ai;
use laravel::db::Vector;

Application::configure()
    .with_services(|app| {
        app.search().embed_with(|texts: Vec<String>| async move {
            let response = ai::embeddings(texts)
                .provider("openai")
                .dimensions(1536)
                .await?;

            Ok(response.embeddings.into_iter().map(Vector::from).collect())
        });
    })
    // ...
```

Laravel генерирует эмбеддинги при каждой [синхронизации](#keeping-the-index-in-sync) модели (до 100 строк за вызов). Даже в движке `database` Laravel генерирует эмбеддинги после `create!` и после обновления размеченных полей. Вектор сохраняется в столбец `embedding` и не запускает повторную синхронизацию. Чтобы сгенерировать эмбеддинги для существующих строк, запустите [`search:import`](#importing-and-flushing).

<a name="customizing-the-embedded-text"></a>
#### Выбор текста для эмбеддинга

По умолчанию Laravel объединяет все непустые текстовые поля, размеченные для поиска (`#[search]`, `prefix`, `full_text` или `weight`), разделяя их пустыми строками, и генерирует эмбеддинг для полученного текста. Неразмеченные столбцы никогда не используются для генерации эмбеддингов и не отправляются в индекс.

Чтобы задать текст для эмбеддинга, реализуйте `embedding_input`. Например, можно использовать только заголовок, если число token в тексте поста превышает лимит модели эмбеддингов. Laravel не знает, какие столбцы читает `embedding_input`. Поэтому если метод возвращает `Some`, синхронизация запускается при каждом обновлении, если только вы не переопределили [`needs_reindex`](#keeping-the-index-in-sync):

```rust
use laravel::search::Searchable;

impl Searchable for Post {
    fn embedding_input(&self) -> Option<String> {
        Some(self.title.clone())
    }
}
```

Если текст для эмбеддинга пуст, Laravel не вызывает генератор эмбеддингов и очищает сохранённый эмбеддинг модели.

<a name="searching-by-meaning"></a>
### Поиск по смыслу

Вызовите `semantic`, чтобы отсортировать посты по близости их сохранённых эмбеддингов к эмбеддингу запроса читателя. Самые близкие посты будут первыми. Laravel генерирует эмбеддинг запроса при поиске и не сопоставляет запрос напрямую с текстом поста, поэтому по запросу «рецепты пасты» найдётся пост о карбонаре:

```rust
let posts = Post::search("pasta recipes")
    .semantic()
    .limit(10)
    .get()
    .await?;
```

Близость определяется косинусным сходством. Значение 1 соответствует одинаковому смыслу, а для несвязанных текстов значения приближаются к 0. В движке `database` семантический поиск по умолчанию оставляет посты со сходством не ниже `0.4`. Meilisearch, Typesense и Turbopuffer ранжируют все посты по сходству без порога. Чтобы задать порог самостоятельно, используйте `min_similarity`:

```rust
let posts = Post::search(terms)
    .semantic()
    .min_similarity(0.5)
    .paginate(15)
    .await?;
```

В Meilisearch `min_similarity` задаёт порог для оценки ранжирования самого движка, а не для косинусного сходства. Пост, не связанный с запросом по смыслу, получает там оценку около 0,5. Turbopuffer не поддерживает порог сходства, поэтому `min_similarity` приводит к ошибке.

У каждой модели эмбеддингов своё распределение значений косинусного сходства, поэтому `min_similarity` может потребоваться подобрать на своих данных. Попробуйте несколько запросов и поднимите порог до границы, ниже которой в выдаче начинаются нерелевантные результаты.

Фильтры, `with`, `limit` и пагинация работают так же, как при текстовом поиске. Порядок результатов определяется сходством, поэтому семантический поиск с `order_by`, `latest` или `oldest` завершается ошибкой с указанием на конфликт. Семантический и гибридный поиск с пустым запросом тоже завершаются ошибкой: сравнивать по смыслу нечего. Если поле поиска пустое, используйте текстовый поиск.

<a name="hybrid-search"></a>
### Гибридный поиск

Семантический поиск может пропустить пост с точным ключевым словом или кодом товара, а текстовый — посты, в которых ту же мысль выразили другими словами. Вызов `hybrid` объединяет ранжирование по тексту и по смыслу. Сначала идут посты, которые получили высокие оценки и по тексту, и по смыслу:

```rust
let posts = Post::search(terms).hybrid().paginate(15).await?;
```

По умолчанию у текстового и семантического ранжирования одинаковый вес (`1.0` и `1.0`). Чтобы одному из них придать больший вес, вызовите `weights`, передав сначала вес совпадения по тексту, а затем вес совпадения по смыслу. Значения относительны: с весами `1.0` и `2.0` совпадение по смыслу влияет на результат вдвое сильнее совпадения по тексту. Это удобно, например, в справочном центре, где читатели редко вводят именно те термины, которые используют авторы:

```rust
let posts = Post::search(terms)
    .hybrid()
    .weights(1.0, 2.0)
    .paginate(15)
    .await?;
```

Метод `min_similarity` задаёт минимальное сходство для семантической части гибридного поиска. Поэтому пост, который не соответствует запросу ни по словам, ни по смыслу, не попадёт в результаты.

Каждый движок объединяет результаты текстового и семантического ранжирования по-своему, поэтому один и тот же запрос может вернуть посты в разном порядке на разных движках.

<a name="letting-the-engine-embed"></a>
### Генерация эмбеддингов на стороне поискового движка

Если вы не хотите обращаться к провайдеру эмбеддингов из приложения, Meilisearch, Typesense и Turbopuffer могут сами генерировать эмбеддинги для документов и поисковых запросов. Модели достаточно стандартного атрибута `#[model(searchable)]` и разметки текстовых полей. Объявление `embedding(...)` и callback `embed_with` не нужны:

```rust
use laravel::model::model;
use laravel::search::Searchable;

#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search(weight = 3)]
    pub title: String,
    #[search]
    pub body: String,
}

impl Searchable for Post {}
```

Как только вы настроите переменную окружения для эмбеддингов выбранного движка по одному из примеров ниже, `semantic()` и `hybrid()` заработают автоматически.

<a name="typesense-embeddings"></a>
#### Typesense

Укажите в `TYPESENSE_EMBEDDING_MODEL` модель, которую поддерживает Typesense (например, встроенную `ts/all-MiniLM-L12-v2`), и запустите `laravel search:index`. Команда добавит поле `embedding`, значение которого Typesense вычисляет по текстовым полям вашей модели:

```ini
TYPESENSE_EMBEDDING_MODEL=ts/all-MiniLM-L12-v2
```

Для модели OpenAI также укажите `TYPESENSE_EMBEDDING_API_KEY`. Typesense использует этот ключ, чтобы генерировать эмбеддинги для документов и поисковых запросов:

```ini
TYPESENSE_EMBEDDING_MODEL=openai/text-embedding-3-small
TYPESENSE_EMBEDDING_API_KEY=sk-...
```

После изменения `TYPESENSE_EMBEDDING_API_KEY` пересоздайте коллекцию командами `search:delete-index`, `search:index` и `search:import`. При этом Typesense заново сгенерирует эмбеддинги для всех документов.

<a name="turbopuffer-embeddings"></a>
#### Turbopuffer

Задайте в `TURBOPUFFER_EMBEDDING_MODEL` одну из [моделей эмбеддингов Turbopuffer](https://turbopuffer.com/docs/embedding), доступных в вашем регионе. Laravel объединяет текстовые поля каждого поста, разделяя их пустыми строками, и записывает результат в атрибут `embedding_input`. Turbopuffer генерирует эмбеддинг по этому атрибуту:

```ini
TURBOPUFFER_EMBEDDING_MODEL=openai/text-embedding-3-small
```

Turbopuffer взимает плату за каждый token, обработанный при генерации эмбеддинга. Поэтому для существующих строк запустите `laravel search:import` один раз, а не при каждом deploy. Если в пространстве имён уже есть документы, добавленные до настройки `TURBOPUFFER_EMBEDDING_MODEL`, пересоздайте пространство имён командами `search:delete-index`, `search:index` и `search:import`.

<a name="meilisearch-embeddings"></a>
#### Meilisearch

Задайте для `MEILISEARCH_EMBEDDING_SOURCE` значение `huggingFace`, если Meilisearch будет запускать модель сам, или `openAi`. Имя модели задайте в `MEILISEARCH_EMBEDDING_MODEL`. Для модели OpenAI также нужно задать `MEILISEARCH_EMBEDDING_API_KEY`:

```ini
MEILISEARCH_EMBEDDING_SOURCE=huggingFace
MEILISEARCH_EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
```

```ini
MEILISEARCH_EMBEDDING_SOURCE=openAi
MEILISEARCH_EMBEDDING_MODEL=text-embedding-3-small
MEILISEARCH_EMBEDDING_API_KEY=sk-...
```

Meilisearch хранит конфигурацию генератора эмбеддингов в настройках каждого индекса. Запустите `laravel search:index`, чтобы зарегистрировать генератор в поисковых индексах, даже если приложение новое и данных ещё нет. Meilisearch генерирует эмбеддинг по первым 400 байтам размеченных текстовых полей каждой модели, соединённых пустыми строками.

Если позже вы измените источник, модель или набор размеченных текстовых полей либо уберёте `MEILISEARCH_EMBEDDING_SOURCE`, снова запустите `laravel search:index`, чтобы обновить или удалить генератор эмбеддингов.

Если вы хотите сами настроить генератор эмбеддингов в настройках каждого индекса (например, задать свой `documentTemplate`, как показано в [руководстве Meilisearch по поиску с ИИ](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started)), укажите имя генератора в `MEILISEARCH_EMBEDDER`. Laravel будет использовать его при поиске и оставит его настройки как есть:

```ini
MEILISEARCH_EMBEDDER=posts
```

<a name="keeping-the-index-in-sync"></a>
## Синхронизация индекса

Когда приложение вызывает `create!`, `update!`, `delete` или `destroy` для модели, доступной для поиска, Laravel синхронизирует строку после commit [транзакции базы данных](database.md#transactions), в которой выполнялась запись. При откате транзакции синхронизации не будет.

В Typesense и Turbopuffer изменения сразу видны в результатах поиска, как только операция записи с синхронизацией завершается. Meilisearch применяет изменения асинхронно в фоновом режиме, поэтому новый или обновлённый пост может появиться в результатах поиска с небольшой задержкой после завершения записи.

При каждой синхронизации Laravel заново читает строку через [`indexed`](#choosing-which-rows-are-searchable). Если `indexed` по-прежнему возвращает строку, Laravel отправляет её размеченные поля в индекс. Если метод больше не возвращает строку (например, пост сняли с публикации или удалили), Laravel удаляет её из индекса.

Обновление запускает синхронизацию, только если меняется размеченное поле или первичный ключ. Например, синхронизации не будет, если изменился счётчик просмотров в неразмеченном столбце. Если в модели определён `indexed` или `embedding_input`, синхронизация запускается при каждом обновлении, потому что Laravel не знает, какие столбцы читают эти методы. Чтобы самостоятельно указать, изменение каких столбцов запускает синхронизацию, переопределите `needs_reindex`:

```rust
use laravel::model::Changes;
use laravel::search::Searchable;

impl Searchable for Post {
    fn needs_reindex(&self, changes: &Changes<Self>) -> bool {
        changes.has(Post::title) || changes.has(Post::author_id)
    }
}
```

Если при синхронизации происходит сбой движка (например, поисковый сервис недоступен), запись в базу данных всё равно завершается успешно, поскольку строка уже сохранена. Laravel [сообщает об ошибке синхронизации](errors.md#reporting-errors) с именем и ключом модели. Вызовы `create!`, `update!`, `delete` и транзакция, в которой выполнялась запись, завершаются как обычно. Чтобы при кратковременных сбоях синхронизация автоматически повторялась, включите [синхронизацию через queue](#queueing-syncs). Когда сервис снова заработает, передайте затронутые строки в `search::sync` или запустите `search:import`, чтобы повторно синхронизировать таблицу. При прямом вызове `search::sync` возвращает ошибки синхронизации вызывающему коду.

Движок `database` выполняет запросы прямо к таблице. Отдельного индекса для синхронизации у него нет, но для модели с [объявленными эмбеддингами](#embedding-your-models) синхронизируются сами эмбеддинги.

<a name="queueing-syncs"></a>
### Синхронизация через queue

По умолчанию Laravel синхронизирует индекс до того, как операция записи модели вернёт результат. В production задайте `SEARCH_QUEUE=true`, чтобы синхронизация выполнялась в [queue](queues.md) и медленный поисковый сервис не задерживал веб-запросы:

```ini
SEARCH_QUEUE=true
```

Если редактор несколько раз за минуту сохраняет пост, индексу достаточно последней версии. При синхронизации одной строки Laravel [объединяет частые изменения](queues.md#debounced-jobs). Job ждёт новых правок 5 секунд перед запуском, но суммарно не дольше минуты. Если поисковый сервис временно недоступен, job синхронизации выполняет до 10 попыток с backoff в 1, 5 и 30 секунд. Если попытки исчерпаны, job попадает в таблицу для job, завершившихся ошибкой. В сообщении об ошибке указаны имя модели и ключи (например, ``syncing `Post` 42: ...``).

При синхронизации одной строки Laravel также берёт блокировку этой строки в хранилище [cache](cache.md) по умолчанию. Так более ранняя синхронизация, которая выполняется медленнее, не перезапишет результат более поздней. Если job обнаружит, что строка заблокирована, он вернётся в queue с задержкой в одну секунду, и это засчитается как одна из 10 попыток. Поскольку данные для объединения изменений и блокировки строк хранятся в cache, в production используйте общее хранилище cache, например `database` или `redis`.

Чтобы настроить время ожидания новых правок и его верхний предел, создайте [файл конфигурации](configuration.md#config-files) `src/config/search.rs` и зарегистрируйте его в `src/config/mod.rs`:

```rust
// src/config/search.rs
use laravel::config::search::Search;
use laravel::config::{self, Env};
use laravel::time::ToSpan;

#[config::section]
fn search(env: &Env) -> Search {
    Search {
        debounce_for: 10.seconds().into(),
        max_wait: 2.minutes().into(),
        ..Search::from_env(env)
    }
}
```

<a name="writes-that-skip-model-events"></a>
### Операции записи без событий модели

Массовые операции через запросы, например `Post::query().filter(..).update()`, `insert` и `upsert`, не отправляют [события модели](models.md#events), поэтому Laravel не синхронизирует эти изменения автоматически. После массовой записи передайте тот же запрос в `search::sync`:

```rust
use laravel::search;

Post::query()
    .filter(Post::author_id.eq(author.id))
    .update()
    .published(false)
    .await?;

search::sync(Post::query().filter(Post::author_id.eq(author.id))).await?;
```

Функция `search::sync` принимает запрос к модели, одну модель (`&post`) или список моделей. Она извлекает первичные ключи и повторно читает строки из базы данных через [`indexed`](#choosing-which-rows-are-searchable) порциями по 500. Строки, которые всё ещё удовлетворяют условиям выборки, функция добавляет в индекс или обновляет, а из индекса удаляет ключи строк, которые больше не существуют или перестали удовлетворять условиям `indexed`. При `SEARCH_QUEUE=true` функция отправляет в queue по одному job на каждые 500 строк без ожидания новых правок.

Если у вас уже есть идентификаторы записей для удаления, `Post::destroy(ids).await?` удалит записи и автоматически синхронизирует индекс. При массовом удалении через запрос `search::sync` не увидит уже удалённые строки. Поэтому сначала загрузите посты, затем удалите их и передайте загруженные модели в `search::sync`, чтобы убрать посты из индекса:

```rust
use laravel::search;

let posts = Post::query().filter(Post::author_id.eq(author.id));
let deleted = posts.get().await?;

posts.delete().await?;

search::sync(&deleted).await?;
```

<a name="pausing-syncing"></a>
### Приостановка синхронизации

Если нужно записать много строк без синхронизации каждой по отдельности (например, в seeder, после которого импортируется вся таблица), оберните операции записи в `search::without_syncing`:

```rust
use laravel::search;

search::without_syncing(async || {
    // Create the posts...
    Ok(())
})
.await?;
```

Внутри `without_syncing` остальные listener событий модели продолжают работать. Если явно вызвать `search::sync` внутри замыкания, переданные в него строки всё равно синхронизируются. Операции записи внутри [транзакции базы данных](database.md#transactions) не синхронизируются даже после её commit, независимо от того, оборачивает ли `without_syncing` транзакцию или выполняется внутри неё.

Если seeder приостанавливает синхронизацию или выполняет массовую вставку через `insert`, после него запустите `search:import`, чтобы новые посты появились в индексе:

```shell
laravel db:seed
laravel search:import Post
```

<a name="importing-and-flushing"></a>
### Импорт и очистка индекса

Когда вы включаете поиск по существующей модели или меняете разметку её полей, запустите `search:import`. Команда обрабатывает все строки, которые возвращает `indexed`, порциями по 500: добавляет новые документы и обновляет существующие на месте. При `SEARCH_QUEUE=true` Laravel отправляет в queue по одному job на каждые 500 строк. Передайте имя структуры модели или имя индекса (с префиксом `SEARCH_PREFIX` или без него):

```shell
laravel search:import Post
```

Чтобы очистить индекс перед импортом, например удалить устаревшие документы, которые больше не соответствуют условиям `indexed`, укажите `--fresh`. Чтобы удалить все документы из индекса модели без повторного импорта, запустите `search:flush`:

```shell
laravel search:import Post --fresh
laravel search:flush Post
```

Для модели с [объявленными эмбеддингами](#embedding-your-models) команда `search:import` также заново генерирует эмбеддинги для каждой строки, в том числе в движке `database`, где она заполняет столбец `embedding`. Запускайте её после смены модели эмбеддингов или изменения текста, из которого генерируется эмбеддинг модели. Laravel обращается к провайдеру эмбеддингов пакетами по 100 строк, поэтому импорт большой таблицы может занять некоторое время.

<a name="custom-engines"></a>
## Собственные поисковые движки

Если вы хотите использовать поисковый сервис, которого нет в поставке Laravel, например Algolia, реализуйте trait `search::Engine` для своего типа. Движок хранит документы, которые отправляет Laravel, и в ответ на поисковые запросы возвращает ключи подходящих строк. Перед вызовом движка Laravel проверяет, разрешены ли фильтры и сортировка разметкой полей, а затем загружает модели по полученным ключам:

```rust
use laravel::search::{Document, Engine, Hits, Index, Search};
use serde_json::Value;

pub struct Algolia {
    pub app_id: String,
}

impl Engine for Algolia {
    async fn upsert(
        &self,
        index: &Index,
        documents: &[Document],
    ) -> laravel::Result<()> {
        // Send the documents to Algolia...
        todo!()
    }

    async fn delete(&self, index: &Index, keys: &[Value]) -> laravel::Result<()> {
        // Remove the documents with these keys...
        todo!()
    }

    async fn search(&self, index: &Index, search: &Search) -> laravel::Result<Hits> {
        // Search Algolia and return the keys it finds...
        todo!()
    }

    async fn flush(&self, index: &Index) -> laravel::Result<()> {
        // Remove every document...
        todo!()
    }

    async fn sync_index(&self, index: &Index) -> laravel::Result<()> {
        // Create the index when it's missing, and send its settings...
        todo!()
    }

    async fn delete_index(&self, name: &str) -> laravel::Result<bool> {
        // Delete the index, returning whether it existed...
        todo!()
    }
}
```

Затем выберите движок в `src/config/search.rs` через `EngineConfig::custom` и передайте структуру с настройками:

```rust
// src/config/search.rs
use laravel::config::search::{EngineConfig, Search};
use laravel::config::{self, Env};

#[derive(Debug)]
pub struct AlgoliaSettings {
    pub app_id: String,
}

#[config::section]
fn search(env: &Env) -> Search {
    let settings = AlgoliaSettings {
        app_id: env.get("ALGOLIA_APP_ID").unwrap_or_default(),
    };

    Search {
        engine: EngineConfig::custom("algolia").settings(settings).into(),
        ..Search::from_env(env)
    }
}
```

Наконец, зарегистрируйте фабрику движка под тем же именем в `src/app.rs`. Laravel вызывает фабрику при первом поиске или синхронизации и передаёт настройки через `definition.settings`:

```rust
// src/app.rs
Application::configure()
    .with_services(|app| {
        app.search().extend("algolia", async |_app, definition| {
            let settings = definition.settings::<AlgoliaSettings>()?;

            Ok(Algolia {
                app_id: settings.app_id.clone(),
            })
        });
    })
```

Вместо этого пакет может зарегистрировать собственный движок в методе `register` своего [service provider](packages.md#service-providers). Если в `SEARCH_ENGINE` указан движок, который не зарегистрирован в коде, приложение не запустится и сообщит об ошибке с именем движка.

<a name="testing"></a>
## Тестирование

Большинство тестов моделей, доступных для поиска, следует запускать на движке `database`. В новых приложениях значение `SEARCH_ENGINE=database` закреплено в `src/testing.rs`, поэтому тесты используют этот движок, даже если в `.env` для разработки выбран Meilisearch. Движок `database` ищет прямо в тестовой базе данных, поэтому тесту, который создаёт пост и затем ищет его, достаточно обычной [тестовой базы данных](testing.md#refreshing-the-database) без поискового сервиса и дополнительной настройки:

```rust
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_search_page_finds_published_posts(
    app: Application,
) -> laravel::Result<()> {
    create!(Post { title: "Rust tips", published: true }).await?;
    create!(Post { title: "Rust drafts", published: false }).await?;

    app.get("/posts?q=rust")
        .await
        .assert_ok()
        .assert_json(json!({ "data": [{ "title": "Rust tips" }] }));

    Ok(())
}
```

Если для модели [объявлены эмбеддинги](#embedding-your-models), Laravel вызывает ваш генератор при каждой синхронизации, даже в движке `database`. Поэтому такие тесты обращались бы к вашему провайдеру эмбеддингов. Если тест не зависит от поиска (например, проверяет форму редактирования поста), запустите его на движке `discard`. Он ничего не индексирует, ничего не находит и никогда не вызывает ваш генератор эмбеддингов. Чтобы все тесты использовали `discard`, измените значение, которым переопределяется `SEARCH_ENGINE` в `src/testing.rs`:

```rust
// src/testing.rs
.with_envs([
    // ...
    ("SEARCH_ENGINE", "discard"),
])
```

<a name="testing-against-a-dedicated-engine"></a>
#### Тестирование с выделенным поисковым движком

Особенности конкретного движка (например, устойчивость Typesense к опечаткам) проявляются только при работе с реальным сервисом. Вынесите такие тесты в отдельный файл, например `tests/search_engines.rs`, и пометьте их атрибутом `#[ignore]`. Переопределите `SEARCH_ENGINE` через `with_envs` и задайте отдельный `SEARCH_PREFIX` (например, `test_blog_`), чтобы при удалении тестового индекса не затронуть индексы для разработки:

```rust
// tests/search_engines.rs
use laravel::model::create;
use laravel::testing::prelude::*;

fn app_on_typesense() -> Application {
    app::testing::configure()
        .with_envs([
            ("SEARCH_ENGINE", "typesense"),
            ("SEARCH_PREFIX", "test_blog_"),
        ])
        .create()
}

#[laravel::test(app = app_on_typesense)]
#[ignore = "needs Typesense"]
async fn typesense_tolerates_typos(app: Application) -> laravel::Result<()> {
    app.command("search:index Post").await.assert_successful();
    let post = create!(Post { title: "Carbonara at home" }).await?;

    let found = Post::search("carbonra").keys().await;
    app.command("search:delete-index Post").await.assert_successful();

    assert_eq!(found?, [post.id]);

    Ok(())
}
```

Чтобы запустить только эту группу, передайте `--ignored`, а чтобы запустить только тесты из этого файла, добавьте `--test search_engines`:

```shell
cargo test -- --ignored

cargo test --test search_engines -- --ignored
```

> [!NOTE]
> В MySQL и MariaDB полнотекстовый поиск не видит строки, записанные в транзакции, которая ещё не прошла commit. Тесты с [`refresh_database`](testing.md#refreshing-the-database) откатывают транзакцию без commit, поэтому в тесте на MySQL или MariaDB поиск `full_text` не найдёт совпадений. Проверяйте такие запросы на PostgreSQL.
