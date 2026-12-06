# HTTP-клиент

- [Введение](#introduction)
- [Отправка запросов](#making-requests)
    - [Ответы](#responses)
    - [Данные запроса](#request-data)
    - [Прикрепление файлов](#attaching-files)
    - [Заголовки](#headers)
    - [Аутентификация](#authentication)
    - [Базовые URL и переиспользуемые запросы](#base-urls-and-reusable-requests)
    - [Параметры URL](#url-parameters)
    - [Тайм-ауты](#timeouts)
    - [Повторы](#retries)
    - [Обработка ошибок](#error-handling)
- [Одновременные запросы](#concurrent-requests)
- [Потоковые ответы](#streaming-responses)
    - [События, отправляемые сервером](#server-sent-events)
- [Настройка клиента](#configuring-the-client)
    - [Настройки транспорта](#transport-options)
    - [Отдельные клиенты](#dedicated-clients)
- [Logging](#logging)
- [Тестирование](#testing)
    - [Fake для ответов](#faking-responses)
    - [Последовательности ответов](#response-sequences)
    - [Callback для fake](#fake-callbacks)
    - [Fake для потоковых ответов](#faking-streamed-responses)
    - [Просмотр запросов](#inspecting-requests)
    - [Запросы вне шаблонов](#stray-requests)

<a name="introduction"></a>
## Введение

В Laravel есть HTTP-клиент на базе [reqwest](https://docs.rs/reqwest) для отправки исходящих запросов к внешним API и веб-сервисам. У клиента выразительный интерфейс, разумные тайм-ауты, настраиваемые повторы и встроенная обработка ошибок. В тестах можно включить fake для ответов на исходящие запросы, чтобы весь набор тестов обходился без сети.

Все функции и типы клиента находятся в модуле `laravel::http::client`.

<a name="making-requests"></a>
## Отправка запросов

Создайте запрос с помощью `get`, `post`, `put`, `patch`, `delete` или `head`, задайте нужные настройки цепочкой вызовов и дождитесь результата:

```rust
use laravel::http::client;

let response = client::get("https://example.com/users").await?;
```

Когда вы дожидаетесь результата, клиент отправляет запрос и читает тело ответа целиком. Даже при кодах состояния HTTP, которые указывают на ошибку, например `404` или `500`, результатом будет `Ok(response)`. Оператор `?` пробросит ошибку только в том случае, если запрос не удалось отправить или истёк тайм-аут. Чтобы автоматически считать ответы с кодами вне диапазона 2xx ошибками, см. раздел [«Обработка ошибок»](#error-handling).

Отправлять запросы можно из обработчиков, консольных команд, job в queue, а также из listener. Чтобы задача, которую вы запускаете сами, унаследовала контекст HTTP-клиента приложения, запускайте её через [`laravel::task::spawn`](tasks.md#spawned-tasks), а не через `tokio::spawn`.

<a name="responses"></a>
### Ответы

У `Response` есть следующие методы для работы с ответом сервера:

| Метод | Что возвращает |
| --- | --- |
| `status()` | Код состояния типа `StatusCode`, который можно напрямую сравнивать с целыми числами (`response.status() == 404`). |
| `successful()` | `true` для кодов состояния 2xx. |
| `redirect()` | `true` для кодов состояния 3xx. |
| `failed()` | `true` для кодов состояния 4xx или 5xx. |
| `client_error()`, `server_error()` | `true` для кодов состояния 4xx и 5xx соответственно. |
| `header("x-name")` | Значение заголовка в виде `Option<&str>`. |
| `headers()` | Все заголовки ответа в виде `&HeaderMap`. |
| `url()` | Итоговый URL после всех перенаправлений. |
| `bytes()`, `text()` | Тело ответа в виде `&Bytes` или `&str`. |
| `json::<T>()` | Результат десериализации тела из JSON в виде `Result<T, Error>`. |

К моменту завершения запроса тело ответа уже находится в буфере, поэтому `json()` и `text()` работают синхронно. Десериализуйте JSON в свою структуру, а если нужно всего несколько полей — в `serde_json::Value`:

```rust
use laravel::http::client;
use serde::Deserialize;

#[derive(Deserialize)]
pub struct GitHubUser {
    pub login: String,
    pub name: String,
}

let user: GitHubUser = client::get("https://api.github.com/users/taylorotwell")
    .await?
    .json()?;

let raw: serde_json::Value = client::get("https://api.github.com/users/taylorotwell")
    .await?
    .json()?;

let name = &raw["name"];
```

<a name="request-data"></a>
### Данные запроса

Метод `json` отправляет любое значение, реализующее `Serialize`, в теле запроса в формате JSON:

```rust
use laravel::http::client;
use serde_json::json;

client::post("https://example.com/users")
    .json(json!({ "name": "Steve", "role": "Network Administrator" }))
    .await?;
```

Чтобы добавить параметры в строку запроса, передайте в `query` пары «ключ — значение», объект `json!` или структуру, реализующую `Serialize`. Поля со значением `None` пропускаются автоматически:

```rust
use laravel::http::client;
use serde::Serialize;
use serde_json::json;

client::get("https://example.com/users")
    .query([("name", "Taylor"), ("role", "admin")])
    .await?;

client::get("https://example.com/users")
    .query(json!({ "name": "Taylor", "page": 2 }))
    .await?;

#[derive(Serialize)]
struct Search {
    q: String,
    page: u32,
    sort: Option<String>,
}

client::get("https://example.com/search")
    .query(Search {
        q: "laravel".into(),
        page: 2,
        sort: None,
    })
    .await?;
```

В массивах Rust все элементы должны быть одного типа. Если значения разных типов, используйте `json!` или структуру, реализующую `Serialize`, либо добавьте несколько вызовов `.query(..)` подряд.

Метод `form` отправляет данные формы в URL-кодировке, `body` — тело запроса без преобразований с явно заданным типом содержимого, а `body_file` передаёт файл потоком прямо с диска, не буферизуя его в памяти:

```rust
client::post("https://example.com/users")
    .form([("name", "Sara"), ("role", "Privacy Consultant")])
    .await?;

client::put("https://example.com/notes/1")
    .body("Remember the milk.", "text/plain")
    .await?;

client::put("https://example.com/backups/latest")
    .body_file("storage/app/backup.zip", "application/zip")
    .await?;
```

<a name="attaching-files"></a>
### Прикрепление файлов

Чтобы отправить файл в составе multipart-запроса, передайте в `attach` имя поля формы и `Attachment`. Вместе с прикреплёнными файлами отправляются и все поля, заданные через `form`:

```rust
use laravel::http::client::{self, Attachment};

client::post("https://example.com/reports")
    .attach("report", Attachment::from_path("storage/app/reports/q3.pdf"))
    .form([("quarter", "Q3")])
    .await?;
```

`Attachment::from_path` передаёт файл потоком с диска и отсчитывает относительные пути от базового пути приложения. `Attachment::from_data(bytes, "avatar.png")` отправляет байты из памяти под указанным именем файла. По умолчанию клиент определяет тип содержимого по имени файла. Имя файла и MIME-тип можно переопределить методами `named` и `mime` соответственно:

```rust
Attachment::from_path("storage/app/exports/1234.tmp")
    .named("export.csv")
    .mime("text/csv")
```

Полученный `UploadedFile` можно переслать прямо из обработчика:

```rust
use laravel::http::{UploadedFile, client};
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct StorePhoto {
    #[validate(required, image)]
    photo: UploadedFile,
}

pub async fn store(Valid(form): Valid<StorePhoto>) -> laravel::Result<Redirect> {
    client::post("https://storage.example.com/photos")
        .attach("photo", &form.photo)
        .await?;

    Ok(Redirect::back())
}
```

Пересылайте загруженные файлы в самом обработчике запроса, а не при выполнении job из queue или фоновой задачи. По завершении запроса Laravel [удаляет временные файлы загрузки](requests.md#keeping-uploaded-files).

<a name="headers"></a>
### Заголовки

Добавляйте заголовки по одному через `header` или сразу несколько через `headers`. Если заголовок с таким именем уже задан, новое значение заменит прежнее:

```rust
use laravel::http::client;
use serde_json::json;

client::post("https://example.com/users")
    .headers([("x-tenant", "acme"), ("x-locale", "en")])
    .header("idempotency-key", "user-1234")
    .json(json!({ "name": "Taylor" }))
    .await?;
```

Задайте заголовок `Accept` с помощью `accept` или сокращённого метода `accept_json`:

```rust
client::get("https://example.com/users").accept_json().await?;

client::get("https://example.com/reports/monthly")
    .accept("text/csv")
    .await?;
```

<a name="authentication"></a>
### Аутентификация

Для аутентификации исходящих запросов можно использовать Bearer token или базовую HTTP-аутентификацию. Чтобы добавить Bearer token в заголовок запроса `Authorization` (`Authorization: Bearer <token>`), вызовите метод `token`:

```rust
use laravel::http::client;

let response = client::get("https://api.github.com/user")
    .token("your-token")
    .await?;
```

Для базовой HTTP-аутентификации передайте имя пользователя и пароль в метод `basic_auth`. Он кодирует их в Base64 и помещает в заголовок `Authorization: Basic`:

```rust
use laravel::http::client;

let response = client::get("https://example.com/user")
    .basic_auth("taylor@laravel.com", "secret")
    .await?;
```

Если API использует собственную схему аутентификации или ждёт ключ API в заголовке, задайте заголовок напрямую через `header`:

```rust
use laravel::http::client;

let response = client::get("https://api.example.com/events")
    .header("x-api-key", "your-api-key")
    .await?;
```

Некоторые сервисы указывают секрет прямо в пути URL. Так устроены, например, входящие webhook в Discord и Slack. Вызовите `redact_url`, чтобы скрыть путь URL в trace, отладочных log, отладочном выводе и сообщениях об ошибках. От URL останутся только схема и хост (например, `https://discord.com`):

```rust
use laravel::http::client;
use serde_json::json;

client::post(webhook_url)
    .redact_url()
    .json(json!({ "content": "Deployed to production." }))
    .ensure_successful()
    .await?;
```

В приложениях, работающих в production, не держите ключи API и token в исходном коде: храните их в [собственной секции конфигурации](configuration.md#your-own-config-sections) и внедряйте эту секцию в обработчик или сервис:

```rust
// src/config/services.rs
use laravel::config::Section;

#[derive(Clone, Section)]
pub struct GitHub {
    #[env("GITHUB_TOKEN", required)]
    pub token: String,
}
```

```rust
use laravel::config::Section;
use laravel::http::client;

use crate::config::services::GitHub;

pub async fn show(github: Section<GitHub>) -> laravel::Result<String> {
    let response = client::get("https://api.github.com/user")
        .token(&github.token)
        .await?;

    Ok(response.text().into_owned())
}
```

Laravel автоматически помечает значения заголовков `Authorization`, `Proxy-Authorization` и `Cookie` как конфиденциальные и скрывает их в отладочном выводе.

<a name="base-urls-and-reusable-requests"></a>
### Базовые URL и переиспользуемые запросы

Если вы обращаетесь к одному API из нескольких мест, создайте шаблон запросов `PendingRequest` с помощью `client::base_url`. Задайте общие заголовки, token и обработку ошибок один раз, а затем передавайте относительные пути в `get`, `post` и остальные методы отправки запросов:

```rust
use laravel::config::Section;
use laravel::http::client::{self, PendingRequest};
use laravel::prelude::*;
use serde_json::json;

use crate::config::services::GitHub;

fn github(config: &GitHub) -> PendingRequest {
    client::base_url("https://api.github.com")
        .token(&config.token)
        .accept_json()
        .ensure_successful()
}

pub async fn show(config: Section<GitHub>) -> laravel::Result<Json<serde_json::Value>> {
    let github = github(&config);

    let user: serde_json::Value = github.get("/user").await?.json()?;

    let repositories: serde_json::Value = github
        .get("/user/repos")
        .query([("per_page", 100)])
        .await?
        .json()?;

    Ok(Json(json!({ "user": user, "repositories": repositories })))
}
```

<a name="url-parameters"></a>
### Параметры URL

Не подставляйте входные данные пользователя в URL через `format!`: значение вроде `../admin` может изменить целевой путь. Используйте заполнители вида `{name}` и передавайте значения через `url_parameters`. Этот метод применяет процентное кодирование, чтобы каждый параметр занимал ровно один сегмент пути:

```rust
use laravel::http::client;

client::get("https://api.github.com/repos/{owner}/{repo}")
    .url_parameters([("owner", "laravel"), ("repo", "framework")])
    .await?;
```

Метод `url_parameters` принимает пары «ключ — значение» или структуру, реализующую `Serialize`, как и `query`. Если значение нужно подставить без кодирования как сегмента пути (например, если это базовый URL целиком), используйте `{+name}`.

<a name="timeouts"></a>
### Тайм-ауты

По умолчанию клиент ждёт полного ответа до 30 секунд, а установления соединения — до 10 секунд. Чтобы изменить лимит для отдельного запроса, вызовите `timeout`:

```rust
use laravel::http::client;
use laravel::prelude::*;

client::get("https://example.com").timeout(3.seconds()).await?;
```

Если тайм-аут запроса истёк, клиент возвращает `Error::Connection`, для которого `error.is_timeout()` даёт `true`. Чтобы изменить значения по умолчанию для всего приложения, [настройте клиент](#configuring-the-client).

<a name="retries"></a>
### Повторы

Чтобы HTTP-клиент автоматически повторял запрос при ошибке соединения или при коде ответа вне диапазона 2xx, вызовите `retry`. Передайте максимальное число попыток и задержку между ними — фиксированную или экспоненциальную через `Backoff::exponential`:

```rust
use laravel::http::client::{self, Backoff};
use laravel::prelude::*;
use serde_json::json;

client::post("https://example.com/webhooks")
    .json(json!({ "event": "order.shipped" }))
    .retry(3, 100.milliseconds())
    .await?;

client::get("https://example.com")
    .retry(5, Backoff::exponential(100.milliseconds())) // 100ms, 200ms, 400ms, 800ms
    .await?;
```

Если все попытки завершились ошибкой, клиент возвращает ошибку последней попытки.

Если ответ с кодом `429` или `503` содержит заголовок `Retry-After` (в секундах или в формате даты HTTP), Laravel ждёт как минимум указанное время, прежде чем повторить запрос. Это происходит, только если ожидание укладывается в оставшееся время по [тайм-ауту](#timeouts) запроса или по `total_timeout`. Если указанная задержка больше оставшегося времени, клиент сразу прекращает повторы и возвращает ошибку, чтобы вы могли её обработать или вернуть job в queue.

У каждой попытки свой [тайм-аут](#timeouts), поэтому несколько повторов могут занять больше времени, чем отведено обработчику. Метод `total_timeout` ограничивает суммарную длительность всех попыток с учётом backoff между ними:

```rust
use laravel::http::client::{self, Backoff};
use laravel::prelude::*;

client::get("https://api.github.com/users/taylorotwell")
    .timeout(2.seconds())
    .retry(5, Backoff::exponential(200.milliseconds()))
    .total_timeout(5.seconds())
    .await?;
```

При `total_timeout(5.seconds())` клиент выждет 3 секунды, указанные в `Retry-After`, если осталось 3 секунды, хотя каждая попытка ограничена 2 секундами. Если `Retry-After` требует ждать 24 часа, клиент сразу вернёт ошибку.

Чтобы повторять запрос только при определённых ошибках, передайте предикат в `retry_when`. Попытки нумеруются с единицы:

```rust
use laravel::http::client::{self, Error};
use laravel::prelude::*;

client::get("https://example.com")
    .retry(3, 100.milliseconds())
    .retry_when(|error, _attempt| matches!(error, Error::Connection(_)))
    .await?;
```

> [!WARNING]
> При повторе отправляется тот же HTTP-запрос. Повторяйте только идемпотентные операции или запросы, защищённые ключом идемпотентности.

<a name="error-handling"></a>
### Обработка ошибок

По умолчанию при ответах с кодами 4xx и 5xx клиент возвращает `Ok(response)`. Вызовите `ensure_successful`, чтобы любой код вне диапазона 2xx приводил к ошибке `Error::Status`:

```rust
use laravel::http::client;

let user: serde_json::Value = client::get("https://api.github.com/users/taylorotwell")
    .ensure_successful()
    .await?
    .json()?;
```

Можно также вызвать `response.ensure_successful()?` после того, как вы проверите ответ.

У `client::Error` четыре варианта для разных типов сбоев:

| Вариант | Причина |
| --- | --- |
| `Error::Connection` | Ответ не пришёл: хост недоступен, произошёл сбой TLS или истёк тайм-аут. |
| `Error::Status` | При использовании `ensure_successful` или `retry` получен ответ с кодом вне диапазона 2xx. Чтобы посмотреть ответ, вызовите `error.response()`. |
| `Error::Decode` | `json()` не смог десериализовать тело ответа в нужный тип. |
| `Error::Invalid` | Запрос не удалось сформировать из-за недопустимого URL или заголовка. |

Обработайте нужные варианты `client::Error` с помощью сопоставления с образцом:

```rust
use laravel::http::client::{self, Error};

let request = client::get("https://api.github.com/users/taylorotwell")
    .ensure_successful();

match request.await {
    Ok(response) => {
        // ...
    }
    Err(Error::Connection(error)) if error.is_timeout() => {
        // ...
    }
    Err(Error::Status(response)) if response.status() == 404 => {
        // ...
    }
    Err(error) => return Err(error.into()),
}
```

Если пробросить ошибку из обработчика через `?`, преобразовав её в `laravel::Error`, Laravel [сообщит об ошибке](errors.md) и вернёт ответ с кодом `500`. URL и начало тела ответа попадут в log:

```text
the HTTP request to https://api.example.com/users returned 404 Not Found: {"message":"Not found"}
```

<a name="concurrent-requests"></a>
## Одновременные запросы

Если нужны ответы от нескольких независимых endpoint, отправьте запросы параллельно с помощью [`task::try_join!`](tasks.md#concurrent-operations). Чтобы получить future каждого запроса, вызовите `.send()`:

```rust
use laravel::http::client;
use laravel::task;

let (repository, release) = task::try_join!(
    client::get("https://api.github.com/repos/laravel/framework").send(),
    client::get("https://api.github.com/repos/laravel/framework/releases/latest").send(),
)?;
```

Если запросов много и нужно ограничить число одновременных, объедините их в поток и вызовите `.buffered(limit)`. Этот метод сохраняет исходный порядок:

```rust
use laravel::http::client;
use laravel::stream::{self, StreamExt};

let responses: Vec<_> = stream::iter(["laravel", "symfony", "rust-lang"])
    .map(|org| {
        client::get("https://api.github.com/orgs/{org}")
            .url_parameters([("org", org)])
            .send()
    })
    .buffered(5)
    .collect()
    .await;
```

<a name="streaming-responses"></a>
## Потоковые ответы

Если вы скачиваете большой объём данных или обращаетесь к потоковому API (например, за ответом ИИ в чате), вызывайте `stream()` вместо того, чтобы ждать загрузки всего тела ответа в память. Метод `stream()` возвращает `StreamedResponse`, как только приходят заголовки ответа.

Вызовите `chunks()`, чтобы читать тело ответа блоками байтов:

```rust
use laravel::http::client;
use laravel::stream::TryStreamExt;

let mut chunks = client::get("https://example.com/exports/orders.csv")
    .ensure_successful()
    .stream()
    .await?
    .chunks();

while let Some(chunk) = chunks.try_next().await? {
    // Process each chunk of bytes...
}
```

Данные из `chunks()` можно также направить прямо в [файловое хранилище](filesystem.md#streaming-large-files) без буферизации загружаемых данных в памяти:

```rust
use laravel::http::client;
use laravel::storage;

let response = client::get("https://example.com/exports/orders.csv")
    .ensure_successful()
    .stream()
    .await?;

storage::disk("local")?
    .write_stream("exports/orders.csv", response.chunks())
    .await?;
```

У `StreamedResponse` те же методы `status()`, `header()` и helper для кодов состояния, что и у `Response`. Тело можно прочитать только один раз. Вызовите `chunks()` для чтения необработанных байтов, `events()` для чтения [событий, отправляемых сервером](#server-sent-events), или `into_response()`, чтобы загрузить остаток тела в буфер и получить обычный `Response`.

При потоковом чтении [тайм-аут](#timeouts) запроса действует на чтение каждого блока, а не всего потока. Поэтому долгоживущий поток не прерывается по тайм-ауту, пока из него поступают данные.

<a name="server-sent-events"></a>
### События, отправляемые сервером

Многие API для ИИ и API реального времени передают ответы потоком в виде [событий, отправляемых сервером](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events). Метод `events()` выдаёт каждое событие, как только оно получено целиком. Его данные доступны через `data()` и `json()`.

Этот обработчик, например, передаёт потоковый ответ OpenAI в браузер в формате [`EventStream`](responses.md#event-streams):

```rust
use laravel::config::Section;
use laravel::http::client;
use laravel::http::sse::EventStream;
use laravel::stream::TryStreamExt;
use serde_json::json;

use crate::config::services::OpenAi;

pub async fn chat(openai: Section<OpenAi>) -> laravel::Result<EventStream> {
    let mut events = client::post("https://api.openai.com/v1/chat/completions")
        .token(&openai.key)
        .json(json!({
            "model": "gpt-6.2-sol",
            "stream": true,
            "messages": [{ "role": "user", "content": "Write a haiku about Rust." }],
        }))
        .ensure_successful()
        .stream()
        .await?
        .events();

    Ok(EventStream::channel(async move |sender| {
        while let Some(event) = events.try_next().await? {
            if event.data() == "[DONE]" {
                break;
            }

            let delta: serde_json::Value = event.json()?;

            if let Some(content) = delta["choices"][0]["delta"]["content"].as_str() {
                sender.send(content).await?;
            }
        }

        Ok(())
    }))
}
```

<a name="configuring-the-client"></a>
## Настройка клиента

Все helper верхнего уровня в `laravel::http::client` (`client::get`, `client::post`, `client::base_url` и другие) отправляют запросы через один общий `Client`, которым управляет приложение. Благодаря общему `Client` разные части приложения могут повторно использовать соединения TCP и TLS из пула, а также пользоваться общими тайм-аутами по умолчанию и hook для запросов.

У общего клиента следующие настройки по умолчанию:

| Настройка | Значение по умолчанию |
| --- | --- |
| `timeout` | 30 секунд |
| `connect_timeout` | 10 секунд |
| `user_agent` | `Laravel-Rust/<version>` |

Чтобы изменить эти настройки для всего приложения, создайте `Client` и зарегистрируйте его с помощью `app.instance` внутри `.with_services` в файле `src/app.rs`:

```rust
use laravel::http::client::Client;
use laravel::prelude::*;

Application::configure()
    .with_services(|app| {
        app.instance(
            Client::new()
                .timeout(10.seconds())
                .connect_timeout(5.seconds())
                .user_agent("Acme/1.0")
                .before_sending(|request| request.header("x-tenant", "acme"))
                .after_response(|response| {
                    tracing::debug!(status = %response.status(), "API response");
                }),
        );
    })
```

Если зарегистрировать клиент через `app.instance` вместо ленивого `singleton`, он будет доступен уже во время загрузки приложения, когда другим сервисам может понадобиться отправить HTTP-запрос.

С помощью hook жизненного цикла можно просматривать и изменять каждый исходящий запрос и каждый ответ, которые проходят через клиент. Перед отправкой каждого запроса клиент выполняет все hook `before_sending` в порядке регистрации. Каждый hook `after_response` получает все пришедшие ответы, в том числе ответы на повторные попытки и ответы от fake в тестах.

Если hook `before_sending` должен срабатывать только для определённого API, проверяйте `request.url()`, прежде чем менять запрос:

```rust
use laravel::http::client::Client;

let client = Client::new().before_sending(|request| {
    if request
        .url()
        .is_ok_and(|url| url.host_str() == Some("api.example.com"))
    {
        request.token("secret")
    } else {
        request
    }
});
```

<a name="transport-options"></a>
### Настройки транспорта

Если нужно настроить транспорт `reqwest` напрямую, передайте замыкание в `configure_transport`. Так можно, например, добавить собственные сертификаты удостоверяющих центров, настроить взаимную аутентификацию TLS или HTTP-прокси, а также изменить политику перенаправлений. Замыкание получает построитель `ClientBuilder` из reqwest и возвращает его после настройки.

Импортируйте типы reqwest из `laravel::http::client::reqwest`, чтобы код всегда использовал ту же версию reqwest, которая поставляется с Laravel:

```rust
use laravel::http::client::{Client, reqwest};

let client = Client::new().configure_transport(|transport| {
    transport.redirect(reqwest::redirect::Policy::none())
});
```

Метод `configure_transport` можно вызвать у отдельного запроса вместо общего `Client`. Тогда у этого запроса будет собственный изолированный пул соединений, а остальные запросы в приложении продолжат работать как прежде.

<a name="dedicated-clients"></a>
### Отдельные клиенты

Иногда для интеграции с одним сторонним сервисом нужны свой `User-Agent`, более строгие тайм-ауты, собственные сертификаты TLS или другая политика перенаправлений. Если вы хотите применять эти настройки только к этой интеграции, создайте отдельный `Client` и вызывайте у него напрямую `get`, `post`, `base_url` и другие методы для работы с запросами.

Каждый `Client` поддерживает собственный пул соединений, поэтому не создавайте новый экземпляр при каждом вызове обработчика запроса. Оберните отдельный `Client` в [сервис](container.md), зарегистрируйте сервис один раз в `src/app.rs` и внедряйте его там, где он нужен:

```rust
// src/services/reports.rs
use laravel::http::client::Client;
use laravel::prelude::*;

pub struct ReportsClient {
    http: Client,
}

impl ReportsClient {
    pub fn new() -> Self {
        Self {
            http: Client::new()
                .timeout(60.seconds())
                .user_agent("Acme Reports/1.0"),
        }
    }

    pub async fn monthly(&self) -> laravel::Result<String> {
        let response = self
            .http
            .get("https://reports.example.com/monthly")
            .ensure_successful()
            .await?;

        Ok(response.text().into_owned())
    }
}
```

Зарегистрируйте сервис в `src/app.rs`, затем получите его экземпляр в обработчике через `Inject`:

```rust
// src/app.rs
use laravel::prelude::*;

use crate::services::reports::ReportsClient;

Application::configure()
    .with_services(|app| {
        app.instance(ReportsClient::new());
    })
```

```rust
use laravel::prelude::*;

use crate::services::reports::ReportsClient;

pub async fn show(reports: Inject<ReportsClient>) -> laravel::Result<String> {
    reports.monthly().await
}
```

Даже если запросы отправляются через отдельный `Client`, `client::fake()` всё равно автоматически перехватывает их в [тестах](#testing).

<a name="logging"></a>
## Logging

Для каждого исходящего запроса HTTP-клиент создаёт в log запись уровня `debug` в категории `laravel::http::client`. В запись попадают метод, URL, код состояния и `duration_ms` (или причина сбоя). Чтобы включить эти записи, задайте `LOG_LEVEL=info,laravel::http::client=debug`. Из URL, записанных в log, и из сообщений об ошибках автоматически удаляются учётные данные и строки запроса, поэтому ключи API никогда туда не попадают.

При включённой [распределённой трассировке](tracing.md#traces-across-services) для каждой попытки создаётся отдельный span и отправляется собственный заголовок W3C `traceparent`. Поэтому у запроса с повторами в трассировке будет по одному span на попытку.

<a name="testing"></a>
## Тестирование

<a name="faking-responses"></a>
### Fake для ответов

В тестах вызывайте `client::fake()`, чтобы перехватывать исходящие запросы и возвращать ответы от fake без обращения к сети. По умолчанию каждый запрос получает пустой ответ с кодом `200`:

```rust
use laravel::http::client;
use laravel::testing::prelude::*;

#[laravel::test]
async fn shows_a_github_profile(app: Application) {
    let http = client::fake();

    app.get("/profile").await.assert_ok();

    http.assert_sent_count(1);
}
```

Сохраняйте возвращённый дескриптор fake, пока тестируете приложение. Когда дескриптор уничтожается, запросы снова идут в сеть. Fake в каждом тесте действует только внутри его приложения, поэтому одновременные тесты друг другу не мешают.

Чтобы задать свои ответы, передайте шаблоны URL в `.with(..)`. Шаблон может совпасть с любой частью URL и поддерживает подстановочный знак `*`. Клиент проверяет шаблоны в порядке регистрации. В качестве ответа можно передать код состояния, строку, значение JSON или построитель ответа `client::response()`:

```rust
use serde_json::json;

let http = client::fake()
    .with(
        "api.github.com/users/*",
        json!({ "login": "taylorotwell", "name": "Taylor Otwell" }),
    )
    .with(
        "api.stripe.com/*",
        client::response()
            .status(402)
            .json(json!({ "error": "card_declined" })),
    )
    .with("example.com/health", 503)
    .with("*", "Hello World");
```

Для имитации сетевых сбоев используйте `client::failed_connection()`, который возвращает `Error::Connection`:

```rust
let http = client::fake().with("api.github.com/*", client::failed_connection());
```

При включённом fake клиент по-прежнему выполняет hook и применяет логику повторов, но пропускает задержки между попытками.

> [!NOTE]
> `client::fake()` перехватывает запросы, отправленные через `laravel::http::client`. Сторонние SDK, которые создают собственный внутренний HTTP-клиент, обходят этот fake.

<a name="response-sequences"></a>
### Последовательности ответов

Метод `client::sequence()` позволяет задать последовательность разных ответов для одного шаблона URL. Это удобно для тестирования повторов:

```rust
use laravel::http::client;
use serde_json::json;

let http = client::fake().with(
    "api.github.com/*",
    client::sequence()
        .push(client::failed_connection())
        .push(503)
        .push(json!({ "login": "taylorotwell" })),
);
```

Когда последовательность исчерпана, следующие запросы завершаются ошибкой `Error::Invalid`, если вы не задали резервный ответ через `when_empty`. Как и `push`, метод `when_empty` принимает любое значение для ответа от fake: код состояния, строку, значение JSON, построитель ответа `client::response()`, `client::failed_connection()` или [callback в виде замыкания](#fake-callbacks):

```rust
let http = client::fake().with(
    "api.github.com/*",
    client::sequence().push("Hello World").when_empty(
        client::response()
            .status(404)
            .json(json!({ "error": "not_found" })),
    ),
);
```

<a name="fake-callbacks"></a>
### Callback для fake

Если ответ от fake зависит от поступившего запроса, передайте замыкание в `with`. Замыкание получает `&Request` и может вернуть любое значение для ответа от fake (код состояния, строку, значение JSON или построитель ответа `client::response()`):

```rust
use laravel::http::client::{self, Request};

let http = client::fake().with("api.example.com/*", |request: &Request| {
    if request.has_header("authorization", "Bearer secret") {
        200
    } else {
        401
    }
});
```

В callback можно посмотреть любую часть исходящего запроса. Для этого доступны те же [методы `Request`](#inspecting-requests), что и в assertion.

<a name="faking-streamed-responses"></a>
### Fake для потоковых ответов

Когда код вызывает `stream()`, тело ответа от fake поступает построчно. В этом примере тест с помощью fake имитирует поток событий, отправляемых сервером OpenAI для [обработчика чата](#server-sent-events):

```rust
use laravel::http::client;
use laravel::testing::prelude::*;

#[laravel::test]
async fn chat_replies_stream(app: Application) {
    let http = client::fake().with(
        "api.openai.com/*",
        client::response()
            .header("content-type", "text/event-stream")
            .body(concat!(
                "data: {\"choices\":[{\"delta\":{\"content\":\"Hel\"}}]}\n\n",
                "data: {\"choices\":[{\"delta\":{\"content\":\"lo!\"}}]}\n\n",
                "data: [DONE]\n\n",
            )),
    );

    app.get("/chat")
        .await
        .assert_ok()
        .assert_see("data: Hel")
        .assert_see("data: lo!");
}
```

<a name="inspecting-requests"></a>
### Просмотр запросов

Пока fake активен, он записывает каждый исходящий запрос, включая повторные попытки. Вызовите `assert_sent`, чтобы убедиться, что хотя бы один записанный запрос удовлетворяет предикату:

```rust
use laravel::http::Method;

http.assert_sent(|request| {
    request.method() == Method::POST
        && request.url() == "https://example.com/users"
        && request.has_header("x-tenant", "acme")
        && request.data()["name"] == "Taylor"
});

http.assert_not_sent(|request| request.url().contains("/posts"));
http.assert_sent_count(5);
http.assert_nothing_sent();
```

`Request` даёт доступ ко всему исходящему запросу и в предикатах `assert_sent`, и в [callback для fake](#fake-callbacks):

| Метод | Описание |
| --- | --- |
| `method()` | HTTP-метод типа `Method` (`GET`, `POST` и т. д.) |
| `url()` | Полный URL с учётом базового URL и строки запроса |
| `header(name)` | Текстовое значение заголовка в виде `Option<&str>` |
| `has_header(name, value)` | Был ли отправлен заголовок с указанным значением |
| `headers()` | Все заголовки исходящего запроса в виде `HeaderMap` |
| `body()` | Необработанные байты тела запроса (`&[u8]`) |
| `data()` | Данные из JSON, формы или текстовых полей multipart-запроса, разобранные в `serde_json::Value` |
| `json::<T>()` | Десериализует тело в формате JSON в структуру заданного типа |
| `files()` | Файлы, прикреплённые к multipart-запросу (`&[SentFile]`) |
| `has_file(name, file_name)` | Прикреплён ли к multipart-запросу файл с указанными именем поля и именем файла |

Например, с помощью `has_file` можно проверить, что файл прикреплён к multipart-запросу:

```rust
http.assert_sent(|request| request.has_file("report", "q3.pdf"));
```

Для собственных assertion можно использовать `sent()`, который возвращает все записанные запросы, и `recorded()`, который возвращает пары `(Request, Response)`:

```rust
let [(request, response)] = http.recorded().try_into().unwrap();

assert_eq!(response.status(), 500);
```

<a name="stray-requests"></a>
### Запросы вне шаблонов

По умолчанию запросы, которые не совпали ни с одним шаблоном, получают пустой ответ с кодом `200`. Вызовите `prevent_stray_requests`, чтобы любой неожиданный запрос завершался ошибкой `Error::Invalid`:

```rust
use serde_json::json;

let http = client::fake()
    .with("api.github.com/*", json!({ "login": "taylorotwell" }))
    .prevent_stray_requests();
```

Чтобы разрешить реальные запросы к определённым хостам (например, к локальному тестовому серверу) и по-прежнему блокировать все остальные запросы вне шаблонов, вызовите `allow_stray_requests`:

```rust
use serde_json::json;

let http = client::fake()
    .with("api.github.com/*", json!({ "login": "taylorotwell" }))
    .allow_stray_requests(["http://127.0.0.1:5000/*"]);
```
