# Запросы

- [Введение](#introduction)
- [Доступ к запросу](#accessing-the-request)
- [Путь, хост и метод запроса](#request-path-host-and-method)
- [Заголовки запроса](#request-headers)
- [Согласование содержимого](#content-negotiation)
- [Cookie](#cookies)
- [Входные данные](#input)
    - [Получение входных данных](#retrieving-input)
    - [Данные из строки запроса](#query-string-input)
    - [Исходное тело запроса и JSON](#the-raw-body-and-json)
    - [Ранее введённые данные](#old-input)
- [Файлы](#files)
    - [Получение загруженных файлов](#retrieving-uploaded-files)
    - [Имена, типы и расширения файлов](#file-names-types-and-extensions)
    - [Сохранение загруженных файлов](#keeping-uploaded-files)
- [Типизированные входные данные с валидацией](#typed-validated-input)
- [Входные данные в middleware](#input-in-middleware)
    - [Преобразование входных данных](#transforming-input)

<a name="introduction"></a>
## Введение

Тип `Request` в Laravel позволяет работать с HTTP-запросом, который приложение обрабатывает в данный момент. Через него можно прочитать URL, заголовки и cookie запроса, а также получить входные данные и файлы, отправленные клиентом. Например, обработчик формы регистрации может получить имя и адрес электронной почты, введённые пользователем, а обработчик endpoint API — прочитать JSON, отправленный клиентом.

Для большинства форм и endpoint API сам `Request` не понадобится. Вместо этого можно описать ожидаемые входные данные в структуре, и Laravel валидирует их до вызова обработчика.

<a name="accessing-the-request"></a>
## Доступ к запросу

Иногда обработчику нужны не только поля формы, но и, например, заголовок, cookie или URL запроса. Чтобы получить текущий запрос в обработчике, добавьте аргумент типа `Request`:

```rust
use laravel::prelude::*;

pub async fn store(request: Request) -> laravel::Result<Redirect> {
    let locale = request.header("accept-language").unwrap_or("en");

    // Store the user...

    Ok(redirect!(users::index))
}
```

Laravel читает тело запроса до вызова обработчика, поэтому данные JSON и формы сразу доступны. Поскольку при получении `Request` читается тело запроса, этот аргумент должен быть последним. Если обработчик также принимает параметры маршрута или другие аргументы, укажите их перед аргументом запроса:

```rust
use laravel::prelude::*;

pub async fn update(Params(id): Params<u64>, request: Request) -> laravel::Result<Redirect> {
    // Update the user with the given ID...

    Ok(redirect!(users::index))
}
```

<a name="request-path-host-and-method"></a>
## Путь, хост и метод запроса

Обработчикам часто нужно знать, куда отправили запрос. Например, по пути запроса можно выделить текущую страницу в меню навигации, а по полному URL — построить ссылку. У запроса есть несколько методов, которые позволяют узнать его путь, URL, хост и метод:

```rust
use laravel::http::Method;

request.path();      // "/users/1"
request.url();       // "https://example.com/users/1", without the query string
request.full_url();  // "https://example.com/users/1?tab=posts"
request.origin();    // "https://example.com"
request.host();      // "example.com"
request.is_secure(); // Whether it was made over HTTPS
request.ip();        // The client's IP address, as an `IpAddr`, such as 203.0.113.5

if request.method() == Method::POST {
    // ...
}
```

Чтобы проверить, соответствует ли путь шаблону, используйте `resembles`. Подстановочный знак `*` соответствует любой части пути, поэтому шаблону `admin/*` подходят и `/admin/users`, и `/admin/users/1`:

```rust
if request.resembles("admin/*") {
    // ...
}
```

Если приложение работает за балансировщиком нагрузки, методы `ip`, `host` и `is_secure` описывают запрос от балансировщика к приложению, а не исходный запрос клиента. После того как вы [укажете балансировщик как доверенный прокси](middleware.md#trusting-proxies), эти методы будут описывать запрос клиента.

Иногда нужна ссылка на текущую страницу с другой строкой запроса, например для сортировки списка или перехода между страницами. Чтобы добавить или заменить параметры строки запроса, используйте `full_url_with_query`, а чтобы удалить их — `full_url_without_query`. Например, для `https://example.com/users?page=2`:

```rust
// "https://example.com/users?page=2&sort=name"
request.full_url_with_query([("sort", "name")]);
request.full_url_without_query(["page"]);        // "https://example.com/users"
```

О том, как прочитать параметр маршрута или узнать, какой маршрут соответствует запросу, например в middleware, читайте в разделе [о доступе к текущему маршруту](routing.md#accessing-the-current-route) руководства по маршрутизации.

<a name="request-headers"></a>
## Заголовки запроса

Чтобы прочитать заголовок, который отправил клиент, например `User-Agent` браузера, сделавшего запрос, используйте `header`. Метод возвращает `None`, если клиент не отправил этот заголовок. Если ваш API аутентифицирует клиентов по token, метод `bearer_token` читает token из заголовка `Authorization: Bearer`:

```rust
let agent = request.header("user-agent"); // Option<&str>
let token = request.bearer_token();       // Option<&str>
```

Иногда нужны все заголовки клиента. Например, при настройке интеграции можно записывать в log заголовки, с которыми сервис присылает webhook. Метод `headers` возвращает `HeaderMap` запроса. Переберите элементы коллекции, чтобы получить имя и значение каждого заголовка. Значение может содержать нетекстовые байты. Чтобы преобразовать значение в строку, используйте `to_str`. Если в значении есть такие байты, метод вернёт ошибку:

```rust
for (name, value) in request.headers() {
    tracing::info!(
        header = %name,
        value = value.to_str().unwrap_or("(not text)"),
        "Webhook header",
    );
}
```

В коллекции также может быть несколько значений для одного имени заголовка, например если клиент отправил заголовок `Accept` несколько раз. Чтобы прочитать все значения, используйте `get_all`:

```rust
for value in request.headers().get_all("accept") {
    // ...
}
```

<a name="content-negotiation"></a>
## Согласование содержимого

Иногда к одному URL обращаются разные клиенты. Например, браузеру нужна страница HTML, а скрипту — JSON. Каждый клиент перечисляет в заголовке `Accept` типы ответов, которые может обработать. У запроса есть несколько методов для работы с этим списком.

Чтобы проверить, принимает ли клиент тип вообще, используйте `accepts`. Например, прежде чем предложить экспорт отчёта в CSV, можно убедиться, что клиент принимает CSV:

```rust
if request.accepts(&["text/csv"]) {
    // Offer the CSV export...
}
```

Чтобы ответить в предпочтительном для клиента формате, передайте доступные типы в `prefers`. Метод учитывает порядок типов и их весовые коэффициенты в заголовке клиента `Accept` и возвращает `None`, если клиент не принимает ни один из предложенных типов. Например, этот обработчик отдаёт страницу документации в Markdown ИИ-агентам, которые запрашивают Markdown, а браузерам отдаёт HTML:

```rust
use laravel::http::header;
use laravel::prelude::*;

pub async fn show(request: Request) -> Response {
    let markdown = "# Installation\n\nRun `cargo install laravel-rust-cli`.";

    match request.prefers(&["text/html", "text/markdown"]) {
        Some("text/markdown") => {
            ([(header::CONTENT_TYPE, "text/markdown")], markdown).into_response()
        }
        _ => view("docs.page", data! { markdown }).into_response(),
    }
}
```

Если нужно лишь узнать, предпочитает ли клиент JSON, используйте `wants_json`. Метод возвращает `true`, если клиент предпочитает JSON всем остальным типам, например когда клиент API отправляет `Accept: application/json`. Например, этот обработчик возвращает посты в формате JSON клиентам API, а всем остальным — в виде страницы:

```rust
use laravel::prelude::*;

use crate::models::Post;

pub async fn index(request: Request) -> laravel::Result<Response> {
    let posts = Post::all().await?;

    if request.wants_json() {
        return Ok(Json(posts).into_response());
    }

    Ok(view("posts.index", data! { posts }).into_response())
}
```

Браузеры и некоторые библиотеки фронтенда, в том числе Inertia, могут загрузить страницу ещё до того, как пользователь нажмёт на ссылку. Тогда при нажатии страница откроется мгновенно. Такие запросы содержат заголовок `Sec-Purpose: prefetch` или `Purpose: prefetch`, и метод `prefetch` возвращает для них `true`. Пользователь может так и не увидеть предварительно загруженную страницу, поэтому не выполняйте действия с побочными эффектами, например не засчитывайте просмотр страницы:

```rust
if !request.prefetch() {
    // Count the page view...
}
```

<a name="cookies"></a>
## Cookie

Чтобы прочитать cookie, которое отправил браузер, например с выбранной пользователем цветовой темой, используйте `cookie`. На маршрутах группы `web` Laravel шифрует cookie, поэтому метод `cookie` возвращает расшифрованное значение. Если браузер изменил значение cookie, метод `cookie` вернёт `None`:

```rust
let theme = request.cookie("theme"); // Option<String>
```

О том, как устанавливать и удалять cookie, читайте в разделе [об отправке cookie](cookies.md#sending-cookies) руководства по cookie.

<a name="input"></a>
## Входные данные

<a name="retrieving-input"></a>
### Получение входных данных

Чтобы прочитать входные данные из отправленной формы или тела запроса в формате JSON, опишите в структуре поля, которые ожидает обработчик. Так обработчик будет работать только с нужными полями, а параметры строки запроса не попадут в payload формы или JSON-запроса. Если для полей нужны правила валидации, например ограничение максимальной длины, используйте [`Valid<T>`](#typed-validated-input). Если правила валидации не нужны, пометьте структуру атрибутом `#[laravel::input]` и десериализуйте тело напрямую с помощью `parse`:

```rust
use laravel::prelude::*;

#[laravel::input]
pub struct NewUser {
    name: String,
    email: String,
    #[serde(default)]
    subscribe: bool,
}

pub async fn store(request: Request) -> laravel::Result<Redirect> {
    let user: NewUser = request.parse()?;

    // Store the user...

    Ok(redirect!(users::index))
}
```

При чтении данных HTML-формы `parse` автоматически приводит текстовые поля к типам, указанным в структуре. Например, `age=42` превращается в значение типа `u32`, а значение `"on"` у отмеченного флажка — в `true`. Браузеры не отправляют неотмеченные флажки, поэтому пометьте соответствующие поля типа `bool` атрибутом `#[serde(default)]`, чтобы по умолчанию они получали значение `false`. Если необязательное поле может отсутствовать или иметь значение `null`, оберните его тип в `Option`.

Вложенные поля формы десериализуются во вложенные структуры и списки так же, как объекты и массивы JSON. Так, `address[city]` заполняет поле `city` структуры `address`, а `items[0][sku]` — поле `sku` первого элемента списка `items`.

Если входные данные не соответствуют вашему типу, `parse` возвращает ошибку [`InvalidInput`](errors.md#invalid-input). В ней перечислены все поля с ошибками и сообщения к ним. Пример сообщения: «The email field is required.» Laravel обрабатывает эту ошибку так же, как ошибку валидации: перенаправляет браузер обратно к форме, а остальным клиентам отправляет ответ с кодом `422`. Это те же сообщения на английском, которые используют правила валидации Laravel. Чтобы изменить сообщение или дать полю более понятное имя, используйте `Valid<T>`. Подробнее читайте в разделе [о собственных сообщениях и названиях полей](validation.md#custom-messages-and-labels) руководства по валидации.

Middleware, которые Laravel использует по умолчанию, удаляют пробельные символы по краям всех значений входных данных, кроме паролей, и преобразуют пустые строки в `null`. Они обрабатывают и строку запроса, и его тело. О том, как отключить один из этих middleware или исключить отдельное поле, читайте в разделе [об изменении настроек по умолчанию](middleware.md#customizing-the-defaults) руководства по middleware.

<a name="query-string-input"></a>
### Данные из строки запроса

Страница поиска или списка обычно читает фильтры из строки запроса, например `/products?status=archived&max_price=50`. Пометьте структуру атрибутом `#[laravel::query]` и добавьте в обработчик аргумент типа `Query<T>`. Он читает только строку запроса, игнорируя тело, если оно есть, и преобразует текст в даты, перечисления, числа и значения других типов:

```rust
use laravel::prelude::*;
use laravel::time::civil::Date;

#[derive(Serialize, Deserialize, Enum)]
#[serde(rename_all = "snake_case")]
pub enum Status {
    Active,
    Archived,
}

#[laravel::query]
pub struct ProductFilters {
    #[default]
    q: String,
    #[default = 1]
    #[validate(min_value(1))]
    page: u32,
    status: Option<Status>,
    max_price: Option<f64>,
    since: Option<Date>,
}

pub async fn index(Query(filters): Query<ProductFilters>) -> String {
    let max_price = filters.max_price.unwrap_or(100.0);

    // List the products...

    format!("Page {} for '{}' up to {max_price}", filters.page, filters.q)
}
```

Атрибут `#[laravel::query]` допускает некорректные значения для всех полей, у которых есть значение на случай ошибки (`Option<T>`, `#[default]` или `#[default = value]`). Если пользователь отправит пустую форму поиска (`?q=&page=`) или откроет устаревшую закладку (`?status=deleted&page=abc`), Laravel отбросит некорректный параметр и подставит `None` или значение поля по умолчанию, чтобы страница открылась без ошибки. Можно также добавить правила `#[validate(..)]`, например `#[validate(min_value(1))]` из примера выше. Тогда при `?page=0` будет подставлено `1`.

Поле без `Option` или `#[default]` обязательно, например `code: String` в callback для OAuth. Если обязательный параметр отсутствует, пуст или некорректен, Laravel возвращает ответ `400 Bad Request` с ошибкой [`InvalidInput`](errors.md#invalid-input). Для маршрута группы `web` браузер получает HTML-страницу ошибки без перенаправления. Запросы, ожидающие JSON, и все запросы к маршрутам группы `api` получают ответ в формате JSON со списком ошибок по каждому полю.

Поскольку `Query<T>` не читает тело запроса, его можно поставить на любое место в списке аргументов обработчика, в том числе перед `Valid<T>` или `Request`. Если обработчик уже принимает `Request`, можно напрямую вызвать `request.query::<ProductFilters>().await?`.

<a name="the-raw-body-and-json"></a>
### Исходное тело запроса и JSON

`Valid<T>` и `request.parse()` читают только именованные поля, поэтому не могут прочитать тело запроса в формате JSON, если на верхнем уровне находится массив или одиночное значение, например `[{"sku": "A"}]`. Чтобы десериализовать тело запроса в формате JSON напрямую в список или одиночное значение, используйте `request.json()`:

```rust
use laravel::prelude::*;

#[laravel::input]
pub struct Item {
    sku: String,
    quantity: u32,
}

pub async fn import(request: Request) -> laravel::Result<String> {
    let items: Vec<Item> = request.json()?;

    // Import the items...

    Ok(format!("Imported {} items", items.len()))
}
```

Если тело запроса не в формате JSON, `json` возвращает ошибку с кодом `400`. Если JSON не соответствует вашему типу, метод возвращает ошибку с кодом `422` и указывает, в каком поле возникла ошибка. Например, если у второго элемента нет `sku`, сообщение будет таким: «The 1.sku field is required.»

Иногда нужны те же байты, которые отправил клиент, например чтобы проверить подпись webhook от Stripe. Для этого используйте `content`. Метод возвращает тело запроса в том виде, в каком его отправил клиент, до разбора и удаления пробельных символов. Для тела в формате JSON это текст JSON, например `{"name":"  Taylor  "}`. Для формы с URL-кодированием это закодированный текст, например `name=++Taylor++`. Если у запроса нет тела, метод возвращает пустое значение. Если тело имеет формат `multipart/form-data`, метод `content` возвращает `None`, поскольку Laravel сохраняет загруженные файлы на диск и не держит тело запроса в памяти:

```rust
let payload = request.content().or_abort(400)?;
let signature = request.header("stripe-signature").or_abort(400)?;

// Verify the signature against the payload...
```

<a name="old-input"></a>
### Ранее введённые данные

Когда форма не проходит валидацию, Laravel сохраняет её входные данные в сессии для следующего запроса. Так можно снова заполнить форму тем, что ввёл пользователь. Обычно шаблоны читают ранее введённые данные с помощью `old`. Подробнее читайте в разделе [об отображении ошибок и ранее введённых данных](validation.md#errors-and-old-input) руководства по валидации.

Если нужно получить ранее введённые данные в обработчике, вызовите у запроса метод `old` с ожидаемым типом. Метод возвращает `None`, если поле отсутствует, его значение не соответствует указанному типу или у запроса нет сессии:

```rust
let name: Option<String> = request.old("name");
let tags = request.old::<Vec<String>>("tags").unwrap_or_default();
```

Чтобы самостоятельно сохранить входные данные для следующего запроса, например если не прошла ваша собственная проверка, перенаправьте клиента обратно, передав входные данные запроса:

```rust
return Ok(Redirect::back().with_input(&request));
```

> [!NOTE]
> Если приложение использует [Inertia](inertia.md), получать ранее введённые данные не нужно. Формы Inertia сохраняют то, что ввёл пользователь, в браузере.

<a name="files"></a>
## Файлы

<a name="retrieving-uploaded-files"></a>
### Получение загруженных файлов

Когда пользователь загружает аватар или прикрепляет к посту фотографии, файлы приходят в теле запроса в формате `multipart/form-data`. Для каждого файла добавьте поле типа `UploadedFile` в [структуру с валидацией](validation.md#files) рядом с другими полями формы. Правила валидации файла укажите прямо на этом поле:

```rust
use laravel::http::UploadedFile;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct UpdateProfile {
    #[validate(required, max_length(255))]
    name: String,
    #[validate(image, max_kilobytes(2048))]
    avatar: Option<UploadedFile>,
}

pub async fn update(Valid(form): Valid<UpdateProfile>) -> laravel::Result<Redirect> {
    if let Some(avatar) = form.avatar {
        // ...
    }

    Ok(Redirect::back())
}
```

Для необязательного файла используйте `Option<UploadedFile>`. Если пользователь отправит форму, не выбрав файл, поле получит значение `None`. Для поля загрузки с атрибутом `multiple` и именем `photos[]` используйте `Vec<UploadedFile>`. В нём файлы хранятся в порядке, в котором их выбрал пользователь.

По умолчанию размер формы с файлами ограничен 16 МБ, а число файлов — 20. Если маршрут принимает файлы большего размера, назначьте ему отдельный middleware [`LimitUploads`](middleware.md#body-size), например `.middleware(LimitUploads::megabytes(100))`. Чтобы разрешить загрузку большего числа файлов, задайте переменную окружения `SERVER_MAX_FILE_UPLOADS`. Если форма превышает хотя бы один из этих лимитов, Laravel отправит ответ с кодом `413` до вызова обработчика.

<a name="file-names-types-and-extensions"></a>
### Имена, типы и расширения файлов

Из `UploadedFile` можно получить сведения о загруженном пользователем файле, например его размер и тип:

```rust
let name = avatar.client_name();          // "Taylor's photo.PNG"
let size = avatar.size();                 // In bytes
let content_type = avatar.content_type(); // Some("image/png")
let extension = avatar.extension();       // Some("png")
```

Laravel определяет `content_type` и `extension` по первым нескольким байтам файла независимо от имени, которое указал пользователь. Большинство форматов, например PNG и PDF, начинаются с узнаваемой сигнатуры. У текстовых форматов, таких как CSV и обычный текст, сигнатуры нет, поэтому оба метода возвращают для них `None`. Чтобы принять CSV-файл, проверьте его имя правилом `extensions`, как показано в разделе [о файлах](validation.md#files) руководства по валидации.

> [!WARNING]
> Методы `client_name`, `client_extension` и `client_content_type` возвращают сведения, которые передал браузер пользователя. Никогда не определяйте тип файла по этим сведениям и не используйте переданное браузером имя файла как путь.

Иногда нужно самостоятельно прочитать содержимое загруженного файла, например чтобы импортировать контакты из CSV. Небольшой файл можно целиком прочитать в память с помощью `bytes`. В этом примере обработчик читает каждую строку загруженного CSV:

```rust
use laravel::http::UploadedFile;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct ImportContacts {
    #[validate(required, extensions("csv"), max_kilobytes(1024))]
    contacts: UploadedFile,
}

pub async fn import(Valid(form): Valid<ImportContacts>) -> laravel::Result<Redirect> {
    let bytes = form.contacts.bytes().await?;
    let contents = String::from_utf8_lossy(&bytes);

    for row in contents.lines() {
        // Import the contact...
    }

    Ok(Redirect::back())
}
```

Большой файл, возможно, не стоит загружать в память целиком. Laravel сохраняет каждый полученный файл как временный, а метод `path` возвращает путь к нему. Этот путь можно передать библиотеке, которая сама прочитает файл, например парсеру CSV:

```rust
let path = form.contacts.path(); // &Path
```

<a name="keeping-uploaded-files"></a>
### Сохранение загруженных файлов

Laravel помещает каждый загруженный файл во временный каталог и удаляет файл после завершения запроса. Чтобы сохранить загруженный файл, запишите его на один из [дисков файловой системы](filesystem.md) с помощью `store`. Укажите каталог назначения, и Laravel присвоит файлу уникальное, случайно сгенерированное имя:

```rust
let path = avatar.store("avatars").disk("public").await?;
```

Метод `store` возвращает путь к файлу на диске. Его можно записать в базу данных, чтобы позже найти файл. Если опустить `.disk(..)`, Laravel сохранит файл на диске по умолчанию.

Чтобы выбрать имя файла самостоятельно, используйте `store_as` и передайте сначала каталог, затем имя:

```rust
let path = avatar.store_as("avatars", "profile.png").disk("public").await?;
```

О том, как сохранять загруженные файлы, в том числе как валидировать их перед сохранением, читайте в разделе [о загрузке файлов](filesystem.md#file-uploads) руководства по файловому хранилищу.

<a name="typed-validated-input"></a>
## Типизированные входные данные с валидацией

Чтобы обработчик получал поля формы или тело запроса в формате JSON как значение вашего типа, опишите поля в структуре с атрибутом `#[laravel::input]` и добавьте в обработчик аргумент типа `Valid<T>`. Например, этот обработчик получает имя и адрес электронной почты нового пользователя:

```rust
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct NewUser {
    #[validate(required, max_length(100))]
    name: String,
    #[validate(required, email)]
    email: String,
}

pub async fn store(Valid(user): Valid<NewUser>) -> Redirect {
    // Store the user...

    redirect!(users::index)
}
```

Обработчик вызывается, только если входные данные соответствуют структуре и проходят валидацию по её правилам. Иначе Laravel перенаправляет браузер обратно к форме с ошибками и данными, которые ввёл пользователь, а клиенту API отправляет ответ в формате JSON с кодом `422` и списком ошибок. Extractor `Valid<T>` читает тело запроса, поэтому этот аргумент должен быть последним. Доступные правила описаны в [руководстве по валидации](validation.md).

<a name="input-in-middleware"></a>
## Входные данные в middleware

[Middleware](middleware.md) тоже получают `Request`. Тело запроса читается только по требованию, поэтому изначально middleware не видит полей формы или тела в формате JSON. Чтобы прочитать входные данные из тела запроса в middleware, сначала вызовите `load_input`, а затем десериализуйте нужные поля с помощью `parse`. Например, этот middleware записывает в log адрес электронной почты при каждой попытке входа:

```rust
use laravel::http::{Next, Request, Response, middleware};

#[laravel::input]
struct LoginAttempt {
    email: Option<String>,
}

#[middleware]
pub async fn log_login_attempts(
    mut request: Request,
    next: Next,
) -> laravel::Result<Response> {
    request.load_input().await?;

    let attempt: LoginAttempt = request.parse()?;
    tracing::info!(email = attempt.email, "Login attempt");

    Ok(next.run(request).await)
}
```

<a name="transforming-input"></a>
### Преобразование входных данных

Иногда нужно, чтобы middleware преобразовывал поле при чтении на всех маршрутах, не загружая тело запроса принудительно. Для этого используйте `transform_input`. Laravel применяет ваше преобразование к строке запроса и к полям его тела при их чтении. Так работают встроенные middleware Laravel `TrimStrings` и `ConvertEmptyStringsToNull`. Например, этот middleware приводит значение поля `email` к нижнему регистру:

```rust
use laravel::http::{Next, Request, Response, middleware};
use serde_json::Value;

#[middleware]
pub async fn lowercase_emails(mut request: Request, next: Next) -> Response {
    request.transform_input(|input| {
        if let Some(Value::String(email)) = input.get_mut("email") {
            *email = email.to_lowercase();
        }
    });

    next.run(request).await
}
```

Если нужно лишь изменить регистр отдельных полей в структуре для входных данных или параметров строки запроса, можно обойтись без middleware. Укажите на нужных полях атрибут `#[transform(lowercase)]` для нижнего регистра или `#[transform(uppercase)]` для верхнего. Подробнее читайте в разделе [о преобразовании полей входных данных](validation.md#transforming-input-fields) руководства по валидации.
