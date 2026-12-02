# Cookies

- [Введение](#introduction)
- [Чтение cookie](#reading-cookies)
- [Отправка cookie](#sending-cookies)
    - [Атрибуты cookie](#cookie-attributes)
    - [Удаление cookie](#deleting-cookies)
- [Cookie и шифрование](#cookies-and-encryption)
    - [Исключение cookie из шифрования](#excluding-cookies-from-encryption)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Cookie позволяют приложению хранить небольшие объёмы данных в браузере посетителя и читать их при последующих запросах. Например, можно запомнить, какую цветовую тему выбрал посетитель или закрыл ли он ознакомительный тур по продукту. Входящие cookie читайте из `Request`, а исходящие добавляйте в ответ, который возвращает обработчик.

На маршрутах из группы middleware `web` cookie автоматически шифруются и подписываются, чтобы посетители не могли их прочитать или подменить. Маршруты вне группы `web`, например маршруты из `src/routes/api.rs`, отправляют cookie без шифрования. Данные, которые должны оставаться на сервере, храните в [сессии](session.md).

<a name="reading-cookies"></a>
## Чтение cookie

Чтобы получить cookie из входящего запроса, вызовите метод `cookie` у `Request`. Он возвращает `Option<String>`, а если браузер не отправил это cookie — `None`:

```rust
use laravel::prelude::*;

pub async fn show(request: Request) -> String {
    let theme = request.cookie("theme").unwrap_or_else(|| "light".to_owned());

    format!("Your theme is {theme}")
}
```

На маршрутах из группы middleware `web` метод `request.cookie(...)` автоматически возвращает расшифрованное значение. Если клиент изменил значение cookie и его не удалось расшифровать, метод `cookie` вернёт `None`.

<a name="sending-cookies"></a>
## Отправка cookie

Чтобы добавить cookie в исходящий ответ, вызовите метод `with_cookie`. Если передать кортеж `(name, value)`, создастся сессионное cookie, которое будет действовать до закрытия браузера:

```rust
use laravel::prelude::*;

pub async fn update() -> Response {
    Response::new("Saved").with_cookie(("theme", "dark"))
}
```

Метод `with_cookie` поддерживают все типы ответов, включая перенаправления, представления и `Json`. Например, если обработчик после обновления настроек перенаправляет пользователя, cookie можно добавить прямо в `Redirect`:

```rust
pub async fn update() -> Redirect {
    Redirect::to("/settings").with_cookie(("theme", "dark"))
}
```

Если ответ уже содержит cookie с тем же именем, путём и доменом, новое cookie его заменит. [Middleware](middleware.md) тоже может добавлять cookie в ответ, который возвращает `next.run(request)`.

<a name="cookie-attributes"></a>
### Атрибуты cookie

Чтобы задать время жизни cookie или изменить его атрибуты, создайте `Cookie` и передайте его вместо кортежа. Время жизни задаётся [промежутком времени](time.md), например `30.days()`:

```rust
use laravel::cookie::{Cookie, SameSite};
use laravel::prelude::*;

pub async fn update() -> Response {
    Response::new("Saved")
        .with_cookie(Cookie::new("theme", "dark").max_age(30.days()))
        .with_cookie(Cookie::new("cookie_consent", "accepted").forever())
        .with_cookie(Cookie::new("embed", "1").same_site(SameSite::None).secure(true))
}
```

| Метод | Атрибут | Действие |
| --- | --- | --- |
| `max_age(span)` | `Max-Age` | Хранит cookie в течение указанного промежутка времени. |
| `expires(time)` | `Expires` | Хранит cookie до указанного момента, например до `laravel::now().end_of_day()?`. |
| `forever()` | `Max-Age` | Хранит cookie 400 дней. Это максимальный срок, который допускают браузеры. |
| `path(path)`, `domain(domain)` | `Path`, `Domain` | Задают путь и домен, для которых браузер отправляет cookie. |
| `secure(bool)` | `Secure` | Браузер отправляет cookie только по HTTPS. |
| `http_only(bool)` | `HttpOnly` | Скрывает cookie от JavaScript. Передайте `false`, чтобы скрипты могли его прочитать. |
| `same_site(SameSite)` | `SameSite` | Определяет, отправляет ли браузер cookie с запросами с других сайтов. Возможные значения — `Lax`, `Strict` и `None`. |

Если вы не переопределили атрибуты, новые cookie получают значения `Path`, `Domain`, `Secure` и `SameSite` по умолчанию из [конфигурации сессии](session.md#configuration), а `HttpOnly` включён. Эти значения безопасны для большинства cookie, поэтому обычно достаточно задать время жизни.

<a name="deleting-cookies"></a>
### Удаление cookie

Чтобы удалить cookie из браузера, вызовите метод `without_cookie` у ответа. Laravel отправит вместо него cookie с истёкшим сроком действия, и браузер удалит исходное cookie:

```rust
use laravel::prelude::*;

pub async fn dismiss() -> Response {
    Response::new("Dismissed").without_cookie("tour")
}
```

Если для cookie изначально указали собственный путь или домен, браузер удалит его, только если путь и домен у cookie для удаления совпадают с исходными. В этом случае передайте `Cookie` с этими атрибутами:

```rust
use laravel::cookie::Cookie;

Response::new("Dismissed").without_cookie(Cookie::new("tour", "").path("/admin"))
```

<a name="cookies-and-encryption"></a>
## Cookie и шифрование

Middleware `EncryptCookies` выполняется первым в [группе middleware](middleware.md#middleware-groups) `web` и шифрует все исходящие cookie [ключом шифрования](encryption.md#configuration) приложения. Когда браузер отправляет эти cookie с последующими запросами, `EncryptCookies` расшифровывает их до вызова обработчика. Если посетитель изменил cookie и его не удаётся расшифровать, `EncryptCookies` отбрасывает его, а `request.cookie(...)` возвращает `None`.

> [!WARNING]
> `EncryptCookies` шифрует cookie только в ответах, которые проходят через него на обратном пути. Middleware вне группы `web`, например глобальный middleware, отправляет свои cookie без шифрования.

<a name="excluding-cookies-from-encryption"></a>
### Исключение cookie из шифрования

Иногда cookie нужно прочитать из JavaScript или другого приложения. Например, скрипт может прочитать cookie, чтобы применить цветовую тему посетителя до отрисовки страницы. Чтобы исключить отдельные cookie из шифрования, замените `EncryptCookies` внутри `with_middleware` в `src/app.rs`:

```rust
use laravel::cookie::EncryptCookies;
use laravel::prelude::*;

Application::configure()
    .with_middleware(|middleware, _| {
        middleware.replace(EncryptCookies::except(["theme"]));
    })
```

Чтобы JavaScript мог прочитать cookie в браузере, при добавлении cookie в ответ также отключите `HttpOnly`:

```rust
Response::new("Saved").with_cookie(Cookie::new("theme", "dark").http_only(false))
```

> [!WARNING]
> Исключайте из шифрования только cookie без конфиденциальных данных. Посетители могут читать и изменять незашифрованные cookie, поэтому всегда относитесь к их значениям как к недоверенным входным данным.

<a name="testing"></a>
## Тестирование

В тестах отправляйте cookie с запросом через `cookie`, а для исходящих cookie используйте assertion `assert_cookie` и `assert_cookie_expired`. И при отправке, и при проверке используются незашифрованные значения, поэтому самостоятельно шифровать или расшифровывать cookie не нужно:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_theme_can_be_changed(app: Application) {
    app.get("/").cookie("theme", "dark").await.assert_see("Your theme is dark");

    app.post("/theme").await.assert_cookie("theme", "dark");

    app.post("/tour/dismiss").await.assert_cookie_expired("tour");
}
```

Подробнее о том, как передавать cookie из ответа в следующий запрос с помощью `with_cookies_from`, читайте в разделе [о cookie и сессиях](testing.md#cookies-and-sessions) руководства по тестированию.
