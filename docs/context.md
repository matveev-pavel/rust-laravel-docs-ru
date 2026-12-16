# Контекст

- [Введение](#introduction)
- [Добавление значений в контекст](#adding-to-the-context)
    - [Скрытые значения](#hidden-values)
- [Мемоизация с once](#memoizing-with-once)
    - [Значения по ключу](#keyed-values)
    - [Замыкания с once](#once-closures)
- [Callback при завершении](#finish-callbacks)
- [Запущенные задачи](#spawned-tasks)

<a name="introduction"></a>
## Введение

Приложение обрабатывает каждый запрос и выполняет каждую консольную команду в отдельном контексте. Контекст — это [локальное для задачи значение Tokio](https://docs.rs/tokio/latest/tokio/macro.task_local.html), которое хранит само приложение и значения, относящиеся к этому запросу или команде.

Функции, которую вызывают глубоко внутри приложения, часто требуется значение из конфигурации, URL маршрута или сервис. Чтобы не передавать приложение каждой функции, которой оно может понадобиться, из любой функции можно вызвать такие helper, как `laravel::config`, `laravel::url::route` и `laravel::resolve`. Они берут нужные данные из контекста.

Например, любая функция приложения может сформировать URL профиля пользователя, не принимая приложение в качестве аргумента.

```rust
use crate::http::handlers::users;
use crate::models::User;

pub fn profile_url(user: &User) -> laravel::Result<String> {
    laravel::url::route(users::show, user.id)
}
```

Для каждого job в queue, каждого [listener в queue](events.md#queued-listeners) и каждой задачи по расписанию тоже создаётся свой контекст. То же касается [тестов](testing.md#unit-and-application-tests), если они принимают аргумент `Application`.

<a name="adding-to-the-context"></a>
## Добавление значений в контекст

При чтении log часто нужно понять, к какому tenant или пользователю относится строка. Эти значения можно добавить в контекст. Они попадут в каждую строку log, записанную в этом контексте, и вы сможете найти все строки, записанные при обработке запроса конкретного tenant. Такие значения удобно добавлять в [middleware](middleware.md).

```rust
use laravel::http::{Next, middleware};
use laravel::prelude::*;

#[middleware]
pub async fn identify_tenant(request: Request, next: Next) -> Response {
    // `acme.example.com` is the `acme` tenant...
    let tenant = request.host().split('.').next().unwrap_or_default().to_owned();

    laravel::context::add("tenant", tenant);

    next.run(request).await
}
```

Если добавить ключ повторно, его значение заменится. Любой код, который выполнится позже при обработке этого запроса, может прочитать значение с помощью `get`. Если у ключа нет значения, этот вызов вернёт `None`.

```rust
use laravel::context;

let tenant: Option<String> = context::get("tenant");
```

Проверить наличие ключа можно с помощью `context::has("tenant")`, а удалить его — с помощью `context::forget("tenant")`.

Когда обработка запроса заканчивается, Laravel удаляет значения, которые вы добавили в его контекст. [Job в queue](queues.md) при запуске получает значения из контекста кода, который отправил его в queue, поэтому в строках log этого job указан тот же tenant, что и у запроса. Если job завершится ошибкой, Laravel сообщит о ней и укажет как эти значения, так и те, которые добавил сам job. Как эти значения выглядят в файлах log в виде обычного текста и в JSON, показано в разделе [о добавлении контекста](logging.md#adding-context) руководства по logging.

<a name="hidden-values"></a>
### Скрытые значения

Если значение нужно только вашему коду, добавьте его через `add_hidden`. Тогда оно не попадёт в log. Прочитать значение можно через `get_hidden`, а удалить — через `forget_hidden`.

```rust
use laravel::context;

context::add_hidden("plan", "pro");

let plan: Option<String> = context::get_hidden("plan");
```

<a name="memoizing-with-once"></a>
## Мемоизация с once

Иногда при обработке запроса одно и то же значение нужно в нескольких местах. Например, число записей может выводиться и в обработчике, и через общие props Inertia. Чтобы не запрашивать его дважды, пометьте асинхронную функцию атрибутом `#[laravel::once]`. Тело функции выполнится один раз за запрос, а последующие вызовы получат клон первого результата. Такие функции можно разместить в любом модуле, например рядом с моделями в `src/models/mod.rs`.

```rust
use crate::models::User;

#[laravel::once]
pub async fn user_count() -> laravel::Result<u64> {
    User::query().count().await
}
```

Тело функции выполняется один раз, даже если её одновременно вызывают из нескольких мест. Результат сохраняется только на время текущего запроса, поэтому при следующем запросе тело выполнится снова. `once` запоминает ошибку так же, как любой другой результат. Поэтому запрос к базе данных, завершившийся ошибкой, не повторится до следующего запроса к приложению.

При каждом вызове результат клонируется, поэтому значение должно реализовывать `Clone`. Если значение не реализует этот trait или занимает много места (например, это отчёт на основе тысяч строк), верните его в `Arc`. Тогда все вызовы получат доступ к одному и тому же значению, а при клонировании `Arc` копируется только указатель.

```rust
use std::sync::Arc;

use crate::reports::SalesReport;

#[laravel::once]
pub async fn sales_report() -> laravel::Result<Arc<SalesReport>> {
    Ok(Arc::new(SalesReport::build().await?))
}
```

<a name="keyed-values"></a>
### Значения по ключу

Если функция принимает аргументы, `once` запоминает отдельный результат для каждого набора аргументов. Два вызова `find_user(1)` при обработке одного запроса обратятся к базе данных только один раз, а `find_user(2)` выполнит отдельный запрос к базе данных и сохранит свой результат.

```rust
use crate::models::User;

#[laravel::once]
pub async fn find_user(id: i64) -> laravel::Result<Option<User>> {
    User::find(id).await
}
```

Аргументами должны быть незаимствованные значения, реализующие `Hash`, такие как идентификатор типа `i64` или строка типа `String`. Например, передавайте `user.id`, а не `User` целиком, и `slug.to_owned()`, а не `&str`.

<a name="once-closures"></a>
### Замыкания с once

Чтобы мемоизировать значение прямо в теле функции, вызовите `laravel::once` с замыканием или передайте в `laravel::once_for` ключ и замыкание, которое его принимает.

```rust
use crate::models::User;

pub async fn find_user(id: i64) -> laravel::Result<Option<User>> {
    laravel::once_for(id, async |id| User::find(id).await).await
}
```

Замыкание не может захватывать переменные, поэтому передайте в ключе всё, от чего зависит вычисляемое значение.

<a name="finish-callbacks"></a>
## Callback при завершении

Иногда по завершении запроса, команды или job в queue нужно провести асинхронную очистку или выполнить накопленные в буфере операции. Например, при импорте файла может создаваться временный каталог, который нужно удалить, даже если импорт прервётся из-за ошибки. Зарегистрируйте callback через `context::on_finish`:

```rust
use std::path::PathBuf;

use laravel::context;

pub async fn import_contacts(working_dir: PathBuf) -> laravel::Result<()> {
    context::on_finish(async move || {
        tokio::fs::remove_dir_all(&working_dir).await?;

        Ok(())
    });

    // Read and import the contacts...

    Ok(())
}
```

Laravel выполняет все callback в порядке регистрации в том же контексте, даже если обработчик вернул ошибку. Если callback завершается ошибкой или в нём возникает паника, Laravel сообщает об этом и выполняет остальные callback. Ответ и код завершения при этом не меняются.

При обработке HTTP-запроса callback выполняются до отправки ответа. Если callback не должен задерживать ответ, запустите вместо него [фоновую задачу](tasks.md#managed-background-work).

<a name="deduplicating-callbacks"></a>
#### Дедупликация callback

Если один и тот же код выполняется несколько раз в рамках одного запроса или job (например, listener модели накапливает операции записи в буфере во время массового импорта), передайте ключ в `context::on_finish_for`. Тогда Laravel сохранит только один ожидающий выполнения callback для этого ключа:

```rust
use laravel::context;

context::on_finish_for("bulk-ops", async || {
    // Flush buffered changes...

    Ok(())
});
```

Повторный вызов `on_finish_for` с тем же ключом заменяет ранее зарегистрированный callback, который ещё не выполнился. Его место в порядке выполнения сохраняется.

<a name="spawned-tasks"></a>
## Запущенные задачи

Задача, запущенная через `tokio::spawn`, начинает выполняться без контекста, потому что локальные значения одной задачи не передаются в новую. При вызове helper в такой задаче возникает паника, а в сообщении указывается имя этого helper.

```text
`laravel::url::to()` can only be used inside the application: while it handles a request or runs a command, in `Application::scope`, or in a task spawned with `laravel::task::spawn`
```

Вместо него используйте [`laravel::task::spawn`](tasks.md#spawned-tasks). Эта функция передаёт новой задаче текущий контекст и span трассировки.

```rust
use laravel::task;

let handle = task::spawn(async { laravel::url::to("/users") });

let url = handle.await?;
```

Задача использует тот же контекст, поэтому `once` по-прежнему вычисляет каждое значение только один раз, а в строки log этой задачи попадают значения, которые вы [добавили](#adding-to-the-context). Если вам нужно выполнять больше работы одновременно, в [руководстве по конкурентности и задачам](tasks.md) показано, как запустить несколько операций сразу и как выполнять работу в фоне, чтобы пользователь не ждал.
