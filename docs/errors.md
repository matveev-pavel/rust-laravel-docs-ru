# Обработка ошибок

- [Введение](#introduction)
- [Режим отладки](#debug-mode)
- [Возврат ошибок](#returning-errors)
    - [Определение собственных типов ошибок](#defining-your-own-errors)
    - [Ошибки со своим кодом состояния](#errors-with-their-own-status)
    - [Добавление контекста](#adding-context)
- [Ошибки HTTP](#http-errors)
    - [Завершение обработки по условию](#aborting-when-a-condition-holds)
    - [Заголовки](#headers)
- [Некорректные входные данные](#invalid-input)
- [Сбои и ожидаемые исходы](#failures-and-expected-outcomes)
    - [Сообщение об ошибке без прерывания обработки](#reporting-and-carrying-on)
    - [Паники](#panics)
- [Страницы ошибок](#error-pages)
- [Настройка обработчика ошибок](#customizing-the-error-handler)
    - [Сообщения об ошибках](#reporting-errors)
    - [Игнорирование ошибок по типу](#ignoring-errors-by-type)
    - [Формирование ответов при ошибках](#rendering-errors)
    - [Изменение всех ответов об ошибках](#adjusting-every-error-response)
    - [Форматирование JSON-ответов об ошибках](#formatting-json-error-responses)
    - [Исключение полей из ранее введённых данных](#keeping-input-out-of-old-input)
    - [Ошибки из пакетов](#errors-from-packages)
    - [Получение сведений об ошибке](#inspecting-errors)
- [Тестирование ошибок](#testing-errors)

<a name="introduction"></a>
## Введение

В новом проекте Laravel обработка ошибок уже настроена. Если обработчик возвращает ошибку (например, когда пост не найден или запрос к базе данных завершился ошибкой), Laravel преобразует её в HTTP-ответ. Клиенты API получают JSON, а браузеры — страницу ошибки. При серверном [сбое](#failures-and-expected-outcomes) Laravel также записывает ошибку в log, чтобы вы могли выяснить, что пошло не так.

Чтобы изменить то, как приложение сообщает об ошибках или формирует ответы на них, настройте обработчик ошибок с помощью `with_errors` в `src/app.rs`.

<a name="debug-mode"></a>
## Режим отладки

Переменная окружения `APP_DEBUG` определяет, сколько сведений Laravel раскрывает при серверном сбое. При `APP_DEBUG=true` браузер получает подробную страницу отладки. На ней видны сама ошибка, место её возникновения, цепочка причин и входящий запрос. В ответе JSON указываются тип ошибки, файл и номер строки.

При `APP_DEBUG=false` Laravel заменяет сообщения о сбоях на `"Server Error"`, чтобы пользователи не увидели внутренние сообщения, предназначенные для log. Единственное исключение — сбои, которые вы намеренно возвращаете клиенту через `abort_with` (например, `laravel::abort_with(503, "We're upgrading. Back in a minute.")`). В этом случае Laravel передаёт указанное сообщение в ответе JSON.

В новых приложениях режим отладки для локальной разработки включён в `.env`.

```ini
APP_DEBUG=true
```

> [!WARNING]
> В production всегда задавайте для `APP_DEBUG` значение `false`. На странице отладки пользователи видят трассировки стека, данные запроса и внутренние сообщения об ошибках.

<a name="returning-errors"></a>
## Возврат ошибок

Обработчики и middleware, которые могут завершиться ошибкой, возвращают `laravel::Result`. При использовании `?` значение любого типа, реализующего `std::error::Error`, автоматически преобразуется в `laravel::Error`. То же касается `anyhow::Error` из библиотеки. Если у ошибки не задан код состояния, Laravel отвечает `500 Internal Server Error`.

```rust
use laravel::prelude::*;

use crate::models::User;

pub async fn show(Params(id): Params<i64>) -> laravel::Result<Json<User>> {
    let user = User::find_or_fail(id).await?;

    Ok(Json(user))
}
```

Если запрос к базе данных завершился ошибкой, `find_or_fail` возвращает ошибку с кодом `500`. Если пользователя с указанным ID нет, метод возвращает ошибку с кодом `404`, поскольку у `ModelNotFound` [код состояния `404`](#errors-with-their-own-status).

Если ошибка нужна только в одном месте, её можно создать из сообщения с помощью `laravel::Error::msg`, не определяя отдельный тип.

```rust
pub fn header_row(contents: &str) -> laravel::Result<&str> {
    let Some(header) = contents.lines().next() else {
        return Err(laravel::Error::msg("the import file has no header row"));
    };

    Ok(header)
}
```

Laravel считает такую ошибку [сбоем](#failures-and-expected-outcomes) с кодом `500`, записывает сообщение в log и при выключенном режиме отладки показывает пользователям `"Server Error"`. Чтобы передать клиенту само сообщение, воспользуйтесь `laravel::abort_with(500, message)`.

<a name="defining-your-own-errors"></a>
### Определение собственных типов ошибок

Типом ошибки может быть любая структура или перечисление, реализующие `std::error::Error`. В новые приложения входит crate [thiserror](https://docs.rs/thiserror), который генерирует эту реализацию через derive. Атрибут `#[error("...")]` задаёт сообщение об ошибке. В него можно подставить значения полей по имени или позиции.

```rust
#[derive(Debug, thiserror::Error)]
pub enum PaymentError {
    #[error("The card was declined: {reason}")]
    Declined { reason: String },

    #[error("The amount {0} is below the minimum")]
    BelowMinimum(u64),

    #[error("The receipt couldn't be saved")]
    Receipt(#[from] std::io::Error),
}
```

Атрибут `#[from]` позволяет оператору `?` автоматически преобразовать вложенную ошибку в нужный вариант перечисления. Так `std::io::Error` преобразуется в `PaymentError::Receipt`, а исходная ошибка `io::Error` сохраняется как его причина.

```rust
pub fn save_receipt(path: &str, contents: &str) -> Result<(), PaymentError> {
    std::fs::write(path, contents)?;

    Ok(())
}
```

<a name="errors-with-their-own-status"></a>
### Ошибки со своим кодом состояния

Чтобы связать тип ошибки с кодом состояния HTTP (например, `409 Conflict` при двойном бронировании), используйте derive `Status` и добавьте атрибут `#[status(..)]`. Если обработчик пробросит такую ошибку через `?`, Laravel отправит ответ с этим кодом.

```rust
use laravel::errors::Status;

#[derive(Debug, thiserror::Error, Status)]
#[error("This time slot is already booked")]
#[status(409)]
pub struct BookingConflict;
```

Каждому варианту перечисления можно назначить свой код состояния. Для вариантов без атрибута `#[status(..)]` по умолчанию используется `500`.

```rust
use laravel::errors::Status;

#[derive(Debug, thiserror::Error, Status)]
pub enum PaymentError {
    #[error("The card was declined: {reason}")]
    #[status(402)]
    Declined { reason: String },

    #[error("The amount {0} is below the minimum")]
    #[status(422)]
    BelowMinimum(u64),

    #[error("The receipt couldn't be saved")]
    Receipt(#[from] std::io::Error),
}
```

Код состояния можно задать числом (`402`) или константой `StatusCode` (`StatusCode::PAYMENT_REQUIRED`).

Для типа ошибки, определённого в другом crate, использовать derive `Status` нельзя. Назначьте этому типу код состояния в `with_errors` в файле `src/app.rs`. Эта настройка переопределяет и код, заданный через derive, например в пакете.

```rust
use laravel::prelude::*;

Application::configure()
    .with_errors(|errors, _| {
        errors.status::<laravel::db::DatabaseError>(503);
    })
```

Чтобы назначить код состояния отдельной ошибке в момент её возврата, оберните её с помощью `laravel::Error::new`.

```rust
return Err(laravel::Error::new(409, BookingConflict));
```

<a name="adding-context"></a>
### Добавление контекста

По низкоуровневой ошибке вроде `"No such file or directory"` редко понятно, что делало приложение, когда она возникла. Чтобы добавить контекст для записи в log, вызовите `context` или `with_context` на любом `Result`. Trait `ErrorContext` входит в [прелюдию](prelude.md).

```rust
use laravel::prelude::*;

let license = tokio::fs::read_to_string("license.txt")
    .await
    .context("the license can't be read")?;

let post = Post::find_or_fail(id)
    .await
    .with_context(|| format!("the post `{id}` can't be loaded"))?;
```

Контекст становится сообщением верхнего уровня, а исходная ошибка — его причиной. В log появится запись ``the post `42` can't be loaded: no such table: posts``. У ошибки сохраняются исходный тип, место вызова и код состояния. Поэтому `404` с контекстом по-прежнему даёт `404`, а в записи log в формате JSON по-прежнему указан исходный тип ошибки, а не `anyhow::Error`.

Контекст предназначен для разработчиков, а не для конечных пользователей. Laravel записывает его в log, передаёт обработчикам сообщений об ошибках и показывает на [странице отладки](#debug-mode). В обычные ответы для пользователей контекст не попадает, поэтому в него можно безопасно включать ID или имена tenant. Ответ на ошибку `404` с контекстом по-прежнему содержит `"Not Found"`. Чтобы изменить сообщение, которое увидит пользователь, настройте [страницы ошибок](#error-pages).

<a name="http-errors"></a>
## Ошибки HTTP

Иногда обработчику нужно сразу завершить работу и вернуть ответ с определённым кодом состояния HTTP (например, `404 Not Found` или `403 Forbidden`). Макрос `abort!` немедленно завершает работу обработчика и возвращает ошибку с указанным кодом состояния и сообщением, если вы его передали. Например, если в модели `User` есть поле `banned`, следующий обработчик скрывает профили заблокированных пользователей.

```rust
use laravel::prelude::*;

use crate::models::User;

pub async fn show(Params(id): Params<i64>) -> laravel::Result<Json<User>> {
    let user = User::find_or_fail(id).await?;

    if user.banned {
        laravel::abort!(404);
    }

    Ok(Json(user))
}
```

Код состояния можно передать числом или значением типа `StatusCode`. Для необязательного сообщения можно передать те же аргументы, что и для `format!`.

```rust
laravel::abort!(StatusCode::FORBIDDEN);

laravel::abort!(409, "The name `{}` is taken.", user.name);
```

Чтобы преобразовать `Option::None` в ошибку HTTP, вызовите `or_abort`. Trait `OrAbort`, предоставляющий этот метод, входит в [прелюдию](prelude.md).

```rust
let user = User::find(id).await?.or_abort(404)?;
```

<a name="aborting-when-a-condition-holds"></a>
### Завершение обработки по условию

Завершить обработку по условию можно с помощью `abort_if` (возвращает ошибку, когда условие равно `true`) и `abort_unless` (возвращает ошибку, когда оно равно `false`). Например, если в модели `Post` есть поле `user_id`, следующий обработчик позволяет редактировать пост только его автору.

```rust
use laravel::prelude::*;
use laravel::view::View;

use crate::models::{Post, User};

pub async fn edit(
    user: Authenticated<User>,
    Params(id): Params<i64>,
) -> laravel::Result<View> {
    let post = Post::find_or_fail(id).await?;

    laravel::abort_if(post.user_id != user.id, 403)?;

    Ok(view("posts.edit", data! { post }))
}
```

Если одну и ту же проверку прав нужно выполнять в нескольких обработчиках, обычно понятнее вынести её в [policy](authorization.md), чем повторять условие в каждом из них.

<a name="headers"></a>
### Заголовки

К любой ошибке можно добавить заголовки ответа, например `Retry-After` для ответа `429 Too Many Requests`. Laravel включит их в ответ и в формате JSON, и в формате HTML. Функции `abort` и `abort_with` только создают `Error` и не возвращают его сразу, поэтому заголовки можно добавить к ошибке перед её возвратом.

```rust
return Err(laravel::abort(429).with_header("retry-after", "60"));
```

<a name="invalid-input"></a>
## Некорректные входные данные

Правила валидации выявляют большинство некорректных входных данных ещё до запуска обработчика. Если обработчик обнаружит проблему, которую нельзя выразить правилами, например если на указанный адрес электронной почты уже отправили приглашение, верните ошибку `InvalidInput` с сообщением для каждого поля, не прошедшего валидацию. Для этого используйте макрос `invalid!`.

```rust
use laravel::validation::invalid;

invalid!(email => "That email is already invited.");
```

Laravel обрабатывает `InvalidInput` как ошибку [валидации](validation.md#adding-errors-after-validation). Если форму отправили из браузера, Laravel перенаправляет пользователя обратно к форме с ошибками и ранее введёнными данными. На запрос к API Laravel отвечает кодом `422 Unprocessable Content` и возвращает payload в формате JSON со списком ошибок для каждого поля.

```json
{
    "message": "That email is already invited.",
    "errors": {
        "email": ["That email is already invited."]
    }
}
```

Подробнее о правилах валидации и возврате ошибок читайте в [руководстве по валидации](validation.md).

<a name="failures-and-expected-outcomes"></a>
## Сбои и ожидаемые исходы

Laravel обрабатывает ошибки по-разному в зависимости от их кода состояния HTTP:

- **Сбоям** соответствуют серверные коды состояния `5xx` (например, `500` или `503`). Сообщая о сбое, Laravel записывает ошибку в log и передаёт её вашим [обработчикам сообщений об ошибках](#reporting-errors). Внутреннее сообщение скрыто от пользователей, кроме случаев, когда вы создали ошибку через `abort_with`.
- **Ожидаемые исходы** могут иметь любой код состояния, кроме `5xx`. Обычно это клиентские коды `4xx`, например `404`, `403` или `422`. Laravel о них не сообщает. В ответе JSON содержится сообщение об ошибке, а на странице ошибки в HTML отображается её код состояния.

<a name="reporting-and-carrying-on"></a>
### Сообщение об ошибке без прерывания обработки

Сбой не всегда должен прерывать обработку всего запроса. Например, страницу товара можно показать без рекомендаций, но о недоступности сервиса рекомендаций всё равно нужно узнать. Вызовите `laravel::report`, чтобы записать ошибку в log и сообщить о ней, не прерывая работу обработчика.

Следующий обработчик загружает рекомендации через [HTTP-клиент](http-client.md). Если запрос не удаётся, обработчик сообщает об ошибке и формирует страницу с пустым списком.

```rust
use laravel::http::client;
use laravel::prelude::*;
use laravel::view::View;

use crate::models::Product;

pub async fn show(Params(id): Params<i64>) -> laravel::Result<View> {
    let product = Product::find_or_fail(id).await?;

    let recommendations = client::get(format!(
        "https://recommendations.example.com/products/{id}",
    ))
        .ensure_successful()
        .await
        .and_then(|response| response.json::<Vec<serde_json::Value>>())
        .unwrap_or_else(|error| {
            laravel::report(error);

            Vec::new()
        });

    Ok(view("products.show", data! { product, recommendations }))
}
```

`laravel::report` записывает ошибку в log вместе с [контекстом](logging.md#adding-context) запроса и передаёт её вашим обработчикам сообщений об ошибках. Функция пропускает ожидаемые исходы, поэтому вызов `laravel::report(laravel::abort(404))` ничего не делает.

<a name="panics"></a>
### Паники

Если обработчик паникует, Laravel перехватывает панику, [записывает в log](logging.md#errors-and-panics) файл и номер строки, где она произошла, и формирует ответ с кодом `500`. Приложение при этом продолжает обслуживать другие запросы. И всё же для сбоев, которые можно предвидеть, возвращайте ошибки через `Result`. Паники оставьте для программных ошибок.

<a name="error-pages"></a>
## Страницы ошибок

Если клиент [ожидает JSON](requests.md#content-negotiation) или запрос направлен к любому маршруту из группы `api`, Laravel возвращает ошибку в формате JSON (`{ "message": "Not Found" }`). На все остальные запросы Laravel возвращает страницу ошибки в HTML.

В ответе JSON поле `"message"` берётся из ошибки, которая определила код состояния. Само сообщение можно передать в `abort!` или `abort_with` либо задать атрибутом `#[error("...")]` у типа ошибки, [для которого указан derive `Status`](#errors-with-their-own-status).

```rust
laravel::abort!(404, "That post doesn't exist.");
```

Например, при возврате `BookingConflict` (`409`) ответ содержит `"This time slot is already booked"`, даже если вы добавили внутренний контекст. Если модель не найдена, Laravel возвращает сообщение `ModelNotFound` с именем модели и ключом. При серверном сбое Laravel возвращает `"Server Error"`, если режим отладки выключен и сбой не создан через `abort_with`.

Страницы ошибок в HTML показывают код состояния и его текстовое описание (`"404 Not Found"` или `"503 Service Unavailable"`), независимо от режима отладки. На странице `403` вместо этого выводится сообщение об ошибке. Так [при отказе по policy](authorization.md#denying-with-a-message) можно объяснить причину. Для серверных сбоев в режиме отладки Laravel показывает страницу отладки вместо обычной страницы ошибки.

Чтобы настроить страницы ошибок, создайте [представление](views.md) с именем по коду состояния, например `resources/views/errors/404.html`. Можно также создать резервные представления `errors/4xx.html` и `errors/5xx.html` для кодов состояния без собственного представления. Каждое представление получает `status` и `message`.

```html
{% extends "layouts.app" %}

{% block content %}
    <h1>{{ status }}</h1>
    <p>{{ message }}</p>
{% endblock %}
```

Если приложение использует [Inertia](inertia.md), ошибки можно показывать с помощью компонента страницы на фронтенде. Верните имя компонента из метода `error_page` вашего middleware `HandleInertiaRequests`. Вместе с общими props компонент получает поле `error`, в котором находятся `status` и `message`. В новых приложениях уже есть компонент страницы `Error`, который можно настроить.

```rust
use laravel::inertia;

impl inertia::Middleware for HandleInertiaRequests {
    fn error_page(&self) -> Option<&str> {
        Some("Error")
    }
}
```

О том, как задавать заголовки и другие метаданные страниц ошибок, читайте в разделе [о страницах ошибок](head.md#error-pages) руководства по метаданным страниц.

<a name="customizing-the-error-handler"></a>
## Настройка обработчика ошибок

Чтобы настроить, как приложение сообщает об ошибках и формирует ответы на них, вызовите `with_errors` в `src/app.rs`. Замыкание получает объект настройки `Errors` и конфигурацию приложения. Это позволяет регистрировать обработчики сообщений об ошибках, если в конфигурации задан ключ сервиса отслеживания ошибок.

```rust
use laravel::prelude::*;

Application::configure()
    .with_errors(|errors, config| {
        // ...
    })
```

<a name="reporting-errors"></a>
### Сообщения об ошибках

Laravel автоматически записывает каждый серверный сбой в log. Чтобы отправлять сбои определённого типа ещё и во внешний сервис, зарегистрируйте обработчик сообщений для этого типа внутри `with_errors`.

```rust
errors.report(|error: &PaymentError| {
    // Send the error to your error tracker...
});
```

Чтобы сообщать о каждом сбое независимо от типа, используйте `report_all`. Замыкание получает ошибку типа `laravel::Error`, в которой можно [посмотреть подробности](#inspecting-errors).

```rust
errors.report_all(|error| {
    // Send every failure to your error tracker...
});
```

По умолчанию Laravel собирает трассировки стека только при `APP_DEBUG=true`. Если обработчику сообщений об ошибках нужны трассировки стека в production, включите `capture_backtraces` внутри `with_errors` и получите кадры стека через `error.frames()`.

```rust
errors
    .capture_backtraces(true)
    .report_all(|error| {
        let frames = error.frames();

        // ...
    });
```

Laravel собирает трассировки стека только для сбоев с кодом `5xx` и перехваченных паник. Для клиентских ошибок с кодом `4xx` он их не собирает. При `APP_DEBUG=false` Laravel не включает трассировки стека в HTTP-ответы. Чтобы в сборках release были доступны имена исходных файлов и номера строк, добавьте `debug = "line-tables-only"` в секцию `[profile.release]` файла `Cargo.toml`.

При включении мониторинга ошибок для окружения в Laravel Cloud задаётся переменная `LARAVEL_CLOUD_ERROR_MONITORING`, которая включает `capture_backtraces` без изменений в приложении. При этом каждый сбой, о котором сообщило приложение, также отправляется на страницу Issues этого окружения. Вместе с трассировкой стека туда попадают сведения о том, что выполнялось: метод, URL, маршрут и заголовки запроса либо имя и строка запуска команды.

<a name="ignoring-errors-by-type"></a>
### Игнорирование ошибок по типу

Чтобы Laravel не записывал предусмотренные сбои в log и не передавал их обработчикам сообщений об ошибках, исключите их тип с помощью `dont_report`. Например, если приложение уже повторяет неудачные вызовы API партнёра, можно игнорировать ошибки [HTTP-клиента](http-client.md).

```rust
use laravel::http::client;

errors.dont_report::<client::Error>();
```

Ответы для игнорируемых ошибок формируются как обычно.

<a name="rendering-errors"></a>
### Формирование ответов при ошибках

Чтобы по-своему формировать ответы для определённого типа ошибки, зарегистрируйте функцию формирования ответа с помощью `render`. Замыкание получает ошибку, запрос и код состояния ошибки, а возвращает `Option<Response>`. Если оно вернёт `None`, Laravel сформирует ответ обычным способом.

Laravel отправляет ответ в том виде, в каком его вернула ваша функция, поэтому указывайте код состояния, иначе ответ будет `200 OK`. Если функция обслуживает и клиентов API, и браузеры, проверяйте `request.wants_json()`. В следующем примере функция возвращает причину отклонения карты в формате JSON для клиентов API и формирует [страницу Inertia](inertia.md#rendering-an-error-as-a-page) для браузеров.

```rust
use laravel::inertia::props;
use serde_json::json;

errors.render(|error: &PaymentError, request, status| {
    let PaymentError::Declined { reason } = error else {
        return None;
    };

    if request.wants_json() {
        let body = json!({
            "message": error.to_string(),
            "reason": reason,
        });

        return Some((status, Json(body)).into_response());
    }

    let page = request
        .inertia()?
        .render("Billing/CardDeclined", props! { reason => reason });

    Some((status, page).into_response())
});
```

Если приложение использует Inertia, с помощью `render` также можно обработать `TokenMismatch`, чтобы при истечении срока действия CSRF token перенаправить пользователя обратно к форме и показать сообщение. Подробнее об этом читайте в разделе [о страницах с истёкшим сроком действия](inertia.md#expired-pages) руководства по Inertia.

<a name="adjusting-every-error-response"></a>
### Изменение всех ответов об ошибках

Чтобы изменять каждый сформированный ответ об ошибке, зарегистрируйте callback с помощью `respond`. Он получает сформированный `Response`, ошибку и запрос, а возвращает ответ, который нужно отправить. Например, следующий callback запрещает браузерам и прокси сохранять страницы ошибок в cache.

```rust
errors.respond(|response, _error, _request| {
    response.with_header("cache-control", "no-store")
});
```

<a name="formatting-json-error-responses"></a>
### Форматирование JSON-ответов об ошибках

Если вашему API нужна единая схема для всех ответов об ошибках (например, RFC 7807 Problem Details), используйте `respond` вместе с `errors::public_message` и `response.with_body`. Вызов `public_message` возвращает сообщение, которое можно показать клиенту: в нём нет контекста для разработчика, а вне режима отладки — и внутренних подробностей сбоя. Метод `with_body` заменяет тело ответа, сохраняя код состояния и заголовки, например `Retry-After`.

```rust
use laravel::errors;
use laravel::validation::InvalidInput;
use serde_json::json;

errors.respond(|response, error, request| {
    if !request.expects_json() {
        return response;
    }

    let status = response.status();

    let mut body = json!({
        "type": "about:blank",
        "title": status.canonical_reason().unwrap_or("Error"),
        "status": status.as_u16(),
        "detail": errors::public_message(error),
    });

    if let Some(invalid) = error.downcast_ref::<InvalidInput>() {
        body["errors"] = json!(invalid);
    }

    response
        .with_body(Json(body))
        .with_header("content-type", "application/problem+json")
});
```

Чтобы получать сведения об ошибках или менять формат ответов на них только на отдельных маршрутах, вызовите `response.error()` в middleware маршрута. Метод возвращает `Some(&laravel::Error)`, если ответ сформировал обработчик ошибок, и `None` для обычных ответов. Запросы, для которых маршрутизатор вернул `404` или `405`, проходят без middleware маршрута. Поэтому, если нужен единый формат для всего API, используйте `errors.respond`.

<a name="keeping-input-out-of-old-input"></a>
### Исключение полей из ранее введённых данных

Когда после неудачной валидации Laravel перенаправляет пользователя обратно к форме, он временно сохраняет отправленные значения полей в сессии как [ранее введённые данные](validation.md#errors-and-old-input). Laravel никогда не сохраняет таким образом `password`, `password_confirmation` или `current_password`. Чтобы исключить другие поля с конфиденциальными данными, перечислите их в `dont_flash`. Для вложенных полей используйте точечную нотацию.

```rust
errors.dont_flash(["ssn", "card.number", "card.cvc"]);
```

<a name="errors-from-packages"></a>
### Ошибки из пакетов

Пакеты настраивают свои ошибки через `app.errors()` в методе `register` своего service provider. Там используется тот же объект настройки `Errors`, что и в `with_errors`. Настройка приложения через `with_errors` выполняется после того, как отработают все service provider. Поэтому для одного и того же типа ошибки коды состояния приложения имеют приоритет над кодами пакета. Функции формирования ответа из приложения вызываются первыми. Если такая функция возвращает `None`, Laravel использует функцию пакета. Подробнее о регистрации ошибок в пакете читайте в разделе [об ошибках](packages.md#errors) руководства по разработке пакетов.

<a name="inspecting-errors"></a>
### Получение сведений об ошибке

В обработчиках сообщений об ошибках, в callback для изменения ответа и в тестах можно получить сведения о `laravel::Error` с помощью следующих методов:

| Метод | Что возвращает |
| --- | --- |
| `status()` | Код состояния ошибки (например, `StatusCode::PAYMENT_REQUIRED`). |
| `is::<PaymentError>()` | Признак того, что ошибка имеет тип `PaymentError`. |
| `downcast_ref::<PaymentError>()` | Ссылку на исходную ошибку, если она имеет тип `PaymentError`. |
| `chain()` | Сообщения контекста, а за ними саму ошибку и её причины. |
| `location()` | Место, где была создана ошибка (например, `src/http/handlers/orders.rs:42:31`). |
| `frames()` | Кадры стека типа `Frame` с полями `function`, `file`, `line`, `column` и `in_app`, начиная с последнего вызова, или один кадр по данным `location()`. |

<a name="testing-errors"></a>
## Тестирование ошибок

В [HTTP-тестах](testing.md) каждый ответ сохраняет ошибку, из которой он был сформирован. Это позволяет проверять тип ошибки напрямую, без сравнения текста HTML. С помощью `assert_error` проверьте тип ошибки, из которой сформирован ответ. Через assertion `assert_reported` и `assert_not_reported` можно проверить, было ли сообщено об ошибке определённого типа, в том числе через `laravel::report`. Чтобы убедиться, что ни об одном сбое не сообщили, используйте assertion `assert_nothing_reported`.

```rust
use laravel::http::client;
use laravel::model::create;
use laravel::testing::prelude::*;

use crate::models::Product;

#[laravel::test]
async fn a_declined_card_is_a_payment_error(app: Application) {
    app.post("/checkout")
        .await
        .assert_payment_required()
        .assert_error::<PaymentError>()
        .assert_nothing_reported();
}

#[laravel::test]
async fn products_show_without_recommendations(app: Application) -> laravel::Result<()> {
    let product = create!(Product { name: "Desk lamp" }).await?;

    let _http = client::fake()
        .with("recommendations.example.com/*", client::failed_connection());

    app.get(format!("/products/{}", product.id))
        .await
        .assert_ok()
        .assert_reported::<client::Error>();

    Ok(())
}
```
