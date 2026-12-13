# Авторизация

- [Введение](#introduction)
- [Написание policy](#writing-policies)
    - [Ответы policy](#denying-with-a-message)
    - [Права, которые не привязаны к записи](#abilities-without-a-record)
    - [Гости](#guests)
    - [Полный доступ для администраторов](#before)
    - [Асинхронные проверки](#asynchronous-checks)
- [Проверка прав](#checking-abilities)
    - [Авторизация через Auth или Request](#checking-the-current-user)
    - [Передача дополнительных аргументов](#passing-more-arguments)
    - [Авторизация формы](#authorizing-a-form)
    - [Проверка прав для типов, отличных от пользователя](#checking-types-other-than-users)
- [Передача прав на фронтенд](#sharing-abilities-with-the-frontend)
    - [В представлениях](#sharing-abilities-in-views)
    - [С Inertia](#sharing-abilities-with-inertia)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

[Аутентификация](authentication.md) устанавливает, от имени какого пользователя поступил запрос, а авторизация определяет, какие действия ему разрешены. Например, в приложении для блога любой пользователь может читать опубликованные посты, но редактировать и удалять пост может только его автор.

Laravel группирует правила авторизации в policy. Каждая policy представляет собой структуру. Её методы определяют, какие действия с конкретной моделью или ресурсом разрешены, например `update` или `delete`. При проверке права вы передаёте сам метод policy, поэтому опечатки в именах и несовпадения типов моделей обнаруживаются на этапе компиляции:

```rust
user.authorize(PostPolicy::update, &post).await?;
```

<a name="writing-policies"></a>
## Написание policy

Чтобы определить policy, добавьте атрибут `#[policy]` к блоку `impl`. Обычно её определяют для структуры без полей, имя которой образовано от имени модели. Каждый метод принимает первым аргументом пользователя, затем модель, если она нужна, и возвращает результат проверки: разрешено ли действие.

Допустим, каждая модель `Post` хранит `user_id` автора. Следующая policy разрешает обновлять или удалять пост только его автору. Её можно разместить в `src/policies/post.rs` или прямо рядом с моделью в `src/models/post.rs`:

```rust
use laravel::auth::policy;

use crate::models::{Post, User};

pub struct PostPolicy;

#[policy]
impl PostPolicy {
    pub fn update(user: &User, post: &Post) -> bool {
        user.id == post.user_id
    }

    pub fn delete(user: &User, post: &Post) -> bool {
        user.id == post.user_id
    }
}
```

Если policy определена рядом с моделью в `src/models/post.rs`, реэкспортируйте её из `src/models/mod.rs`:

```rust
// src/models/mod.rs
mod post;
mod user;

pub use post::{Post, PostFactory, PostPolicy};
pub use user::{User, UserFactory};
```

Если вы предпочитаете хранить policy в отдельном каталоге `src/policies`, объявите модуль `policies` в `src/lib.rs`, как описано в разделе [«Добавление собственных модулей»](structure.md#adding-your-own-modules), и реэкспортируйте каждую policy из `src/policies/mod.rs`:

```rust
// src/lib.rs
pub mod policies;

// src/policies/mod.rs
mod post;

pub use post::PostPolicy;
```

Называйте каждый метод по действию, которое он разрешает. Обычно используют имена `view_any`, `view`, `create`, `update`, `delete`, `restore` и `force_delete`, но можно добавить любое право, нужное вашему приложению.

Для атрибута `#[policy]` каждая функция блока — метод проверки права. Поэтому общие helper выносите в отдельный блок `impl` без атрибута `#[policy]`:

```rust
#[policy]
impl PostPolicy {
    pub fn update(user: &User, post: &Post) -> bool {
        Self::owns(user, post)
    }

    pub fn delete(user: &User, post: &Post) -> bool {
        Self::owns(user, post)
    }
}

impl PostPolicy {
    fn owns(user: &User, post: &Post) -> bool {
        user.id == post.user_id
    }
}
```

<a name="denying-with-a-message"></a>
### Ответы policy

Если метод policy возвращает `false`, Laravel отказывает в доступе и отвечает с кодом `403` и сообщением по умолчанию «This action is unauthorized.» Чтобы задать своё сообщение об отказе, возвращайте ответ типа `Access` с помощью `Access::allow()` и `Access::deny(..)`:

```rust
use laravel::auth::{Access, policy};

#[policy]
impl PostPolicy {
    pub fn update(user: &User, post: &Post) -> Access {
        if user.id == post.user_id {
            Access::allow()
        } else {
            Access::deny("You do not own this post.")
        }
    }
}
```

Чтобы пользователи без доступа не могли узнать, существует ли запись (например, приватный проект другой команды), верните `Access::deny_as_not_found()`. Laravel ответит с кодом `404` там, где обычно вернул бы `403`.

```rust
#[policy]
impl ProjectPolicy {
    pub fn view(user: &User, project: &Project) -> Access {
        if user.team_id == project.team_id {
            Access::allow()
        } else {
            Access::deny_as_not_found()
        }
    }
}
```

Если нужен другой код состояния HTTP, вызовите `Access::deny_with_status(..)`. Laravel вернёт этот код и соответствующую ему стандартную фразу:

```rust
Access::deny_with_status(401)
```

<a name="abilities-without-a-record"></a>
### Права, которые не привязаны к записи

Для некоторых действий, например создания поста, записи ещё нет. Соответствующие методы принимают только пользователя. В этом примере создавать посты могут пользователи, которые уже подтвердили адрес электронной почты:

```rust
#[policy]
impl PostPolicy {
    pub fn create(user: &User) -> bool {
        user.email_verified_at.is_some()
    }

    // ...
}
```

Права, которые не относятся к конкретной модели, например право просматривать дашборд администратора, вынесите в отдельную policy. Допустим, в таблице пользователей есть столбец `is_admin`:

```rust
use laravel::auth::policy;

use crate::models::User;

pub struct AdminPolicy;

#[policy]
impl AdminPolicy {
    pub fn view_dashboard(user: &User) -> bool {
        user.is_admin
    }
}
```

<a name="guests"></a>
### Гости

По умолчанию гостю сразу отказывают в доступе, если метод policy принимает `&User`. Сам метод при этом не вызывается. Чтобы явно проверять права гостей, принимайте `Option<&User>`. Для посетителей, которые не прошли аутентификацию, метод получит `None`. Допустим, у постов есть столбец `published`. Тогда опубликованные посты может просматривать кто угодно, а черновики видны только их авторам:

```rust
#[policy]
impl PostPolicy {
    pub fn view(user: Option<&User>, post: &Post) -> bool {
        post.published || user.is_some_and(|user| user.id == post.user_id)
    }

    // ...
}
```

<a name="before"></a>
### Полный доступ для администраторов

Иногда администраторам разрешены все действия, которые охватывает policy. Чтобы не проверять `is_admin` в каждом методе, добавьте метод `before`. Он принимает пользователя и возвращает `Option<bool>`:

```rust
#[policy]
impl PostPolicy {
    fn before(user: &User) -> Option<bool> {
        user.is_admin.then_some(true)
    }

    // ...
}
```

Laravel автоматически вызывает метод `before` перед каждым другим методом policy:

- `Some(true)` сразу разрешает действие. Метод, который проверяет право на это действие, не вызывается.
- `Some(false)` сразу запрещает действие.
- `None` передаёт решение методу, который проверяет нужное право (`update`, `delete` и т. д.).

Поскольку `before` принимает `&User`, для неаутентифицированных гостей он не вызывается. Благодаря этому методы, которые принимают `Option<&User>` и доступны гостям, проверяют их права напрямую.

Если методу `before` нужно знать, какое право проверяется, принимайте имя метода вторым параметром типа `&str`. Так можно, например, разрешить администраторам всё, кроме окончательного удаления постов:

```rust
#[policy]
impl PostPolicy {
    fn before(user: &User, ability: &str) -> Option<bool> {
        if ability == "force_delete" {
            return None;
        }

        user.is_admin.then_some(true)
    }

    // ...
}
```

<a name="asynchronous-checks"></a>
### Асинхронные проверки

Если для проверки прав нужен запрос к базе данных, объявите метод policy как `async` и возвращайте `laravel::Result`. Например, эта policy разрешает автору удалить пост, только пока у поста нет комментариев:

```rust
use laravel::auth::{Access, policy};

use crate::models::{Comment, Post, User};

#[policy]
impl PostPolicy {
    pub async fn delete(user: &User, post: &Post) -> laravel::Result<Access> {
        if user.id != post.user_id {
            return Ok(Access::deny("You do not own this post."));
        }

        if Comment::query().filter(Comment::post_id.eq(post.id)).exists().await? {
            return Ok(Access::deny("You can't delete a post with comments."));
        }

        Ok(Access::allow())
    }

    // ...
}
```

Асинхронный метод policy может вернуть `Err`, например при сбое запроса к базе данных. В этом случае Laravel завершает запрос с ошибкой сервера `500`, а не считает это отказом в доступе.

<a name="checking-abilities"></a>
## Проверка прав

Определив policy, проверяйте права в обработчиках с помощью методов `authorize` или `can` вашего типа пользователя. Первым передайте метод policy, а за ним — дополнительные аргументы, если они есть.

В обработчике получите вошедшего пользователя через `Authenticated<User>`, а нужную модель — через [привязку модели к маршруту](models.md#route-model-binding):

```rust
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;

use crate::models::{Post, User};
use crate::policies::post::PostPolicy;

pub async fn edit(
    user: Authenticated<User>,
    post: Post,
) -> laravel::Result<Page> {
    user.authorize(PostPolicy::update, &post).await?;

    Ok(inertia::render("Posts/Edit", props! { "post" => &post }))
}

pub async fn show(
    user: Authenticated<User>,
    post: Post,
) -> laravel::Result<Page> {
    let can_delete = user.can(PostPolicy::delete, &post).await?;

    Ok(inertia::render("Posts/Show", props! { "post" => &post, "canDelete" => can_delete }))
}
```

При отказе `authorize` возвращает ошибку, поэтому оператор `?` прерывает выполнение обработчика и Laravel возвращает ответ с [заданным кодом состояния и сообщением](#denying-with-a-message). Метод `can` возвращает `bool`, чтобы вы могли сами выбрать, что делать дальше.

Оба метода определены в trait `Authorizable`. Он импортируется из [прелюдии](prelude.md) и автоматически реализуется для каждой модели, реализующей `Authenticatable`.

Если методу проверки права нужен только пользователь, как в `PostPolicy::create`, передайте `()` вторым аргументом.

```rust
pub async fn create(user: Authenticated<User>) -> laravel::Result<Page> {
    user.authorize(PostPolicy::create, ()).await?;

    Ok(inertia::render("Posts/Create", props! {}))
}
```

<a name="checking-the-current-user"></a>
### Авторизация через Auth или Request

Если маршрут доступен и гостям, и вошедшим пользователям, вызывайте `can` или `authorize` у `Auth<User>` или `Request`:

```rust
use laravel::auth::Auth;
use laravel::inertia::Page;
use laravel::prelude::*;

use crate::models::{Post, User};
use crate::policies::post::PostPolicy;

pub async fn show(auth: Auth<User>, post: Post) -> laravel::Result<Page> {
    auth.authorize(PostPolicy::view, &post).await?;

    // ...
}

pub async fn create(request: Request) -> laravel::Result<Page> {
    request.authorize(PostPolicy::create, ()).await?;

    // ...
}
```

Гости получают ответ с кодом `403` от `authorize` и значение `false` от `can`, если метод policy не принимает [`Option<&User>`](#guests).

<a name="passing-more-arguments"></a>
### Передача дополнительных аргументов

Если решение зависит от нескольких моделей, метод policy может принимать после пользователя до трёх дополнительных аргументов. Допустим, автор может перенести пост в категорию `Category`, только если она не заблокирована:

```rust
use laravel::auth::policy;

use crate::models::{Category, Post, User};

#[policy]
impl PostPolicy {
    pub fn move_to(user: &User, post: &Post, category: &Category) -> bool {
        user.id == post.user_id && !category.locked
    }

    // ...
}
```

Если дополнительных аргументов два или три, передавайте их кортежем в том же порядке, что и в методе:

```rust
user.authorize(PostPolicy::move_to, (&post, &category)).await?;
```

<a name="authorizing-a-form"></a>
### Авторизация формы

[Тип формы](validation.md#authorizing-the-request) может автоматически авторизовать входящий запрос с помощью `#[validate(authorize(..))]`. В этом случае обработчику не нужно самому вызывать `authorize`. Если метод policy ожидает модель, например `Post` для маршрута `/posts/{post}`, укажите `route("post")`. По этому параметру маршрута Laravel получит модель и передаст её в policy.

```rust
use laravel::prelude::*;

use crate::models::Post;
use crate::policies::post::PostPolicy;

#[laravel::input]
#[validate(authorize(PostPolicy::update, route("post")))]
pub struct UpdatePost {
    #[validate(required, max_length(255))]
    title: String,
}

pub async fn update(post: Post, Valid(input): Valid<UpdatePost>) -> laravel::Result<Redirect> {
    // Only users who may update the post get here, with a valid title...

    Ok(Redirect::back())
}
```

`Valid<UpdatePost>` проверяет право текущего пользователя через `PostPolicy::update` до валидации входных данных. Если пользователю нельзя обновлять пост, он получит ответ об отказе в доступе вместо ошибок валидации.

Если имя параметра маршрута совпадает с именем модели в формате snake case, вместо `route("post")` можно написать `route`. В этом примере Laravel ищет `{post}`, потому что `PostPolicy::update` ожидает `Post`:

```rust
#[validate(authorize(PostPolicy::update, route))]
```

Если при авторизации учитываются несколько записей, перечислите их в порядке параметров метода. Например, в маршруте `/posts/{post}/categories/{destination}` Laravel сам определит параметр `{post}`, а параметр целевой категории нужно указать явно:

```rust
#[validate(authorize(PostPolicy::move_to, route, route("destination")))]
```

При проверке права без привязки к записи укажите только метод policy, как в `#[validate(authorize(PostPolicy::create))]`.

<a name="checking-types-other-than-users"></a>
### Проверка прав для типов, отличных от пользователя

Policy может определять права и для типа, отличного от пользователя. Например, она может проверять права команды, у которой число проектов ограничено тарифом. Реализуйте `Authorizable` для нужного типа в пустом блоке `impl`. Укажите этот тип в первом параметре методов policy:

```rust
use laravel::auth::{Authorizable, policy};

use crate::models::Team;

impl Authorizable for Team {}

pub struct ProjectPolicy;

#[policy]
impl ProjectPolicy {
    pub fn create(team: &Team) -> bool {
        team.projects_count < team.project_limit
    }
}
```

Затем проверяйте права команды так же, как права пользователя. Например, такую проверку можно добавить в обработчик маршрута `/teams/{team}/projects`.

```rust
pub async fn store(team: Team) -> laravel::Result<Redirect> {
    team.authorize(ProjectPolicy::create, ()).await?;

    // ...
}
```

Первый параметр всех методов одной policy должен иметь один и тот же тип. Чтобы проверять права и пользователей, и команд, напишите отдельную policy для каждого типа.

<a name="sharing-abilities-with-the-frontend"></a>
## Передача прав на фронтенд

Страницам часто нужно знать права пользователя, например чтобы скрыть кнопку **Редактировать** от тех, кто не может редактировать. Проверьте права на сервере и передайте результаты в представления или на страницы Inertia.

<a name="sharing-abilities-in-views"></a>
### В представлениях

Если [представления](views.md) рендерятся на сервере, проверьте права в обработчике и передайте результаты через `data!`:

```rust
use laravel::prelude::*;
use laravel::view::View;

use crate::models::{Post, User};
use crate::policies::post::PostPolicy;

pub async fn show(user: Authenticated<User>, post: Post) -> laravel::Result<View> {
    let can = data! {
        update => user.can(PostPolicy::update, &post).await?,
        delete => user.can(PostPolicy::delete, &post).await?,
    };

    Ok(view("posts.show", data! { post, can }))
}
```

Затем используйте эти логические значения в условиях шаблона:

```html
{% if can.update %}
    <a href="/posts/{{ post.id }}/edit">Edit</a>
{% endif %}
```

Если результаты проверки нужны каждому шаблону, передайте их всем представлениям текущего запроса через [`laravel::view::share`](views.md#sharing-data-with-all-views) в middleware.

<a name="sharing-abilities-with-inertia"></a>
### С Inertia

В [Inertia](inertia.md) передавайте результаты проверки прав как props:

```rust
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;
use serde_json::json;

use crate::models::{Post, User};
use crate::policies::post::PostPolicy;

pub async fn show(
    user: Authenticated<User>,
    post: Post,
) -> laravel::Result<Page> {
    let can = json!({
        "update": user.can(PostPolicy::update, &post).await?,
        "delete": user.can(PostPolicy::delete, &post).await?,
    });

    Ok(inertia::render("Posts/Show", props! { "post" => &post, "can" => can }))
}
```

Результаты проверок, которые нужны каждой странице, возвращайте из метода [`share`](inertia.md#shared-data) вашего middleware для Inertia в `src/http/middleware`. В этом примере метод возвращает результат проверки права на создание постов.

```rust
use laravel::http::Request;
use laravel::inertia::{self, Props, props};
use serde_json::json;

use crate::models::User;
use crate::policies::post::PostPolicy;

impl inertia::Middleware for HandleInertiaRequests {
    async fn share(&self, request: &Request) -> laravel::Result<Props> {
        let user: Option<User> = request.user().await?;

        Ok(props! {
            auth => json!({
                "user": user,
                "permissions": {
                    "post": { "create": request.can(PostPolicy::create, ()).await? },
                },
            }),
        })
    }
}
```

Скрытая кнопка не защищает endpoint, поэтому обработчик действия всё равно должен вызывать `authorize`.

<a name="testing"></a>
## Тестирование

Чтобы проверить авторизацию в обработчике, отправьте запросы от имени разных пользователей с помощью [`acting_as`](authentication.md#testing) и проверьте каждый ответ:

```rust
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn only_the_author_may_update_a_post(app: Application) -> laravel::Result<()> {
    let author = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    let other = create!(User {
        name: "Abigail",
        email: "abigail@laravel.com",
        password: "password",
    })
    .await?;

    let post = create!(Post { user_id: author.id, title: "Hello", published: true }).await?;

    app.put(format!("/posts/{}", post.id))
        .acting_as(&other)
        .json(json!({ "title": "Goodbye" }))
        .await
        .assert_forbidden()
        .assert_json_path("message", "You do not own this post.");

    app.put(format!("/posts/{}", post.id))
        .acting_as(&author)
        .json(json!({ "title": "Goodbye" }))
        .await
        .assert_redirect();

    Ok(())
}
```

Метод policy — обычная функция, поэтому в модульном тесте его можно вызвать и напрямую, передав созданные в тесте записи, например `PostPolicy::update(&user, &post)`. При прямом вызове также выполняется `before`.
