# Ответы

- [Введение](#introduction)
- [Создание ответов](#creating-responses)
    - [Строки и JSON](#strings-and-json)
    - [HTML](#html)
    - [Inertia](#inertia)
    - [Ответы «Создано» и «Нет содержимого»](#created-and-no-content)
    - [Коды состояния и заголовки](#status-codes-and-headers)
    - [Cookie](#cookies)
- [Перенаправления](#redirects)
    - [Перенаправление на маршрут](#redirecting-to-routes)
    - [Перенаправление с временными данными сессии](#redirecting-with-flashed-session-data)
    - [Перенаправление на запрошенную страницу](#redirecting-to-the-intended-page)
    - [Коды состояния при перенаправлении](#redirect-status-codes)
- [Файлы](#files)
    - [Скачивание файлов](#file-downloads)
    - [Отображение файлов в браузере](#file-responses)
    - [Скачивание сгенерированных данных](#downloads-of-generated-content)
- [Потоковые ответы](#streamed-responses)
    - [Потоковые ответы в JSON](#streamed-json-responses)
    - [Потоки событий](#event-streams)
- [Собственные типы ответов](#responses-of-your-own)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Каждый маршрут и обработчик приложения возвращает HTTP-ответ для браузера пользователя или клиента API. Вручную собирать HTTP-ответ приходится редко: Laravel преобразует любое значение, реализующее trait `IntoResponse`, в полноценный ответ.

Что бы ни вернул обработчик — обычный текст, JSON, отрисованное представление, перенаправление, файл для скачивания или поток данных в реальном времени, — Laravel сам задаст код состояния и заголовки, а также сформирует тело ответа.

<a name="creating-responses"></a>
## Создание ответов

<a name="strings-and-json"></a>
### Строки и JSON

Самый простой ответ — строка. Laravel отправляет её как обычный текст.

```rust
use laravel::prelude::*;

pub fn routes(route: &mut Router) {
    route.get("/", async || "Hello World");
}
```

Если вы пишете API или возвращаете структурированные данные, оберните любое значение, реализующее `Serialize`, в `Json`. Laravel сериализует значение и установит для заголовка `Content-Type` значение `application/json`.

```rust
use laravel::prelude::*;
use serde::Serialize;

#[derive(Serialize)]
pub struct Health {
    pub status: &'static str,
    pub version: &'static str,
}

pub async fn health() -> Json<Health> {
    Json(Health {
        status: "ok",
        version: "1.0.0",
    })
}
```

Если нужно быстро собрать payload для разового JSON-ответа и объявлять отдельную структуру для этого избыточно, можно воспользоваться макросом `serde_json::json!`.

```rust
use laravel::prelude::*;
use serde_json::{Value, json};

pub async fn status() -> Json<Value> {
    Json(json!({
        "status": "ok",
        "version": "1.0.0",
    }))
}
```

[Модели](models.md) реализуют `Serialize`, поэтому модель или список моделей тоже можно вернуть, обернув в `Json`.

```rust
use laravel::prelude::*;

use crate::models::User;

pub async fn index() -> laravel::Result<Json<Vec<User>>> {
    let users = User::all().await?;

    Ok(Json(users))
}
```

Поля с атрибутом `#[serde(skip)]` не попадают в JSON. В модели `User` вашего приложения так помечены поля `password` и `remember_token`, поэтому они не раскрываются в JSON-ответах.

<a name="html"></a>
### HTML

Чтобы отрисовать HTML-страницу на сервере, верните [представление](views.md).

```rust
use laravel::prelude::*;
use laravel::view::View;

pub async fn about() -> View {
    view("about", data! { company => "Laravel" })
}
```

Иногда у вас уже есть HTML, которому можно доверять, например страница с условиями использования, которую сборка генерирует из Markdown. Оберните этот код в `Html::raw`, чтобы отправить его как HTML без экранирования.

```rust
use laravel::view::Html;

pub async fn terms() -> Html {
    Html::raw(include_str!("../../../resources/terms.html"))
}
```

<a name="inertia"></a>
### Inertia

Если вы хотите написать фронтенд на React, Vue или Svelte без разработки и поддержки отдельного API, вместо представления, отрисованного на сервере, можно вернуть ответ [Inertia](inertia.md). Передайте в `inertia::render` имя компонента страницы на фронтенде и его props.

```rust
use laravel::inertia::{self, Page, props};

use crate::models::Post;

pub async fn show(post: Post) -> Page {
    inertia::render("Posts/Show", props! { post })
}
```

Как отрисовывать страницы Inertia, передавать общие данные и обрабатывать формы на фронтенде, описано в [руководстве по Inertia](inertia.md).

<a name="created-and-no-content"></a>
### Ответы «Создано» и «Нет содержимого»

В JSON API после создания ресурса обычно возвращают `201 Created`, а после удаления — `204 No Content`. Laravel предоставляет `Created`, чтобы сериализовать значение в JSON и вернуть ответ с кодом `201`, и `NoContent`, чтобы отправить пустой ответ с кодом `204`.

В модуле обработчиков `posts`, показанном ниже, `NewPost` — это [структура для заполнения модели](models.md#fill-structs) поста. Обработчик `store` создаёт пост для вошедшего пользователя, а `destroy` удаляет пост, указанный в маршруте.

```rust
use laravel::http::{Created, NoContent};
use laravel::model::create;
use laravel::prelude::*;

use crate::models::{Post, User};

#[laravel::input(fills = Post)]
#[validate(authenticated)]
pub struct NewPost {
    #[validate(required, max_length(255))]
    pub title: String,
    #[validate(required)]
    pub body: String,
}

pub async fn store(
    Authenticated(user): Authenticated<User>,
    Valid(input): Valid<NewPost>,
) -> laravel::Result<Created<Post>> {
    let post = create!(Post { user: &user, ..input }).await?;

    Ok(Created(post))
}

pub async fn destroy(post: Post) -> laravel::Result<NoContent> {
    post.delete().await?;

    Ok(NoContent)
}
```

Чтобы также сообщить клиенту, где находится новый ресурс, добавьте заголовок `Location` с его URL. Вызов `with_header` у `Created` преобразует его в `Response`, поэтому обработчик возвращает `laravel::Result<Response>`.

```rust
pub async fn store(
    Authenticated(user): Authenticated<User>,
    Valid(input): Valid<NewPost>,
) -> laravel::Result<Response> {
    let post = create!(Post { user: &user, ..input }).await?;

    let location = route!(posts::show, &post)?;

    Ok(Created(post).with_header("location", location))
}
```

<a name="status-codes-and-headers"></a>
### Коды состояния и заголовки

Иногда обработчику нужно вернуть код состояния, отличный от `200 OK`. Например, после отправки фонового экспорта в queue можно вернуть `202 Accepted`. Чтобы задать код состояния, верните его в кортеже вместе с телом ответа.

```rust
use laravel::prelude::*;

pub async fn export() -> (StatusCode, &'static str) {
    // Queue the export...

    (StatusCode::ACCEPTED, "Your export is being prepared.")
}
```

Код состояния любого ответа можно также изменить методом `with_status`, передав `StatusCode` или числовой код. Для `View` и `Page` метод `with_status` сохраняет конкретный тип.

```rust
pub async fn readiness() -> Response {
    "Database unavailable".with_status(StatusCode::SERVICE_UNAVAILABLE)
}
```

Чтобы добавить заголовок к любому ответу, вызовите `with_header`. Если заголовков несколько, можно передать их все сразу в `with_headers`. Новый заголовок заменяет одноимённый, в том числе заданный по умолчанию, например `Content-Type` у представления.

```rust
use laravel::prelude::*;
use laravel::view::View;

pub async fn feed() -> View {
    view("feed", data! {}).with_header("content-type", "application/rss+xml")
}

pub async fn show() -> View {
    view("reports.show", data! {}).with_headers([
        ("cache-control", "no-store"),
        ("x-frame-options", "DENY"),
    ])
}
```

Даже если в разных ветках обработчика формируются разные виды ответов, Rust требует, чтобы обработчик возвращал один тип. Возвращайте `Response`, вызывая `.into_response()` в каждой ветке. Если в обработчике также используется `?`, возвращайте `laravel::Result<Response>` и оберните результат каждой ветки в `Ok(..)`.

```rust
use laravel::prelude::*;

pub async fn show(request: Request) -> Response {
    let report = json!({ "title": "Q3 Sales", "total": 1_200 });

    if request.wants_json() {
        return Json(report).into_response();
    }

    view("reports.show", data! { report }).into_response()
}
```

<a name="cookies"></a>
### Cookie

Иногда обработчику нужно сохранить в браузере пользователя небольшое значение, например выбранную им цветовую тему. Метод `with_cookie` добавляет cookie к любому исходящему ответу, а `without_cookie` позволяет досрочно завершить срок действия cookie.

```rust
use laravel::prelude::*;

pub async fn update_theme() -> Redirect {
    Redirect::back().with_cookie(("theme", "dark"))
}

pub async fn forget_theme() -> Redirect {
    Redirect::back().without_cookie("theme")
}
```

О времени жизни и атрибутах cookie, а также о том, как Laravel их шифрует, читайте в [руководстве по cookie](cookies.md).

<a name="redirects"></a>
## Перенаправления

После сохранения формы или завершения действия обычно не отрисовывают страницу сразу, а перенаправляют пользователя на другую. Чтобы перенаправить пользователя по пути или полному URL (например, на страницу оплаты у платёжного провайдера), верните `Redirect::to`. Чтобы вернуть пользователя на страницу, с которой он пришёл, верните `Redirect::back()`.

```rust
use laravel::prelude::*;

pub async fn dashboard() -> Redirect {
    Redirect::to("/home/dashboard")
}

pub async fn update() -> Redirect {
    // Save the user's settings...

    Redirect::back()
}
```

Если отправленная форма не прошла валидацию, перенаправлять пользователя обратно вручную не нужно. [Валидация](validation.md#validation-responses) сама вернёт его к форме с ошибками валидации и ранее введёнными данными.

<a name="redirecting-to-routes"></a>
### Перенаправление на маршрут

Чтобы перенаправить пользователя на один из маршрутов приложения, передайте [обработчик этого маршрута](routing.md#routes-are-identified-by-their-handlers) в `redirect!` (доступен в [прелюдии](prelude.md)). Параметры маршрута передаются так же, как в [`route!`](urls.md#route-parameters). Если параметров нет, передайте только обработчик. Если есть, передайте позиционные параметры (например, модель) или именованные пары `key = value`. Этот обработчик создаёт пост из данных формы [`NewPost`](#created-and-no-content) и перенаправляет пользователя на страницу нового поста.

```rust
use laravel::model::create;
use laravel::prelude::*;

use crate::models::{Post, User};

pub async fn store(
    Authenticated(user): Authenticated<User>,
    Valid(input): Valid<NewPost>,
) -> laravel::Result<Redirect> {
    let post = create!(Post { user: &user, ..input }).await?;

    Ok(redirect!(posts::show, &post))
}
```

Чтобы добавить к URL перенаправления параметры строки запроса (например, для выбора активной вкладки или фильтра), передайте именованные параметры напрямую или вызовите `with_query` с любым значением, реализующим `Serialize` (например, с парами «ключ — значение» или со структурой). Вызовите `with_fragment`, чтобы браузер прокрутил целевую страницу до нужного раздела, например до комментариев к посту. В примере ниже пользователь будет перенаправлен на `/posts/42?tab=comments#reply`.

```rust
redirect!(posts::show, &post)
    .with_query([("tab", "comments")])
    .with_fragment("reply")
```

Если нужна функция, вызовите `Redirect::route(handler, params)` напрямую вместо макроса.

<a name="redirecting-with-flashed-session-data"></a>
### Перенаправление с временными данными сессии

При перенаправлении на другую страницу часто нужно [временно сохранить данные в сессии](session.md#flash-data), например чтобы показать баннер с подтверждением, что форма сохранена. Чтобы сохранить значение для следующего запроса, вызовите метод `with` у перенаправления.

```rust
use laravel::prelude::*;

pub async fn update() -> Redirect {
    // Update the user's profile...

    Redirect::back().with("status", "Profile updated!")
}
```

Временно сохранённое значение доступно только в следующем запросе. Представление может прочитать его с помощью [`session("status")`](templates.md#session-data). Метод `with` хранит значение в сессии, поэтому работает только на маршрутах группы middleware `web`.

При перенаправлении из обработчика Inertia используйте [`inertia::flash`](inertia.md#flash-data), чтобы целевая страница получила сообщение в своём поле `flash`. Страница Inertia может прочитать значение, сохранённое через `Redirect::with`, только если передать его в составе props, например [добавив значение ключа сессии в общие props](inertia.md#expired-pages).

<a name="redirecting-to-the-intended-page"></a>
### Перенаправление на запрошенную страницу

Когда гость открывает страницу, требующую аутентификации, [`Authenticate`](authentication.md#redirecting-guests) сохраняет её URL в сессии и перенаправляет гостя на страницу входа. После входа `Redirect::intended` перенаправляет пользователя на страницу, которую он изначально запросил. Если в сессии нет сохранённого URL, используется маршрут, который вы передадите этому методу.

```rust
use laravel::prelude::*;

pub async fn store() -> Redirect {
    // Log the user in...

    Redirect::intended(dashboard::show, ())
}
```

<a name="redirect-status-codes"></a>
### Коды состояния при перенаправлении

По умолчанию при перенаправлении возвращается код состояния `302 Found`. Чтобы задать другой код состояния, передайте число или `StatusCode` в метод `status`. Вызовите `permanent` для постоянного перенаправления с кодом `301 Moved Permanently`.

```rust
Redirect::to("/login").status(303);
Redirect::to("/new-home").permanent();
```

Если ваше приложение использует Inertia, Laravel [автоматически меняет код перенаправления с `302` на `303`](inertia.md#redirects) после запросов `PUT`, `PATCH` и `DELETE`. Задавать код вручную не нужно.

<a name="files"></a>
## Файлы

Некоторые файлы не должны быть общедоступными. Например, счета и отчёты должен видеть только их владелец. Проверив, что у пользователя есть доступ, обработчик может вернуть файл с диска в виде `File`.

<a name="file-downloads"></a>
### Скачивание файлов

Чтобы браузер предложил пользователю скачать файл, верните `File::download` с путём к файлу. Браузер сохранит файл под тем же именем, что и на диске, если не указать другое имя методом `name`.

```rust
use laravel::http::File;

pub async fn report() -> File {
    File::download("storage/reports/q3.pdf").name("Q3 Report.pdf")
}
```

<a name="file-responses"></a>
### Отображение файлов в браузере

Чтобы браузер сразу показал файл (например, изображение или PDF) без скачивания, верните `File::new`.

```rust
use laravel::http::File;
use laravel::prelude::*;

pub async fn invoice(Params(id): Params<u64>) -> File {
    File::new(format!("storage/invoices/{id}.pdf"))
}
```

И для `File::download`, и для `File::new` Laravel устанавливает заголовок `Content-Type` по расширению файла и поддерживает условные запросы и запросы диапазонов. Благодаря этому браузеры могут сохранять файл в cache и возобновлять прерванные загрузки. Если файла нет на диске, Laravel возвращает ответ с кодом `404`. Относительные пути отсчитываются от [базового пути](configuration.md#the-base-path) приложения, независимо от рабочего каталога процесса.

> [!WARNING]
> Никогда не формируйте путь для `File` напрямую из недоверенных входных данных пользователя, например из имени файла, взятого из запроса без обработки. Путь с `..` или начальным `/` может позволить пользователю читать произвольные файлы на диске. Используйте типизированный ID, получайте путь из базы данных или отдавайте файлы через [диск файловой системы](filesystem.md).

Если файл хранится без расширения, явно укажите тип содержимого с помощью `content_type`.

```rust
pub async fn avatar(Params(id): Params<u64>) -> File {
    File::new(format!("storage/avatars/{id}")).content_type("image/png")
}
```

Если временный файл на диске создан только для этого ответа (например, при разовом экспорте), вызовите `delete_after_send`. Laravel удалит файл, как только отправит его.

```rust
pub async fn export() -> File {
    File::download("storage/exports/tmp-users.csv")
        .name("users.csv")
        .delete_after_send()
}
```

> [!NOTE]
> Laravel отдаёт статические файлы из каталога `public` без маршрута. Используйте `File` для закрытых файлов: отдавать такой файл или нет, решают ваши маршруты.

<a name="downloads-of-generated-content"></a>
### Скачивание сгенерированных данных

Сгенерированные данные, например результат экспорта в CSV, можно отдать для скачивания без предварительной записи во временный файл на диске. Верните `Download` с именем файла и его содержимым. Laravel определит тип содержимого по имени файла.

```rust
use laravel::http::Download;

use crate::models::User;

pub async fn export() -> laravel::Result<Download> {
    let users = User::all().await?;

    let mut csv = String::from("name,email\n");

    for user in users {
        csv.push_str(&format!("{},{}\n", user.name, user.email));
    }

    Ok(Download::new("users.csv", csv))
}
```

При экспорте большого объёма данных держать весь файл в памяти нецелесообразно. Передайте [поток](#streamed-responses) порций данных в `Download::try_stream`, если при их формировании возможны ошибки (например, при чтении строк через `cursor` модели). Laravel отправляет каждую порцию, как только она готова.

```rust
use laravel::http::Download;
use laravel::stream::StreamExt;

use crate::models::User;

pub async fn export() -> Download {
    let rows = User::query()
        .cursor()
        .map(|row| row.map(|user| format!("{},{}\n", user.name, user.email)));

    Download::try_stream("users.csv", rows)
}
```

Если при чтении из потока ошибки исключены, используйте `Download::stream`.

<a name="streamed-responses"></a>
## Потоковые ответы

На подготовку некоторых ответов нужно время. Например, ответ модели ИИ поступает по одному token, а вывод deploy появляется по мере его выполнения. Потоковый ответ передаёт клиенту каждую порцию данных сразу, не дожидаясь, пока будет готов весь ответ.

Чтобы передавать порции данных из асинхронного замыкания, верните `Streamed::channel`. Замыкание начнёт выполняться, когда обработчик вернёт ответ, и будет отправлять данные порциями через `sender.send`.

```rust
use laravel::http::Streamed;

pub async fn deploy() -> Streamed {
    Streamed::channel(async |sender| {
        for step in ["Building", "Migrating", "Done"] {
            // Run the step...

            sender.send(format!("{step}\n")).await?;
        }

        Ok(())
    })
}
```

При отключении клиента Laravel уничтожает замыкание в текущей точке ожидания `.await`, а `sender.send` возвращает ошибку, о которой Laravel не сообщает. Поэтому `?` корректно завершает выполнение замыкания. Если после отключения клиента нужно выполнить асинхронную очистку, перенесите `sender` в `laravel::task::background` и дождитесь завершения `sender.closed()`. Если замыкание вернёт любую другую ошибку, Laravel [сообщит о ней](errors.md#reporting-errors) и оборвёт отправку ответа. Так клиент сможет определить, что поток прервался.

По умолчанию потоковые ответы используют тип содержимого `text/plain`. Чтобы задать другой тип содержимого, вызовите у ответа метод `content_type`.

```rust
pub async fn answer() -> Streamed {
    Streamed::channel(async |sender| {
        sender.send("# Summary\n\n").await?;
        sender.send("Here is the streamed Markdown reply.").await?;

        Ok(())
    })
    .content_type("text/markdown")
}
```

> [!NOTE]
> Laravel сохраняет сессию после того, как обработчик вернёт ответ, и до отправки тела ответа. Все изменения в [сессии](session.md) вносите в самом обработчике до возврата потокового ответа, за пределами замыкания, которое формирует данные.

Если у вас уже есть `Stream` байтов или строк, в котором исключены ошибки (или вы создаёте такой поток с помощью `stream!`), передайте его напрямую в `Streamed::new`. Модуль `laravel::stream` реэкспортирует средства для работы с потоками, в том числе `StreamExt` с методами вроде `map` и `filter`, а также макросы `stream!` и `try_stream!` для создания асинхронных потоков с помощью `yield`.

На фронтенде потоковый ответ можно читать с помощью hook `useStream` из `@laravel/stream-react` или `@laravel/stream-vue`. Установите пакет для вашего фронтенда.

```shell
npm install @laravel/stream-react
```

Hook `useStream` отправляет запрос `POST`, поэтому зарегистрируйте маршрут вызовом `route.post` в `src/routes/web.rs` (`route.post("/deploy", deploys::deploy)`). Этот hook читает CSRF token из cookie `XSRF-TOKEN`, которое устанавливает группа `web`. После вызова `send` hook автоматически добавляет каждую полученную порцию данных в конец `data`.

```tsx
import { useStream } from "@laravel/stream-react";

export default function Deploy() {
    const { data, isFetching, isStreaming, send } = useStream("/deploy");

    return (
        <div>
            <pre>{data}</pre>
            {isFetching && <p>Connecting...</p>}
            <button onClick={() => send({})} disabled={isStreaming}>
                Deploy
            </button>
        </div>
    );
}
```

<a name="streamed-json-responses"></a>
### Потоковые ответы в JSON

Если нужно вернуть большой список в JSON (например, всех пользователей из базы данных), загрузка всего списка в память может потребовать много времени и ресурсов. Верните `JsonStream`, чтобы сериализовать и отправлять каждый элемент по мере поступления.

Передайте в `JsonStream::try_new` поток, в котором возможны ошибки. Подойдёт, например, `cursor` запроса модели, который читает из базы данных по одной строке. По умолчанию `JsonStream` отправляет элементы в виде массива JSON.

```rust
use laravel::http::JsonStream;

use crate::models::User;

pub async fn users() -> JsonStream {
    JsonStream::try_new(User::query().cursor()) // [{"id":1,...},...]
}
```

Чтобы поместить массив в объект JSON под ключом верхнего уровня, вызовите у потока метод `key`.

```rust
pub async fn users() -> JsonStream {
    JsonStream::try_new(User::query().cursor()).key("users") // {"users":[{"id":1,...},...]}
}
```

Если запрос завершится ошибкой, не успев вернуть все строки, Laravel [сообщит об ошибке](errors.md#reporting-errors) и оборвёт ответ. Клиент получит незавершённый JSON, так что частичный список нельзя будет принять за полный. Если ошибки в потоке исключены, используйте `JsonStream::new`. Чтобы создать собственный поток, в котором возможны ошибки, вместо курсора запроса используйте макрос `try_stream!` из `laravel::stream`. В теле потока он позволяет пробрасывать ошибки через `?` и выдавать элементы через `yield` по мере готовности.

На фронтенде hook `useJsonStream` из `@laravel/stream-react` или `@laravel/stream-vue` читает потоковый ответ и разбирает JSON, когда поток завершается.

```tsx
import { useJsonStream } from "@laravel/stream-react";

type User = {
    id: number;
    name: string;
    email: string;
};

export default function Users() {
    const { data, send } = useJsonStream<{ users: User[] }>("/users");

    return (
        <div>
            <ul>
                {data?.users.map((user) => (
                    <li key={user.id}>{user.name}</li>
                ))}
            </ul>
            <button onClick={() => send({})}>Load Users</button>
        </div>
    );
}
```

<a name="event-streams"></a>
### Потоки событий

Чтобы обновлять страницу по мере того, как что-то происходит на сервере, верните `EventStream` для отправки событий с сервера (`text/event-stream`). Так можно показывать ход выполнения job в реальном времени или новые задачи по мере их добавления в список. Передайте асинхронное замыкание в `EventStream::channel`, вызывайте `sender.send(...)` для каждого события и используйте `?`, чтобы пробрасывать ошибки. Можно отправить текст, `Json`, `Html` или представление. По умолчанию Laravel отправляет каждое такое значение как событие `update`.

```rust
use laravel::http::sse::EventStream;
use laravel::prelude::*;
use laravel::task;
use serde_json::json;

use crate::models::Export;

pub async fn progress(mut export: Export) -> EventStream {
    EventStream::channel(async move |sender| {
        loop {
            sender.send(Json(json!({ "percent": export.percent }))).await?;

            if export.percent >= 100 {
                break;
            }

            task::sleep(1.seconds()).await;

            let Some(updated) = Export::find(export.id).await? else {
                break;
            };

            export = updated;
        }

        Ok(())
    })
}
```

При отключении клиента Laravel уничтожает замыкание в текущей точке ожидания `.await`, а `sender.send` возвращает ошибку, о которой Laravel не сообщает. Поэтому `?` корректно завершает выполнение замыкания. Если после отключения клиента нужно выполнить асинхронную очистку, перенесите `sender` в `laravel::task::background` и дождитесь завершения `sender.closed()`. Если замыкание вернёт любую другую ошибку, Laravel [сообщит о ней](errors.md#reporting-errors) и завершит поток без заключительного события `</stream>`.

Чтобы дать событию своё имя, по которому браузер сможет отдельно его отслеживать, оберните данные события в `Event`.

```rust
use laravel::http::sse::Event;

sender.send(Event::new("export-progress", Json(json!({ "percent": export.percent })))).await?;
```

Если у вас уже есть `Stream`, в котором исключены ошибки (например, поток из [подписки Redis](redis.md#pubsub), преобразованный с помощью `StreamExt::map`), передайте его напрямую в `EventStream::new`.

На фронтенде hook `useEventStream` из `@laravel/stream-react` или `@laravel/stream-vue` слушает события `update` и обновляет `message` при каждом таком событии.

```tsx
import { useEventStream } from "@laravel/stream-react";

export default function Progress() {
    const { message } = useEventStream("/progress");

    return <div>{message}</div>;
}
```

Когда события в потоке заканчиваются, Laravel отправляет заключительное событие `update` с содержимым `</stream>`. Так все hook из `@laravel/stream` узнают, что поток завершился. Если вы сами читаете поток через API браузера `EventSource`, закройте соединение при получении `</stream>`, чтобы браузер не подключился снова автоматически.

```js
const source = new EventSource("/progress");

source.addEventListener("update", (event) => {
    if (event.data === "</stream>") {
        source.close();

        return;
    }

    console.log(event.data);
});
```

Заключительное событие можно настроить с помощью `end_with` или отключить с помощью `without_end_event`.

```rust
EventStream::new(events).end_with(Event::new("done", "complete"));

EventStream::new(events).without_end_event();
```

Пока новые события не поступают, Laravel отправляет комментарий каждые 15 секунд, чтобы прокси не закрыли соединение.

<a name="responses-of-your-own"></a>
## Собственные типы ответов

Если несколько обработчиков приложения возвращают однотипные ответы, их можно обернуть в собственный тип, реализующий `IntoResponse`. Например, API, который ставит фоновые job в queue, может объявить тип `Accepted`. Он сериализует payload в JSON и возвращает ответ с кодом состояния `202 Accepted`.

```rust
use laravel::prelude::*;
use serde::Serialize;

pub struct Accepted<T>(pub T);

impl<T: Serialize> IntoResponse for Accepted<T> {
    fn into_response(self) -> Response {
        (StatusCode::ACCEPTED, Json(self.0)).into_response()
    }
}
```

Теперь обработчики могут возвращать `Accepted(job)` напрямую. Поскольку `Accepted` реализует `IntoResponse`, ему также доступны методы `with_header`, `with_headers`, `with_cookie` и `without_cookie`.

<a name="testing"></a>
## Тестирование

Чтобы протестировать ответы маршрутов, отправляйте запросы через тестовый `Application` и проверяйте полученный ответ цепочкой вызовов assertion. Например, тесты ниже проверяют, что `/feed` возвращает ответ с типом содержимого RSS, а `/dashboard` перенаправляет на `/home/dashboard`.

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_feed_is_rss(app: Application) {
    app.get("/feed")
        .await
        .assert_ok()
        .assert_header("content-type", "application/rss+xml");
}

#[laravel::test]
async fn the_old_dashboard_redirects(app: Application) {
    app.get("/dashboard").await.assert_redirect_to("/home/dashboard");
}
```

О том, как проверять коды состояния, заголовки, cookie, перенаправления и JSON-ответы, читайте в разделе [«Доступные assertion»](testing.md#available-assertions) руководства по тестированию. Как посмотреть страницу, на которую ведёт перенаправление, описано в разделе [«Переход по перенаправлениям»](testing.md#following-redirects).
