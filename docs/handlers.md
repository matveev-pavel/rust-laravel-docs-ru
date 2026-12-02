# Обработчики

- [Введение](#introduction)
- [Написание обработчиков](#writing-handlers)
    - [Простые обработчики](#basic-handlers)
    - [Обработчики и маршруты](#handlers-and-routes)
- [Аргументы обработчика](#handler-arguments)
    - [Если функция не может обрабатывать запросы](#when-a-function-cant-handle-requests)

<a name="introduction"></a>
## Введение

Обработку запросов можно вынести из замыканий в файлах маршрутов в отдельные обработчики. Обработчик — это асинхронная функция, которая обрабатывает запрос. Связанные обработчики объединяют в модуль. Например, в модуле `posts` могут быть обработчики, которые выводят список постов блога, показывают отдельный пост и создают новый. Такие модули хранятся в каталоге приложения `src/http/handlers`.

<a name="writing-handlers"></a>
## Написание обработчиков

<a name="basic-handlers"></a>
### Простые обработчики

Обработчик получает всё необходимое через аргументы и возвращает [ответ](responses.md). Возьмём для примера модуль `posts` в файле `src/http/handlers/posts.rs`. Обработчик `index` выводит список всех постов, `show` показывает отдельный пост, а `store` создаёт пост по данным отправленной формы:

```rust
use laravel::inertia::{self, Page, props};
use laravel::model::create;
use laravel::prelude::*;

use crate::models::Post;

#[laravel::input(fills = Post)]
#[validate(authenticated)]
pub struct NewPost {
    #[validate(required, max_length(255))]
    pub title: String,
    #[validate(required)]
    pub body: String,
}

pub async fn index() -> laravel::Result<Page> {
    let posts = Post::all().await?;

    Ok(inertia::render("Posts/Index", props! { posts }))
}

pub async fn show(post: Post) -> Page {
    inertia::render("Posts/Show", props! { post })
}

pub async fn store(Valid(input): Valid<NewPost>) -> laravel::Result<Redirect> {
    let post = create!(Post { ..input }).await?;

    Ok(redirect!(show, &post))
}
```

Каждый обработчик принимает только те аргументы, которые ему нужны. Laravel передаёт их при поступлении запроса:

- `show` получает [пост, указанный в URI маршрута](models.md#route-model-binding), например пост с ID 42 для `/posts/42`. Если поста с таким ID нет, Laravel возвращает страницу ошибки `404` и не вызывает `show`.
- `store` получает входные данные формы после [валидации](validation.md). Если данные не прошли валидацию, Laravel возвращает пользователя к форме и передаёт ей ошибки. В противном случае `store` создаёт пост и перенаправляет пользователя на страницу нового поста.

Каждый обработчик возвращает `laravel::Result`, поэтому может пробросить любую ошибку через `?`. Если обработчик возвращает ошибку, Laravel [формирует](errors.md) из неё ответ, например страницу ошибки.

Написав модуль, объявите его в `src/http/handlers/mod.rs`, чтобы его обработчики можно было использовать в файлах маршрутов:

```rust
pub mod posts;
```

<a name="handlers-and-routes"></a>
### Обработчики и маршруты

Написав обработчик, свяжите его с маршрутом в файле маршрутов, например в `src/routes/web.rs`. Когда запрос соответствует URI маршрута, Laravel формирует из запроса аргументы обработчика и вызывает его:

```rust
use laravel::prelude::*;

use crate::http::handlers::posts;

pub fn routes(route: &mut Router) {
    route.get("/posts", posts::index);
    route.get("/posts/{post}", posts::show);
    route.post("/posts", posts::store);
}
```

Каждый маршрут определяется своим обработчиком, поэтому при генерации ссылки на маршрут укажите имя обработчика. Например, `route!(posts::show, &post)?` возвращает URL поста, такой как `http://example.com/posts/42`. Подробнее см. раздел [о ссылках на маршруты](routing.md#routes-are-identified-by-their-handlers) в руководстве по маршрутизации.

Некоторые обработчики должны быть доступны только определённым пользователям. Например, к обработчику создания постов следует допускать только вошедших пользователей. Чтобы проверить запрос до вызова обработчика, назначьте его маршруту [middleware](middleware.md). Например, `Authenticate` перенаправляет гостей на страницу входа:

```rust
use laravel::auth::Authenticate;

route.post("/posts", posts::store).middleware(Authenticate);
```

Во многих модулях используется один и тот же набор обработчиков: `index`, `create`, `store`, `show`, `edit`, `update` и `destroy`. Они выводят список моделей, создают, показывают, изменяют и удаляют модели. Вместо того чтобы регистрировать маршрут для каждого из них, можно зарегистрировать их все сразу с помощью `resource!(posts)`. Подробнее см. раздел о [ресурсных маршрутах](routing.md#resource-routes) в руководстве по маршрутизации.

<a name="handler-arguments"></a>
## Аргументы обработчика

Обработчик может принимать сколько угодно аргументов. Каждый аргумент — это extractor: тип, который Laravel формирует из запроса перед вызовом обработчика. Если Laravel не удаётся сформировать аргумент, он отвечает на запрос без вызова обработчика. Например, если поста нет, Laravel возвращает ответ с кодом `404`, а если входные данные не прошли валидацию, перенаправляет пользователя обратно к форме.

Обработчики чаще всего принимают следующие аргументы:

| Аргумент | Что это |
| --- | --- |
| Модель, например `Post` | Модель, которую Laravel находит по одноимённому [параметру маршрута](models.md#route-model-binding). |
| `Authenticated<User>` | [Вошедший пользователь](authentication.md#retrieving-the-logged-in-user). Этот extractor перенаправляет гостей на страницу входа. |
| `Auth<User>` | Состояние [аутентификации](authentication.md). Используется для входа и выхода пользователей, а также на страницах, доступных и гостям. |
| `Valid<T>` | Входные данные запроса, которые прошли [валидацию](validation.md) и представлены значением типа `T`. |
| `Query<T>` | Данные из [строки запроса](requests.md#query-string-input), которые Laravel разбирает и помещает в структуру `T` с атрибутом `#[laravel::query]`. |
| `Request` | [Запрос](requests.md) с входными данными. Его [сессия](session.md) доступна через `request.session()`, а вошедший пользователь — через `request.user()`. |
| `Session` | [Сессия](session.md) запроса на маршрутах группы `web`. |
| `Params<T>` | [Параметры маршрута](routing.md#route-parameters). |
| `Inject<T>` | [Сервис](container.md) из контейнера. |
| `Section<T>` | Одна из ваших собственных [секций конфигурации](configuration.md#your-own-config-sections). |
| `Inertia` | Состояние [Inertia](inertia.md) для текущего запроса. Позволяет задавать параметры страницы, недоступные через `inertia::render`. |

`Valid<T>` и `Request` читают тело запроса, а прочитать его можно только один раз. Поэтому обработчик может принимать лишь один из этих двух аргументов, и этот аргумент должен быть последним. Например, этот обработчик обновляет профиль вошедшего пользователя. Первым аргументом он принимает пользователя, последним — данные формы, прошедшие валидацию:

```rust
use laravel::model::update;
use laravel::prelude::*;

use crate::models::User;

#[laravel::input(fills = User)]
#[validate(authenticated)]
pub struct EditProfile {
    #[validate(required, max_length(255))]
    pub name: String,
}

pub async fn update(
    Authenticated(mut user): Authenticated<User>,
    Valid(input): Valid<EditProfile>,
) -> laravel::Result<Redirect> {
    update!(user { ..input }).await?;

    Ok(Redirect::back())
}
```

Обработчик также может принимать любой extractor из Axum. Однако лучше использовать `Query<T>` и `Valid<T>` из Laravel вместо extractor `Query` и `Form` из Axum. Если входные данные некорректны, `Query` и `Form` из Axum возвращают ответ в виде обычного текста в обход [обработки ошибок](errors.md) приложения, поэтому пользователь не видит ошибок валидации. С `Query<T>`, `Valid<T>` и `Request::parse` из Laravel форма получает ошибки после перенаправления, JSON-клиенты получают структурированные ошибки в формате JSON, а при разборе строки запроса в структуру некорректные значения необязательных фильтров аккуратно отбрасываются.

<a name="when-a-function-cant-handle-requests"></a>
### Если функция не может обрабатывать запросы

Если обработчик маршрута принимает аргумент, который Laravel не может сформировать, или аргументы идут в неправильном порядке, маршрут не компилируется. Компилятор выдаёт ошибку «this function can't handle requests». Обычно это происходит, когда после аргумента, который читает тело запроса, например `Request`, стоит ещё один аргумент. Сообщение об ошибке не уточняет, какой аргумент вызвал проблему. Чтобы выяснить это, добавьте к обработчику атрибут `#[debug_handler]`:

```rust
use laravel::prelude::*;
use laravel::routing::debug_handler;

#[debug_handler]
pub async fn update(request: Request, session: Session) -> Redirect {
    // Save the form, then redirect...
    todo!()
}
```

С атрибутом `#[debug_handler]` компилятор укажет на `Request` и сообщит, что этот аргумент должен быть последним. Чтобы исправить обработчик, переставьте `request` после `session`. Атрибут `#[debug_handler]` можно оставить: он добавляет проверки только на этапе компиляции.
