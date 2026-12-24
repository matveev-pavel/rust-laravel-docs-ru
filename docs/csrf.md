# Защита от CSRF

- [Введение](#introduction)
- [Как Laravel защищает ваше приложение](#how-laravel-protects-your-application)
- [Отправка token](#sending-the-token)
    - [Формы](#forms)
    - [JavaScript и Inertia](#javascript-and-inertia)
- [Исключение URI из защиты](#excluding-uris-from-protection)
- [Приём запросов с поддоменов](#accepting-requests-from-subdomains)

<a name="introduction"></a>
## Введение

Межсайтовая подделка запросов (CSRF) — атака, при которой сторонний сайт заставляет браузер вошедшего пользователя отправить запрос вашему приложению. Допустим, в приложении есть маршрут `/user/email`, который принимает запрос `POST` для смены адреса электронной почты пользователя. Без защиты вредоносный сайт может разместить у себя форму с адресом электронной почты злоумышленника и отправить её по этому маршруту сразу при загрузке страницы:

```html
<form action="https://your-application.com/user/email" method="POST">
    <input type="email" name="email" value="malicious-email@example.com">
</form>

<script>
    document.forms[0].submit();
</script>
```

Браузер отправляет вместе с запросом cookie сессии пользователя. Поэтому, если злоумышленник заманит кого-нибудь из ваших пользователей на эту страницу, приложение заменит адрес электронной почты пользователя на адрес злоумышленника.

Laravel по умолчанию защищает ваше приложение от таких запросов. В [группу middleware](middleware.md#middleware-groups) `web` входит middleware, который проверяет все запросы, кроме запросов `GET`, `HEAD` и `OPTIONS`. Запросы с этими тремя методами никогда не проверяются, поэтому убедитесь, что маршруты, которые их обрабатывают, не меняют данные.

<a name="how-laravel-protects-your-application"></a>
## Как Laravel защищает ваше приложение

Middleware `PreventRequestForgery` из группы `web` проверяет каждый запрос в два этапа:

1. Если браузер указал в заголовке `Sec-Fetch-Site`, что у запроса и приложения один источник, middleware пропускает запрос. Современные браузеры отправляют этот заголовок по HTTPS, поэтому уже на этом этапе проходят почти все запросы с ваших собственных страниц.
2. В остальных случаях запрос должен содержать CSRF token, который хранится в [сессии](session.md) пользователя. Если в запросе нет token или он не совпадает с сохранённым, middleware отклоняет запрос и возвращает ответ с кодом `403` и заголовком `X-CSRF-Error: token-mismatch`.

Сторонний сайт не может прочитать token пользователя, поэтому не сможет подделать запрос с этим token. Laravel также меняет token при каждом входе пользователя в систему и выходе из неё.

Если ваше приложение использует [Inertia](inertia.md), вместо страницы ошибки `403` можно вернуть пользователей к форме и показать им сообщение. Подробнее об этом читайте в разделе о [страницах с истёкшим сроком действия](inertia.md#expired-pages) руководства по Inertia.

<a name="sending-the-token"></a>
## Отправка token

Большинство запросов с ваших страниц проходят проверку по заголовку `Sec-Fetch-Site`, и `PreventRequestForgery` не приходится проверять их CSRF token. Однако старые браузеры не отправляют заголовок `Sec-Fetch-Site`, а по обычному HTTP его не отправляет ни один браузер. Поэтому в таких запросах нужно передавать token. Чтобы все запросы работали, передавайте CSRF token из всех форм и во всех запросах из JavaScript.

<a name="forms"></a>
### Формы

HTML-форма отправляет token в скрытом поле `_token`. Добавлять это поле вручную не нужно. Вызовите `csrf_field()` внутри формы в [представлении](templates.md#forms-and-csrf), и Laravel выведет скрытое поле с текущим token:

```html
<form method="POST" action="/profile">
    {{ csrf_field() }}

    <!-- Renders <input type="hidden" name="_token" value="..."> -->
</form>
```

<a name="javascript-and-inertia"></a>
### JavaScript и Inertia

В группе `web` middleware `PreventRequestForgery` записывает CSRF token в cookie `XSRF-TOKEN`. Axios и [Inertia](inertia.md) читают это cookie и автоматически отправляют его значение обратно в заголовке `X-XSRF-TOKEN`.

Некоторые клиенты, например встроенный в браузер `fetch`, не читают это cookie. Для таких клиентов передавайте token в заголовке `X-CSRF-TOKEN`. Сначала выведите token в теге `<meta>` в представлении макета с помощью `csrf_token()`:

```html
<meta name="csrf-token" content="{{ csrf_token() }}">
```

Затем считывайте значение тега при каждой отправке запроса. Считать его один раз при загрузке страницы недостаточно: при входе пользователя в систему token меняется.

```js
fetch("/messages", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "X-CSRF-TOKEN": document.querySelector('meta[name="csrf-token"]').content,
    },
    body: JSON.stringify({ body: "Hello!" }),
});
```

<a name="excluding-uris-from-protection"></a>
## Исключение URI из защиты

Иногда нужно исключить некоторые URI из защиты от CSRF. Например, если вы обрабатываете платежи через Stripe и используете его webhook, серверы Stripe отправляют POST-запросы напрямую вашему приложению и не могут узнать CSRF token пользователя. Если поставщик сервиса подписывает запросы, проверяйте их по подписи.

Сессия для webhook нужна редко, поэтому маршрут для него обычно лучше разместить в `src/routes/api.rs`. Laravel пропускает проверку CSRF для запросов к API, которые обрабатываются без сохранения состояния, даже если вы [включите сессии для фронтенда](api-authentication.md#single-page-apps). Если вы хотите оставить webhook в `src/routes/web.rs`, можно исключить его из проверки `PreventRequestForgery`.

Чтобы исключить сразу несколько URI, например все маршруты для webhook, замените в `src/app.rs` middleware `PreventRequestForgery` на экземпляр со списком URI, которые нужно пропускать. Подстановочный знак `*` соответствует любому фрагменту URI, поэтому `stripe/*` исключает из проверки `/stripe/webhook`, `/stripe/refunds` и все остальные URI внутри `/stripe`:

```rust
use laravel::http::middleware::PreventRequestForgery;

.with_middleware(|middleware, _| {
    middleware.replace(
        PreventRequestForgery::new().except(["stripe/*", "webhooks/*"]),
    );
})
```

Если нужно исключить только один маршрут, можно вызвать `without_middleware` при его определении в файле маршрутов. Так исключение будет рядом с маршрутом, к которому относится:

```rust
use laravel::http::middleware::PreventRequestForgery;

route
    .post("/stripe/webhook", webhooks::stripe)
    .without_middleware::<PreventRequestForgery>();
```

<a name="accepting-requests-from-subdomains"></a>
## Приём запросов с поддоменов

Некоторые приложения работают на нескольких поддоменах, которые отправляют друг другу POST-запросы. Например, страница на `dashboard.example.com` может отправить форму на `example.com`. Браузер помечает такой запрос как пришедший с того же сайта. Источник у запроса другой, поэтому `PreventRequestForgery` проверяет в нём CSRF token. Чтобы пропускать запросы с других ваших поддоменов без token, замените middleware в `src/app.rs` на экземпляр с вызовом `allow_same_site`:

```rust
use laravel::http::middleware::PreventRequestForgery;

.with_middleware(|middleware, _| {
    middleware.replace(PreventRequestForgery::new().allow_same_site());
})
```
