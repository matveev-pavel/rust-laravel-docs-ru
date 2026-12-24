# Middleware

- [Введение](#introduction)
- [Определение middleware](#defining-middleware)
    - [Аргументы middleware](#middleware-arguments)
    - [Middleware и ответы](#middleware-and-responses)
- [Регистрация middleware](#registering-middleware)
    - [Глобальные middleware](#global-middleware)
    - [Назначение middleware маршрутам](#assigning-middleware-to-routes)
    - [Группы middleware](#middleware-groups)
    - [Исключение middleware](#excluding-middleware)
    - [Порядок выполнения](#ordering)
- [Параметры middleware](#middleware-parameters)
- [Middleware Laravel по умолчанию](#laravels-default-middleware)
    - [Настройка middleware по умолчанию](#customizing-the-defaults)
    - [Доверенные прокси](#trusting-proxies)
    - [Доверенные хосты](#trusting-hosts)
    - [Заголовки безопасности](#security-headers)
- [Ограничения](#limits)
    - [Размер тела запроса](#body-size)
    - [Тайм-ауты](#timeouts)
- [Ограничение частоты запросов](#rate-limiting)
- [Заголовки для cache](#cache-headers)
- [Слои Tower](#tower-layers)

<a name="introduction"></a>
## Введение

Middleware позволяют проверять и фильтровать HTTP-запросы, поступающие в приложение. Например, в Laravel есть middleware, который проверяет, вошёл ли пользователь в систему. Если пользователь не вошёл, middleware перенаправляет его на страницу входа в приложение. Если вошёл, middleware пропускает запрос к вашему обработчику.

Собственные middleware можно писать и для других задач, помимо аутентификации. Например, один может записывать в log все запросы к приложению, а другой — добавлять заголовок к каждому ответу. В Laravel есть несколько встроенных middleware, в том числе те, которые запускают сессию и защищают формы от межсайтовой подделки запросов. Свои middleware обычно размещают в каталоге `src/http/middleware` приложения.

<a name="defining-middleware"></a>
## Определение middleware

Middleware — это асинхронная функция с атрибутом `#[middleware]`. Она принимает запрос и `next`, через который запрос передаётся дальше по приложению, а возвращает ответ. Свои middleware можно хранить в `src/http/middleware`. Например, этот middleware пропускает запрос, только если в нём передан правильный token для API:

```rust
use laravel::http::{Next, Request, Response, middleware};

#[middleware]
pub async fn ensure_token_is_valid(request: Request, next: Next) -> laravel::Result<Response> {
    if request.header("x-api-token") != Some("my-secret-token") {
        laravel::abort!(403);
    }

    Ok(next.run(request).await)
}
```

Если token не совпадает с ожидаемым, middleware прерывает обработку запроса и возвращает ответ с кодом `403` и [страницей ошибки](errors.md). Если token верен, `next.run(request)` передаёт запрос дальше по приложению, а middleware возвращает полученный ответ. Если middleware никогда не возвращает ошибку, он может вернуть `Response` вместо `laravel::Result<Response>`.

> [!NOTE]
> В этом примере middleware читает только заголовок. Laravel читает тело запроса только при обращении к нему, поэтому middleware, которому нужны входные данные формы или JSON, должен сначала загрузить тело запроса. Подробнее об этом читайте в разделе [о входных данных в middleware](requests.md#input-in-middleware) руководства по запросам.

<a name="middleware-arguments"></a>
### Аргументы middleware

Middleware может принимать те же аргументы, что и обработчик: [сервис](container.md), [секцию конфигурации](configuration.md#your-own-config-sections), [параметр маршрута](routing.md#route-parameters) или вошедшего пользователя. Указывайте эти аргументы перед `request`. Например, этот middleware записывает в log, от какого пользователя поступил каждый запрос:

```rust
use laravel::auth::Auth;
use laravel::http::{Next, Request, Response, middleware};

#[middleware]
pub async fn log_user(
    auth: Auth<User>,
    request: Request,
    next: Next,
) -> laravel::Result<Response> {
    if let Some(user) = auth.user().await? {
        tracing::info!(user.id = user.id, path = request.path(), "Handling request");
    }

    Ok(next.run(request).await)
}
```

Учтите, что `log_user` может определить вошедшего пользователя только после запуска сессии, а глобальные middleware выполняются раньше. Поэтому не регистрируйте такой middleware глобально, а назначьте его маршрутам или добавьте в группу middleware `web`.

<a name="middleware-and-responses"></a>
### Middleware и ответы

Некоторые middleware выполняют свои действия после обработчика, например добавляют заголовок к каждому ответу. Код до вызова `next.run` выполняется перед обработчиком, а код после вызова — когда ответ уже готов. Например, этот middleware измеряет время обработки запроса и добавляет к ответу заголовок `Server-Timing`:

```rust
use std::time::Instant;

use laravel::http::{Next, Request, Response, middleware};

#[middleware]
pub async fn add_server_timing(request: Request, next: Next) -> Response {
    let started = Instant::now();

    let response = next.run(request).await;

    response.with_header("server-timing", format!("app;dur={}", started.elapsed().as_millis()))
}
```

Если middleware должен заменить тело ответа и при этом сохранить код состояния и такие заголовки, как `Retry-After` и `Set-Cookie`, вызовите `with_body`. Метод удаляет устаревшие заголовки, относящиеся к прежнему телу (например, `Content-Length`, `Content-Type` и `ETag`), и подставляет заголовки нового тела:

```rust
use laravel::http::{Next, middleware};
use laravel::prelude::*;
use serde_json::json;

#[middleware]
pub async fn wrap_not_found(request: Request, next: Next) -> Response {
    let response = next.run(request).await;

    if response.status() != StatusCode::NOT_FOUND {
        return response;
    }

    response
        .with_body(Json(json!({ "error": "Not found" })))
        .with_header("content-type", "application/problem+json")
}
```

Внутри middleware вызовите `response.error()`, чтобы проверить ответы, сформированные обработчиком ошибок Laravel, или изменить их формат. Подробнее о настройке ответов с ошибками читайте в [руководстве по обработке ошибок](errors.md#formatting-json-error-responses).

<a name="registering-middleware"></a>
## Регистрация middleware

<a name="global-middleware"></a>
### Глобальные middleware

Чтобы middleware выполнялся при каждом HTTP-запросе к приложению, добавьте его в конец списка глобальных middleware в `src/app.rs`, как в примере с `add_server_timing` выше:

```rust
use crate::http::middleware::add_server_timing;

Application::configure()
    .with_middleware(|middleware, _| {
        middleware.append(add_server_timing);
    })
```

`append` добавляет middleware в конец списка глобальных middleware, а `prepend` — в начало. Второй аргумент замыкания — конфигурация приложения, поэтому middleware можно добавлять только в определённых окружениях. В этом примере заголовок со временем обработки добавляется, только когда включён режим отладки:

```rust
.with_middleware(|middleware, config| {
    if config.app.debug {
        middleware.append(add_server_timing);
    }
})
```

<a name="assigning-middleware-to-routes"></a>
### Назначение middleware маршрутам

Большинство middleware нужны только на отдельных маршрутах. Чтобы назначить middleware маршруту или [группе маршрутов](routing.md#route-groups), вызовите `middleware` в файле маршрутов:

```rust
use laravel::auth::Authenticate;

route.get("/profile", profile::show).middleware(Authenticate);

route.middleware(Authenticate).group(|route| {
    route.get("/settings", settings::show);
});
```

Чтобы назначить сразу несколько middleware, передайте кортеж. Laravel выполняет их в том порядке, в котором вы их указали. В этом примере `Authenticate` проверяет, что пользователь вошёл, прежде чем `RequireVerifiedEmail` проверит его адрес электронной почты:

```rust
use laravel::auth::{Authenticate, RequireVerifiedEmail};

route.get("/billing", billing::show).middleware((Authenticate, RequireVerifiedEmail));
```

<a name="middleware-groups"></a>
### Группы middleware

Если нескольким маршрутам нужен один и тот же набор middleware (например, страницы оплаты доступны только вошедшим пользователям с подтверждённым адресом электронной почты), объедините эти middleware в `MiddlewareGroup`. Соберите группу в функции, а затем назначьте её маршрутам так же, как отдельный middleware:

```rust
use laravel::auth::{Authenticate, RequireVerifiedEmail};
use laravel::http::MiddlewareGroup;

pub fn verified() -> MiddlewareGroup {
    MiddlewareGroup::new().with(Authenticate).with(RequireVerifiedEmail)
}

pub fn routes(route: &mut Router) {
    route.prefix("/billing").middleware(verified()).group(|route| {
        // ...
    });
}
```

В Laravel также есть две встроенные группы. Для маршрутов из `src/routes/web.rs` выполняются middleware группы `web`, а для маршрутов из `src/routes/api.rs` — middleware группы `api`. Чтобы добавить middleware в одну из этих групп, вызовите `web` или `api` в `src/app.rs`. В примере ниже каждая веб-страница получает заголовок со временем обработки, а каждый запрос к API должен содержать действительный token:

```rust
.with_middleware(|middleware, _| {
    middleware.web(|web| {
        web.append(add_server_timing);
    });

    middleware.api(|api| {
        api.prepend(ensure_token_is_valid);
    });
})
```

<a name="excluding-middleware"></a>
### Исключение middleware

Иногда для маршрута нужно пропустить один из middleware его группы. Например, Stripe не может передавать CSRF token, когда отправляет webhook, поэтому на маршруте для webhook нужно отключить защиту от CSRF из группы `web`. Вызовите `without_middleware`, указав тип middleware:

```rust
use laravel::http::middleware::PreventRequestForgery;

route
    .post("/webhooks/stripe", webhooks::stripe)
    .without_middleware::<PreventRequestForgery>();
```

Если нескольким маршрутам нужно одно и то же исключение (например, всем маршрутам для webhook), вызовите `without_middleware` перед `group`. На маршрутах вложенных групп этот middleware тоже будет пропущен:

```rust
route.prefix("/webhooks").without_middleware::<PreventRequestForgery>().group(|route| {
    route.post("/stripe", webhooks::stripe);
    route.post("/github", webhooks::github);
});
```

Чтобы исключить middleware, который вы написали с атрибутом `#[middleware]`, передайте его функцию в качестве аргумента типа: `without_middleware::<ensure_token_is_valid>()`.

`without_middleware` не может исключить глобальный middleware. Глобальные middleware выполняются ещё до того, как Laravel определит, какому маршруту соответствует запрос. Чтобы изменить глобальный middleware, [замените или удалите](#customizing-the-defaults) его.

<a name="ordering"></a>
### Порядок выполнения

Когда запрос поступает на маршрут, middleware выполняются в таком порядке:

1. Глобальные middleware, которые выполняются при каждом запросе.
2. Группа middleware `web` или `api` в зависимости от того, где определён маршрут: в `src/routes/web.rs` или в `src/routes/api.rs`.
3. Middleware, назначенные [группе маршрутов](routing.md#route-groups), в которую входит маршрут. Если группы вложены, сначала выполняются middleware внешней группы, затем внутренней.
4. Middleware, назначенные непосредственно при определении маршрута (`route.get(..).middleware(Authenticate)`).

На каждом этапе middleware выполняются в том порядке, в котором вы их добавили. Ответ проходит через них в обратном порядке.

Глобальные middleware выполняются до того, как Laravel найдёт подходящий маршрут, поэтому они срабатывают даже для запросов, которым не соответствует ни один маршрут. Они также выполняются до того, как группа `web` запустит сессию, поэтому у них нет доступа ни к сессии, ни к вошедшему пользователю. Если middleware нужен доступ к сессии или пользователю, назначьте его маршрутам или добавьте в группу `web`, где он выполнится после `StartSession`.

<a name="middleware-parameters"></a>
## Параметры middleware

Некоторым middleware маршрут должен передать значение, например роль, необходимую пользователю для просмотра страницы. Указывайте такие параметры после `next`. Допустим, у каждого `User` есть `role`, а некоторые маршруты доступны только редакторам или администраторам:

```rust
use laravel::auth::Auth;
use laravel::http::{Next, Request, Response, middleware};

#[derive(Clone, Copy, PartialEq)]
pub enum Role {
    Editor,
    Admin,
}

#[middleware]
pub async fn ensure_role(
    auth: Auth<User>,
    request: Request,
    next: Next,
    role: Role,
) -> laravel::Result<Response> {
    let user = auth.user().await?;

    laravel::abort_unless(user.is_some_and(|user| user.role == role), 403)?;

    Ok(next.run(request).await)
}
```

Чтобы подключить `ensure_role` к маршруту, вызовите его с ролью, которую требует маршрут (`ensure_role(Role::Admin)`). Передавать `auth`, `request` и `next` самостоятельно не нужно: Laravel передаст их при поступлении запроса. В этом примере редакторы могут обновлять публикации, а удалять их могут только администраторы:

```rust
route.put("/posts/{post}", posts::update).middleware(ensure_role(Role::Editor));
route.delete("/posts/{post}", posts::destroy).middleware(ensure_role(Role::Admin));
```

Laravel клонирует параметры для каждого запроса, поэтому их типы должны реализовывать trait `Clone`.

<a name="laravels-default-middleware"></a>
## Middleware Laravel по умолчанию

В новом приложении Laravel уже зарегистрировано несколько middleware. Одни выполняются при каждом запросе, например убирают пробельные символы по краям значений полей формы или отвечают на кросс-доменные запросы к API. Другие работают только на маршрутах группы `web`. Они запускают сессию, шифруют cookie и защищают формы от межсайтовой подделки запросов. Настраивать их самостоятельно не нужно, но стоит знать, что делает каждый из них. Они выполняются в порядке, указанном в таблице:

| Middleware | Где выполняется | Что делает |
| --- | --- | --- |
| Доверенные прокси | Перед всеми остальными | Удаляет заголовки `X-Forwarded-*`, если запрос пришёл не через [доверенный прокси](#trusting-proxies). |
| `SecurityHeaders` | Глобально | Добавляет [заголовки безопасности](#security-headers) к каждому ответу. |
| `TrustHosts` | Глобально | Отклоняет запросы к [хостам, которые ваше приложение не обслуживает](#trusting-hosts). |
| `HandleCors` | Глобально | Отвечает на [кросс-доменные запросы](routing.md#cors) к API. |
| `SpoofMethods` | Глобально | Позволяет [HTML-формам](routing.md#form-method-spoofing) отправлять запросы `PUT`, `PATCH` и `DELETE`. |
| `TrimStrings` | Глобально | Удаляет пробельные символы по краям строковых входных данных, кроме паролей. |
| `ConvertEmptyStringsToNull` | Глобально | Заменяет пустые строки во входных данных на `null`. |
| `EncryptCookies` | `web` | Шифрует заданные вами [cookie](cookies.md) и расшифровывает их, когда они приходят обратно. |
| `StartSession` | `web` | Загружает [сессию](session.md) перед обработкой запроса и сохраняет её после. |
| `PreventRequestForgery` | `web` | Отклоняет межсайтовые запросы, которые меняют состояние. Подробнее в разделе о [защите от CSRF](csrf.md). |

<a name="customizing-the-defaults"></a>
### Настройка middleware по умолчанию

Иногда middleware по умолчанию нужно настроить иначе или он вообще не нужен. Например, может понадобиться отключить защиту от CSRF только для webhook, оставить пробельные символы по краям значения поля `secret` или оставить пустые строки без изменений. `replace` ставит на место исходного middleware тот же middleware с другими настройками, а `remove` удаляет его. Оба метода ищут middleware среди глобальных middleware и в группах `web` и `api`. Если middleware есть в нескольких списках (например, одновременно в группах `web` и `api`), Laravel заменит или удалит его в каждом из них:

```rust
use laravel::http::middleware::{ConvertEmptyStringsToNull, PreventRequestForgery, TrimStrings};

.with_middleware(|middleware, _| {
    middleware.replace(PreventRequestForgery::new().except(["webhooks/*"]));
    middleware.replace(TrimStrings::except(["secret"]));
    middleware.remove::<ConvertEmptyStringsToNull>();
})
```

Замыкание `with_middleware` выполняется после того, как все [пакеты](packages.md#service-providers) добавят свои middleware, поэтому `replace` и `remove` можно применять и к middleware пакетов.

<a name="trusting-proxies"></a>
### Доверенные прокси

Если приложение работает за балансировщиком нагрузки, который завершает TLS-соединение, он передаёт сведения об исходном запросе в заголовках `X-Forwarded-*`. В них указаны IP-адрес клиента и то, использовал ли он HTTPS. Такие заголовки может отправить любой клиент, поэтому Laravel учитывает их, только если запрос пришёл через доверенный прокси. Если доверенный прокси не настроен, `request.ip()` возвращает адрес балансировщика нагрузки, а URL начинаются с `http://`.

Укажите IP-адреса или сети балансировщика нагрузки в `src/app.rs`:

```rust
.with_middleware(|middleware, _| {
    middleware.trust_proxies(["10.0.0.0/8"]);
})
```

Если адрес балансировщика нагрузки неизвестен, можно указать `"*"`, чтобы доверять прокси, от которого приложение получило запрос. IP-адресом клиента тогда считается адрес, который видел этот прокси: последний адрес в `X-Forwarded-For`, отличный от собственного адреса прокси. Более ранние адреса мог указать сам клиент, поэтому Laravel их игнорирует.

В [Laravel Cloud](https://laravel.com/cloud) ничего настраивать не нужно. Если вы сами не перечислите прокси, Laravel будет доверять прокси, от которого приложение получает запрос, как при настройке `"*"`.

По умолчанию Laravel учитывает все заголовки `X-Forwarded-*`, которые отправляет доверенный прокси, в том числе `X-Forwarded-Host`. Этот заголовок заменяет хост запроса. Некоторые прокси сами задают `X-Forwarded-For`, но передают `X-Forwarded-Host` в том виде, в каком его прислал клиент. В этом случае клиент может выбрать хост для URL, которые генерирует приложение. Если ваш прокси работает так, укажите с помощью `trust_forwarded_headers` только те заголовки, которые он задаёт сам:

```rust
.with_middleware(|middleware, _| {
    middleware.trust_proxies(["10.0.0.0/8"]);
    middleware.trust_forwarded_headers(["X-Forwarded-For", "X-Forwarded-Proto"]);
})
```

Laravel удаляет из каждого запроса заголовки этого семейства, которых нет в списке. В этом примере `request.ip()` по-прежнему возвращает адрес клиента, а `request.origin()` использует хост, который прокси передал в заголовке `Host`.

> [!WARNING]
> Если запросы проходят через несколько прокси (например, через CDN перед балансировщиком нагрузки), при настройке `"*"` IP-адресом клиента окажется адрес предпоследнего прокси. Перечислите сети всех прокси, чтобы Laravel пропустил их адреса и нашёл адрес клиента.

<a name="trusting-hosts"></a>
### Доверенные хосты

Laravel строит абсолютные URL (например, ссылки для сброса пароля) по хосту из запроса, поэтому поддельный заголовок `Host` может направить эти ссылки на другой сайт. В production Laravel обслуживает только запросы к хосту из `APP_URL` и его поддоменам. На запросы к другим хостам он отвечает `400 Bad Request`. В окружениях `local` и `testing` Laravel не проверяет хосты.

Если приложение обслуживает и другие хосты, перечислите их. Этот список заменяет список по умолчанию, поэтому включите в него и хост из `APP_URL`. `*.example.com` означает все поддомены `example.com`, но не сам `example.com`:

```rust
.with_middleware(|middleware, _| {
    middleware.trust_hosts(["example.com", "*.example.com", "example.org"]);
})
```

<a name="security-headers"></a>
### Заголовки безопасности

Laravel автоматически добавляет два заголовка безопасности ко всем ответам, включая страницы ошибок и статические файлы из `public/`. Эти заголовки защищают пользователей от кликджекинга и определения MIME-типа по содержимому:

| Заголовок | Что делает |
| --- | --- |
| `X-Frame-Options: SAMEORIGIN` | Запрещает другим сайтам встраивать ваши страницы в `<iframe>` и разрешает встраивание с того же источника. |
| `X-Content-Type-Options: nosniff` | Указывает браузерам использовать заданный вами заголовок `Content-Type` вместо определения типа ответа по содержимому. |

Если такой заголовок уже есть в ответе, Laravel сохраняет указанное вами значение. Если заголовки безопасности уже настраивает обратный прокси или CDN, глобальный middleware `SecurityHeaders` можно отключить с помощью `middleware.remove::<SecurityHeaders>()`.

Иногда отдельную страницу, например общедоступный виджет, нужно встраивать на других сайтах. Пока `SecurityHeaders` входит в список глобальных middleware, исключить его для отдельного маршрута через `without_middleware` нельзя. Перенесите `SecurityHeaders` из списка глобальных middleware в группу `web` (и в `api`, если эти заголовки нужны и в ответах API). Сделайте это в `src/app.rs`:

```rust
// src/app.rs
use laravel::http::middleware::SecurityHeaders;

.with_middleware(|middleware, _| {
    middleware
        .remove::<SecurityHeaders>()
        .web(|web| {
            web.prepend(SecurityHeaders);
        })
        .api(|api| {
            api.prepend(SecurityHeaders);
        });
})
```

Затем исключите `SecurityHeaders` для маршрута страницы, которую можно встраивать. Сделайте это в `src/routes/web.rs`:

```rust
// src/routes/web.rs
route.get("/widget", widget::show).without_middleware::<SecurityHeaders>();
```

Учтите, что после переноса `SecurityHeaders` из списка глобальных middleware этих заголовков больше не будет в ответах со статическими файлами из `public/` и в ответах с кодом `404` на запросы, которым не соответствует ни один маршрут.

<a name="limits"></a>
## Ограничения

Для каждого маршрута ограничены размер тела запроса и время его обработки. Значения по умолчанию подходят большинству маршрутов, но для загрузки видео или большого экспорта может понадобиться увеличить лимиты. Каждое ограничение — это middleware, поэтому его можно задать глобально, для группы или для отдельного маршрута. Если одно и то же ограничение задано в нескольких местах, Laravel использует настройку, ближайшую к маршруту.

<a name="body-size"></a>
### Размер тела запроса

Если тело запроса считывается в память (например, при обработке JSON или данных формы), его размер ограничен 2 МБ. Для формы в формате multipart предел составляет 16 МБ, а файлы записываются на диск по мере поступления. Если тело запроса превышает предел, Laravel возвращает `413 Content Too Large` до выполнения middleware и обработчика маршрута, даже если тело запроса никто не читает. В форме может быть не более 1 000 полей и не более 20 загружаемых файлов. Эти пределы можно увеличить через переменные окружения `SERVER_MAX_INPUT_VARS` и `SERVER_MAX_FILE_UPLOADS`. Для тела запроса в формате JSON суммарная длина всех ключей не может превышать десятикратное значение `LimitBody` для маршрута. По умолчанию этот предел составляет 20 МБ. При подсчёте длины каждого вложенного ключа учитывается и длина всех его родительских ключей. При превышении лимита Laravel возвращает `413`.

`LimitBody` ограничивает размер тела запроса, которое считывается в память, а `LimitUploads` — размер формы в формате multipart:

```rust
use laravel::http::middleware::{LimitBody, LimitUploads};

route.post("/videos", videos::store).middleware(LimitUploads::megabytes(500));
route.post("/imports", imports::store).middleware(LimitBody::megabytes(10));
```

У обоих есть метод `bytes(..)` для задания точного размера и метод `none()` для снятия ограничения на маршрутах, которые сами читают тело запроса потоком. Чтобы изменить ограничения для всех маршрутов, добавьте эти middleware в конец списка глобальных middleware в `src/app.rs`:

```rust
.with_middleware(|middleware, _| {
    middleware
        .append(LimitBody::megabytes(8))
        .append(LimitUploads::megabytes(64));
})
```

<a name="timeouts"></a>
### Тайм-ауты

Обработка запроса может занимать до 30 секунд. Если она длится дольше, Laravel возвращает `503 Service Unavailable`. Чтобы дать маршруту больше времени, задайте `Timeout`:

```rust
use laravel::http::middleware::Timeout;

route.get("/reports/export", reports::export).middleware(Timeout::after(2.minutes()));
```

`Timeout::none()` снимает ограничение, например для маршрутов длительного опроса. Тайм-аут перестаёт действовать, как только обработчик возвращает результат, поэтому [потоковый ответ](responses.md#streamed-responses) может передаваться и дольше заданного времени.

<a name="rate-limiting"></a>
## Ограничение частоты запросов

Некоторыми маршрутами легко злоупотребить, например маршрутом формы обратной связи, которая отправляет вам письмо, или ресурсоёмким endpoint API. Чтобы защитить такие маршруты, ограничьте число запросов от каждого клиента, добавив к маршруту middleware `Throttle`. Как только клиент превысит лимит, Laravel будет отвечать `429 Too Many Requests`, пока не пройдёт достаточно времени. Например, этот маршрут принимает от каждого клиента до 60 сообщений в минуту:

```rust
use laravel::http::middleware::Throttle;

route.post("/messages", messages::store).middleware(Throttle::per_minute(60));
```

Подробнее, в том числе о том, как ограничивать каждого пользователя отдельно и как выбирать лимит для каждого запроса, читайте в [документации по ограничению частоты запросов](rate-limiting.md).

<a name="cache-headers"></a>
## Заголовки для cache

Некоторые страницы, например страница с ценами, выглядят одинаково для всех посетителей. Чтобы браузеры и CDN могли хранить ответы маршрута в cache, добавьте `CacheHeaders` к маршруту или группе. Методы этого middleware соответствуют следующим директивам `Cache-Control`: `public`, `private`, `no_cache`, `no_store`, `must_revalidate`, `immutable`, `max_age` и `s_maxage`. При использовании `etag` браузер, у которого уже есть содержимое ответа, получает `304 Not Modified` без тела ответа:

```rust
use laravel::http::middleware::CacheHeaders;

route
    .get("/pricing", pages::pricing)
    .middleware(CacheHeaders::new().public().max_age(5.minutes()).etag());
```

`CacheHeaders` меняет только успешные ответы на запросы `GET` и `HEAD`, поэтому страницы ошибок никогда не сохраняются в cache.

> [!WARNING]
> Группа `web` устанавливает в ответах cookie, в том числе cookie сессии. Такие ответы не следует хранить в общих cache. Используйте `public` только на маршрутах вне группы `web`, например на маршрутах API.

<a name="tower-layers"></a>
## Слои Tower

Laravel построен на Axum, поэтому любой слой Tower можно использовать как middleware. Добавьте crate слоя в `Cargo.toml`, например `tower-http` с feature `compression-gzip`, и оберните слой вызовом `layer`:

```rust
use laravel::http::layer;
use tower_http::compression::CompressionLayer;

.with_middleware(|middleware, _| {
    middleware.append(layer(CompressionLayer::new()));
})
```

Чтобы удалить слой, добавленный таким способом, укажите его тип: `middleware.remove::<CompressionLayer>()`.
