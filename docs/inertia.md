# Inertia

- [Введение](#introduction)
- [Middleware Inertia](#the-inertia-middleware)
- [Корневое представление](#the-root-view)
    - [Другое корневое представление](#using-another-root-view)
- [Рендеринг страниц](#rendering-pages)
    - [Props](#props)
    - [Отложенные props](#deferred-props)
    - [Загрузка при появлении в области просмотра](#load-when-visible)
    - [Ленивые и другие props](#lazy-deferred-and-other-props)
- [Общие данные](#shared-data)
- [Ссылки и предварительная загрузка](#links-and-prefetching)
    - [Предварительная загрузка](#prefetching)
- [Формы](#forms)
    - [Ошибки валидации](#validation-errors)
    - [Флеш-данные](#flash-data)
    - [Перенаправления](#redirects)
- [Периодический опрос](#polling)
- [Props с автообновлением](#live-props)
    - [Настройка клиента](#set-up-the-client)
    - [Подписка на один канал](#listen-on-one-channel)
    - [Ограничение частоты обновлений](#throttle-refreshes)
    - [Отправка новых значений через broadcasting](#broadcast-new-values)
- [Страницы ошибок](#error-pages)
    - [Рендеринг отдельной страницы для ошибки](#rendering-an-error-as-a-page)
    - [Страницы с истёкшим сроком действия](#expired-pages)
- [Шифрование истории](#history-encryption)
- [Версионирование ассетов](#asset-versioning)
- [Серверный рендеринг](#server-side-rendering)
- [Просмотр запросов в DevTools](#inspecting-requests-with-devtools)
- [Тестирование страниц](#testing-pages)
    - [Область действия assertion](#scoping-assertions)
    - [Тестирование частичной перезагрузки](#testing-partial-reloads)

<a name="introduction"></a>
## Введение

При разработке одностраничного приложения обычно приходится поддерживать два отдельных приложения: JSON API на сервере и фронтенд, который отвечает за маршрутизацию и загрузку данных. С [Inertia](https://laravel.com/inertia) можно обойтись без API. Вы определяете маршруты и обработчики так же, как для представлений, которые рендерятся на сервере. Каждый обработчик рендерит компонент страницы на React, Vue или Svelte и передаёт ему нужные props.

Например, обработчик в `src/http/handlers/posts.rs` загружает пост и передаёт его компоненту `Posts/Show`:

```rust
use laravel::inertia::{self, Page, props};

use crate::models::Post;

pub async fn show(post: Post) -> Page {
    inertia::render("Posts/Show", props! { post })
}
```

Компонент React в `resources/js/pages/Posts/Show.tsx` получает `post` напрямую в составе props:

```tsx
type Post = {
    id: number;
    title: string;
    body: string;
};

export default function Show({ post }: { post: Post }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>
        </article>
    );
}
```

Поддержка Inertia встроена в Laravel через Cargo feature `inertia`, которая включена по умолчанию. В новых приложениях Laravel уже настроены React, TypeScript, Tailwind и Vite Plus и зарегистрирован middleware Inertia, поэтому можно сразу [рендерить страницы](#rendering-pages).

> [!NOTE]
> В этом руководстве описано, как Inertia работает с Laravel и как пользоваться основными возможностями Inertia. Подробнее о возможностях на стороне клиента, таких как макеты, которые сохраняются при переходах, программные переходы, управление прокруткой и адаптеры для Vue и Svelte, читайте в [документации Inertia](https://laravel.com/inertia/docs).

<a name="the-inertia-middleware"></a>
## Middleware Inertia

Inertia настраивается в middleware приложения `HandleInertiaRequests` в каталоге `src/http/middleware`. Он реализует trait `inertia::Middleware`. У всех методов этого trait есть реализации по умолчанию, поэтому переопределяйте только те методы, поведение которых нужно изменить. По умолчанию в новых приложениях на каждую страницу передаётся имя приложения, а для ошибок используется компонент страницы `Error`:

```rust
use laravel::inertia::{self, Props, props};
use laravel::prelude::*;

pub struct HandleInertiaRequests;

impl inertia::Middleware for HandleInertiaRequests {
    async fn share(&self, _request: &Request) -> laravel::Result<Props> {
        Ok(props! {
            name => laravel::config().app.name.clone(),
        })
    }

    fn error_page(&self) -> Option<&str> {
        Some("Error")
    }
}
```

Другие методы этого trait позволяют задать [корневое представление](#using-another-root-view) и [версию ассетов](#asset-versioning), а через `configure` можно изменить такие настройки, как [шифрование истории](#history-encryption).

В новых приложениях `HandleInertiaRequests` регистрируется в [группе middleware](middleware.md#middleware-groups) `web` в файле `src/app.rs`:

```rust
.with_middleware(|middleware, _| {
    middleware.web(|web| {
        web.append(inertia::middleware(HandleInertiaRequests));
    });
})
```

Inertia работает только на маршрутах, где выполняется `HandleInertiaRequests`. Если вызвать `inertia::render` на маршруте вне группы `web` (например, на маршруте `api`), сервер вернёт ошибку.

<a name="the-root-view"></a>
## Корневое представление

При первом открытии приложения браузер получает полный HTML-документ — корневое представление. Оно запускает фронтенд и монтирует страницу. При последующих переходах загружаются только JSON-данные следующей страницы. По умолчанию корневое представление находится в `resources/views/app.html`:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        {{ vite_react_refresh() }}
        {{ vite("resources/js/app.tsx", "resources/js/pages/" ~ page.component ~ ".tsx") }}
        {{ inertia_head }}
    </head>
    <body>
        {{ inertia }}
    </body>
</html>
```

| В корневом представлении | Что выводит |
| --- | --- |
| `{{ inertia }}` | Корневой элемент, в который Inertia монтирует страницу. |
| `{{ inertia_head }}` | [Метаданные страницы](head.md#in-inertia-pages). |
| `{{ page }}` | Объект страницы с полями `component`, `props`, `url` и `version`. |
| `{{ vite(...) }}` | Теги для подключения ассетов точек входа Vite. |
| `{{ vite_react_refresh() }}` | React Fast Refresh, пока запущен сервер разработки Vite. |

Корневое представление — обычное [представление](views.md). Ему доступны [данные, общие для всех представлений](views.md#sharing-data-with-all-views), и оно может наследовать макет. Чтобы в одном ответе передать данные только корневому представлению, минуя props Inertia, вызовите `with_view_data` в цепочке после `render`:

```rust
inertia::render("Dashboard", ()).with_view_data("theme", "dark")
```

Вне [режима отладки](configuration.md#debug-mode) Laravel сохраняет в памяти корневое представление и манифест Vite при запуске, поэтому после пересборки ассетов фронтенда перезапустите приложение.

<a name="using-another-root-view"></a>
### Другое корневое представление

Чтобы использовать другой шаблон для корневого представления, переопределите `root_view` в `HandleInertiaRequests` и передайте имя представления в `page.view`:

```rust
use laravel::inertia::{self, RootPage};
use laravel::view::Html;

impl inertia::Middleware for HandleInertiaRequests {
    fn root_view(&self, page: &RootPage<'_>) -> laravel::Result<Html> {
        page.view("layouts.inertia").render()
    }
}
```

<a name="rendering-pages"></a>
## Рендеринг страниц

Чтобы отрендерить страницу Inertia из обработчика, вызовите `inertia::render` с именем компонента страницы и его props:

```rust
use laravel::inertia::{self, Page, props};

use crate::models::User;

pub async fn show(user: User) -> Page {
    inertia::render("Users/Show", props! { user })
}
```

Компоненты страниц находятся в `resources/js/pages`, поэтому имя `"Users/Show"` соответствует компоненту из файла `resources/js/pages/Users/Show.tsx`.

Если странице достаточно [общих данных](#shared-data), передайте `()` вторым аргументом, как в `inertia::render("Dashboard", ())`. Если странице вообще не нужен обработчик, зарегистрируйте её напрямую через [`route.inertia("/about", "About")`](routing.md#view-and-inertia-routes).

<a name="props"></a>
### Props

Собирайте props с помощью макроса `props!`. Он работает так же, как `data!` для представлений: принимает имена локальных переменных и пары `name => value`. Если ключ недопустим как идентификатор Rust, заключите его в кавычки. Это относится, например, к путям с точками к вложенным props:

```rust
inertia::render(
    "Users/Show",
    props! { user, can_edit => true, "auth.permissions" => ["edit"] },
)
```

Регистр букв в ключах сохраняется: `can_edit` останется `can_edit`. Если фронтенд ожидает camelCase, напишите `canEdit => can_edit`. Если указать только имя переменной, макрос заимствует её, и она останется доступна после вызова. В паре `name => value` макрос забирает значение во владение, если не передать `&value`.

Внутри `props!` можно добавлять props по условию с помощью блоков `if`, `else if`, `else` и `if let`:

```rust
inertia::render("Users/Show", props! {
    user,
    if user.is_admin {
        can_edit => true,
    }
    if let Some(team) = &user.team {
        team,
    }
})
```

Если условие блока `if` ложно, поле из этого блока вообще не попадает в props ответа, а не отправляется как `null` (в отличие от значения `Option::None`). Если одна ветвь условного выражения возвращает результат вызова helper для props, например `inertia::once`, а в другой нужно вернуть `null`, вызовите `inertia::null()`, чтобы обе ветви возвращали один и тот же тип `Prop`:

```rust
inertia::render("Users/Show", props! {
    user => if let Some(user) = user {
        inertia::once(async move || user)
    } else {
        inertia::null()
    },
})
```

Если вам удобнее использовать типизированные структуры, вместо `props!` можно передать в `inertia::render` любую структуру, реализующую `Serialize`:

```rust
#[derive(Serialize)]
struct ShowProps {
    user: User,
    can_edit: bool,
}

inertia::render("Users/Show", ShowProps { user, can_edit: true })
```

Все props отправляются в браузер и видны любому, кто изучает содержимое страницы. Передавайте только то, что нужно странице, и помечайте закрытые поля модели атрибутом `#[serde(skip)]`. Типы `PasswordHash` и `RememberToken` не реализуют `Serialize`, поэтому случайно раскрыть их через props невозможно.

<a name="deferred-props"></a>
### Отложенные props

Если получение данных для страницы требует времени, как в случае с постами пользователя или аналитикой дашборда, оберните их в `inertia::defer`, чтобы не задерживать первый рендеринг страницы. Inertia не включает такие props в первый ответ и запрашивает их автоматически в фоне сразу после монтирования страницы:

```rust
use laravel::inertia::{self, Page, props};

use crate::models::{Post, User};

pub async fn show(user: User) -> Page {
    let user_id = user.id;

    inertia::render("Users/Show", props! {
        user,
        posts => inertia::defer(async move || {
            Post::query().filter(Post::user_id.eq(user_id)).get().await
        }),
    })
}
```

Все callback для props выполняются после того, как обработчик вернёт результат, поэтому они не могут заимствовать его локальные переменные. Передавайте значения во владение callback через `async move`, а всё, что ещё нужно обработчику, скопируйте или клонируйте, как `user_id` в примере выше.

На фронтенде оберните отложенное содержимое в компонент Inertia `<Deferred>` и передайте элемент `fallback`, который будет виден, пока загружается нужное поле из props:

```tsx
import { Deferred } from "@inertiajs/react";

type User = { id: number; name: string };
type Post = { id: number; title: string };

export default function Show({ user, posts }: { user: User; posts?: Post[] }) {
    return (
        <div>
            <h1>{user.name}</h1>

            <Deferred data="posts" fallback={<div>Loading posts...</div>}>
                <ul>
                    {posts?.map((post) => (
                        <li key={post.id}>{post.title}</li>
                    ))}
                </ul>
            </Deferred>
        </div>
    );
}
```

По умолчанию все отложенные props страницы загружаются одним дополнительным запросом. Чтобы получить props, которые загружаются дольше, отдельным параллельным запросом, объедините их в именованную группу с помощью `.group(...)`. Можно также добавить в цепочку `.rescue()`, чтобы ошибка при загрузке одного поля из props не помешала получить остальные из того же запроса:

```rust
posts => inertia::defer(async move || {
    Post::query().filter(Post::user_id.eq(user_id)).get().await
})
.group("posts")
.rescue(),
```

<a name="load-when-visible"></a>
### Загрузка при появлении в области просмотра

Некоторые разделы ниже на странице (например, комментарии или похожие материалы) достаточно загружать, когда пользователь прокрутит страницу до них. Для этого используйте `inertia::optional` на сервере и компонент Inertia `<WhenVisible>` на фронтенде:

```rust
use laravel::inertia::{self, Page, props};

use crate::models::{Comment, Post};

pub async fn show(post: Post) -> Page {
    let post_id = post.id;

    inertia::render("Posts/Show", props! {
        post,
        comments => inertia::optional(async move || {
            Comment::query().filter(Comment::post_id.eq(post_id)).get().await
        }),
    })
}
```

На фронтенде `<WhenVisible>` следит за элементом с помощью `IntersectionObserver` и автоматически запрашивает поле `comments` из props, как только элемент появляется в области просмотра:

```tsx
import { WhenVisible } from "@inertiajs/react";

export default function Show({ post, comments }: { post: Post; comments?: Comment[] }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>

            <WhenVisible data="comments" fallback={<div>Loading comments...</div>}>
                <ul>
                    {comments?.map((comment) => (
                        <li key={comment.id}>{comment.body}</li>
                    ))}
                </ul>
            </WhenVisible>
        </article>
    );
}
```

Чтобы данные начали загружаться ещё до того, как пользователь прокрутит страницу до элемента, передайте в props `buffer` с расстоянием в пикселях (например, `buffer={500}`).

<a name="lazy-deferred-and-other-props"></a>
### Ленивые и другие props

Помимо отложенных props, в Inertia есть helper, которые определяют, когда вычислять каждое поле из props и как обновлять его на клиенте при частичной перезагрузке (например, при вызове `router.reload({ only: ['posts'] })` после изменения фильтра):

| Поле из props | Поведение |
| --- | --- |
| `inertia::lazy(async \|\| { .. })` | Вычисляется, только если это поле из props включено в ответ. |
| `inertia::optional(..)` | Отправляется, только если его явно запросили при частичной перезагрузке. |
| `inertia::always(value)` | Включается в каждый ответ, даже если его не запрашивали при частичной перезагрузке. |
| `inertia::merge(value)` | На клиенте добавляется к текущему значению поля из props. Это удобно, когда список дополняется по команде «Загрузить ещё». |
| `inertia::once(..)` | Вычисляется один раз и сохраняется в cache на клиенте. Добавьте в цепочку `.until(7.days())`, чтобы значение устарело через заданный промежуток времени, или `.fresh_if(cond)`, чтобы принудительно обновить его по условию. |
| `inertia::scroll_with(async \|\| { .. })` | Оборачивает [paginator](pagination.md#infinite-scroll) для компонента Inertia `<InfiniteScroll>` (`inertia::scroll(paginator)` оборачивает уже полученный paginator). |

К любому полю из props можно добавить вызов `.when(condition, |prop| ..)`, чтобы применять модификаторы по условию. Любой callback для props может возвращать `laravel::Result` и использовать `?`. Laravel обрабатывает ошибки в callback так же, как ошибки обработчиков, поэтому внутри callback тоже работает `or_abort`.

<a name="shared-data"></a>
## Общие данные

Некоторые данные нужны на каждой странице. Например, панель навигации может показывать сведения о вошедшем пользователе. Возвращайте общие данные из `HandleInertiaRequests::share`, и каждая страница получит эти данные вместе со своими props. Передавать их из каждого обработчика не нужно. Метод `share` асинхронный и возвращает `laravel::Result`, поэтому в нём можно обращаться к базе данных и использовать `?`. В общие данные включайте только необходимое: они передаются с каждым ответом Inertia.

Чтобы передать данные о вошедшем пользователе на все страницы, вызовите [`request.user()`](authentication.md#retrieving-the-logged-in-user). Для гостей страницы получат `null`:

```rust
use laravel::inertia::{self, Props, props};
use laravel::prelude::*;
use serde_json::json;

use crate::models::User;

impl inertia::Middleware for HandleInertiaRequests {
    async fn share(&self, request: &Request) -> laravel::Result<Props> {
        let user: Option<User> = request.user().await?;

        Ok(props! {
            auth => json!({ "user": user }),
        })
    }
}
```

Метод `share` выполняется при каждом запросе до вызова обработчика. Если вычисление одного из общих props требует много ресурсов или обработчик может изменить его значение (например, число товаров в корзине, которое хранится в сессии), оберните это поле из props в [`inertia::lazy`](#lazy-deferred-and-other-props). Тогда Inertia вычислит его при рендеринге страницы, когда обработчик уже вернёт результат. Callback для ленивых props не может заимствовать `request`, поэтому клонируйте дескриптор `Session` (он даёт доступ к тем же данным сессии запроса) и передайте его во владение замыканию:

```rust
async fn share(&self, request: &Request) -> laravel::Result<Props> {
    let session = request.session()?.clone();

    Ok(props! {
        cartCount => inertia::lazy(async move || {
            session.get::<Vec<String>>("cart").unwrap_or_default().len()
        }),
    })
}
```

Метод `share` получает данные аутентифицированного пользователя до запуска обработчика. Поэтому после входа или выхода пользователя всегда выполняйте перенаправление: следующая страница получит актуальные данные о пользователе.

<a name="links-and-prefetching"></a>
## Ссылки и предварительная загрузка

Чтобы переходить между страницами без полной перезагрузки в браузере, используйте компонент Inertia `<Link>` вместо стандартных тегов `<a>`:

```tsx
import { Link } from "@inertiajs/react";

export default function Navigation() {
    return (
        <nav>
            <Link href="/dashboard">Dashboard</Link>
            <Link href="/posts">Posts</Link>
            <Link href="/logout" method="post" as="button">
                Log out
            </Link>
        </nav>
    );
}
```

Если ссылка использует метод, отличный от `GET` (например, `POST` или `DELETE`), передайте `as="button"`, чтобы Inertia отрендерила элемент `<button>` вместо тега ссылки.

<a name="prefetching"></a>
### Предварительная загрузка

Чтобы переходы воспринимались как мгновенные, добавьте `prefetch` в props любого компонента `<Link>`. По умолчанию Inertia заранее загружает данные целевой страницы, если пользователь держит указатель над ссылкой дольше 75 миллисекунд, и ненадолго сохраняет ответ в cache, чтобы при нажатии на ссылку страница отобразилась сразу:

```tsx
import { Link } from "@inertiajs/react";

<Link href="/dashboard" prefetch>
    Dashboard
</Link>
```

Чтобы начать предварительную загрузку сразу при монтировании ссылки, без наведения указателя, передайте `prefetch="mount"`. Срок хранения загруженного ответа в cache можно настроить через `cacheFor`:

```tsx
<Link href="/dashboard" prefetch="mount" cacheFor="1m">
    Dashboard
</Link>
```

Пользователь может навести указатель на ссылку и не нажать на неё, поэтому в обработчике на Rust можно проверить [`request.prefetch()`](requests.md#content-negotiation) и пропустить побочные эффекты, например увеличение счётчика просмотров страницы.

<a name="forms"></a>
## Формы

Компонент Inertia `<Form>` и hook `useForm` отправляют стандартные HTTP-запросы обработчикам Laravel без полной перезагрузки страницы в браузере. Обработчик валидирует входные данные, сохраняет их и возвращает перенаправление, а Inertia автоматически обновляет страницу или показывает ошибки валидации.

В большинстве случаев компонент Inertia `<Form>` работает как обычная HTML-форма `<form>`. Состояние формы, в том числе `errors` и `processing`, доступно через функцию рендеринга, переданную в составе props:

```tsx
import { Form } from "@inertiajs/react";

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors, processing }) => (
                <>
                    <div>
                        <input type="text" name="title" placeholder="Title" />
                        {errors.title && <p>{errors.title}</p>}
                    </div>

                    <div>
                        <textarea name="body" placeholder="Write your post..." />
                        {errors.body && <p>{errors.body}</p>}
                    </div>

                    <button type="submit" disabled={processing}>
                        {processing ? "Publishing..." : "Publish"}
                    </button>
                </>
            )}
        </Form>
    );
}
```

Чтобы управлять состоянием формы из кода (например, динамически менять поля или сбрасывать значения после отправки), используйте hook `useForm`:

```tsx
import { useForm } from "@inertiajs/react";

export default function CreatePost() {
    const { data, setData, post, processing, errors } = useForm({
        title: "",
        body: "",
    });

    function submit(event: React.FormEvent) {
        event.preventDefault();
        post("/posts");
    }

    return (
        <form onSubmit={submit}>
            <div>
                <input
                    type="text"
                    value={data.title}
                    onChange={(event) => setData("title", event.target.value)}
                />
                {errors.title && <p>{errors.title}</p>}
            </div>

            <div>
                <textarea
                    value={data.body}
                    onChange={(event) => setData("body", event.target.value)}
                />
                {errors.body && <p>{errors.body}</p>}
            </div>

            <button type="submit" disabled={processing}>
                Publish
            </button>
        </form>
    );
}
```

На сервере обработчик валидирует данные формы с помощью `Valid<T>`, сохраняет запись и возвращает перенаправление:

```rust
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
) -> laravel::Result<Redirect> {
    let post = create!(Post { user: &user, ..input }).await?;

    Ok(redirect!(posts::show, &post))
}
```

Если валидация не проходит, Laravel автоматически перенаправляет пользователя обратно и заполняет `errors` на странице. Благодаря этому `<Form>` и `useForm` сразу показывают ошибку каждого поля и сохраняют всё, что ввёл пользователь.

> [!NOTE]
> О загрузке файлов, сбросе полей, отслеживании изменений в форме и других возможностях форм на стороне клиента читайте в [документации Inertia о формах](https://laravel.com/inertia/docs/forms).

<a name="validation-errors"></a>
### Ошибки валидации

Валидируйте данные формы с помощью [типизированной валидации](validation.md), используя `Valid<T>` или `request.validate::<T>().await?`. Если валидация не проходит, Laravel автоматически перенаправляет пользователя обратно и заполняет поле `errors` в props страницы, чтобы helper для форм Inertia показали ошибку каждого поля.

Если обработчик обнаружил ошибку, которую не выявили правила валидации (например, имя уже занято), верните её через `invalid!`. Макрос перенаправит пользователя обратно и автоматически заполнит поле `errors` в props:

```rust
use laravel::validation::invalid;

invalid!(name => "This name is already in use.");
```

<a name="flash-data"></a>
### Флеш-данные

После сохранения данных формы часто нужно показать на следующей странице всплывающее уведомление или баннер с подтверждением. Вызовите `inertia::flash`. Вызов работает так же, как [флеш-данные сессии](session.md#flash-data), но значение передаётся в поле страницы `flash` отдельно от props. Поэтому сообщение не появится снова, когда пользователь нажмёт кнопку «Назад» в браузере:

```rust
use laravel::inertia;
use laravel::prelude::*;

pub async fn store() -> laravel::Result<Redirect> {
    // Create the user...

    inertia::flash("toast", "User created!")?;

    Ok(Redirect::back())
}
```

Передать таким способом можно значение любого типа, который сериализуется в JSON. Чтобы передать флеш-данные на страницу, которую вы рендерите напрямую, добавьте вызов `flash` после `inertia::render`:

```rust
inertia::render("Users/Index", props! { users }).flash("toast", "Welcome back!")
```

Чтобы сохранить сообщение во флеш-данных и выполнить перенаправление одной цепочкой вызовов, укажите `Inertia` в аргументах обработчика:

```rust
use laravel::inertia::{HttpResponse, Inertia};

pub async fn update(inertia: Inertia) -> HttpResponse {
    // Update the user...

    inertia.flash("toast", "User updated!").back()
}
```

В макете React читайте флеш-данные из `usePage().flash`. По умолчанию Inertia присваивает таким значениям тип `unknown`, поэтому перед рендерингом убедитесь, что `toast` — строка:

```tsx
import { usePage } from '@inertiajs/react';
import type { ReactNode } from 'react';

export default function Layout({ children }: { children: ReactNode }) {
    const { toast } = usePage().flash;

    return (
        <main>
            {typeof toast === 'string' && <div role="status">{toast}</div>}
            {children}
        </main>
    );
}
```

<a name="redirects"></a>
### Перенаправления

В обработчиках Inertia используйте для перенаправлений обычный [`Redirect`](responses.md#redirects). После запроса `PUT`, `PATCH` или `DELETE` Laravel автоматически заменяет код перенаправления `302` на `303`, чтобы браузер перешёл по новому адресу запросом `GET`.

При переходе через XHR клиент Inertia не может последовать перенаправлению на другой домен. Чтобы перенаправить пользователя на внешний URL (например, на страницу оплаты Stripe) или принудительно полностью перезагрузить страницу, верните `inertia::location`:

```rust
use laravel::inertia::{self, HttpResponse};

pub async fn billing() -> laravel::Result<HttpResponse> {
    inertia::location("https://billing.stripe.com/p/session/test_123")
}
```

<a name="polling"></a>
## Периодический опрос

Если данные на странице нужно регулярно обновлять без настройки WebSockets, используйте hook Inertia `usePoll`. Передайте интервал опроса в миллисекундах, и Inertia будет автоматически перезагружать страницу с этим интервалом. Опрос прекратится, когда компонент размонтируется:

```tsx
import { usePoll } from "@inertiajs/react";

export default function Dashboard({ stats }: { stats: Stats }) {
    usePoll(5000);

    return <div>Active users: {stats.activeUsers}</div>;
}
```

Чтобы при каждом опросе обновлять только определённые props, передайте опции частичной перезагрузки вторым аргументом. Из возвращаемого объекта также можно извлечь `start` и `stop` с помощью деструктуризации, чтобы управлять опросом вручную:

```tsx
import { usePoll } from "@inertiajs/react";

export default function Notifications({ notifications }: { notifications: Notification[] }) {
    const { start, stop } = usePoll(
        5000,
        { only: ["notifications"] },
        { autoStart: false },
    );

    return (
        <div>
            <button onClick={start}>Start polling</button>
            <button onClick={stop}>Stop polling</button>
        </div>
    );
}
```

<a name="live-props"></a>
## Props с автообновлением

На некоторых страницах данные меняются прямо во время просмотра — например, статус заказа или число непрочитанных уведомлений. Поле из props с автообновлением само обновляется всякий раз, когда страница получает соответствующее [событие, отправленное через broadcasting](broadcasting.md). По умолчанию клиент Inertia запускает частичную перезагрузку для этого поля, чтобы получить актуальное значение от обработчика.

Чтобы включить автообновление поля из props, передайте `inertia::on(&event)` в его метод `live`. Это поле будет слушать все каналы, в которые отправляется событие:

```rust
use laravel::event::Event;
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;

use crate::models::Order;

#[derive(Event)]
#[event(broadcast(private = "orders.{order_id}"))]
pub struct OrderUpdated {
    pub order_id: i64,
}

pub async fn show(Params(order_id): Params<i64>) -> laravel::Result<Page> {
    Ok(inertia::render("Orders/Show", props! {
        order => inertia::lazy(async move || Order::find(order_id).await)
            .live(inertia::on(&OrderUpdated { order_id })?),
    }))
}
```

`inertia::on` только читает имена каналов и имя события, а само событие не отправляет. Чтобы поле из props обновлялось в ответ на несколько событий, вызовите `.live(...)` отдельно для каждого. Автообновление можно включить для props `defer`, `optional`, `once` и `always`. Для props `merge` оно недоступно.

<a name="set-up-the-client"></a>
### Настройка клиента

Для props с автообновлением нужен клиент Inertia для фронтенда версии `3.11` или новее. В опцию `live` функции `createInertiaApp` нужно передать транспорт. Если вы используете Reverb с React, [установите и настройте Echo](broadcasting.md#installing-echo), затем передайте транспорт `echo()` в `resources/js/app.tsx`:

```js
import { createInertiaApp } from '@inertiajs/react';
import { echo } from '@inertiajs/react/echo';
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

createInertiaApp({
    live: echo(),
    // ...
});
```

При переходах между страницами Inertia автоматически подписывается на каналы и отписывается от них. Для подписки на приватные каналы и каналы присутствия нужна авторизация. Подробнее об этом читайте в разделе [об авторизации подписок](broadcasting.md#authorizing-subscriptions) руководства по broadcasting.

Чтобы проверить props с автообновлением локально, настройте [broadcasting](broadcasting.md#configuration) через Reverb и запустите `laravel reverb:start` вместе с приложением и queue worker. Подробнее о запуске локального сервера читайте в [руководстве по WebSockets](websockets.md).

<a name="listen-on-one-channel"></a>
### Подписка на один канал

По умолчанию поле из props с автообновлением слушает все каналы, в которые отправляется его событие. Если `OrderUpdated` отправляется и в `orders.42`, и в `orders`, это поле будет обновляться при изменении любого заказа. Чтобы слушать только один определённый канал или подписаться без создания экземпляра события, используйте `inertia::on_channel`:

```rust
use laravel::broadcast::Channel;

orders => inertia::defer(async || Order::all().await)
    .live(inertia::on_channel::<OrderUpdated>(Channel::private("orders")?)),
```

`on_channel` использует имя события, сгенерированное `#[derive(Event)]`. Если вы вручную переопределили `broadcast_as` у события, используйте `inertia::on` с экземпляром этого события.

<a name="throttle-refreshes"></a>
### Ограничение частоты обновлений

По умолчанию клиент Inertia обновляет каждое поле из props с автообновлением не чаще одного раза в секунду. Чтобы изменить интервал для конкретного поля, добавьте в цепочку вызов `.throttle(...)` и передайте ему длительность интервала. События, полученные за этот интервал, приводят к одному обновлению:

```rust
orders => inertia::defer(async || Order::all().await)
    .live(inertia::on_channel::<OrderUpdated>(Channel::private("orders")?))
    .throttle(5.seconds()),
```

<a name="broadcast-new-values"></a>
### Отправка новых значений через broadcasting

По умолчанию каждая открытая вкладка, которая слушает событие, отправляет серверу запрос на частичную перезагрузку. Если дашборд одновременно открыт в тысячах браузеров, это может вызвать всплеск трафика. Чтобы передавать обновлённые значения из props прямо в payload, отправляемом через broadcasting, реализуйте метод `broadcast_props` в [собственной реализации trait `Broadcast`](broadcasting.md#custom-broadcasts). Используйте имена полей из props в качестве ключей:

```rust
use laravel::broadcast::{Broadcast, Channel};
use laravel::event::Event;
use serde_json::{Value, json};

#[derive(Event)]
#[event(broadcast)]
pub struct OrderUpdated {
    pub order_id: u64,
    pub status: String,
}

impl Broadcast for OrderUpdated {
    fn broadcast_on(&self) -> laravel::Result<Vec<Channel>> {
        Ok(vec![Channel::private(format!("orders.{}", self.order_id))?])
    }

    fn broadcast_props(&self) -> laravel::Result<Value> {
        Ok(json!({ "order": { "id": self.order_id, "status": self.status } }))
    }
}
```

Клиент Inertia обновит эти props прямо в браузере без дополнительного HTTP-запроса.

Клиент Inertia отправляет ID сокета страницы с каждым запросом. Поэтому при отправке события через `broadcast::event(event).to_others()` вкладка, из которой пришло изменение, не обновится. Подробнее читайте в разделе [об опциях отправки](broadcasting.md#dispatch-options) руководства по broadcasting.

> [!WARNING]
> Все подписчики канала получают один и тот же payload, отправленный через broadcasting. Отправляйте только те значения из props, которые может видеть каждый подписчик. Данные отдельных пользователей обновляйте через обычную частичную перезагрузку.

<a name="error-pages"></a>
## Страницы ошибок

Если произошла ошибка или посетитель запросил несуществующий URL, обычно нужно показать страницу ошибки в общем макете приложения. Чтобы рендерить ошибки с помощью компонента Inertia, верните его имя из `HandleInertiaRequests::error_page`:

```rust
use laravel::inertia;

impl inertia::Middleware for HandleInertiaRequests {
    fn error_page(&self) -> Option<&str> {
        Some("Error")
    }
}
```

Компонент `Error` получает поле `error` с кодом состояния `status` и сообщением `message` вместе с общими props. Сообщение совпадает с тем, что выводится на встроенных [страницах ошибок](errors.md#error-pages). Считайте общие props внутри `Error` необязательными: если получить значение одного из этих полей не удалось, оно не попадёт на страницу ошибки. Если клиент API запрашивает JSON, он по-прежнему получает ответ в этом формате, а при сбое сервера в [режиме отладки](errors.md#debug-mode) по-прежнему отображается страница отладки.

На маршрутах, где выполняется `HandleInertiaRequests`, этот компонент заменяет [HTML-представления ошибок](errors.md#error-pages). Если URL не соответствует ни одному маршруту, middleware маршрута не выполняется. Поэтому в новых приложениях файл `src/routes/web.rs` заканчивается вызовом `route.fallback(async || laravel::abort(404))`, чтобы страницы `404` тоже рендерились через компонент Inertia `Error`.

<a name="rendering-an-error-as-a-page"></a>
### Рендеринг отдельной страницы для ошибки

Чтобы показать отдельную страницу Inertia для ошибки определённого типа (например, страницу со ссылкой на обновление платёжных данных, если платёж по карте отклонён), зарегистрируйте [функцию рендеринга ошибки](errors.md#rendering-errors) в `src/app.rs` и отрендерите страницу через `request.inertia()`:

```rust
use laravel::inertia::props;
use laravel::prelude::*;
use serde_json::json;

#[derive(Debug, thiserror::Error)]
#[error("Your card was declined.")]
pub struct CardDeclined {
    pub code: String,
}

Application::configure()
    .with_errors(|errors, _| {
        errors
            .status::<CardDeclined>(402)
            .render(|error: &CardDeclined, request, status| {
                if request.wants_json() {
                    let body = json!({
                        "message": error.to_string(),
                        "code": error.code,
                    });

                    return Some((status, Json(body)).into_response());
                }

                let page = request
                    .inertia()?
                    .render("Billing/CardDeclined", props! { code => &error.code });

                Some((status, page).into_response())
            });
    })
```

На маршрутах, где `HandleInertiaRequests` не выполняется, `request.inertia()` возвращает `None`. Благодаря оператору `?` на таких маршрутах Laravel рендерит ошибки обычным способом.

<a name="expired-pages"></a>
### Страницы с истёкшим сроком действия

Если запрос не проходит [защиту от CSRF](csrf.md#how-laravel-protects-your-application), сервер возвращает ошибку с кодом `403` и типом `TokenMismatch`. Современные браузеры при работе по HTTPS проходят проверку источника, но при обычном HTTP или в старом браузере пользователь получит ошибку из-за несовпадения token, если его сессия истекла, пока форма оставалась открытой. Защита от CSRF срабатывает до `HandleInertiaRequests`, поэтому Laravel рендерит встроенную страницу `403`, а клиент Inertia показывает её в модальном окне поверх формы.

Чтобы пользователю было удобнее продолжить, перенаправьте его обратно к форме и покажите уведомление. Для этого зарегистрируйте [функцию рендеринга ошибки](errors.md#rendering-errors) для `TokenMismatch` в `src/app.rs`:

```rust
use laravel::http::middleware::TokenMismatch;
use laravel::prelude::*;

Application::configure()
    .with_errors(|errors, _| {
        errors.render(|_: &TokenMismatch, request, _| {
            if request.header("X-Inertia").is_some() {
                return Some(
                    Redirect::back()
                        .status(303)
                        .with("status", "The page expired. Please try again."),
                );
            }

            None
        });
    })
```

Сохраните все три элемента этой функции рендеринга:

- Обработка только `TokenMismatch` ограничивает перенаправление случаями, когда не совпадает CSRF token. Остальные ответы `403`, например при отказе в доступе, Laravel рендерит как обычно.
- Проверка `X-Inertia` ограничивает перенаправление переходами через Inertia. Клиенты, ожидающие JSON, по-прежнему получают ответ `403` в формате JSON, а при отправке формы с другого сайта по-прежнему возвращается страница ошибки.
- Код `303` указывает браузеру выполнить перенаправление запросом `GET`. Поскольку `HandleInertiaRequests` ещё не выполнялся, Laravel не успел заменить `302` на `303` для запросов `PUT`, `PATCH` или `DELETE`. При ответе `302` браузер повторил бы запрос с исходным методом.

Поскольку `HandleInertiaRequests` ещё не выполнялся, сохраните уведомление через `Redirect::with` как [флеш-данные сессии](session.md#flash-data). Чтобы показать уведомление, прочитайте `status` из сессии в `HandleInertiaRequests::share`. Целевая страница получит уведомление в `props.status`. В поле `flash` его не будет:

```rust
async fn share(&self, request: &Request) -> laravel::Result<Props> {
    Ok(props! {
        status => request.session()?.get::<String>("status"),
    })
}
```

Если вы хотите обработать истечение срока действия формы на фронтенде и оставить пользователя на странице с несохранёнными данными, подпишитесь на событие Inertia `httpException` в `resources/js/app.tsx` и проверьте заголовок `X-CSRF-Error`, который Laravel отправляет при несовпадении token:

```tsx
import { router } from "@inertiajs/react";

router.on("httpException", (event) => {
    if (event.detail.response.headers["x-csrf-error"] === "token-mismatch") {
        event.preventDefault();
        // Show a notice or dialog prompting the user to refresh...
    }
});
```

<a name="history-encryption"></a>
## Шифрование истории

Inertia сохраняет props каждой страницы в состоянии истории браузера. Благодаря этому кнопка «Назад» мгновенно восстанавливает предыдущие страницы без запроса к серверу. Однако после выхода пользователя любой, кто нажмёт кнопку «Назад», всё ещё сможет увидеть закрытые страницы из его сессии. Чтобы этого избежать, включите шифрование истории в `HandleInertiaRequests::configure`:

```rust
use laravel::inertia;

impl inertia::Middleware for HandleInertiaRequests {
    fn configure(&self, config: inertia::Config) -> inertia::Config {
        config.encrypt_history(true)
    }
}
```

Затем вызывайте `inertia::clear_history()?`, когда пользователь [выходит из системы](authentication.md#logging-out). Inertia удалит ключ шифрования, и браузер больше не сможет расшифровать ранее посещённые страницы при нажатии кнопки «Назад».

Если нужно шифровать только определённые страницы, оставьте `configure` как есть и добавьте вызов `.encrypt_history(true)` после `inertia::render`:

```rust
inertia::render("Billing/Invoices", props! { invoices }).encrypt_history(true)
```

Для шифрования истории нужен браузерный Web Crypto API, который доступен только по HTTPS или на `localhost`.

<a name="asset-versioning"></a>
## Версионирование ассетов

Когда вы выкладываете новые ассеты фронтенда, у пользователей, которые уже открыли приложение, продолжает работать старая версия JavaScript. При следующем переходе Inertia обнаружит несовпадение версий и полностью перезагрузит страницу, чтобы браузер автоматически получил новые ассеты.

По умолчанию Laravel вычисляет версию ассетов по хешу манифеста сборки Vite. Чтобы задать собственную версию ассетов, переопределите `version` в `HandleInertiaRequests`:

```rust
use laravel::inertia;

impl inertia::Middleware for HandleInertiaRequests {
    fn version(&self) -> Option<String> {
        Some(env!("CARGO_PKG_VERSION").to_owned())
    }
}
```

<a name="server-side-rendering"></a>
## Серверный рендеринг

Без серверного рендеринга при первой загрузке страницы браузер получает пустой корневой контейнер. Он остаётся пустым, пока браузер не загрузит и не выполнит бандл JavaScript. При серверном рендеринге (SSR) исходный HTML формируется на сервере, поэтому браузеры и поисковые системы сразу получают полную разметку.

По умолчанию SSR отключён. Включите его в `.env`:

```ini
INERTIA_SSR=true
```

При локальной разработке Vite рендерит страницы по запросу. В production соберите бандл для SSR командой `npm run build:ssr` и запустите SSR-сервер командой `node bootstrap/ssr/app.js` вместе с исполняемым файлом Laravel. Убедитесь, что бандл уже собран к моменту запуска приложения: вне режима отладки Laravel проверяет его наличие только один раз при запуске.

Если SSR-сервер недоступен или отрендерить страницу не удалось, Laravel автоматически возвращается к обычному рендерингу на стороне клиента.

> [!NOTE]
> При deploy в [Laravel Cloud](https://laravel.com/cloud) платформа может автоматически собрать и запустить SSR-сервер Inertia. Дополнительно управлять сервером не потребуется.

<a name="inspecting-requests-with-devtools"></a>
## Просмотр запросов в DevTools

С помощью [расширения Inertia DevTools](https://laravel.com/inertia/docs/devtools) можно посмотреть, какие props переданы при переходе, каков код состояния ответа и какой маршрут соответствует запросу. Чтобы начать запись, задайте `INERTIA_DEVTOOLS_ENABLED=true` в `.env` и перезапустите приложение. Откройте приложение по адресу `localhost` или `127.0.0.1`, затем выберите вкладку **Inertia** в инструментах разработчика браузера.

Laravel ведёт запись, только если задано `APP_ENV=local` и браузер подключается через интерфейс loopback. Последние записи хранятся в памяти. Тела запросов и заголовки с учётными данными Laravel не записывает. Чтобы увидеть подробности на стороне клиента, например группировку переходов, запустите сервер разработки Vite.

Если вы обращаетесь к локальному приложению через другой хост, например при работе через туннель или в удалённом окружении разработки, укажите этот хост в `INERTIA_DEVTOOLS_HOSTS`. Если хостов несколько, перечислите их через запятую. Шаблон `*.example.com` соответствует всем поддоменам `example.com`. При `APP_ENV=local` Laravel будет записывать запросы к указанным хостам с любого адреса:

```ini
INERTIA_DEVTOOLS_HOSTS=*.ngrok.app
```

<a name="testing-pages"></a>
## Тестирование страниц

В [HTTP-тестах](testing.md) вызывайте `assert_inertia()` у тестового ответа, чтобы проверить, какой компонент страницы был отрендерен и какие props он получил:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_user_page_shows_the_user(app: Application) {
    app.get("/users/1")
        .await
        .assert_inertia()
        .component("Users/Show")
        .has("user")
        .equals("user.name", "Taylor")
        .missing("user.password");
}
```

Уровни вложенности в пути к props можно разделять точками, как в `user.name` или `users.0.name`. Вызов `component(...)` также проверяет, что в `resources/js/pages` есть файл нужного компонента страницы. Если в имени компонента опечатка, тест не пройдёт.

| Assertion | Что проверяет |
| --- | --- |
| `component(name)`, `url(url)`, `version(version)` | Компонент страницы, её URL или версию ассетов. |
| `has(path)`, `missing(path)` | Наличие или отсутствие поля в props. |
| `has_any(&[..])` | Наличие хотя бы одного из перечисленных props. |
| `equals(path, value)` | Значение поля из props. При сравнении объектов порядок ключей не учитывается. |
| `satisfies(path, \|value: T\| ..)` | Что поле из props десериализуется в тип `T` и проходит проверку в замыкании (например, `\|views: u64\| views > 10`). |
| `contains(path, item)` | Что элемент списка или значение в объекте полностью совпадает с `item`. Для частичных проверок используйте `satisfies`. |
| `has_count(path, count)`, `has_count_in(path, 1..=3)` | Число элементов в списке или объекте из props. |
| `deferred(group, &[..])` | Какие отложенные props входят в группу. |
| `flash(path, value)`, `has_flash(path)`, `missing_flash(path)` | Флеш-данные страницы. |
| `scope(path, ..)`, `first(path, ..)`, `each(path, ..)` | Props внутри вложенного объекта или элемента списка. Примеры приведены в разделе [«Область действия assertion»](#scoping-assertions) ниже. |

<a name="scoping-assertions"></a>
### Область действия assertion

Чтобы проверить содержимое вложенного объекта, вызовите `scope`. Пути внутри замыкания задаются относительно поля из props, выбранного этим вызовом. Используйте `first`, чтобы ограничить проверку первым элементом списка, и `each`, чтобы проверить каждый элемент списка:

```rust
app.get("/posts")
    .await
    .assert_inertia()
    .has_count("posts", 2)
    .first("posts", |post| {
        post.equals("title", "Hello")
            .satisfies("views", |views: u64| views > 10)
            .scope("author", |author| author.equals("name", "Taylor").etc())
    })
    .each("posts", |post| post.has("id").missing("author.email").etc());
```

Если в выбранном объекте из props замыкание оставит хотя бы одно поле без проверки, assertion не пройдёт. Так тест обнаружит неожиданные props на странице. Вызовите `etc()` в конце проверки объекта, если хотите разрешить оставшиеся props без отдельных assertion для каждого из них.

<a name="testing-partial-reloads"></a>
### Тестирование частичной перезагрузки

Чтобы проверить, как страница ведёт себя при [частичной перезагрузке](#lazy-deferred-and-other-props), вызовите метод перезагрузки прямо на объекте проверяемой страницы. Метод `reload_only` запрашивает только указанные props, как и `router.reload({ only: [..] })`. Метод `reload_except` запрашивает все props, кроме указанных, а `reload` перезагружает страницу целиком. При каждой перезагрузке используются заголовки, cookie и данные об аутентифицированном пользователе из исходного запроса:

```rust
let page = app.get("/posts/1").await.assert_inertia();

page.missing("reviews");

page.reload_only(&["reviews"]).await.has_count("reviews", 3);

page.reload_except(&["reviews"]).await.has("post").missing("reviews");
```

Чтобы воспроизвести загрузку [отложенных props](#deferred-props) браузером после первого рендеринга, вызовите `load_deferred_props`. Чтобы загрузить только определённые группы отложенных props, вызовите `load_deferred_groups`:

```rust
let page = app.get("/dashboard").await.assert_inertia();

page.missing("stats").deferred("default", &["stats"]);

page.load_deferred_props().await.has("stats.visits");

page.load_deferred_groups(&["sidebar"]).await.has("teams");
```
