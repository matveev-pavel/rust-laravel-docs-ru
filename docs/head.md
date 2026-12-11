# Метаданные страницы

- [Введение](#introduction)
- [Рендеринг метаданных](#rendering-the-head)
    - [В представлениях](#in-views)
    - [На страницах Inertia](#in-inertia-pages)
- [Настройка значений по умолчанию](#setting-defaults)
    - [Заголовки](#titles)
    - [Страницы ошибок](#error-pages)
- [Метаданные маршрутов](#metadata-for-routes)
- [Метаданные отдельной страницы](#metadata-for-a-page)
    - [Как объединяются уровни метаданных](#how-layers-combine)
- [Open Graph и Twitter](#open-graph-and-twitter)
- [Иконки, подсказки для браузера и другие теги](#icons-hints-and-other-tags)
- [Структурированные данные](#structured-data)
- [Тестирование метаданных](#testing-the-head)

<a name="introduction"></a>
## Введение

Когда кто-то находит ваш товар в поисковой выдаче или делится ссылкой на него в чате, заголовок, описание и изображение для предпросмотра берутся из `<head>` документа. Поисковые роботы и сервисы предпросмотра ссылок читают первоначальный HTML-ответ ещё до выполнения JavaScript, поэтому эти теги нужно сформировать на сервере. Модуль `laravel::head` формирует метаданные страницы на сервере как для [представлений](views.md), так и для страниц [Inertia](inertia.md).

Метаданные описываются значением типа `Head`. Приложение задаёт глобальные значения по умолчанию, маршруты могут добавлять статические метаданные, а обработчики объединяют их с метаданными конкретного запроса, прежде чем вернуть ответ. Например, этот обработчик берёт заголовок и описание товара из полей его модели:

```rust
use laravel::head::{self, Head};
use laravel::prelude::*;
use laravel::view::View;

use crate::models::Product;

pub async fn show(product: Product) -> laravel::Result<View> {
    head::merge(Head::new().title(&product.name).description(&product.summary));

    Ok(view("products.show", data! { product }))
}
```

<a name="rendering-the-head"></a>
## Рендеринг метаданных

В новых приложениях метаданные страницы уже выводятся в корневом представлении Inertia. Если вы создаёте макет для представлений с серверным рендерингом, добавьте helper для вывода метаданных и в него.

<a name="in-views"></a>
### В представлениях

Вызовите `head()` внутри `<head>` макета сразу после статических тегов вроде `charset` и `viewport`:

```html
<!-- resources/views/layouts/app.html -->

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    {{ head() }}
</head>
```

Метаданные выводятся вместе с представлением, поэтому вызовите `head::merge`, прежде чем обработчик вернёт ответ. Подключайте таблицы стилей и скрипты после `{{ head() }}` с помощью [`vite(..)`](templates.md#assets-with-vite).

<a name="in-inertia-pages"></a>
### На страницах Inertia

[Корневое представление](inertia.md#the-root-view) Inertia выводит метаданные через `{{ inertia_head }}` вместо `head()`. Laravel также передаёт теги страницы в составе props, в поле `head`, чтобы клиент Inertia обновлял теги в документе при переходах между страницами. В новых приложениях это поведение включено параметром `serverHead` в `resources/js/app.tsx`:

```ts
createInertiaApp({
    serverHead: true,
    // ...
});
```

Не задавайте клиентский callback Inertia `title`: Laravel уже применяет ваш [шаблон заголовка](#titles) на сервере. Заголовки, описания и теги для соцсетей задавайте через `head::merge`, а компонент Inertia `<Head>` используйте только для тегов, которые сервер не выводит. Если и сервер, и компонент задают `<title>`, после гидратации клиент перезапишет заголовок, а поисковые роботы по-прежнему будут видеть заголовок, сформированный сервером.

При [частичной перезагрузке](inertia.md#lazy-deferred-and-other-props) (например, при вызове `router.reload({ only: ['reviews'] })`) Laravel не передаёт поле `head` в составе props. Уже выведенные теги сохраняются, а остальные props обновляются.

<a name="setting-defaults"></a>
## Настройка значений по умолчанию

По умолчанию Laravel добавляет название приложения в конец заголовка каждой страницы (`About · Laravel`). В большинстве приложений для всех страниц также задают описание, канонический URL и теги для соцсетей по умолчанию. Настройте эти значения в `with_head` в файле `src/app.rs`:

```rust
use laravel::head::{Head, OgType, TwitterCard};
use laravel::prelude::*;

Application::configure()
    .with_head(|head, config| {
        head.defaults(
            Head::new()
                .description("Build something great.")
                .canonical()
                .og_type(OgType::Website)
                .og_site_name(&config.app.name)
                .twitter_card(TwitterCard::SummaryLargeImage),
        );
    })
```

`canonical()` выводит тег `<link rel="canonical">` для текущего URL без строки запроса. Поэтому у `/products?utm_source=news` и `/products` один канонический URL. Чтобы оставить в каноническом URL отдельные параметры строки запроса, например параметр пагинации, используйте `canonical_with_query(["page"])`. Чтобы указать совсем другой URL, используйте `canonical_url("/products/1")`.

<a name="titles"></a>
### Заголовки

Заголовки страниц формируются по шаблону заголовка, в котором вместо `%s` подставляется заголовок страницы. По умолчанию шаблон выглядит так: `%s · {app name}`, поэтому `title("About")` даёт `About · Laravel`. Если у страницы нет заголовка, выводится только название приложения. Если `title(...)` задан в глобальных значениях по умолчанию, этот заголовок выводится как есть, без применения шаблона.

Чтобы изменить шаблон для всего приложения или для группы маршрутов (например, для раздела администрирования), вызовите `title_template`. Чтобы задать заголовок отдельной страницы без шаблона, используйте `exact_title`:

```rust
Head::new().title_template("%s | Laravel News")

Head::new().exact_title("Laravel | The Rust Web Framework")
```

<a name="error-pages"></a>
### Страницы ошибок

По умолчанию заголовок каждой страницы ошибки формируется из текстового пояснения к коду состояния HTTP (`Not Found · Laravel`). Поисковым системам не следует индексировать страницы ошибок, а для страницы с кодом `404` полезно задать более понятное описание. Поэтому настройте метаданные ошибок в `with_head` с помощью `errors` для всех страниц ошибок и `error` для конкретного кода состояния:

```rust
use laravel::head::{Head, Robots};
use laravel::prelude::*;

Application::configure()
    .with_head(|head, _| {
        head.errors(Head::new().robots([Robots::NoIndex, Robots::Follow]));

        head.error(
            404,
            Head::new().description("The page you are looking for could not be found."),
        );
    })
```

Метаданные ошибки переопределяют любые метаданные маршрута или обработчика и применяются к [представлениям ошибок](errors.md#error-pages), [странице ошибки Inertia](inertia.md#error-pages) и собственным [функциям рендеринга](errors.md#rendering-errors). На страницах ошибок каноническая ссылка появляется, только если она явно задана в метаданных ошибки.

<a name="metadata-for-routes"></a>
## Метаданные маршрутов

Статические метаданные, например заголовок страницы контактов или правило `robots` для всего раздела администрирования, можно задать прямо для маршрута, группы маршрутов или ресурсного маршрута. Для этого передайте `Head` в `with_head`:

```rust
use laravel::head::{Head, Robots};
use laravel::prelude::*;

pub fn routes(route: &mut Router) {
    route
        .view("/contact", "contact")
        .with_head(Head::new().title("Contact Us").description("Get in touch."));

    route
        .with_head(Head::new().robots(Robots::None))
        .prefix("/admin")
        .group(|route| {
            route
                .get("/dashboard", admin::dashboard)
                .with_head(Head::new().title("Dashboard"));
        });
}
```

Если вложенные группы или сам маршрут задают один и тот же тег, Laravel берёт значение с наиболее конкретного уровня. Метаданные маршрута переопределяют метаданные его группы, а метаданные вложенной группы переопределяют метаданные внешней.

<a name="metadata-for-a-page"></a>
## Метаданные отдельной страницы

Большая часть метаданных зависит от текущего запроса. Так, название и фото берутся из данных конкретного товара. Вызовите `head::merge` в обработчике или middleware до рендеринга ответа. За один запрос можно вызвать `head::merge` несколько раз: поздние вызовы переопределяют значения, заданные ранними.

Например, этот обработчик берёт данные для изображения товара в Open Graph из столбцов `image_url` и `image_alt` и скрывает неопубликованные черновики от поисковых систем:

```rust
use laravel::head::{self, Head, OgImage, OgType};
use laravel::prelude::*;
use laravel::view::View;

use crate::models::Product;

pub async fn show(product: Product) -> laravel::Result<View> {
    head::merge(
        Head::new()
            .title(&product.name)
            .og_type(OgType::Website)
            .og_image(
                OgImage::new(&product.image_url)
                    .alt(&product.image_alt)
                    .size(1200, 630),
            ),
    );

    if product.published_at.is_none() {
        head::merge(Head::new().hidden_from_robots());
    }

    Ok(view("products.show", data! { product }))
}
```

`head::merge` принимает любое значение, тип которого реализует `Into<Head>`, поэтому можно добавить реализацию `From<&Product> for Head` рядом с моделью и передавать в обработчике ссылку на модель напрямую:

```rust
use laravel::head::Head;

impl From<&Product> for Head {
    fn from(product: &Product) -> Self {
        Head::new().title(&product.name).description(&product.summary)
    }
}
```

```rust
pub async fn show(product: Product) -> laravel::Result<View> {
    head::merge(&product);

    Ok(view("products.show", data! { product }))
}
```

<a name="how-layers-combine"></a>
### Как объединяются уровни метаданных

Laravel объединяет метаданные с пяти уровней, от низшего приоритета к высшему:

1. Название приложения, которое служит заголовком, если он не задан.
2. Глобальные значения по умолчанию, заданные через `head.defaults(...)` в `src/app.rs`.
3. Метаданные групп маршрутов, затем метаданные самого маршрута.
4. Метаданные из каждого вызова `head::merge(...)` во время обработки запроса, в порядке вызовов.
5. Для ответов с ошибкой заголовком служит текстовое пояснение к коду состояния HTTP, затем применяются `head.errors(...)` и `head.error(status, ...)`.

Для тегов с одним значением (`title`, `description` и подобных) Laravel берёт значение с уровня наивысшего приоритета, на котором задан этот тег. Остальные теги с нижних уровней сохраняются. Например, если обработчик задаёт только заголовок, описание маршрута не меняется. Теги, которые могут повторяться (например, ссылки на версии страницы на других языках), Laravel объединяет. Если на более приоритетном уровне задана та же запись, Laravel берёт её оттуда. Изображения, видео и аудиофайлы Open Graph, заданные для страницы, заменяют соответствующие глобальные значения по умолчанию. Так фотография товара не выводится вместе с изображением, которое сайт по умолчанию использует для соцсетей.

<a name="open-graph-and-twitter"></a>
## Open Graph и Twitter

Когда кто-то делится ссылкой в соцсети или мессенджере, сервис берёт данные для предпросмотра из тегов Open Graph и Twitter Card. Возьмём [глобальные значения по умолчанию, заданные ранее](#setting-defaults), и вызовем `head::merge` в обработчике маршрута `/products/1`:

```rust
use laravel::head::{self, Head, OgImage};

head::merge(
    Head::new()
        .title("Trail Running Shoes")
        .description("Lightweight waterproof shoes built for mountain trails.")
        .og_image(OgImage::new("/images/shoes.jpg").alt("Trail Running Shoes")),
);
```

В `<head>` документа появятся следующие теги:

```html
<title>Trail Running Shoes · Laravel</title>
<meta name="description" content="Lightweight waterproof shoes built for mountain trails.">
<link rel="canonical" href="https://example.com/products/1">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:title" content="Trail Running Shoes · Laravel">
<meta property="og:description" content="Lightweight waterproof shoes built for mountain trails.">
<meta property="og:image" content="https://example.com/images/shoes.jpg">
<meta property="og:image:alt" content="Trail Running Shoes">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Trail Running Shoes · Laravel">
<meta name="twitter:description" content="Lightweight waterproof shoes built for mountain trails.">
<meta name="twitter:image" content="https://example.com/images/shoes.jpg">
<meta name="twitter:image:alt" content="Trail Running Shoes">
```

Если у страницы есть хотя бы один тег Open Graph, для `og:title` и `og:description` автоматически подставляются заголовок и описание страницы. Если у страницы есть хотя бы один тег Twitter (например, тег карточки по умолчанию), Laravel таким же образом подставляет недостающие значения из Open Graph. Значения, явно заданные через `og_title`, `og_description`, `twitter_title`, `twitter_description` или `twitter_image`, всегда имеют приоритет над автоматически подставленными.

Относительные пути к изображениям (например, `/images/shoes.jpg`) автоматически преобразуются в абсолютные URL, потому что роботам соцсетей нужны полные URL.

<a name="icons-hints-and-other-tags"></a>
## Иконки, подсказки для браузера и другие теги

Из `<head>` браузеры также узнают, какие иконки сайта и цвета темы использовать, какие ресурсы загрузить заранее и где найти ленты RSS или Atom. В большинстве приложений эти параметры достаточно один раз задать через `head.defaults(...)` внутри `with_head`:

```rust
use laravel::head::{Feed, Head, Icon, ImageType, Link, Media, Preload};

head.defaults(
    Head::new()
        .theme_color("#ffffff")
        .theme_color_for(Media::Dark, "#111827")
        .icon(Icon::new("/favicon.svg").mime(ImageType::Svg))
        .apple_touch_icon(Icon::new("/apple-touch-icon.png").sizes("180x180"))
        .manifest("/site.webmanifest")
        .preconnect("https://fonts.bunny.net")
        .preload("/fonts/inter.woff2", Preload::Font)
        .alternate("fr", "https://example.com/fr/about")
        .feed(Feed::atom("/feed.atom").title("Laravel Atom"))
        .meta("format-detection", "telephone=no")
        .link(
            Link::new("search", "/opensearch.xml")
                .attr("type", "application/opensearchdescription+xml"),
        ),
);
```

Для тегов без собственного helper используйте `meta` или `link`, как в двух последних вызовах примера.

Если результаты разбиты на страницы, передайте paginator в `paginated`. В каноническом URL метод сохраняет параметр страницы, который использует paginator (`page` или `cursor`). Если есть предыдущая или следующая страница, метод выводит соответствующий тег `<link rel="prev">` или `<link rel="next">`:

```rust
use laravel::head::{self, Head};
use laravel::prelude::*;
use laravel::view::View;

use crate::models::Product;

pub async fn index() -> laravel::Result<View> {
    let products = Product::query().order_by(Product::id).paginate(15).await?;

    head::merge(Head::new().paginated(&products));

    Ok(view("products.index", data! { products }))
}
```

Если вы формируете ссылки пагинации вручную, без paginator, вызовите `canonical_with_query(["page"])`, `prev_page` и `next_page` напрямую.

<a name="structured-data"></a>
## Структурированные данные

Поисковые системы читают структурированные данные JSON-LD, чтобы показывать расширенные результаты поиска. Например, рядом со ссылкой на товар в выдаче можно показать его цену и указать, есть ли он в наличии. Чтобы вывести скрипты JSON-LD, вызовите `schema` у значения типа `Head`. В модуле `laravel::head::schema` есть билдеры для типов `Article`, `BlogPosting`, `Product`, `Offer`, `Brand`, `Breadcrumbs`, `Faq`, `Organization`, `Person`, `WebPage` и `WebSite`:

```rust
use laravel::head::schema::{Availability, Breadcrumbs, Offer, Product};
use laravel::head::{self, Head};

head::merge(
    Head::new()
        .schema(
            Product::new().name("Running shoes").offers(
                Offer::new()
                    .price(49.99)
                    .currency("USD")
                    .availability(Availability::InStock),
            ),
        )
        .schema(
            Breadcrumbs::new()
                .item("Home", "https://example.com")
                .item("Shop", "https://example.com/shop"),
        ),
);
```

Данные любого другого типа schema.org можно собрать динамически с помощью `Thing` (например, `Thing::new("Recipe").set("name", "Pancakes")`). Если один и тот же собственный тип схемы используется в разных частях приложения, реализуйте trait `Schema` для структуры, которая реализует `Serialize`:

```rust
use laravel::head::schema::Schema;
use serde::Serialize;

#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct JobPosting {
    title: String,
}

impl Schema for JobPosting {
    fn schema_type(&self) -> &str {
        "JobPosting"
    }
}
```

Пропускайте пустые поля, а не передавайте пустые строки или `None`. В [режиме отладки](configuration.md#debug-mode) рендеринг схемы с пустым значением завершается ошибкой, в которой указан путь к проблемному полю. В production Laravel записывает предупреждение в log и пропускает схему.

<a name="testing-the-head"></a>
## Тестирование метаданных

В [HTTP-тестах](testing.md#making-requests) вызовите `assert_head()` для ответа. Одни и те же assertion подходят и для `<head>` HTML-представления, и для поля `head` в props страницы Inertia:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn product_pages_have_social_tags(app: Application) {
    app.get("/products/1")
        .await
        .assert_head()
        .title("Trail Running Shoes · Laravel")
        .meta("og:title", "Trail Running Shoes · Laravel")
        .link("canonical", "http://localhost/products/1")
        .schema("Product")
        .missing("robots");
}
```

| Assertion | Что проверяет |
| --- | --- |
| `title(text)` | В метаданных есть ровно один тег `<title>`, и его текст совпадает с заданным. |
| `meta(name, content)` | У тега `<meta>` с заданным `name` или `property` ожидаемое содержимое. |
| `link(rel, href)` | Есть тег `<link>` с указанными `rel` и URL. |
| `schema(type)` | Есть схема JSON-LD с заданным `@type` (например, `Product`). |
| `has(key)`, `missing(key)` | Тег, соответствующий ключу (например, `robots`, `og:title` или `canonical`), присутствует или отсутствует. |

Чтобы убедиться, что при [частичной перезагрузке](inertia.md#testing-partial-reloads) поле `head` не передаётся в составе props, перезагрузите страницу и используйте assertion `missing("head")`:

```rust
#[laravel::test]
async fn reviews_reload_without_the_head(app: Application) {
    app.get("/products/1")
        .await
        .assert_inertia()
        .reload_only(&["reviews"])
        .await
        .missing("head");
}
```
