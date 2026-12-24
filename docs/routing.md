# Маршрутизация

- [Основы маршрутизации](#basic-routing)
    - [Файлы маршрутов по умолчанию](#the-default-route-files)
    - [Доступные методы маршрутизатора](#available-router-methods)
    - [Маршруты перенаправления](#redirect-routes)
    - [Маршруты для представлений и страниц Inertia](#view-and-inertia-routes)
    - [Список маршрутов](#listing-your-routes)
- [Параметры маршрутов](#route-parameters)
    - [Необязательные параметры](#optional-parameters)
    - [Ограничение значений параметров](#restricting-parameter-values)
    - [Модели в параметрах маршрута](#records-in-route-parameters)
- [Ссылки на маршруты](#routes-are-identified-by-their-handlers)
- [Группы маршрутов](#route-groups)
    - [Префиксы](#prefixes)
    - [Middleware](#middleware)
    - [Маршрутизация по домену](#domain-routing)
    - [Метаданные страницы](#head-metadata)
- [Ресурсные маршруты](#resource-routes)
    - [Регистрация отдельных действий](#partial-resources)
    - [Вложение ресурса в модуль родительского ресурса](#nested-resources)
    - [Одиночный ресурс](#single-resources)
    - [Middleware для отдельных действий](#resource-middleware)
- [Fallback-маршруты](#fallback-routes)
- [Подмена метода формы](#form-method-spoofing)
- [Доступ к текущему маршруту](#accessing-the-current-route)
- [CORS](#cors)
- [Маршрут health check](#the-health-route)

<a name="basic-routing"></a>
## Основы маршрутизации

Когда кто-то открывает страницу вашего приложения или отправляет форму, Laravel определяет подходящий маршрут по методу и URI запроса (например, `GET /greeting`). Маршрут указывает Laravel, какой код обработает запрос. В простейшем случае маршрут связывает URI с замыканием, которое возвращает ответ.

```rust
use laravel::prelude::*;

pub fn routes(route: &mut Router) {
    route.get("/greeting", async || "Hello World");
}
```

Замыкание может объявить нужные ему аргументы, а Laravel передаст их при поступлении запроса. Например, замыкание с аргументом типа `User` получает пользователя с ID из URI, поэтому запрос к `/users/1` вернёт имя пользователя с ID 1. Если пользователя с таким ID нет, Laravel вернёт страницу с кодом `404`.

```rust
use crate::models::User;

pub fn routes(route: &mut Router) {
    route.get("/users/{user}", async |user: User| user.name);
}
```

Замыкания удобны, когда нужно быстро добавить страницу. Но по мере роста приложения файл маршрутов с замыканиями становится труднее читать, ведь в нём собрана логика всех страниц. Поэтому большинство маршрутов указывают на [обработчики](handlers.md). Обработчик — асинхронная функция в отдельном модуле в каталоге `src/http/handlers`. В файле маршрутов остаётся короткий список URI, а в каждом обработчике — код одной страницы. Аргументы обработчика — extractor, например [запрос](requests.md), [сервис](container.md) или [параметры маршрута](#route-parameters). Обработчик возвращает [ответ](responses.md).

```rust
use crate::http::handlers::users;

pub fn routes(route: &mut Router) {
    route.get("/users", users::index);
    route.get("/users/{user}", users::show);
    route.post("/users", users::store);
}
```

<a name="the-default-route-files"></a>
### Файлы маршрутов по умолчанию

В каждом файле маршрутов определена функция, которая принимает `Router`. Файлы маршрутов приложения находятся в `src/routes` и регистрируются в `src/app.rs`.

```rust
Application::configure()
    .with_routing(|routing, _| {
        routing
            .web(routes::web::routes)
            .api(routes::api::routes);
    })
```

В большинстве приложений маршруты сначала определяют в `src/routes/web.rs`. На маршрутах, зарегистрированных через `web`, выполняется [группа middleware](middleware.md#middleware-groups) `web`. Эта группа обеспечивает поддержку сессий и зашифрованных cookie, а также [защиту от CSRF](csrf.md).

Если к API вашего приложения будут обращаться другие приложения, скрипты или сервисы, определите маршруты API в `src/routes/api.rs`. По умолчанию маршруты в группе middleware `api` работают без сохранения состояния. Вы можете [аутентифицировать запросы к API](api-authentication.md) с помощью персональных token доступа или разрешить своему фронтенду использовать cookie сессии.

Laravel добавляет `/api` в начало каждого URI в `src/routes/api.rs`, поэтому маршрут `/users` из этого файла отвечает на запросы к `/api/users`. Префикс можно изменить методом `api_prefix`.

```rust
routing.api(routes::api::routes).api_prefix("/api/v1");
```

Чтобы зарегистрировать файл маршрутов, к которому не применяется ни одна из этих групп, используйте `routes`. У таких маршрутов нет сессии, проверки CSRF и префикса, поэтому middleware для них вы выбираете сами.

```rust
// src/app.rs
.with_routing(|routing, _| {
    routing
        .web(routes::web::routes)
        .api(routes::api::routes)
        .routes(routes::webhooks::routes);
})
```

```rust
// src/routes/webhooks.rs
use laravel::prelude::*;

use crate::http::handlers::webhooks;
use crate::http::middleware::verify_stripe_signature;

pub fn routes(route: &mut Router) {
    route.middleware(verify_stripe_signature).group(|route| {
        route.post("/webhooks/stripe", webhooks::stripe);
    });
}
```

Методы `web`, `api` и `routes` можно вызывать несколько раз, чтобы распределить маршруты по разным файлам.

Второй аргумент замыкания — конфигурация приложения. С её помощью можно регистрировать отдельные маршруты только в определённых окружениях.

```rust
.with_routing(|routing, config| {
    routing.web(routes::web::routes);

    if config.app.debug {
        routing.web(routes::debug::routes);
    }
})
```

<a name="available-router-methods"></a>
### Доступные методы маршрутизатора

Маршрутизатор предоставляет отдельный метод для каждого HTTP-метода.

```rust
route.get(uri, handler);
route.post(uri, handler);
route.put(uri, handler);
route.patch(uri, handler);
route.delete(uri, handler);
route.options(uri, handler);
```

Маршрут `GET` отвечает и на запросы `HEAD`. Чтобы маршрут отвечал на несколько методов, используйте `on`, а чтобы на любой метод — `any`.

```rust
use laravel::http::Method;

route.on(&[Method::GET, Method::POST], "/search", search::show);
route.any("/webhooks/stripe", webhooks::stripe);
```

<a name="redirect-routes"></a>
### Маршруты перенаправления

Маршруту, который только перенаправляет на другой URI, обработчик не нужен. Для кода `302` используйте `redirect`, для кода `301` — `permanent_redirect`.

```rust
route.redirect("/here", "/there");
route.permanent_redirect("/here", "/there");
```

Перенаправления особенно удобны, когда меняются адреса разделов сайта. Допустим, публикации блога переехали с `/posts` на `/articles`. У посетителей и поисковых систем остались старые ссылки, поэтому настройте перенаправление на новые адреса. В целевом URI можно использовать те же параметры, что и в старом.

```rust
route.permanent_redirect("/posts/{post}", "/articles/{post}");
route.permanent_redirect("/blog/{*slug}", "https://blog.example.com/{*slug}");
```

Во втором перенаправлении подстановочный параметр `{*slug}` захватывает остаток пути вместе с косыми чертами. Поэтому запрос к `/blog/2026/hello-world` перенаправляется на `https://blog.example.com/2026/hello-world`. Это удобно, когда вы переносите целый раздел сайта на другой домен.

<a name="view-and-inertia-routes"></a>
### Маршруты для представлений и страниц Inertia

Некоторым страницам не нужна собственная логика, например странице о проекте или странице с тарифами, содержимое которой целиком задано в шаблоне. Чтобы не заводить обработчик, который только отрисовывает страницу, можно поручить самому маршруту отрисовать [представление](views.md) или страницу [Inertia](inertia.md). Передайте имя представления в `view` или имя компонента страницы в `inertia`.

```rust
route.view("/about", "about");
route.inertia("/pricing", "Pricing");
```

Представление получает только данные, [общие для всех представлений](views.md#sharing-data-with-all-views), а страница — только [общие props](inertia.md#shared-data). Если нужны дополнительные данные, напишите обработчик. У этих маршрутов и маршрутов перенаправления нет обработчика, на который можно [сослаться](#routes-are-identified-by-their-handlers), поэтому ссылайтесь на них по URI.

<a name="listing-your-routes"></a>
### Список маршрутов

[Консольная команда](console.md) `route:list` показывает все маршруты приложения.

```shell
laravel route:list
```

Команда поддерживает несколько опций. Опция `-v` показывает middleware каждого маршрута, а `--json` выводит список в формате JSON для скриптов и других инструментов. Чтобы увидеть только часть маршрутов, отфильтруйте список по URI опцией `--path=admin` или по обработчику опцией `--handler=users`.

<a name="route-parameters"></a>
## Параметры маршрутов

Чтобы получить значение сегмента URI (например, ID пользователя), задайте параметр маршрута в фигурных скобках.

```rust
route.get("/users/{user}", users::show);
route.get("/posts/{post}/comments/{comment}", comments::show);
```

Обработчик получает параметры через extractor `Params`, который преобразует каждый параметр в значение указанного вами типа (например, `u64` или `String`). Если параметров несколько, они передаются в кортеже в том же порядке, что и в URI.

```rust
use laravel::prelude::*;

pub async fn show(Params(id): Params<u64>) -> String {
    format!("User {id}")
}

pub async fn show_comment(Params((post, comment)): Params<(u64, u64)>) -> String {
    format!("Comment {comment} on post {post}")
}
```

Если значение параметра не удаётся преобразовать в указанный тип (например, при запросе к `/users/taylor` с параметром типа `u64`), Laravel отвечает кодом `404` и не вызывает обработчик.

Подстановочный параметр `{*path}` захватывает остаток URI вместе с косыми чертами.

```rust
route.get("/files/{*path}", files::show);
```

Если одному URI соответствуют несколько маршрутов, Laravel сравнивает их сегмент за сегментом. Фиксированный сегмент (`create`) имеет приоритет перед обычным параметром (`{user}`), а обычный параметр — перед подстановочным (`{*path}`). Поэтому запрос к `/users/create` попадёт на маршрут `/users/create`, даже если вы сначала зарегистрировали `/users/{user}`.

<a name="optional-parameters"></a>
### Необязательные параметры

Добавьте `?` к имени параметра, чтобы его сегмент стал необязательным. Необязательные параметры должны стоять в конце URI.

```rust
route.get("/archive/{year?}/{month?}", archive::show);
```

Этот маршрут подходит для `/archive`, `/archive/2026` и `/archive/2026/10`. Задайте каждому необязательному параметру тип `Option` и определите значения по умолчанию в обработчике. В этом примере обработчик получает параметры в структуре с именованными полями, поэтому `params.year` нельзя перепутать с `params.month`.

```rust
use laravel::prelude::*;
use serde::Deserialize;

#[derive(Deserialize)]
pub struct ArchiveParams {
    year: Option<u16>,
    month: Option<u8>,
}

pub async fn show(Params(params): Params<ArchiveParams>) -> String {
    match params.year {
        Some(year) => format!("Archive for {year}, month {:?}", params.month),
        None => "All archives".to_owned(),
    }
}
```

Кортеж тоже подойдёт. Если параметров один или два, запись будет короче. Например, `Params<(u16, Option<u8>)>` подойдёт для маршрута `/archive/{year}/{month?}`.

<a name="restricting-parameter-values"></a>
### Ограничение значений параметров

Если значение параметра не удаётся преобразовать в указанный тип, Laravel возвращает ответ с кодом `404`. Так выбранный тип ограничивает допустимые значения параметра. Чтобы принимать только значения из заданного набора (например, категории товаров в магазине), укажите для параметра тип перечисления.

```rust
use laravel::prelude::*;
use serde::Deserialize;

#[derive(Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Category {
    Movies,
    Songs,
    Paintings,
}

pub async fn show(Params(category): Params<Category>) -> &'static str {
    match category {
        Category::Movies => "Movies",
        Category::Songs => "Songs",
        Category::Paintings => "Paintings",
    }
}
```

Если назначить этот обработчик маршруту `/categories/{category}`, запрос к `/categories/songs` попадёт в обработчик, а запрос к `/categories/podcasts` получит ответ с кодом `404`.

<a name="records-in-route-parameters"></a>
### Модели в параметрах маршрута

Если параметр содержит ключ модели (например, ID публикации в `/posts/{post}`), укажите [модель](models.md#route-model-binding) как аргумент обработчика. Перед вызовом обработчика Laravel автоматически найдёт публикацию с этим ID в базе данных и передаст её как аргумент. Если публикации с таким ID нет, Laravel вернёт ответ с кодом `404` и не вызовет обработчик.

```rust
use crate::models::Post;

pub async fn show(post: Post) -> String {
    post.title
}
```

Чтобы найти публикацию по другому полю (например, по slug), укажите имя поля после двоеточия (`/blog/{post:slug}`). Подробнее о поиске моделей по полям, отличным от ID, читайте в разделе [о настройке ключа](models.md#customizing-the-key) руководства по моделям.

Чтобы получить модель не через аргументы обработчика (например, в middleware), передайте имя параметра в `request.model`.

```rust
let post: Post = request.model("post").await?;
```

Можно также вызвать `request.bound()` без имени параметра. Laravel использует имя модели в формате snake_case: `{post}` для `Post` или `{blog_post}` для `BlogPost`. Например, для маршрута `/posts/{post}` этот вызов вернёт ту же публикацию, что и `request.model("post")`.

```rust
let post: Post = request.bound().await?;
```

В маршруте `/posts/{post}/compare/{other}` вызов `request.bound()` по-прежнему использует `{post}`. Чтобы получить публикацию, на которую указывает `{other}`, передайте `"other"` в `request.model`.

```rust
let other: Post = request.model("other").await?;
```

Обработчик может одновременно принимать модель и другие параметры маршрута. Укажите модель отдельным аргументом, а остальные параметры получите через `Params`. Удобнее всего использовать структуру. В ней достаточно указать только нужные параметры, пропустив параметр модели. Например, для маршрута `/posts/{post}/comments/{sort}` подойдёт такая структура:

```rust
use laravel::prelude::*;
use serde::Deserialize;

use crate::models::Post;

#[derive(Deserialize)]
pub struct CommentParams {
    sort: String,
}

pub async fn index(post: Post, Params(params): Params<CommentParams>) -> String {
    format!("Comments on {}, sorted by {}", post.title, params.sort)
}
```

<a name="routes-are-identified-by-their-handlers"></a>
## Ссылки на маршруты

Чтобы сослаться на маршрут, укажите его обработчик — функцию, которую вы указали при регистрации маршрута. В обработчике или middleware передайте этот обработчик и параметры, если они есть, в `route!` или `redirect!` (оба макроса есть в [прелюдии](prelude.md)).

```rust
let url = route!(users::show, 1)?; // http://localhost/users/1

let response = redirect!(users::show, 1);
```

Вместо ID модели можно передать саму модель. Laravel подставит в параметр ключ маршрута этой модели. По умолчанию ключом служит её ID, если вы [не настроили другой ключ](models.md#customizing-the-key).

```rust
let url = route!(posts::show, &post)?; // http://localhost/posts/42

let response = redirect!(posts::show, &post);
```

Если у маршрута несколько параметров, передайте их в порядке, в котором они указаны в URI, или укажите их по имени в формате `key = value`.

```rust
// http://localhost/posts/42/comments/7
let url = route!(comments::show, &post, &comment)?;
```

Ссылки строятся по обработчикам, а не по URI, поэтому URI маршрута можно менять без правок в коде, который на него ссылается. Если вы переименуете или удалите обработчик, компилятор укажет на все вызовы `route!` и `redirect!`, в которых тот ещё используется.

Чтобы сгенерировать URL в [шаблоне](templates.md#urls), передайте в `route` путь к обработчику в том виде, в каком его выводит `route:list`, а затем параметры маршрута.

```html
<a href="{{ route("posts::show", post) }}">{{ post.title }}</a>
```

Подробнее о генерации URL, в том числе о том, как добавлять строки запроса и создавать подписанные URL, читайте в [документации по генерации URL](urls.md).

<a name="route-groups"></a>
## Группы маршрутов

Группы маршрутов позволяют задать общие атрибуты, например префикс или middleware, сразу для нескольких маршрутов. Группу можно вложить в другую группу. Префикс внутренней группы добавляется после префикса внешней, а на маршрутах внутренней группы выполняются middleware обеих групп.

<a name="prefixes"></a>
### Префиксы

Метод `prefix` добавляет префикс к URI каждого маршрута в группе. Например, все маршруты панели администрирования могут начинаться с `/admin`.

```rust
route.prefix("/admin").group(|route| {
    route.get("/users", admin::users::index); // Matches "/admin/users"...
});
```

<a name="middleware"></a>
### Middleware

Чтобы назначить [middleware](middleware.md) всем маршрутам группы, вызовите `middleware` перед `group`. При этом можно задать и другие атрибуты группы.

```rust
use laravel::auth::Authenticate;

route.prefix("/admin").middleware(Authenticate).group(|route| {
    route.get("/", admin::dashboard);
    route.get("/reports", admin::reports);
});
```

Можно также назначить middleware отдельному маршруту. Если маршрут входит в группу, его middleware выполняются после middleware группы. В этом примере все страницы панели администрирования доступны только вошедшим пользователям, а для доступа к странице оплаты нужен ещё и подтверждённый адрес электронной почты.

```rust
use laravel::auth::{Authenticate, RequireVerifiedEmail};

route.prefix("/admin").middleware(Authenticate).group(|route| {
    route.get("/", admin::dashboard);
    route.get("/billing", admin::billing).middleware(RequireVerifiedEmail);
});
```

Иногда на одном из маршрутов группы нужно отключить один из её middleware. Вызовите для этого маршрута `without_middleware`. Эта страница состояния находится по адресу с префиксом `/admin`, но доступна всем.

```rust
route.prefix("/admin").middleware(Authenticate).group(|route| {
    route.get("/", admin::dashboard);
    route.get("/status", admin::status).without_middleware::<Authenticate>();
});
```

Метод `without_middleware` позволяет также отключать middleware из групп `web` и `api` (например, защиту от CSRF). Чтобы отключить middleware сразу для всей группы, вызовите этот метод перед `group`. Подробнее читайте в разделе [об исключении middleware](middleware.md#excluding-middleware) руководства по middleware.

<a name="domain-routing"></a>
### Маршрутизация по домену

Используйте `domain`, чтобы привязать группу к хосту. Часть имени хоста можно получить как параметр, например идентификатор учётной записи клиента в мультитенантном приложении.

```rust
route.domain("admin.example.com").group(|route| {
    route.get("/dashboard", admin::dashboard);
});

route.domain("{account}.example.com").group(|route| {
    route.get("/users/{user}", users::show);
});
```

Запрос к `acme.example.com/users/42` соответствует маршруту во второй группе. Его обработчик получает идентификатор учётной записи из домена и ID пользователя из пути. Параметры домена передаются первыми.

```rust
use laravel::prelude::*;

pub async fn show(Params((account, user)): Params<(String, u64)>) -> String {
    format!("User {user} on the {account} account")
}
```

Маршруты с указанным доменом имеют приоритет перед маршрутами без домена. Если подходят несколько маршрутов с доменом, Laravel выбирает тот, который зарегистрировали первым. Поэтому регистрируйте маршруты для конкретных хостов до маршрутов с шаблонами вроде `{account}.example.com`.

> [!WARNING]
> В production Laravel отвечает только на запросы к хосту, указанному в `APP_URL`, и его поддоменам. Если маршрут использует другой домен (например, `example.org`, когда в `APP_URL` указано `https://example.com`), добавьте его в список [доверенных хостов](middleware.md#trusting-hosts). Иначе Laravel отклонит запросы к этому домену с кодом `400`.

При создании ссылки на маршрут на одном из этих доменов сначала передайте параметры домена, затем параметры пути.

```rust
let url = route!(users::show, "acme", 42)?; // http://acme.example.com/users/42
```

Подробнее читайте в разделе [о параметрах домена](urls.md#domain-parameters) руководства по генерации URL.

<a name="head-metadata"></a>
### Метаданные страницы

С помощью `with_head` можно задать [метаданные страницы](head.md) для маршрута или группы, например её заголовок.

```rust
use laravel::head::{Head, Robots};

route.get("/", welcome::show).with_head(Head::new().title("Welcome"));

route.with_head(Head::new().robots(Robots::None)).prefix("/admin").group(|route| {
    route.get("/dashboard", admin::dashboard).with_head(Head::new().title("Dashboard"));
});
```

Если и для маршрута, и для его группы задан один и тот же тег (например, заголовок), Laravel использует значение из маршрута. Обработчик по-прежнему может изменить любой тег своей страницы вызовом [`head::merge`](head.md).

<a name="resource-routes"></a>
## Ресурсные маршруты

В большинстве приложений есть модели, для которых нужен один и тот же набор маршрутов для создания, чтения, обновления и удаления (CRUD). Например, фотогалерее нужны страница со списком фотографий, форма загрузки новой фотографии, страница просмотра отдельной фотографии и маршруты для её редактирования и удаления. Чтобы не регистрировать все семь маршрутов для каждой модели вручную, можно поручить это Laravel. Создайте модуль с [обработчиками](handlers.md), имена которых совпадают с именами действий, и зарегистрируйте его с помощью `resource!`.

```rust
use laravel::routing::resource;

use crate::http::handlers::photos;

pub fn routes(route: &mut Router) {
    resource!(photos);
}
```

В модуле `photos` каждой публичной функции с именем действия соответствует маршрут для этого действия.

| Метод | URI | Обработчик |
| --- | --- | --- |
| `GET` | `/photos` | `photos::index` |
| `GET` | `/photos/create` | `photos::create` |
| `POST` | `/photos` | `photos::store` |
| `GET` | `/photos/{photo}` | `photos::show` |
| `GET` | `/photos/{photo}/edit` | `photos::edit` |
| `PUT`, `PATCH` | `/photos/{photo}` | `photos::update` |
| `DELETE` | `/photos/{photo}` | `photos::destroy` |

Если в модуле (например, в модуле API) нет обработчиков `create` или `edit`, Laravel регистрирует только остальные маршруты.

Это обычные маршруты, поэтому обработчики могут принимать фотографию как [модель](#records-in-route-parameters). Laravel найдёт фотографию по параметру `{photo}` или вернёт ответ с кодом `404`. Чтобы сослаться на маршрут, можно передать саму модель.

```rust
// src/http/handlers/photos.rs
use crate::models::Photo;

pub async fn show(photo: Photo) -> String {
    photo.title
}
```

```rust
let url = route!(photos::show, &photo)?; // http://localhost/photos/42
```

Имя ресурса берётся из имени модуля, при этом знаки подчёркивания заменяются дефисами. Так, модулю `blog_posts` соответствует маршрут `/blog-posts/{blog_post}`. Параметр получает имя в единственном числе, поэтому у `photos` это `{photo}`, а у `categories` — `{category}`.

<a name="partial-resources"></a>
### Регистрация отдельных действий

Иногда нужны только некоторые маршруты ресурса. Например, счета можно выводить списком и просматривать, но нельзя редактировать. Перечислите нужные действия, как в объявлении `use`. Если нужны почти все действия, короче перечислить исключения с помощью `except`. В этом примере для фотографий регистрируются все маршруты, кроме маршрутов к формам `create` и `edit`.

```rust
use laravel::routing::{Action, resource};

resource!(invoices::{index, show});
resource!(photos).except([Action::Create, Action::Edit]);
```

<a name="nested-resources"></a>
### Вложение ресурса в модуль родительского ресурса

Некоторые ресурсы имеют смысл только как часть другого ресурса. Например, в фотогалерее каждый комментарий оставляют к конкретной фотографии. Список комментариев к фотографии 42 можно показать по адресу `/photos/42/comments`, а отдельный комментарий — по адресу `/photos/42/comments/7`. Чтобы сделать ресурс вложенным, поместите его обработчики во вложенный модуль родительского ресурса. Обработчики комментариев находятся в `src/http/handlers/photos/comments.rs`, а сам вложенный модуль объявлен в модуле фотографий.

```rust
// src/http/handlers/photos.rs
pub mod comments;
```

Затем зарегистрируйте вложенный модуль. Laravel построит каждый URI по обоим модулям.

```rust
resource!(photos::comments);
```

| Метод | URI | Обработчик |
| --- | --- | --- |
| `GET` | `/photos/{photo}/comments` | `photos::comments::index` |
| `GET` | `/photos/{photo}/comments/create` | `photos::comments::create` |
| `POST` | `/photos/{photo}/comments` | `photos::comments::store` |
| `GET` | `/photos/{photo}/comments/{comment}` | `photos::comments::show` |
| `GET` | `/photos/{photo}/comments/{comment}/edit` | `photos::comments::edit` |
| `PUT`, `PATCH` | `/photos/{photo}/comments/{comment}` | `photos::comments::update` |
| `DELETE` | `/photos/{photo}/comments/{comment}` | `photos::comments::destroy` |

Обработчики могут принимать и фотографию, и комментарий в виде моделей. Laravel ищет фотографию по `{photo}`, а комментарий — по `{comment}`.

```rust
// src/http/handlers/photos/comments.rs
use crate::models::{Comment, Photo};

pub async fn show(photo: Photo, comment: Comment) -> String {
    format!("{} on {}", comment.body, photo.title)
}
```

Уже созданный комментарий часто можно найти по его собственному ID, без ID фотографии в начале пути. Чтобы сократить URI в этом случае, вызовите `shallow`. Из маршрутов для отдельного комментария параметр фотографии исчезнет, а в маршрутах для списка и создания комментариев останется, поскольку для этих действий нужно знать, к какой фотографии относятся комментарии.

```rust
resource!(photos::comments).shallow();
```

| Метод | URI | Обработчик |
| --- | --- | --- |
| `GET` | `/photos/{photo}/comments` | `photos::comments::index` |
| `GET` | `/photos/{photo}/comments/create` | `photos::comments::create` |
| `POST` | `/photos/{photo}/comments` | `photos::comments::store` |
| `GET` | `/comments/{comment}` | `photos::comments::show` |
| `GET` | `/comments/{comment}/edit` | `photos::comments::edit` |
| `PUT`, `PATCH` | `/comments/{comment}` | `photos::comments::update` |
| `DELETE` | `/comments/{comment}` | `photos::comments::destroy` |

Каталог с обработчиками не всегда соответствует родительскому ресурсу. Например, если обработчики страниц администрирования находятся в `src/http/handlers/admin/`, макрос `resource!(admin::users)` примет `admin` за родительский ресурс и создаст маршрут `/admin/{admin}/users`. Поскольку `admin` здесь не ресурс, импортируйте модуль и добавьте префикс `/admin` с помощью [группы маршрутов](#prefixes).

```rust
use crate::http::handlers::admin::users;

route.prefix("/admin").group(|route| {
    resource!(users); // /admin/users, /admin/users/{user}, ...
});
```

<a name="single-resources"></a>
### Одиночный ресурс

Некоторые ресурсы представлены одним объектом. У каждого пользователя ровно один профиль, поэтому ID в его URI не нужен. По адресу `/profile` открывается профиль вошедшего пользователя, а по адресу `/profile/edit` — форма его редактирования. Чтобы зарегистрировать такой ресурс без ID в URI, вызовите `single`.

```rust
resource!(profile).single();
```

Если обработчики `show`, `edit` и `update` находятся в модуле `profile`, Laravel зарегистрирует следующие маршруты:

| Метод | URI | Обработчик |
| --- | --- | --- |
| `GET` | `/profile` | `profile::show` |
| `GET` | `/profile/edit` | `profile::edit` |
| `PUT`, `PATCH` | `/profile` | `profile::update` |

У одиночного ресурса могут быть любые действия, кроме `index`, поскольку выводить список из одного объекта незачем.

<a name="resource-middleware"></a>
### Middleware для отдельных действий

Макрос `resource!` возвращает маршруты ресурса. Назначить [middleware](middleware.md) всем маршрутам можно через `middleware`, а отдельным действиям — через `middleware_for`. Чтобы исключить один из middleware группы для отдельных действий, вызовите `without_middleware_for`. В этом примере смотреть фотографии могут все, а загружать, изменять и удалять их — только вошедшие пользователи с подтверждённым адресом электронной почты.

```rust
use laravel::auth::{Authenticate, RequireVerifiedEmail};
use laravel::routing::{Action, resource};

route.middleware(Authenticate).group(|route| {
    resource!(photos)
        .middleware_for(
            [Action::Store, Action::Update, Action::Destroy],
            RequireVerifiedEmail,
        )
        .without_middleware_for::<Authenticate>([Action::Index, Action::Show]);
});
```

<a name="fallback-routes"></a>
## Fallback-маршруты

Если fallback-маршрута нет и запрос не соответствует ни одному маршруту, Laravel возвращает страницу с кодом `404`. С помощью метода `fallback` можно задать маршрут, который вместо этого обработает такие запросы:

```rust
route.fallback(pages::not_found);
```

При запросе неизвестной страницы fallback-маршрут приложения, `async || laravel::abort(404)`, возвращает [страницу ошибки](errors.md#error-pages) Inertia. На fallback-маршруте в `src/routes/web.rs` выполняется группа middleware `web`, как и на остальных маршрутах этого файла. Fallback-маршрут обрабатывает только URI с префиксом своей группы. Например, fallback-маршрут в `src/routes/api.rs` обрабатывает `/api/..`, а fallback-маршрут для веба — все остальные URI. Вам не нужно задавать fallback-маршрут для API: Laravel уже возвращает ответ с кодом `404` в формате JSON для неизвестных URI с префиксом `/api`.

Fallback-маршрут обрабатывает запросы `GET` и `HEAD`. На любой другой запрос к неизвестному URI, например при отправке формы на несуществующую страницу, Laravel возвращает `404` без вызова fallback-маршрута и его middleware. Поэтому на `POST` к несуществующей странице Laravel отвечает кодом `404` вместо `403`, который вернула бы защита от CSRF. Для URI с префиксом `/api` этот ответ `404` тоже приходит в формате JSON.

<a name="static-files"></a>
Если в каталоге `public` есть файл, соответствующий запросу, Laravel отдаёт его до того, как запрос дойдёт до fallback-маршрута.

<a name="form-method-spoofing"></a>
## Подмена метода формы

HTML-формы могут отправлять только запросы `GET` и `POST`. Чтобы из формы обратиться к маршруту `PUT`, `PATCH` или `DELETE`, добавьте скрытое поле `_method`. Laravel возьмёт из него метод запроса.

```html
<form action="/posts/1" method="POST">
    <input type="hidden" name="_method" value="DELETE">
    {{ csrf_field() }}
</form>
```

В форме загрузки файлов поместите поле `_method` перед полями выбора файлов. [Inertia](inertia.md) и другие клиенты на JavaScript отправляют запросы с методами `PUT`, `PATCH` и `DELETE` напрямую, поэтому им не нужно поле `_method`.

<a name="accessing-the-current-route"></a>
## Доступ к текущему маршруту

Иногда код за пределами обработчика тоже должен знать, какой маршрут соответствует запросу. Например, это может понадобиться [middleware](middleware.md), который применяется только к некоторым страницам. Чтобы прочитать параметр домена или пути из запроса, вызовите `request.route`. Метод вернёт значение параметра в виде строки или `None`, если в маршруте нет такого параметра.

```rust
if let Some(account) = request.route("account") {
    tracing::info!(account, "Serving an account page");
}
```

Если значение параметра нужно получить в другом типе (например, в виде числа), вызовите `route_as` с этим типом. Как и при использовании `Params` в обработчике, Laravel вернёт ответ с кодом `404`, если значение не подходит для указанного типа.

```rust
let user_id: u64 = request.route_as("user")?;
```

Метод `current_route` возвращает маршрут, соответствующий запросу, а `route_is` проверяет, назначен ли этому маршруту указанный обработчик.

```rust
if let Some(route) = request.current_route() {
    route.uri();     // "/users/{user}"
    route.handler(); // "app::http::handlers::users::show"
}

if request.route_is(users::show) {
    // ...
}
```

Глобальные middleware выполняются до маршрутизации, поэтому при вызове из них `current_route()` возвращает `None`. В middleware маршрута и в обработчиках маршрут, соответствующий запросу, уже доступен.

<a name="cors"></a>
## CORS

Когда JavaScript-код на другом домене обращается к приложению, например когда одностраничное приложение вызывает ваш API, браузеры сначала выясняют, разрешено ли такое обращение. Laravel сам отвечает на эти запросы CORS (cross-origin resource sharing) по правилам из секции `cors` вашей [конфигурации](configuration.md). По умолчанию к маршрутам, подходящим под `api/*`, можно обращаться из любого источника.

Чтобы изменить список источников, которым разрешено обращаться к приложению, отредактируйте [файл конфигурации](configuration.md#config-files) `src/config/cors.rs`. В этом примере добавляется путь `webhooks/*`, разрешаются запросы только из источника `https://app.example.com` и включается передача cookie в запросах.

```rust
// src/config/cors.rs
use laravel::config;
use laravel::config::cors::{Allowed, Cors};
use laravel::time::ToSpan;

#[config::section]
fn cors() -> Cors {
    Cors {
        paths: vec!["api/*".to_owned(), "webhooks/*".to_owned()],
        methods: Allowed::Any,
        origins: Allowed::only(["https://app.example.com"]),
        origin_patterns: Vec::new(),
        headers: Allowed::Any,
        exposed_headers: Vec::new(),
        max_age: Some(0.seconds().into()),
        credentials: true,
    }
}
```

| Поле | Что разрешает | По умолчанию |
| --- | --- | --- |
| `paths` | Пути, по которым принимаются кросс-доменные запросы. Символ `*` — подстановочный знак | `api/*` |
| `origins` | Источники, которым разрешено обращаться к приложению. Символ `*` — подстановочный знак, как в `https://*.example.com` | Любые |
| `origin_patterns` | Регулярные выражения для других источников, например `OriginPattern::new(r"https://pr-\d+\.preview\.dev")` | Нет |
| `methods` | HTTP-методы, которые могут использовать эти источники | Любые |
| `headers` | Заголовки, которые эти источники могут отправлять в запросах | Любые |
| `exposed_headers` | Заголовки ответа, которые может читать JavaScript-код из этих источников | Нет |
| `max_age` | Как долго браузеры могут хранить в cache ответ на предварительный запрос | Не задано |
| `credentials` | Можно ли передавать cookie в запросах | `false` |

<a name="the-health-route"></a>
## Маршрут health check

Приложение отвечает на запросы health check по адресу `/up`, заданному в `src/app.rs`. Такие запросы отправляют балансировщики нагрузки и системы мониторинга доступности.

```rust
.with_routing(|routing, _| {
    routing
        .web(routes::web::routes)
        .api(routes::api::routes)
        .health("/up");
})
```

Маршрут отвечает кодом `200` после успешной загрузки приложения и кодом `503`, если загрузиться не удалось (например, если при загрузке не прошла проверка, заданная пакетом). Маршрут обрабатывается до выполнения любого middleware, поэтому работают и проверочные запросы по IP-адресу.

Маршрут health check не проверяет базу данных. Если приложение не должно обслуживать запросы при недоступности базы данных, выполните запрос к базе данных в callback `booted` в `src/app.rs`. Если этот запрос завершится ошибкой, приложение не запустится.

```rust
use laravel::db;

Application::configure()
    .booted(async |_| {
        db::query!("SELECT 1").statement().await?;

        Ok(())
    })
```
