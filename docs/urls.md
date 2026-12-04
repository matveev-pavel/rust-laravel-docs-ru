# Генерация URL

- [Введение](#introduction)
- [Конфигурация](#configuration)
- [URL для маршрутов](#urls-for-routes)
    - [Параметры маршрута](#route-parameters)
    - [Параметры домена](#domain-parameters)
    - [Модели и собственные типы](#models-and-your-own-types)
- [URL для путей](#urls-for-paths)
    - [Ассеты пакетов](#package-assets)
- [Текущий URL](#the-current-url)
- [Подписанные URL](#signed-urls)
    - [Проверка запросов с подписанным URL](#validating-signed-route-requests)
    - [Ответы на запросы с недействительной подписью](#responding-to-invalid-signed-routes)

<a name="introduction"></a>
## Введение

В модуле `laravel::url` собраны helper для генерации абсолютных URL для маршрутов и путей приложения, а также для ассетов пакетов. Например, когда в ответ API нужно включить ссылку на комментарии к публикации или отправить клиенту письмо со ссылкой для отписки, `laravel::url` сформирует полный URL с нужной схемой и хостом.

Можно также генерировать подписанные URL, которые защищают параметры маршрута и строки запроса от подмены или автоматически перестают действовать через заданное время.

<a name="configuration"></a>
## Конфигурация

При обработке HTTP-запроса сгенерированные URL получают схему и хост, с которыми пришёл запрос. Вне обработки запроса (например, при выполнении [job в queue](queues.md) или [консольной команды](console.md)) Laravel берёт их из переменной окружения `APP_URL`. В production укажите в `APP_URL` публичный URL приложения, чтобы ссылки, отправленные из фоновых job, не вели на `http://localhost`.

```ini
APP_URL=https://example.com
```

<a name="urls-for-routes"></a>
## URL для маршрутов

Чтобы сгенерировать URL для любого маршрута приложения, передайте его функцию-обработчик в макрос `route!`, доступный в [прелюдии](prelude.md). При генерации вы указываете обработчик напрямую, поэтому при изменении URI маршрута все сгенерированные URL обновятся автоматически. Если переименовать или удалить обработчик, ошибка обнаружится на этапе компиляции и в приложение не попадёт нерабочая ссылка.

Допустим, вы зарегистрировали маршрут вызовом `route.get("/users/{user}", users::show)`. В следующем примере генерируется URL для пользователя `1`.

```rust
use laravel::prelude::*;

let url = route!(users::show, 1)?; // "http://example.com/users/1"
```

`route!` возвращает `laravel::Result`, поскольку обработчик может быть не привязан ни к одному маршруту или может отсутствовать обязательный параметр. В обработчике оператор `?` превращает такой сбой в ответ с [ошибкой](errors.md). Когда вместо макроса нужна функция, например в обобщённом коде, вызовите `url::route(handler, params)` напрямую.

В шаблоне указывайте путь к обработчику строкой, как в вызове `{{ route("users::show", user) }}`. О генерации ссылок в представлениях читайте в разделе [«URL»](templates.md#urls) руководства по шаблонам. Чтобы перенаправить пользователя на маршрут, верните из обработчика результат вызова [`redirect!`](responses.md#redirecting-to-routes) с теми же параметрами.

<a name="route-parameters"></a>
### Параметры маршрута

Если у маршрута нет параметров, передайте только обработчик. Для маршрутов с заполнителями вида `{placeholders}` передавайте позиционные аргументы в том порядке, в котором идут заполнители маршрута.

```rust
route!(home::show)?;           // "http://example.com"
route!(users::show, 1)?;       // "http://example.com/users/1"
route!(comments::show, 1, 2)?; // "http://example.com/posts/1/comments/2"
```

Параметры можно передавать и по имени, в форме `key = value`. В одном вызове в именованных параметрах можно смешивать модели, числа и строки. Именованный параметр, для которого в маршруте нет заполнителя, добавляется в строку запроса URL.

```rust
// "http://example.com/users?page=2"
route!(users::index, page = 2)?;

// "http://example.com/users/1?tab=posts"
route!(users::show, user = 1, tab = "posts")?;
```

Если имя параметра строки запроса не является идентификатором Rust, заключите ключ в кавычки, как в вызове `route!(users::index, "utm-source" = "newsletter")?`.

Если в конце маршрута есть [необязательные параметры](routing.md#optional-parameters), их можно пропустить или передать вместо них `None`. Благодаря поддержке `None` значения типа `Option`, полученные обработчиком, можно передавать напрямую в `route!`. Ниже показаны варианты для маршрута `/archive/{year?}/{month?}`.

```rust
route!(archive::show)?;                 // "http://example.com/archive"
route!(archive::show, 2026, 10)?;       // "http://example.com/archive/2026/10"
route!(archive::show, 2026, None::<u8>)?; // "http://example.com/archive/2026"
```

<a name="domain-parameters"></a>
### Параметры домена

Если маршрут определён в [группе маршрутов с доменом](routing.md#domain-routing), `route!` формирует хост URL по домену группы. Всегда передавайте параметры домена явно. Laravel никогда не подставляет их из текущего запроса. Значения позиционных параметров сначала подставляются в заполнители домена, затем — в заполнители пути.

Так можно сгенерировать URL для маршрута `/users/{user}` в группе с доменом `{account}.example.com`.

```rust
// "http://acme.example.com/users/42"
route!(users::show, "acme", 42)?;

// "http://acme.example.com/users/42"
route!(users::show, account = "acme", user = 42)?;
```

<a name="models-and-your-own-types"></a>
### Модели и собственные типы

При работе с [моделями](models.md) часто нужно генерировать URL. В таких случаях можно передать ссылку на саму модель в качестве параметра маршрута. Laravel автоматически извлечёт первичный ключ модели, её переопределённый ключ маршрута `route_key` или значение из столбца, указанного в заполнителе маршрута (например, из столбца `slug` для `{post:slug}`).

Например, этот обработчик API возвращает публикацию вместе с URL, по которому доступны комментарии к ней.

```rust
use laravel::prelude::*;
use serde_json::{Value, json};

use crate::models::Post;

pub async fn show(post: Post) -> laravel::Result<Json<Value>> {
    Ok(Json(json!({
        "title": post.title,
        // "http://example.com/posts/42/comments"
        "comments_url": route!(comments::index, &post)?,
    })))
}
```

В качестве параметров маршрута сразу можно использовать строки, целые числа, UUID и ULID. Чтобы передать значение собственного типа (например, перечисления), реализуйте для него trait `RouteParam`.

```rust
use laravel::prelude::*;
use laravel::url::RouteParam;

pub enum Category {
    Engineering,
    Design,
    Product,
}

impl RouteParam for Category {
    fn to_route_param(&self) -> String {
        match self {
            Self::Engineering => "engineering",
            Self::Design => "design",
            Self::Product => "product",
        }
        .to_owned()
    }
}

// "http://example.com/articles/engineering"
let url = route!(articles::by_category, Category::Engineering)?;
```

<a name="urls-for-paths"></a>
## URL для путей

Иногда нужен абсолютный URL для пути без обработчика маршрута, например для статического файла из каталога `public`. Передайте путь в `url::to`, и Laravel добавит перед ним схему и хост приложения. Если передать полный URL (например, `https://laravel.com`), `url::to` вернёт его без изменений.

```rust
use laravel::url;

let url = url::to("/about"); // "http://example.com/about"
```

<a name="package-assets"></a>
### Ассеты пакетов

[Пакет](packages.md#assets) может отдавать собственные CSS, JavaScript и изображения. Чтобы сгенерировать URL для одного из этих файлов, передайте в `url::vendor_asset` пространство имён ассетов пакета и путь к файлу. Laravel добавляет хеш файла в строку запроса, чтобы браузеры автоматически загружали свежую копию при каждом изменении файла.

```rust
// "http://example.com/vendor/inspire/inspire.css?id=34b6aba934cd2bfe"
let url = url::vendor_asset("inspire", "inspire.css");
```

<a name="the-current-url"></a>
## Текущий URL

Чтобы получить URL входящего запроса в обработчике, вызовите метод `url` или `full_url` у объекта `Request`. URL последней страницы, которую посетил пользователь, можно получить методом `previous_url` у [сессии](session.md).

```rust
use laravel::prelude::*;

pub async fn show(request: Request) -> laravel::Result<String> {
    let current = request.url();                       // "http://example.com/users"
    let with_query = request.full_url();               // "http://example.com/users?page=2"
    let previous = request.session()?.previous_url();  // Some("http://example.com/dashboard")

    // ...
}
```

Как добавить или удалить параметры строки запроса при создании ссылки на текущую страницу, описано в разделе [«Путь, хост и метод запроса»](requests.md#request-path-host-and-method) руководства по запросам.

<a name="signed-urls"></a>
## Подписанные URL

Некоторые ссылки позволяют выполнить действие от имени пользователя без входа в систему. Пример — ссылка для отписки в почтовой рассылке. Маршрут общедоступен, поэтому нужно проверить, что ID пользователя и другие параметры URL никто не изменил. В строку запроса подписанного URL добавляется параметр `signature` с криптографическим хешем. По нему Laravel определяет, была ли изменена какая-либо часть URL.

Чтобы создать подписанный URL для маршрута, вызовите `url::signed_route`. Функция принимает те же параметры, что и `url::route`.

```rust
use laravel::url;

// "http://example.com/unsubscribe/1?signature=…"
let url = url::signed_route(newsletter::unsubscribe, 1)?;
```

Если нужно ограничить срок действия ссылки (например, для скачивания счёта), используйте `url::temporary_signed_route`. Укажите, сколько времени ссылка должна действовать с текущего момента (например, `30.minutes()`), или задайте конкретный [момент](time.md), когда срок её действия истечёт.

```rust
use laravel::prelude::*;
use laravel::url;

let url = url::temporary_signed_route(invoices::download, 30.minutes(), 42)?;
```

Laravel подписывает URL с помощью ключа `APP_KEY` приложения. Если `APP_KEY` не задан, подписать URL не удастся. Имена параметров строки запроса `signature` и `expires` зарезервированы для подписанных URL. Не используйте эти имена для собственных параметров маршрута или строки запроса.

<a name="validating-signed-route-requests"></a>
### Проверка запросов с подписанным URL

Чтобы отклонять запросы без действительной подписи, назначьте маршруту в файле маршрутов `ValidateSignature` — [middleware](middleware.md#assigning-middleware-to-routes), который возвращает ответ с кодом `403`, если подпись отсутствует, недействительна или просрочена.

```rust
use laravel::http::middleware::ValidateSignature;

route
    .get("/unsubscribe/{user}", newsletter::unsubscribe)
    .middleware(ValidateSignature);
```

Если хотите проверить подпись вручную в обработчике, вызовите метод `has_valid_signature` у объекта `Request`.

```rust
use laravel::prelude::*;

pub async fn unsubscribe(request: Request) -> laravel::Result<Redirect> {
    laravel::abort_unless(request.has_valid_signature(), 403)?;

    // Unsubscribe the user...

    Ok(Redirect::to("/"))
}
```

> [!WARNING]
> Подпись распространяется только на URL. Тело запроса она не покрывает. Берите подписанные значения из параметров маршрута либо из строки запроса через [`Query<T>`](requests.md#query-string-input) или `request.query()`. Никогда не получайте их из `Valid<T>` или `request.parse()`.

Некоторые почтовые сервисы автоматически добавляют параметры отслеживания (например, `utm_source`) к ссылкам в исходящих письмах. Из-за этого подпись становится недействительной. Чтобы разрешить отдельные параметры строки запроса для одного маршрута, передайте их в `ValidateSignature::ignore(...)`.

```rust
route
    .get("/unsubscribe/{user}", newsletter::unsubscribe)
    .middleware(ValidateSignature::ignore(["utm_source", "utm_campaign"]));
```

Чтобы игнорировать параметры отслеживания во всех подписанных URL приложения, перечислите их в переменной окружения `APP_SIGNED_URL_IGNORE`. Метод `request.has_valid_signature()` тоже игнорирует эти параметры.

```ini
APP_SIGNED_URL_IGNORE=utm_source,utm_campaign,fbclid
```

Подпись не защищает параметры, которые вы исключили из проверки. Их может изменить кто угодно, поэтому никогда не доверяйте их значениям.

Если приложение работает за балансировщиком нагрузки, который завершает TLS-соединения, [укажите балансировщик как доверенный](middleware.md#trusting-proxies). Иначе Laravel будет считать, что все запросы пришли по `http`, и URL с подписью для `https` не пройдёт проверку.

<a name="responding-to-invalid-signed-routes"></a>
### Ответы на запросы с недействительной подписью

Когда кто-то открывает подписанную ссылку, которую изменили или срок действия которой истёк, Laravel возвращает стандартную страницу ошибки с кодом `403`. Этому ответу соответствует ошибка `InvalidSignature`. Вариант `InvalidSignature::Expired` означает, что срок действия временной ссылки истёк, а `InvalidSignature::Incorrect` — что подпись отсутствует или недействительна.

Чтобы вернуть собственный ответ (например, предложить отправить новую ссылку, если срок действия прежней истёк), зарегистрируйте в `src/app.rs` [функцию, которая формирует ответ на ошибку](errors.md#rendering-errors).

```rust
use laravel::url::InvalidSignature;

.with_errors(|errors, _| {
    errors.render(|invalid: &InvalidSignature, _request, status| {
        if *invalid == InvalidSignature::Expired {
            return Some((status, "This link has expired. Please request a new one."));
        }

        None
    });
})
```
