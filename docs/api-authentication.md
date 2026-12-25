# Аутентификация в API

- [Введение](#introduction)
- [Начало работы](#getting-started)
    - [Таблица для token](#the-tokens-table)
- [Выпуск token](#issuing-tokens)
    - [Scope для token](#token-scopes)
    - [Срок действия token](#token-expiration)
- [Защита маршрутов](#protecting-routes)
    - [Проверка scope](#checking-scopes)
- [Отзыв token](#revoking-tokens)
    - [Удаление просроченных token](#pruning-expired-tokens)
- [Аутентификация в мобильных приложениях](#mobile-apps)
    - [Выход из аккаунта](#logging-out)
- [Аутентификация в одностраничных приложениях](#single-page-apps)
    - [Вход и защита от CSRF](#spa-logging-in)
    - [Общая сессия для нескольких поддоменов](#sharing-the-session)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

В Laravel встроены два способа аутентификации для маршрутов в `src/routes/api.rs`: персональные token доступа и аутентификация по сессии с помощью cookie. Оба способа используют ваш существующий провайдер пользователей и middleware `Authenticate` и подходят для запросов от мобильных приложений, скриптов, сторонних интеграций и вашего одностраничного приложения.

По аналогии с персональными token доступа GitHub Laravel позволяет каждому пользователю создавать несколько token для API в настройках своего аккаунта. Для этого не нужно настраивать OAuth. Каждому token можно назначить конкретные scope, которые ограничат доступные действия. Любой token можно в любой момент отозвать отдельно. Laravel хранит хеши всех token в одной таблице базы данных и использует их для аутентификации входящих запросов по заголовку `Authorization: Bearer`.

> [!NOTE]
> Встроенные персональные token доступа Laravel использовать необязательно. Если вы предпочитаете свой формат token для API, свой заголовок для передачи ключа или свою схему с подписанными учётными данными, зарегистрируйте собственный [guard для запросов](authentication.md#request-guards). Он позволит аутентифицировать входящие запросы к API так, как нужно вашему приложению.

<a name="getting-started"></a>
## Начало работы

Чтобы включить персональные token доступа, вызовите `auth.tokens()` в замыкании `with_auth` в `src/app.rs`, там же, где настраивается [guard сессии](authentication.md#registering-a-guard). Laravel автоматически использует для token уже настроенные [соединение с базой данных](database.md#configuration) и провайдер пользователей:

```rust
use laravel::model;

Application::configure()
    .with_auth(|auth, _| {
        auth.session::<model::Users<User>>();
        auth.tokens().prefix("acme_");
    })
```

Параметр `prefix` задавать необязательно. Узнаваемый префикс позволяет настроить сканер секретов на поиск token, случайно попавших в commit репозитория. Изменение префикса затрагивает только новые token.

<a name="the-tokens-table"></a>
### Таблица для token

Затем создайте [миграцию](migrations.md) для таблицы `personal_access_tokens`:

```shell
laravel make:migration create_personal_access_tokens_table
```

Замените содержимое созданного файла в `database/migrations` следующей строкой, затем выполните `laravel migrate`:

```rust
laravel::auth::tokens_table!();
```

Миграция рассчитана на целочисленные ID пользователей. Если вы используете UUID или другое имя таблицы пользователей, можете написать миграцию вручную и настроить столбец `user_id` и его внешний ключ под вашу таблицу пользователей:

```rust
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("personal_access_tokens", |table| {
            table.id();

            table
                .foreign_id("user_id")
                .index()
                .constrained()
                .cascade_on_delete();

            table.string("name");
            table.string("token").length(64);
            table.text("scopes");
            table.timestamp("last_used_at").nullable();
            table.timestamp("expires_at").nullable().index();
            table.timestamp("created_at");
        })
        .await
}
```

<a name="issuing-tokens"></a>
## Выпуск token

Чтобы пользователи могли создавать token для API в настройках своего аккаунта, зарегистрируйте маршрут `POST` в `src/routes/web.rs`. Тогда для создания token потребуется сессия браузера. В обработчике передайте в `PersonalAccessToken::create` вошедшего пользователя и имя для нового token:

```rust
use laravel::auth::PersonalAccessToken;
use laravel::inertia;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct CreateToken {
    #[validate(required, max_length(255))]
    name: String,
}

pub async fn store(
    Authenticated(user): Authenticated<User>,
    form: Valid<CreateToken>,
) -> laravel::Result<Redirect> {
    let token = PersonalAccessToken::create(&user, &form.name).await?;

    inertia::flash("plain_text_token", token.plain_text())?;

    Ok(Redirect::back())
}
```

Дождитесь результата `create`, чтобы получить `NewAccessToken`. Метод `plain_text()` вернёт исходную строку token, а `token()` — сохранённый `PersonalAccessToken`. Передайте исходную строку через [`inertia::flash`](inertia.md#flash-data), чтобы один раз показать её на странице настроек в модальном окне или баннере без сохранения в истории браузера.

Laravel хранит хеш SHA-256 исходного значения token. Получить исходное значение можно только через `NewAccessToken`, поэтому попросите пользователя скопировать его в надёжное место, прежде чем он уйдёт со страницы.

<a name="token-scopes"></a>
### Scope для token

По умолчанию персональному token доступа назначаются все scope. Чтобы ограничить доступные ему действия, при создании добавьте к цепочке вызовов `.scopes(...)`:

```rust
use laravel::auth::PersonalAccessToken;

let token = PersonalAccessToken::create(&user, &form.name)
    .scopes(["orders:read"])
    .await?;
```

Названия scope вы задаёте сами. [Проверяйте их](#checking-scopes) на маршрутах, в обработчиках или в policy, где нужны эти права.

В настройках аккаунта обычно показывают список доступных scope с флажками, чтобы пользователь сам выбрал, какие права выдать новому token. Прежде чем передать полученный список в `scopes`, убедитесь, что все выбранные scope разрешены в приложении:

```rust
use laravel::auth::PersonalAccessToken;
use laravel::inertia;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct CreateToken {
    #[validate(required, max_length(255))]
    name: String,
    #[validate(
        min_items(1),
        distinct,
        each(one_of(["orders:read", "orders:create", "orders:delete"])),
    )]
    scopes: Vec<String>,
}

pub async fn store(
    Authenticated(user): Authenticated<User>,
    form: Valid<CreateToken>,
) -> laravel::Result<Redirect> {
    let token = PersonalAccessToken::create(&user, &form.name)
        .scopes(&form.scopes)
        .await?;

    inertia::flash("plain_text_token", token.plain_text())?;

    Ok(Redirect::back())
}
```

<a name="token-expiration"></a>
### Срок действия token

Выданные token действуют, пока вы их не отзовёте, даже если пользователь изменит или сбросит пароль. Для временной интеграции можно задать срок действия при создании token. Например, следующий token позволяет пользователю импортировать заказы в течение 30 дней:

```rust
use laravel::auth::PersonalAccessToken;
use laravel::prelude::*;

let token = PersonalAccessToken::create(&user, "Trial import")
    .scopes(["orders:create"])
    .expires_in(30.days())
    .await?;
```

<a name="protecting-routes"></a>
## Защита маршрутов

Чтобы защитить маршрут в `src/routes/api.rs`, используйте тот же middleware `Authenticate`, что и для веб-маршрутов:

```rust
use laravel::auth::Authenticate;
use laravel::prelude::*;

pub fn routes(route: &mut Router) {
    route.get("/user", me).middleware(Authenticate);
}

async fn me(Authenticated(user): Authenticated<User>) -> Json<User> {
    Json(user)
}
```

Клиент отправляет свой token в заголовке `Authorization` с каждым запросом по HTTPS:

```shell
curl https://example.com/api/user -H "Authorization: Bearer $TOKEN"
```

Laravel находит token и запрашивает у провайдера пользователей его владельца. Если token действителен, получить пользователя можно через `Authenticated<User>`, `Auth<User>` или `request.user()`. При этом Laravel не открывает сессию. Аутентификация по Bearer token не распространяется на маршруты `web`.

Если Laravel вернул ответ `401`, клиент может проверить заголовок `WWW-Authenticate`, чтобы понять, что делать дальше. Значение `Bearer` означает, что клиенту нужно отправить token. Если клиент отправил недействительный, просроченный или отозванный token, заголовок будет содержать `Bearer error="invalid_token"`. Попросите пользователя предоставить новый token, прежде чем повторять запрос.

<a name="checking-scopes"></a>
### Проверка scope

Если вы назначили [scope](#token-scopes) для token, их можно проверять прямо на маршрутах через middleware `RequireScopes`. Например, интеграции с доступом только на чтение можно разрешить получать список заказов и запретить создавать новые. Используйте `RequireScopes::all`, если нужны все scope из списка, или `RequireScopes::any`, если достаточно хотя бы одного из них:

```rust
use laravel::auth::{Authenticate, RequireScopes};

route.middleware(Authenticate).group(|route| {
    route
        .get("/orders", orders::index)
        .middleware(RequireScopes::all(["orders:read"]));

    route
        .post("/orders", orders::store)
        .middleware(RequireScopes::any(["orders:create", "orders:admin"]));
});
```

Если у token нет нужного scope, Laravel возвращает ответ `403`. Заголовок `WWW-Authenticate` сообщает клиенту, какие scope нужны для доступа к маршруту. Например, он может содержать `Bearer error="insufficient_scope", scope="orders:read"`.

Вы также можете проверить отдельный scope у аутентифицированного пользователя методом `user.token_can(...)` (или у `Auth<User>` методом `auth.token_can(...)`) и посмотреть текущий token с помощью `auth.token()`:

```rust
if user.token_can("orders:create") {
    // ...
}
```

Назначенные scope ограничивают действия, которые token может выполнять от имени своего владельца. Права самого пользователя по-прежнему нужно проверять через [policy](authorization.md). Если запрос аутентифицирован по сессии браузера, `user.token_can(...)` всегда возвращает `true`. Поэтому одна и та же policy может защищать и веб-интерфейс, и маршруты API:

```rust
use laravel::auth::policy;

use crate::models::{Order, User};

pub struct OrderPolicy;

#[policy]
impl OrderPolicy {
    pub fn update(user: &User, order: &Order) -> bool {
        user.id == order.user_id && user.token_can("orders:update")
    }
}
```

<a name="revoking-tokens"></a>
## Отзыв token

Чтобы вывести список token пользователя на странице настроек, вызовите `PersonalAccessToken::of(&user)`:

```rust
use laravel::auth::PersonalAccessToken;

let tokens = PersonalAccessToken::of(&user).await?;
```

Эти записи можно передать странице Inertia или вернуть в ответе JSON, не раскрывая ни исходных значений token, ни их хешей. В каждой записи есть ID и имя token, его scope и метки времени `created_at`, `last_used_at` и `expires_at`. Laravel обновляет `last_used_at` не чаще раза в минуту, чтобы пользователь видел, какие устройства ещё активны.

Чтобы отозвать один token, ищите его среди token вошедшего пользователя. Например, обработчик маршрута `DELETE /tokens/{id}` в группе `web` может выглядеть так:

```rust
use laravel::auth::PersonalAccessToken;
use laravel::prelude::*;

pub async fn destroy(
    Authenticated(user): Authenticated<User>,
    Params(id): Params<i64>,
) -> laravel::Result<Redirect> {
    let token = PersonalAccessToken::find(&user, id)
        .await?
        .or_abort(404)?;

    token.revoke().await?;

    Ok(Redirect::back())
}
```

Если token с таким ID выдан другому пользователю, `find` вернёт `None`, а обработчик ответит кодом `404`. Чтобы отозвать все token пользователя сразу, вызовите `PersonalAccessToken::revoke_all`:

```rust
PersonalAccessToken::revoke_all(&user).await?;
```

<a name="pruning-expired-tokens"></a>
### Удаление просроченных token

Просроченный token перестаёт действовать сразу, но остаётся в базе данных, пока вы его не удалите. Команда `auth:prune-tokens` удаляет token, срок действия которых истёк более 24 часов назад. Срок хранения можно изменить опцией `--hours`. Чтобы команда выполнялась каждый день, добавьте её в [расписание](scheduling.md) в `src/console/mod.rs`:

```rust
use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.command("auth:prune-tokens").daily();
}
```

<a name="mobile-apps"></a>
## Аутентификация в мобильных приложениях

Вместо того чтобы просить пользователей копировать token на телефон, можно предложить им входить по адресу электронной почты и паролю. Зарегистрируйте в `src/routes/api.rs` маршрут входа, на который не распространяется защита `Authenticate`. Laravel сам [ограничивает число попыток ввода пароля](authentication.md#throttling-login-attempts):

```rust
route.post("/tokens", tokens::store);
```

Приложение также должно передать имя, которое пользователь узнает на странице настроек, например «iPhone Тейлора».

Метод `validate` проверяет только адрес электронной почты и пароль. Если ваше приложение поддерживает [двухфакторную аутентификацию](two-factor-authentication.md), добавьте необязательное поле `code`. Если пользователь включил двухфакторную аутентификацию, а в запросе нет кода, верните `{"two_factor": true}`. Тогда приложение сможет запросить у пользователя код из приложения-аутентификатора или код восстановления и повторить запрос с полем `code`. Проверьте этот код через `two_factor.verify(&user, code).await?`:

```rust
use laravel::auth::{Auth, PersonalAccessToken, TwoFactor};
use laravel::hash::Password;
use laravel::prelude::*;
use laravel::validation::invalid;
use serde_json::{Value, json};

#[laravel::input]
#[validate(anyone)]
pub struct Login {
    #[transform(lowercase)]
    #[validate(required, email)]
    email: String,
    #[validate(required)]
    password: Password,
    #[validate(required, max_length(255))]
    device_name: String,
    code: Option<Password>,
}

pub async fn store(
    auth: Auth<User>,
    two_factor: TwoFactor<User>,
    form: Valid<Login>,
) -> laravel::Result<Json<Value>> {
    let Some(user) = auth.validate(&form.email, &form.password).await? else {
        invalid!(email => "These credentials do not match our records.");
    };

    if user.has_two_factor() {
        let Some(code) = &form.code else {
            return Ok(Json(json!({ "two_factor": true })));
        };

        two_factor.verify(&user, code).await?;
    }

    let token = PersonalAccessToken::create(&user, &form.device_name).await?;

    Ok(Json(json!({ "token": token.plain_text() })))
}
```

Метод `two_factor.verify` проверяет коды из приложения-аутентификатора и коды восстановления, помечает код как использованный и ограничивает число попыток пятью в минуту, как при проверке кода в браузере. Если учётные данные или код неверны, Laravel возвращает ответ `422` с ошибкой валидации. Если попыток слишком много, Laravel возвращает ответ `429`. Получив token, приложение должно сохранить его в защищённом хранилище устройства и отправлять его в последующих запросах как [Bearer token](#protecting-routes).

<a name="logging-out"></a>
### Выход из аккаунта

Когда пользователь выходит из аккаунта на телефоне, отзывайте только тот token, который передал телефон. В обработчике защищённого маршрута API `DELETE /tokens/current` получите текущий token через `auth.token()`:

```rust
use laravel::auth::Auth;
use laravel::http::NoContent;
use laravel::prelude::*;

pub async fn destroy(auth: Auth<User>) -> laravel::Result<NoContent> {
    let token = auth.token().await?.or_abort(401)?;

    token.revoke().await?;

    Ok(NoContent)
}
```

Теперь приложение может удалить свою копию token. Для вызова `auth.logout()` нужна сессия браузера, которую этот метод завершает. Используйте его только на веб-маршруте выхода.

<a name="single-page-apps"></a>
## Аутентификация в одностраничных приложениях

Если ваше одностраничное приложение обращается к API Laravel, персональные token доступа не нужны. Это касается, например, фронтенда на Next.js, Nuxt.js, React или Vue. Для запросов фронтенда можно использовать встроенную в Laravel аутентификацию по сессии с помощью cookie. Она обеспечивает [защиту от CSRF](csrf.md) и позволяет не хранить учётные данные в хранилище браузера.

Чтобы запросы к маршрутам в `src/routes/api.rs` проходили аутентификацию по cookie сессии фронтенда, вызовите `stateful_api` в замыкании `with_middleware` в `src/app.rs`. Если к API обращается только ваш фронтенд, вызывать `auth.tokens()` и создавать таблицу `personal_access_tokens` не нужно:

```rust
Application::configure()
    .with_middleware(|middleware, _| {
        middleware.stateful_api();
    })
```

Для входа пользователей используйте обычный [маршрут входа](authentication.md#attempting-a-login), а маршруты API защитите с помощью `Authenticate`. Если сессия пользователя истечёт, защищённые маршруты API вернут ответ `401`, и фронтенд сможет перенаправить пользователя на страницу входа.

<a name="spa-logging-in"></a>
### Вход и защита от CSRF

Если фронтенд обслуживается отдельно от Laravel и его не рендерит маршрут `web`, при отправке POST-запроса на маршрут входа в браузере ещё не будет cookie для защиты от CSRF. Добавьте маршрут `GET` в `src/routes/web.rs`, к которому фронтенд сможет обратиться заранее, чтобы получить cookie `XSRF-TOKEN`:

```rust
use laravel::http::NoContent;

route.get("/csrf-cookie", async || NoContent);
```

Настройте HTTP-клиент так, чтобы он отправлял cookie и передавал URL-декодированное значение cookie `XSRF-TOKEN` в заголовке `X-XSRF-TOKEN` в запросах, которые меняют состояние. Если используете `fetch`, запросите cookie для защиты от CSRF перед отправкой учётных данных, затем указывайте `credentials: 'include'` в запросах к API:

```js
await fetch('https://api.example.com/csrf-cookie', {
    credentials: 'include',
});

const xsrfToken = decodeURIComponent(
    document.cookie
        .split('; ')
        .find((row) => row.startsWith('XSRF-TOKEN='))
        ?.split('=')[1] ?? '',
);

await fetch('https://api.example.com/login', {
    method: 'POST',
    credentials: 'include',
    headers: {
        'Content-Type': 'application/json',
        'X-XSRF-TOKEN': xsrfToken,
    },
    body: JSON.stringify({ email, password }),
});

const orders = await fetch('https://api.example.com/api/orders', {
    credentials: 'include',
}).then((response) => response.json());
```

<a name="sharing-the-session"></a>
### Общая сессия для нескольких поддоменов

Если у фронтенда и API один источник, домен для cookie сессии можно не задавать. Если фронтенд расположен на отдельном поддомене (например, `app.example.com` обращается к `api.example.com`), задайте `SESSION_DOMAIN=.example.com` в `.env`, чтобы одни и те же cookie были доступны на разных поддоменах.

В `src/config/cors.rs` укажите точный разрешённый источник фронтенда, задайте для `credentials` значение `true` и добавьте пути маршрутов входа, выхода и `/csrf-cookie` в список [путей CORS](routing.md#cors) вместе с `api/*`:

```rust
use laravel::config;
use laravel::config::cors::{Allowed, Cors};

#[config::section]
fn cors() -> Cors {
    Cors {
        paths: vec![
            "api/*".to_owned(),
            "csrf-cookie".to_owned(),
            "login".to_owned(),
            "logout".to_owned(),
        ],
        origins: Allowed::only(["https://app.example.com"]),
        credentials: true,
        ..Cors::default()
    }
}
```

> [!WARNING]
> Используйте общие cookie только на поддоменах, которые вы контролируете. Браузер отправляет cookie сессии на все поддомены указанного домена. На общем хостинге используйте собственный домен или обслуживайте приложение и API на одном хосте.

<a name="testing"></a>
## Тестирование

Чтобы проверить, к каким маршрутам можно обращаться с token, у которого есть определённые scope, используйте `acting_as` вместе с `with_scopes` в [функциональном тесте](testing.md). Создавать token в тесте не нужно:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_export_cannot_create_orders(
    app: Application,
) -> laravel::Result<()> {
    let user = User::factory().create().await?;

    app.post("/api/orders")
        .acting_as(&user)
        .with_scopes(["orders:read"])
        .await
        .assert_forbidden();

    Ok(())
}
```

Без `with_scopes` пользователю предоставляются все scope.
