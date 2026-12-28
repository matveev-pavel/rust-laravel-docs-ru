# Тестирование

- [Введение](#introduction)
- [Написание тестов](#unit-and-application-tests)
    - [Запуск тестов](#running-tests)
- [Настройка тестов](#configuring-your-tests)
- [Отправка запросов](#making-requests)
    - [Настройка заголовков запроса](#customizing-request-headers)
    - [Отправка входных данных](#sending-input)
    - [Загрузка файлов](#uploading-files)
    - [Cookie и сессии](#cookies-and-sessions)
    - [Запросы от имени пользователя](#acting-as-a-user)
    - [Переход по перенаправлениям](#following-redirects)
    - [Перенаправление на предыдущую страницу](#redirecting-back)
- [Доступные assertion](#available-assertions)
    - [Assertion о кодах состояния](#status-assertions)
    - [Assertion о перенаправлениях](#redirect-assertions)
    - [Assertion о заголовках и скачивании файлов](#header-and-download-assertions)
    - [Assertion о содержимом ответа](#content-assertions)
    - [Assertion о результатах валидации](#validation-assertions)
    - [Прямой доступ к данным ответа](#inspecting-responses-directly)
- [Тестирование JSON API](#testing-json-apis)
    - [Цепочки assertion о JSON](#fluent-json-assertions)
- [Тестирование страниц Inertia](#testing-inertia-pages)
- [Тестирование представлений](#testing-views)
- [Тестирование метаданных страницы](#testing-head-metadata)
- [Тестирование ошибок](#testing-errors)
- [Тестирование базы данных](#testing-the-database)
    - [Обновление базы данных](#refreshing-the-database)
    - [Заполнение базы данных](#seeding-the-database)
    - [Assertion о данных в базе](#database-assertions)
- [Fake](#fakes)
- [Замена сервисов](#swapping-services)
- [Перевод времени](#time-travel)
- [Тестирование без запросов](#testing-without-requests)
- [Тестирование консольных команд](#testing-console-commands)

<a name="introduction"></a>
## Введение

Laravel создан с расчётом на тестирование. Вы можете без привязки к сетевому порту отправить HTTP-запрос напрямую через весь стек middleware, маршрутизации и обработчиков приложения, а затем в нескольких строках кода проверить полученный ответ:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_application_returns_a_successful_response(app: Application) {
    app.get("/").await.assert_ok();
}
```

В этом тесте `app.get("/")` отправляет запрос `GET` через весь конвейер middleware, маршрутизации и обработки ошибок, а `assert_ok()` проверяет, что код состояния ответа — `200`. Такие функциональные тесты проверяют совместную работу маршрутов, middleware и обработчиков в тех же условиях, что и при реальных запросах из браузера.

`laravel::testing::prelude` импортирует всё из [прелюдии](prelude.md), а также trait тестового клиента, реализованные для `Application`, и макрос `json!`, который формирует JSON для payload и assertion.

<a name="unit-and-application-tests"></a>
## Написание тестов

Размещайте интеграционные тесты в каталоге `tests/` и добавляйте к каждой тестовой функции атрибут `#[laravel::test]`. Параметры теста определяют, что ему нужно, поэтому тест без параметров выполняется как лёгкий модульный тест без загрузки приложения:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
fn titles_become_slugs() {
    assert_eq!("Laravel Is Here!".slug(), "laravel-is-here");
}
```

Для assertion о значениях используйте встроенные макросы Rust `assert!`, `assert_eq!` и `assert_ne!`:

```rust
assert!(user.is_admin);
assert!(!user.is_suspended);
assert_eq!(invoice.total, 12_000);
assert_ne!(user.email, "other@example.com");
```

Тест с параметром `Application` получает новый экземпляр приложения. Подробнее об этом в разделе [«Настройка тестов»](#configuring-your-tests). Весь тест выполняется в контексте этого приложения, поэтому функции вроде `crypt::encrypt_string` или `laravel::config()` можно вызывать напрямую. Если вам нужны только такие функции, назовите аргумент `_app`:

```rust
use laravel::crypt;
use laravel::testing::prelude::*;

#[laravel::test]
fn secrets_can_be_decrypted(_app: Application) -> laravel::Result<()> {
    let payload = crypt::encrypt_string("secret")?;

    assert_eq!(crypt::decrypt_string(&payload)?, "secret");

    Ok(())
}
```

Тест может быть асинхронным (`async`) и возвращать `Result`, чтобы можно было использовать `?`. У каждого теста свои сервисы, часы и мемоизированные значения, поэтому одновременно выполняющиеся тесты никогда не мешают друг другу.

<a name="running-tests"></a>
### Запуск тестов

Запускайте тесты через Cargo. Чтобы запустить только часть тестов, передайте фрагмент их имён:

```shell
cargo test

cargo test invitations
```

Cargo запускает тесты параллельно. Можно также использовать `cargo nextest run`. У каждого теста свой изолированный экземпляр приложения, а если включить [`refresh_database`](#refreshing-the-database), то и своя изолированная база данных. Поэтому тесты никогда не ждут друг друга.

<a name="configuring-your-tests"></a>
## Настройка тестов

Тесты приложения вызывают `app::testing::create` из `src/testing.rs`. Эта функция собирает приложение с помощью `for_testing`. При этом загружается файл `.env` (переменные, заданные в оболочке, имеют приоритет), переменной `APP_ENV` присваивается значение `testing`, а затем применяются переопределения для тестов из `src/testing.rs`:

```rust
use laravel::Application;
use laravel::foundation::ApplicationBuilder;

pub fn create() -> Application {
    configure().create()
}

pub fn configure() -> ApplicationBuilder {
    crate::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .with_envs([
            ("APP_ENV", "testing"),
            ("APP_DEBUG", "true"),
            ("BCRYPT_ROUNDS", "4"),
            ("BROADCAST_CONNECTION", "discard"),
            ("CACHE_STORE", "memory"),
            ("FEATURE_STORE", "memory"),
            ("INERTIA_SSR", "false"),
            ("MAIL_MAILER", "log"),
            ("OTEL_SDK_DISABLED", "true"),
            ("QUEUE_CONNECTION", "sync"),
            ("SESSION_DRIVER", "memory"),
            ("SMS_SENDER", "log"),
            ("WORKFLOW_STORE", "memory"),
        ])
        .refresh_database()
}
```

Переменные из `.env`, которые не переопределены в `src/testing.rs`, действуют как обычно. Это касается, например, `DATABASE_URL` и ключей API вашего приложения. Если переменная в `.env` отсутствует или пуста (например, `APP_KEY` в CI без файла `.env`), `for_testing` подставляет новый `APP_KEY` и те же быстрые запасные настройки с хранением в памяти, что перечислены выше. Благодаря этому тесты всё равно запускаются.

Чтобы изменить значение переменной для всех тестов, добавьте или измените запись в `with_envs` в файле `src/testing.rs`. Если нужно использовать значение из `.env` вместо переопределения (например, при тестировании с cache Redis, настроенным в `.env`), удалите соответствующую строку из `with_envs`.

В окружении `testing` каждый job отправляется в соединение queue по умолчанию, даже если у него указано своё соединение. Так job из queue выполняются во время теста.

Вы также можете создать файл `.env.testing` в корне проекта. Если `.env.testing` существует, `for_testing` читает его вместо `.env`, а переопределения из `src/testing.rs` по-прежнему применяются поверх значений из файла.

Чтобы переопределить переменную только для некоторых тестов, напишите функцию, которая начинает с вызова `app::testing::configure()`, затем вызывает `with_env` или `with_envs` по цепочке и возвращает `Application`. Укажите имя функции в атрибуте теста:

```rust
use laravel::testing::prelude::*;

fn app_in_euros() -> Application {
    app::testing::configure().with_env("BILLING_CURRENCY", "eur").create()
}

#[laravel::test(app = app_in_euros)]
async fn prices_are_shown_in_euros(app: Application) {
    app.get("/pricing").await.assert_see("€");
}
```

Если тест указывает фабрику в атрибуте, он выполняется в контексте созданного ею приложения даже без аргумента. Аргумент можно опустить, когда тесту нужны только функции вроде `laravel::config()`.

<a name="making-requests"></a>
## Отправка запросов

Чтобы отправить HTTP-запрос в тесте, вызовите `get`, `post`, `put`, `patch` или `delete` у `app` и дождитесь результата. Вы получите `TestResponse`, на котором можно вызывать [assertion](#available-assertions) по цепочке:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn posts_are_listed(app: Application) {
    app.get("/posts").await.assert_ok().assert_see("Posts");
}
```

Запросы отправляются с адреса `127.0.0.1` на хост, заданный в `APP_URL`. Тестовый клиент автоматически помечает их как запросы из того же источника, поэтому [защита от CSRF](csrf.md) пропускает их.

<a name="customizing-request-headers"></a>
### Настройка заголовков запроса

Добавляйте свои заголовки к тестовому запросу с помощью `header`:

```rust
app.get("/users")
    .header("accept", "application/json")
    .header("accept-language", "fr")
    .await
    .assert_ok();
```

Чтобы аутентифицировать запрос к API с помощью bearer token, вызовите `token`. Этот метод устанавливает заголовок `Authorization`:

```rust
app.get("/api/me").token("my-api-token").await.assert_ok();
```

Чтобы имитировать запрос с определённого IP-адреса (например, при тестировании [доверенных прокси](middleware.md#trusting-proxies) или [ограничений частоты запросов](rate-limiting.md#testing)), вызовите `with_ip`:

```rust
app.post("/login").with_ip([203, 0, 113, 7]).await.assert_redirect();
```

<a name="sending-input"></a>
### Отправка входных данных

Используйте `form`, чтобы отправлять поля формы на веб-маршруты и маршруты [Inertia](inertia.md) так же, как это делает браузер. Поэтому, если валидация не пройдёт, приложение перенаправит пользователя на предыдущую страницу с ошибками. Метод `json` отправляет payload в формате JSON на endpoint API с заголовком `Accept: application/json`:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_can_sign_up(app: Application) {
    app.post("/sign-up")
        .form([
            ("name", "Taylor"),
            ("email", "taylor@laravel.com"),
            ("password", "secret123"),
            ("password_confirmation", "secret123"),
        ])
        .await
        .assert_redirect_to("/dashboard");

    app.post("/api/users")
        .json(json!({ "name": "Abigail", "email": "abigail@laravel.com" }))
        .await
        .assert_created();
}
```

Чтобы отправить тело запроса без изменений (например, подписанный payload для webhook), используйте `body`, а тип содержимого укажите через `header`:

```rust
app.post("/webhooks/stripe")
    .header("content-type", "application/json")
    .body(r#"{"type": "invoice.paid"}"#)
    .await
    .assert_ok();
```

<a name="uploading-files"></a>
### Загрузка файлов

Чтобы протестировать загрузку файлов, передайте [`Attachment`](http-client.md#attaching-files) методу `attach`. Он кодирует запрос как multipart-форму, в которую входят вложение и все поля, переданные через `form`. Метод `Attachment::from_path` читает тестовый файл по пути относительно корня приложения:

```rust
use laravel::http::client::Attachment;

app.post("/avatar")
    .attach("avatar", Attachment::from_path("tests/fixtures/taylor.png"))
    .form([("name", "Taylor")])
    .await
    .assert_ok();
```

Если файл создаётся прямо в тесте, используйте `Attachment::from_data(bytes, "taylor.png")`.

Чтобы проверить ограничения размера файла или загрузку изображений, не добавляя тестовые файлы в репозиторий, используйте `Attachment::fake(name, kilobytes)` или `Attachment::fake_image(name, width, height)`. Второй метод создаёт корректный PNG:

```rust
app.post("/avatar")
    .attach("avatar", Attachment::fake_image("taylor.png", 640, 480))
    .await
    .assert_ok();

app.post("/documents")
    .attach("document", Attachment::fake("report.pdf", 6_000))
    .await
    .assert_invalid(&["document"]);
```

`Attachment::fake` заполняет файл нулевыми байтами. Правила валидации, которые проверяют содержимое файла (например, `image` или `mimes`), отклонят такой файл.

<a name="cookies-and-sessions"></a>
### Cookie и сессии

Каждый тестовый запрос начинается с пустым хранилищем cookie. Чтобы передать cookie (в том числе cookie сессии) из ответа в следующий запрос, передайте первый ответ методу `with_cookies_from`:

```rust
let first = app.post("/settings/theme").form([("theme", "dark")]).await;

app.get("/settings")
    .with_cookies_from(&first)
    .await
    .assert_see("Dark theme");
```

Используйте `with_session`, чтобы заполнить сессию данными перед запросом, а затем проверьте с помощью `assert_session_has` или `assert_session_missing`, что обработчик записал в сессию, включая данные, сохранённые только для следующего запроса:

```rust
app.post("/checkout")
    .with_session(json!({ "coupon": "WELCOME10" }))
    .await
    .assert_redirect_to("/orders")
    .assert_session_has("status", "Order placed!")
    .assert_session_missing("coupon");
```

Ключи сессии поддерживают точечную нотацию (`settings.theme`). Метод `assert_session_present` проверяет только наличие ключа. Чтобы проверить десериализованное значение из сессии с помощью замыкания, используйте `assert_session_where`:

```rust
app.post("/cart")
    .form([("product", "7")])
    .await
    .assert_session_present("cart")
    .assert_session_where("cart", |cart: Vec<u64>| cart.contains(&7));
```

Все helper для работы с сессией действуют только на маршрутах, где выполняется middleware сессии (например, на маршрутах группы `web`).

Чтобы отправить cookie с запросом, передайте его незашифрованное значение в `cookie(name, value)`. Laravel сам берёт на себя шифрование cookie, поэтому обработчик получает значение независимо от того, выполняется ли на этом маршруте [`EncryptCookies`](cookies.md). Расшифрованные значения cookie в ответе можно проверить с помощью `assert_cookie`, удаление cookie — с помощью `assert_cookie_expired`, а наличие или отсутствие — с помощью `assert_cookie_present` и `assert_cookie_missing`:

```rust
app.get("/").cookie("theme", "dark").await.assert_see("dark");

app.post("/theme")
    .form([("theme", "dark")])
    .await
    .assert_cookie("theme", "dark");

app.post("/tour/dismiss").await.assert_cookie_expired("tour");
```

<a name="acting-as-a-user"></a>
### Запросы от имени пользователя

Чтобы отправить запрос от имени вошедшего пользователя, используйте `acting_as`:

```rust
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_see_their_dashboard(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    app.get("/dashboard").acting_as(&user).await.assert_ok();

    Ok(())
}
```

Чтобы проверить состояние аутентификации после входа, регистрации или выхода, используйте `assert_authenticated`, `assert_authenticated_as(&user)` или `assert_guest`:

```rust
app.post("/login")
    .form([("email", "taylor@laravel.com"), ("password", "password")])
    .await
    .assert_redirect_to("/dashboard")
    .assert_authenticated_as(&user);

app.post("/login")
    .form([("email", "taylor@laravel.com"), ("password", "wrong")])
    .await
    .assert_guest();
```

<a name="following-redirects"></a>
### Переход по перенаправлениям

Чтобы протестировать страницу, на которую перенаправляет форма, вызовите `follow_redirects`:

```rust
app.post("/posts")
    .form([("title", "Hello")])
    .follow_redirects()
    .await
    .assert_ok()
    .assert_see("Post created!");
```

Тестовый клиент выполняет запрос `GET` при каждом перенаправлении и передаёт cookie. Так на конечной странице доступны сессия и данные, сохранённые в ней на один запрос. Если перенаправление ведёт на другой сайт, например на сайт платёжного сервиса, клиент останавливается и возвращает ответ с перенаправлением. Его можно проверить с помощью `assert_redirect_to`.

<a name="redirecting-back"></a>
### Перенаправление на предыдущую страницу

Если форма не проходит валидацию, приложение перенаправляет пользователя на предыдущую страницу, передавая ошибки валидации и сохраняя входные данные для следующего запроса. Укажите тестовому клиенту, с какой страницы пришёл запрос, с помощью `from`, затем проверьте перенаправление через `assert_redirect_back_with_errors`:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn sign_ups_need_a_valid_email(app: Application) {
    app.post("/sign-up")
        .from("/sign-up")
        .form([("name", "Taylor"), ("email", "taylor"), ("password", "secret123")])
        .await
        .assert_redirect_back_with_errors(&["email"])
        .assert_session_has_input("email", "taylor")
        .assert_session_missing_input("password");
}
```

`from` задаёт заголовок запроса `Referer`. Метод `assert_redirect_back` проверяет только перенаправление, а `assert_redirect_back_without_errors` дополнительно проверяет, что в сессии нет ошибок валидации. Метод `assert_session_has_input` проверяет старые входные данные, которые следующая страница читает через `request.old`. Поля с паролями никогда не сохраняются для следующего запроса.

<a name="available-assertions"></a>
## Доступные assertion

Каждый assertion для `TestResponse` заимствует ответ и возвращает его, поэтому можно использовать несколько assertion в цепочке. Помимо перечисленных ниже assertion, в отдельных разделах описаны assertion для [cookie и сессий](#cookies-and-sessions), [аутентификации](#acting-as-a-user), [JSON](#testing-json-apis), [Inertia](#testing-inertia-pages), [представлений](#testing-views), [метаданных страницы](#testing-head-metadata) и [ошибок](#testing-errors).

<a name="status-assertions"></a>
### Assertion о кодах состояния

Передайте в `assert_status` числовой код состояния или `StatusCode` либо вызовите один из helper для распространённых кодов состояния HTTP:

```rust
app.get("/posts").await.assert_ok();
app.post("/api/posts").json(json!({ "title": "Hello" })).await.assert_created();
app.delete("/api/posts/1").await.assert_no_content();
app.get("/missing").await.assert_not_found();
app.get("/custom").await.assert_status(418);
```

| Метод | Что проверяет |
| --- | --- |
| `assert_status(code)` | Точный код состояния, заданный числом или значением `StatusCode` |
| `assert_ok()`, `assert_created()`, `assert_accepted()`, `assert_no_content()` | Код `200`, `201`, `202` или `204` (в последнем случае тело ответа должно быть пустым) |
| `assert_successful()`, `assert_client_error()`, `assert_server_error()` | Любой код состояния из диапазона `2xx`, `4xx` или `5xx` |
| `assert_bad_request()`, `assert_unauthorized()`, `assert_forbidden()`, `assert_not_found()` | Код `400`, `401`, `403` или `404` |
| `assert_unprocessable()`, `assert_too_many_requests()`, `assert_internal_server_error()` | Код `422`, `429` или `500` |

<a name="redirect-assertions"></a>
### Assertion о перенаправлениях

Проверяйте ответы с перенаправлением и URL или маршруты, на которые они ведут:

```rust
app.post("/posts")
    .form([("title", "Hello")])
    .await
    .assert_redirect_to_route(posts::index, ());

app.post("/orders")
    .form([("plan", "pro")])
    .await
    .assert_redirect_to_route(orders::show, &order);

app.post("/invitations")
    .form([("email", "abigail@laravel.com")])
    .await
    .assert_redirect_to_signed_route(invitations::accept, &invitation);
```

| Метод | Что проверяет |
| --- | --- |
| `assert_redirect()`, `assert_found()`, `assert_moved_permanently()` | Любое перенаправление, код `302` или `301` |
| `assert_redirect_to(path)`, `assert_redirect_contains(text)` | Перенаправление на указанный путь или URL либо на URL, содержащий заданный текст |
| `assert_redirect_to_route(handler, params)` | Перенаправление на маршрут обработчика |
| `assert_redirect_to_signed_route(handler, params)` | Перенаправление на действительный [подписанный URL](urls.md#signed-urls) для маршрута |
| `assert_redirect_back()`, `assert_redirect_back_with_errors(&[..])`, `assert_redirect_back_without_errors()` | Возврат на страницу, [с которой пришёл запрос](#redirecting-back) |

<a name="header-and-download-assertions"></a>
### Assertion о заголовках и скачивании файлов

Проверяйте заголовки ответа или то, что ответ запускает скачивание файла:

```rust
app.get("/api/posts")
    .await
    .assert_header("x-request-id", "req_123")
    .assert_header_contains("cache-control", "no-store")
    .assert_header_present("etag")
    .assert_header_missing("x-powered-by");

let response = app.get("/invoices/1/download").await;

response.assert_ok().assert_download("invoice-1.pdf");

assert!(response.bytes().starts_with(b"%PDF-"));
```

| Метод | Что проверяет |
| --- | --- |
| `assert_header(name, value)`, `assert_header_contains(name, text)` | Точное значение заголовка или наличие подстроки хотя бы в одном из его значений |
| `assert_header_present(name)`, `assert_header_missing(name)` | Наличие или отсутствие заголовка |
| `assert_download(name)` | Что ответ запускает скачивание файла с заданным именем |

<a name="content-assertions"></a>
### Assertion о содержимом ответа

Проверяйте текст или исходную HTML-разметку в теле ответа:

```rust
app.get("/posts")
    .await
    .assert_ok()
    .assert_see("Taylor's Post")
    .assert_dont_see("Draft Post")
    .assert_see_in_order(&["First Post", "Second Post"])
    .assert_see_html("<h1>Posts</h1>");
```

| Метод | Что проверяет |
| --- | --- |
| `assert_see(text)`, `assert_dont_see(text)` | Наличие или отсутствие текста в теле ответа. Учитывается как исходный текст, так и текст с экранированием для HTML |
| `assert_see_in_order(&[..])` | Что все строки встречаются в теле ответа в заданном порядке |
| `assert_see_text(text)`, `assert_dont_see_text(text)` | Наличие или отсутствие строки в тексте ответа. При поиске теги игнорируются, символьные ссылки декодируются, а последовательности пробельных символов заменяются одним пробелом. Теги удаляются до проверки, поэтому отсутствие разметки проверяйте через `assert_dont_see_html` |
| `assert_see_text_in_order(&[..])` | Что все строки встречаются в тексте ответа в заданном порядке |
| `assert_see_html(markup)`, `assert_dont_see_html(markup)` | Наличие или отсутствие точного фрагмента HTML-разметки в теле ответа |

<a name="validation-assertions"></a>
### Assertion о результатах валидации

Проверяйте, какие поля прошли валидацию, а какие нет. Эти assertion работают и с ответами JSON с кодом `422`, и с ошибками веб-запросов, сохранёнными в сессии для следующего запроса:

```rust
app.post("/sign-up")
    .form([("name", "Taylor"), ("email", "not-an-email")])
    .await
    .assert_invalid(&["email", "password"])
    .assert_valid(&["name"])
    .assert_invalid_messages(&[("email", "valid email")]);

app.post("/settings/password")
    .form([("password", "short")])
    .await
    .assert_invalid_in("password", &["password"]);
```

| Метод | Что проверяет |
| --- | --- |
| `assert_invalid(&[..])`, `assert_valid(&[..])` | Наличие или отсутствие ошибок валидации у перечисленных полей |
| `assert_invalid_messages(&[(field, text)])` | Что сообщение об ошибке для каждого поля содержит заданный текст |
| `assert_invalid_in(form, &[..])` | Что у перечисленных полей в [именованной форме](validation.md#pages-with-several-forms) есть ошибки |

<a name="inspecting-responses-directly"></a>
### Прямой доступ к данным ответа

Для собственных assertion обращайтесь к данным ответа напрямую через `status()`, `header(name)`, `cookie(name)`, `bytes()`, `text()` и `json()`. Для скачиваемых двоичных файлов используйте `bytes()`, поскольку `text()` заменяет некорректные последовательности UTF-8.

Каждый assertion заимствует ответ, поэтому сохраните его в переменной, если хотите также использовать его cookie повторно или вывести тело ответа при отладке:

```rust
let response = app.get("/posts").await;

response.assert_ok().assert_see("Posts");

println!("{}", response.text());
```

Cargo скрывает вывод прошедших тестов, если не передать `-- --nocapture` команде `cargo test`.

<a name="testing-json-apis"></a>
## Тестирование JSON API

Метод `assert_json` ищет частичное совпадение, начиная с корня JSON-ответа. Воспроизведите структуру до полей, которые хотите проверить. Laravel проигнорирует лишние ключи в объектах (`id`, `email`, `meta`) и лишние элементы в конце массивов. Элементы массива сравниваются по порядку, начиная с индекса `0`.

Например, если `/api/users` возвращает такой ответ:

```json
{
    "data": [
        { "id": 1, "name": "Taylor", "email": "taylor@laravel.com" },
        { "id": 2, "name": "Abigail", "email": "abigail@laravel.com" }
    ],
    "meta": { "total": 2 }
}
```

Достаточно указать ключи, которые нужно проверить:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_are_listed(app: Application) {
    app.get("/api/users")
        .await
        .assert_ok()
        .assert_json(json!({
            "data": [
                { "name": "Taylor" },
                { "name": "Abigail" },
            ],
        }));
}
```

Если assertion не проходит, сообщение об ошибке сразу указывает на первый путь с несовпадением (например, `data.1.name`).

Чтобы проверить отдельное значение по пути в точечной нотации, вызовите `assert_json_path`. Для проверки длины массива используйте `assert_json_count` или `assert_json_count_at`:

```rust
app.get("/api/users")
    .await
    .assert_json_path("data.0.name", "Taylor")
    .assert_json_count_at("data", 2);
```

Чтобы проверить десериализованное значение по собственному условию, передайте замыкание с указанным типом аргумента в `assert_json_path_where`. Чтобы проверить отсутствие ключа, используйте `assert_json_missing_path`:

```rust
app.get("/api/users")
    .await
    .assert_json_path_where("meta.total", |total: u64| total >= 2)
    .assert_json_missing_path("data.0.password");
```

Чтобы проверить совпадение JSON целиком, без лишних ключей и элементов, используйте `assert_exact_json`. Если порядок элементов массива не важен, используйте `assert_similar_json`.

Метод `assert_json` проверяет совпадение от корня ответа. Метод `assert_json_fragment` проверяет, встречается ли объект JSON где-нибудь в payload (например, среди элементов массива), а `assert_json_missing` проверяет, что такого объекта нет нигде:

```rust
app.get("/api/users")
    .await
    .assert_json_fragment(json!({ "name": "Taylor", "role": "admin" }))
    .assert_json_missing(json!({ "name": "Jess" }));
```

Чтобы проверить ключи и вложенность JSON без указания точных значений, используйте `assert_json_structure`. В массивах перечисляются обязательные ключи, в объектах ключам сопоставляются вложенные структуры, а `"*"` позволяет проверить каждый элемент массива:

```rust
app.get("/api/users")
    .await
    .assert_json_structure(json!({
        "data": { "*": ["id", "name", { "team": ["id", "name"] }] },
        "meta": ["total"],
    }));
```

Используйте `assert_exact_json_structure`, если непредусмотренные ключи тоже должны приводить к сбою теста.

<a name="fluent-json-assertions"></a>
### Цепочки assertion о JSON

В ответах API могут случайно появиться поля, которые нельзя раскрывать, например конфиденциальный атрибут, добавленный в модель. Метод `assert_json_matches` передаёт замыканию построитель, который позволяет вызывать assertion по цепочке. Если хотя бы один ключ ответа остался без проверки, тест завершится ошибкой, если только вы явно не разрешили это с помощью `etc()`:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_are_shown_without_their_password(app: Application) {
    app.get("/api/users/1").await.assert_json_matches(|json| {
        json.equals("id", 1)
            .equals("name", "Taylor")
            .missing("password")
            .scope("team", |team| team.has("id").etc())
    });
}
```

Используйте `scope` для перехода к вложенному объекту или массиву (пути внутри замыкания задаются относительно указанного пути), `first` для проверки первого элемента массива, `each` для проверки каждого элемента и `etc()`, чтобы разрешить остальные непроверенные ключи:

```rust
app.get("/api/users").await.assert_json_matches(|json| {
    json.has_count("data", 2)
        .first("data", |user| user.equals("name", "Taylor").etc())
        .each("data", |user| user.satisfies("id", |id: u64| id > 0).missing("password").etc())
        .etc()
});
```

| Метод | Что проверяет |
| --- | --- |
| `has(path)`, `has_any(&[..])`, `missing(path)` | Наличие значения по указанному пути, наличие значения хотя бы по одному из указанных путей или отсутствие значения по указанному пути |
| `equals(path, value)` | Значение по указанному пути |
| `satisfies(path, check)` | Что значение по указанному пути удовлетворяет вашему условию. Для чтения значения используется тип аргумента замыкания |
| `contains(path, item)` | Что элемент списка или значение в объекте полностью совпадает с `item` |
| `has_count(path, n)`, `has_count_in(path, range)` | Число элементов списка или объекта |
| `scope(path, ..)`, `first(path, ..)`, `each(path, ..)` | В замыкании проверяется значение по указанному пути, первый элемент списка или каждый элемент списка |
| `etc()` | Ничего. Разрешает ключи, которые замыкание не проверяет |

<a name="testing-inertia-pages"></a>
## Тестирование страниц Inertia

Чтобы протестировать страницу [Inertia](inertia.md), вызовите `assert_inertia`, затем проверьте её компонент и props:

```rust
app.get("/users/1")
    .await
    .assert_inertia()
    .component("Users/Show")
    .has("user")
    .equals("user.name", "Taylor")
    .missing("user.password");
```

Полный список assertion для страниц Inertia и описание тестирования частичной перезагрузки см. в разделе [«Тестирование страниц»](inertia.md#testing-pages) руководства по Inertia.

<a name="testing-views"></a>
## Тестирование представлений

В ответе, сформированном из [представления](views.md), сохраняются имя представления и данные, переданные в шаблон:

```rust
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_user_list_shows_each_user(app: Application) -> laravel::Result<()> {
    create!(User { name: "Taylor", email: "taylor@laravel.com", password: "password" }).await?;

    app.get("/users")
        .await
        .assert_view_is("users.index")
        .assert_view_has("users.0.name", "Taylor");

    Ok(())
}
```

<a name="testing-head-metadata"></a>
## Тестирование метаданных страницы

Метод `assert_head` читает [метаданные страницы](head.md) из ответа, будь то HTML-страница или страница Inertia:

```rust
app.get("/posts/1")
    .await
    .assert_head()
    .title("Hello World · Laravel")
    .meta("og:title", "Hello World · Laravel")
    .missing("robots");
```

Полный список assertion для `<head>` см. в разделе [«Тестирование метаданных»](head.md#testing-the-head) руководства по метаданным страницы.

<a name="testing-errors"></a>
## Тестирование ошибок

Ответ, сформированный для [ошибки](errors.md), сохраняет исходную ошибку, поэтому её тип можно проверить напрямую, а не сверять HTML-вывод. Допустим, обработчик оформления заказа возвращает собственную ошибку `PaymentFailed`. Метод `assert_error` проверяет тип ошибки, а `assert_error_where` позволяет проверить ещё и её поля:

```rust
app.post("/checkout").await.assert_payment_required().assert_error::<PaymentFailed>();

app.post("/checkout")
    .await
    .assert_error_where(|error: &PaymentFailed| error.reason == "insufficient funds");
```

Метод `assert_reported::<E>()` проверяет, что об ошибке типа `E` [сообщили](errors.md#failures-and-expected-outcomes). Это происходит, если из-за ошибки не удалось обработать запрос или её передали в [`laravel::report`](errors.md#reporting-and-carrying-on). С помощью `assert_not_reported::<E>()` можно проверить, что ни об одной ошибке типа `E` не сообщили, а с помощью `assert_nothing_reported()` — что не сообщили вообще ни об одной ошибке.

<a name="testing-the-database"></a>
## Тестирование базы данных

Тестам, которые создают пользователей или оформляют заказы, нужна база данных с применёнными миграциями, изолированная от других тестов. Laravel выдаёт каждому тесту свою копию базы данных и автоматически откатывает все операции записи по завершении теста.

<a name="refreshing-the-database"></a>
### Обновление базы данных

Чтобы каждый тест получал чистую базу данных, подготовленную с помощью ваших [миграций](migrations.md), вызовите `refresh_database` в `src/testing.rs`. В новых приложениях этот вызов уже есть. Метод читает `DATABASE_URL` из файла `.env` или `.env.testing`. В `src/testing.rs` можно указать отдельную базу данных для тестов:

```rust
use laravel::foundation::ApplicationBuilder;

pub fn configure() -> ApplicationBuilder {
    crate::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .with_env("DATABASE_URL", "postgres://postgres@127.0.0.1/laravel_test")
        .refresh_database()
}
```

Каждому тесту на время выделяется нумерованная копия этой базы данных (например, `laravel_test_1`), которую в этот момент не использует ни один другой тест. Благодаря этому тесты выполняются параллельно. Laravel создаёт такие копии в PostgreSQL и MySQL, поэтому у пользователя базы данных должно быть право создавать базы данных.

Копии сохраняются между запусками тестов, поэтому не приходится каждый раз ждать выполнения миграций. Laravel пересоздаёт копии при изменении кода приложения, в том числе миграции или файла схемы. Изменения только в тестах не приводят к пересозданию копий. Чтобы всё же пересоздать их (например, после изменения файла, который читает миграция), перед запуском тестов обновите метку времени файла с исходным кодом:

```shell
touch src/app.rs && cargo test
```

Каждый тест выполняется в транзакции, которая никогда не доходит до commit. Поэтому после завершения теста его изменения исчезают. Учитывайте следующие особенности:

- Счётчик автоинкрементных ID продолжает расти от теста к тесту, поскольку откат его не сбрасывает. Проверяйте ID, возвращённые приложением, и избегайте жёстко заданных значений вроде `1`.
- Создавайте таблицы только в миграциях. В MySQL инструкция вроде `CREATE TABLE` выполняет commit транзакции.
- Другие процессы, например запущенный вручную queue worker, не видят строки, записанные тестом.

Если в приложении сотни миграций, пересоздание копий может занять некоторое время. Чтобы ускорить этот процесс, [объедините миграции](migrations.md#squashing-migrations) в файл схемы. Laravel загружает этот файл в каждую копию, затем выполняет только миграции, добавленные после его создания.

Создавайте нужные тесту строки с помощью [`create!`](models.md#creating-models) (пример см. в разделе [«Запросы от имени пользователя»](#acting-as-a-user)) или с помощью [фабрик моделей](factories.md).

<a name="seeding-the-database"></a>
### Заполнение базы данных

Если тесту нужна всего одна-две записи, лучше использовать [фабрики моделей](factories.md). С ними, в отличие от seeder, прямо в каждом тесте видно, от каких данных он зависит:

```rust
let user = User::factory().create().await?;

let posts = Post::factory()
    .for_(Post::user, &user)
    .count(3)
    .create()
    .await?;
```

Если тесту нужно больше тестовых данных, вызовите `seed` с одним из ваших [seeder](seeding.md). Этот seeder выполняется в транзакции теста, поэтому добавленные им строки исчезают по завершении теста:

```rust
use app::seeders;
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_archive_lists_every_post(app: Application) -> laravel::Result<()> {
    app.seed(seeders::posts).await;

    app.get("/archive").await.assert_ok().assert_see("Archive");

    Ok(())
}
```

Если большинству тестов нужны одни и те же строки (например, роли), заполните каждую тестовую базу данных один раз. Для этого вызовите `seed_once` в `src/testing.rs`:

```rust
pub fn configure() -> ApplicationBuilder {
    crate::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .refresh_database()
        .seed_once(crate::seeders::roles)
}
```

Для каждой копии тестовой базы данных seeder выполняется один раз, сразу после миграций. Каждый тест откатывает только собственные изменения, поэтому все тесты начинают работу с уже добавленными строками, в том числе тесты, которые подсчитывают или перечисляют строки. Как и миграции, seeder выполняется снова при изменении кода приложения.

Если тесту нужны дополнительные строки, он всё равно может вызвать `seed`. Те seeder, которые уже выполнялись для этой копии, повторно не запускаются. Поэтому, если тест запускает seeder `users`, который вызывает `roles`, роли не создаются дважды.

Чтобы запускать seeder перед каждым тестом, который использует тестовое приложение, и не сохранять добавленные строки между тестами, вызовите `seed` у построителя тестового приложения:

```rust
fn app_with_posts() -> Application {
    app::testing::configure().seed(app::seeders::posts).create()
}

#[laravel::test(app = app_with_posts)]
async fn the_archive_paginates(app: Application) {
    app.get("/archive?page=2").await.assert_ok();
}
```

И `seed`, и `seed_once` требуют, чтобы в тестовом приложении был включён [`refresh_database`](#refreshing-the-database). `refresh_database` запускает каждый тест с изолированной копией базы данных и автоматически откатывает изменения. Такое требование не даёт тестовому seeder случайно записать тестовые данные в общую или локальную базу данных для разработки.

<a name="database-assertions"></a>
### Assertion о данных в базе

Чтобы проверить, что записало приложение, используйте `assert_database_has` и другие assertion о данных в базе. Каждый такой метод читает таблицу, когда вы дожидаетесь его результата:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn cancelling_an_import_fails_it(app: Application) {
    app.post("/imports/7/cancel").await.assert_redirect();

    app.assert_database_has("imports", json!({ "id": 7, "status": "failed" })).await;
    app.assert_database_missing("imports", json!({ "id": 7, "failed_at": null })).await;
    app.assert_database_empty("import_chunks").await;
}
```

| Assertion | Что проверяет |
| --- | --- |
| `assert_database_has(table, columns)` | Что есть строка со всеми указанными значениями столбцов |
| `assert_database_missing(table, columns)` | Что нет ни одной строки со всеми указанными значениями столбцов |
| `assert_database_count(table, count)` | Что в таблице ровно `count` строк |
| `assert_database_empty(table)` | Что в таблице нет строк |
| `assert_model_exists(&model)` | Что в таблице модели есть строка с ключом этой модели |
| `assert_model_missing(&model)` | Что в таблице модели нет строки с ключом этой модели |

Значению `null` соответствует SQL NULL. Числа и логические значения сравниваются независимо от того, как их хранит база данных. Записывайте даты и время в текстовом формате базы данных. Например, PostgreSQL записывает `timestamptz` как `2026-10-23 12:00:00+00`, а MySQL записывает `DATETIME` как `2026-10-23 12:00:00`. Если `assert_database_has` не находит совпадения, он показывает в этом формате строки, наиболее близкие к заданным значениям.

Чтобы прочитать данные через соединение, отличное от используемого по умолчанию, укажите его имя с помощью `connection`. Например, `app.assert_database_count("audits", 1).connection("reporting").await`.

Можно также запрашивать модели напрямую из теста и проверять их поля через стандартные assertion, например `assert_eq!` и `assert!`. Так часто проще проверять перечисления, даты или вычисляемые значения:

```rust
let import = Import::find_or_fail(import.id).await?;

assert_eq!(import.status, "failed");
assert!(import.failed_at.is_some());
```

<a name="fakes"></a>
## Fake

Встроенные fake Laravel позволяют тестировать приложение без обращений к внешним API, отправки настоящих писем и запуска внешних процессов. Они перехватывают вызовы и записывают их для последующих assertion. Каждая функция для включения fake возвращает дескриптор. Fake действует, пока дескриптор не уничтожен. Сохраните его в переменной (`let mail = mail::fake();`). Запись `let _ = ...` сразу уничтожит дескриптор.

API для fake и assertion описан в руководстве по тестированию каждой подсистемы:

- [Broadcasting](broadcasting.md#testing) (`broadcast::fake`)
- [События](events.md#testing-events) (`event::fake`)
- [Feature flag](feature-flags.md#testing) (`feature::fake`)
- [Хранилище файлов](filesystem.md#testing) (`storage::fake`)
- [HTTP-клиент](http-client.md#testing) (`client::fake`)
- [Почта](mail.md#testing) (`mail::fake`)
- [Уведомления](notifications.md#testing) (`notification::fake`)
- [Паузы](tasks.md#testing-pauses) (`task::fake_sleep`)
- [Процессы](processes.md#testing) (`process::fake`)
- [Queue](queues.md#testing) (`queue::fake`)
- [SMS](notifications.md#sending-a-text-without-a-notification) (`sms::fake`)

<a name="swapping-services"></a>
## Замена сервисов

Чтобы протестировать код, который взаимодействует с внешней системой, например с платёжным шлюзом, замените в контейнере настоящий [сервис](container.md) на fake. Допустим, обработчик оформления заказа получает сервис `Stripe` через внедрение зависимостей:

```rust
use app::services::Stripe;
use laravel::prelude::*;

pub async fn store(stripe: Inject<Stripe>) -> laravel::Result<Redirect> {
    stripe.charge(2_000).await?;

    Ok(Redirect::to("/orders"))
}
```

В `Stripe` можно добавить конструктор `fake`, который записывает списания в память без обращения к API Stripe:

```rust
// src/services/stripe.rs
use std::sync::Mutex;

pub struct Stripe {
    mode: Mode,
}

enum Mode {
    Live { api_key: String },
    Fake(Mutex<Vec<u64>>),
}

impl Stripe {
    pub fn fake() -> Self {
        Self { mode: Mode::Fake(Mutex::default()) }
    }

    pub async fn charge(&self, cents: u64) -> laravel::Result<()> {
        match &self.mode {
            Mode::Live { api_key } => {
                // Send the charge request to Stripe...
                Ok(())
            }
            Mode::Fake(charges) => {
                charges.lock().unwrap().push(cents);
                Ok(())
            }
        }
    }

    pub fn assert_charged(&self, cents: u64) {
        let Mode::Fake(charges) = &self.mode else {
            panic!("Stripe is not faked");
        };

        assert!(charges.lock().unwrap().contains(&cents));
    }
}
```

В тесте `app.swap` заменяет сервис в контейнере и возвращает дескриптор `Arc<Stripe>` для assertion:

```rust
use app::services::Stripe;
use laravel::testing::prelude::*;

#[laravel::test]
async fn checkout_charges_the_customer(app: Application) {
    let stripe = app.swap(Stripe::fake());

    app.post("/checkout").await.assert_redirect();

    stripe.assert_charged(2_000);
}
```

Замените сервис до отправки запросов, при обработке которых приложение получает его из контейнера.

Если обработчики принимают зависимость через [контракт на основе trait](container.md#trait-contracts), например `Inject<dyn Geocoder>`, для fake можно создать отдельную небольшую структуру, которая реализует этот trait. Сохраните у себя ссылку `Arc` на экземпляр для assertion и установите fake с помощью `swap_as`. Этот fake геокодера возвращает фиксированные координаты и записывает каждый полученный адрес. При этом тест обходится без вызовов настоящего сервиса геокодирования:

```rust
use std::sync::{Arc, Mutex};

use app::services::geocoder::{Coordinates, Geocoder};
use async_trait::async_trait;
use laravel::testing::prelude::*;

#[derive(Default)]
struct FakeGeocoder {
    addresses: Mutex<Vec<String>>,
}

#[async_trait]
impl Geocoder for FakeGeocoder {
    async fn locate(&self, address: &str) -> laravel::Result<Coordinates> {
        self.addresses.lock().unwrap().push(address.to_owned());

        Ok(Coordinates { latitude: 41.8781, longitude: -87.6298 })
    }
}

#[laravel::test]
async fn stores_are_found_near_the_address(app: Application) {
    let geocoder = Arc::new(FakeGeocoder::default());

    app.swap_as(Arc::clone(&geocoder) as Arc<dyn Geocoder>);

    app.get("/stores?address=Chicago").await.assert_ok();

    assert_eq!(*geocoder.addresses.lock().unwrap(), ["Chicago"]);
}
```

<a name="time-travel"></a>
## Перевод времени

Чтобы протестировать поведение, зависящее от времени, например истечение срока действия приглашения, переведите часы приложения вперёд без ожидания. Допустим, ссылки-приглашения действуют 24 часа:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn invitations_expire_after_a_day(app: Application) {
    let invitation = app.post("/invitations").await;

    let link = invitation.json()["link"].as_str().unwrap().to_owned();

    app.travel(25.hours());

    app.get(&link).await.assert_forbidden();
}
```

В `travel` можно передать промежуток времени в любых единицах (например, `25.hours()` или `1.month()`). После перевода часов время в приложении останавливается до вызова `travel_back`. Можно также вызвать следующие методы:

- `travel_to(time)` переводит часы на конкретный момент времени, заданный, например, значением типа `ZonedDateTime` или `Timestamp`.
- `freeze_time()` останавливает часы на текущем значении.
- `freeze_second()` устанавливает часы на начало текущей секунды и останавливает их. Так время в тесте точно совпадёт со временем, которое база данных сохранила с точностью до секунды.
- `travel_back()` возвращает часы к текущему времени.

У каждого тестового приложения свои изолированные часы, поэтому тесты, выполняющиеся одновременно, никогда не меняют время друг друга. Чтобы тесты могли управлять временем, узнавайте текущее время через [`laravel::now()`](time.md#the-current-time) вместо `ZonedDateTime::now()` или `SystemTime::now()`.

<a name="testing-without-requests"></a>
## Тестирование без запросов

Некоторый код проще тестировать прямым вызовом без HTTP-запроса. Тест с параметром `Application` выполняется в контексте приложения, поэтому можно вызывать свои функции и получать [сервисы](container.md) через `app.resolve::<T>()`. Этот вызов возвращает тот же экземпляр, который получают обработчики. Допустим, приложение регистрирует сервис `Cart` с методом `count`:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_cart_starts_empty(app: Application) {
    let cart = app.resolve::<Cart>().await;

    assert_eq!(cart.count(), 0);
}
```

<a name="testing-console-commands"></a>
## Тестирование консольных команд

Вызовите `app.command(...)`, чтобы выполнить [консольную команду](console.md), перехватить её вывод и проверить код завершения и содержимое потоков вывода:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn newsletters_can_be_sent(app: Application) {
    app.command("newsletter:send --queue=high")
        .await
        .assert_successful()
        .assert_error_output_contains("Sent.");
}
```

Сообщения о состоянии, например от `console.success`, выводятся в stderr. Проверяйте их через `assert_error_output_contains`. Для вывода в stdout (от `line` и таблиц) используйте `assert_output_contains`. Проверить, что в выводе нет заданного текста или что вывода нет вовсе, можно с помощью `assert_output_missing`, `assert_error_output_missing` и `assert_no_output`.

Чтобы имитировать интерактивный ввод пользователя, добавьте в цепочку `expects_question`, `expects_confirmation` или другие helper `expects_`, прежде чем дожидаться завершения команды. Подробнее см. раздел [«Тестирование команд»](console.md#testing-commands) руководства по консольным командам.
