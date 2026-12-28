# Сброс пароля

- [Введение](#introduction)
- [Подготовка приложения](#preparing-your-application)
- [Маршрутизация](#routing)
- [Отправка ссылок для сброса пароля](#sending-reset-links)
- [Сброс пароля](#resetting-the-password)
    - [Вход после сброса пароля](#logging-in-after-a-reset)
    - [Проверка ссылки перед показом формы](#checking-a-link)
- [Настройка письма для сброса пароля](#customizing-the-reset-email)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

С помощью extractor `Passwords<User>` Laravel может создавать и проверять token сброса пароля, отправлять письма со ссылками для сброса и обновлять пароли пользователей. Маршруты и формы вы определяете в приложении.

Сначала настройте [аутентификацию](authentication.md), чтобы пользователи могли войти в приложение.

<a name="preparing-your-application"></a>
## Подготовка приложения

Laravel отправляет письма для сброса пароля через [почтовую систему](mail.md), передавая пользователя в `mail::to(&user)`. Чтобы использовать `User` в качестве получателя, реализуйте `From<&User> for Address` в `src/models/user.rs` (см. раздел «[Получатели](mail.md#recipients)»):

```rust
use laravel::mail::Address;

impl From<&User> for Address {
    fn from(user: &User) -> Self {
        Address::new(&user.email).with_name(&user.name)
    }
}
```

Письма для сброса пароля [ставятся в queue](mail.md#queueing-mail), поэтому Laravel отвечает на запрос, не дожидаясь почтового сервиса. Чтобы письма отправлялись, должен работать [queue worker](queues.md#running-the-worker).

Laravel хранит token сброса пароля в хранилище [cache](cache.md), выбранном по умолчанию. Если у вас несколько серверов, используйте общее для них хранилище, например `database` или `redis`. Хранилище `memory` для этого не подходит.

Хост в ссылке для сброса пароля берётся из запроса. В production Laravel отвечает только на запросы к хосту, указанному в `APP_URL`, и его поддоменам. Поэтому подмена заголовка `Host` не позволит направить пользователя по ссылке на другой сайт. Если приложение обслуживает и другие домены, добавьте их в список [доверенных хостов](middleware.md#trusting-hosts).

<a name="routing"></a>
## Маршрутизация

Для сброса пароля нужны четыре маршрута: два для показа формы запроса ссылки и отправки самой ссылки, ещё два для показа формы сброса и сохранения нового пароля. Добавьте их к маршрутам `web` и назначьте им middleware `RedirectIfAuthenticated`, который перенаправит уже вошедшего пользователя на его главную страницу:

```rust
use laravel::auth::RedirectIfAuthenticated;

route.middleware(RedirectIfAuthenticated).group(|route| {
    route.get("/forgot-password", passwords::show_forgot_password);
    route.post("/forgot-password", passwords::send_reset_link);
    route.get("/reset-password/{token}", passwords::show_reset_password);
    route.post("/reset-password", passwords::reset_password);
});
```

<a name="sending-reset-links"></a>
## Отправка ссылок для сброса пароля

На странице запроса ссылки для сброса пароля покажите форму с полем `email`. Когда пользователь отправит форму, валидируйте адрес электронной почты и передайте его методу `send_reset_link`. Он отправит пользователю письмо со ссылкой на страницу сброса пароля:

```rust
use laravel::auth::Passwords;
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct ForgotPassword {
    #[transform(lowercase)]
    #[validate(required, email)]
    email: String,
}

pub async fn show_forgot_password() -> Page {
    inertia::render("Auth/ForgotPassword", props! {})
}

pub async fn send_reset_link(
    passwords: Passwords<User>,
    Valid(form): Valid<ForgotPassword>,
) -> laravel::Result<Redirect> {
    passwords.send_reset_link(&form.email).await?;

    Ok(
        Redirect::back()
            .with("status", "If that email has an account, we've sent it a reset link."),
    )
}
```

Если пользователя с таким адресом нет, `send_reset_link` не отправляет письмо и возвращает тот же результат, что и при отправке. По ответу нельзя узнать, существует ли учётная запись. Показывайте одно и то же сообщение о результате в обоих случаях. Если пользователь запросит ещё одну ссылку в течение 60 секунд, `send_reset_link` не отправит новое письмо; если он запросит её позже, новая ссылка заменит предыдущую.

<a name="resetting-the-password"></a>
## Сброс пароля

При переходе по ссылке из письма вызывается обработчик, который вы [пометили](authentication.md#marking-pages) атрибутом `#[laravel::auth::page(reset_password)]`. В параметре маршрута `{token}` передаётся token сброса пароля, а адрес электронной почты — в строке запроса, как в `https://acme.test/reset-password/4Fq…?email=taylor%40laravel.com`.

На странице сброса пароля покажите форму с полями для адреса электронной почты, нового пароля и его подтверждения. Поместите token в скрытое поле. Когда пользователь отправит форму, передайте её значения методу `reset`:

```rust
use laravel::auth::Passwords;
use laravel::hash::Password;
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct ResetPassword {
    #[validate(required)]
    token: String,
    #[transform(lowercase)]
    #[validate(required, email)]
    email: String,
    #[validate(required, password, confirmed)]
    password: Password,
}

#[laravel::query]
pub struct ResetLink {
    #[default]
    email: String,
}

#[laravel::auth::page(reset_password)]
pub async fn show_reset_password(
    Params(token): Params<String>,
    Query(ResetLink { email }): Query<ResetLink>,
) -> Page {
    inertia::render(
        "Auth/ResetPassword",
        props! { "token" => token, "email" => email },
    )
}

pub async fn reset_password(
    passwords: Passwords<User>,
    Valid(form): Valid<ResetPassword>,
) -> laravel::Result<Redirect> {
    passwords.reset(&form.email, &form.token, &form.password).await?;

    Ok(redirect!(auth::show_login).with("status", "Your password has been reset."))
}
```

Сделайте поле с адресом электронной почты доступным только для чтения и задайте ему `autocomplete="username"`, чтобы менеджер паролей сохранил новый пароль для этой учётной записи.

`reset` проверяет token сброса пароля, сохраняет новый пароль и возвращает пользователя. Каждый token можно использовать только один раз, и действует он 60 минут. Если token недействителен или срок его действия истёк, `reset` возвращает ошибку валидации для поля `email` с сообщением `"This password reset token is invalid."`. Отображайте ошибки для этого поля. При сбросе, как и при [смене пароля](authentication.md#changing-a-password), Laravel завершает сессии пользователя на всех устройствах.

<a name="logging-in-after-a-reset"></a>
### Вход после сброса пароля

`reset` сам по себе не выполняет вход. Чтобы сразу выполнить вход без перенаправления на страницу входа, передайте пользователя, которого возвращает `reset`, методу `login`. Вызовите `with_two_factor()`, чтобы пользователям, которые включили [двухфакторную аутентификацию](two-factor-authentication.md), по-прежнему нужно было вводить код:

```rust
use laravel::auth::{Auth, Passwords};
use laravel::prelude::*;

pub async fn reset_password(
    passwords: Passwords<User>,
    auth: Auth<User>,
    Valid(form): Valid<ResetPassword>,
) -> laravel::Result<Redirect> {
    let user = passwords.reset(&form.email, &form.token, &form.password).await?;

    auth.login(&user).with_two_factor().await?;

    Ok(redirect!(dashboard::show))
}
```

<a name="checking-a-link"></a>
### Проверка ссылки перед показом формы

Пользователь может открыть ссылку, срок действия которой истёк или которой уже воспользовались. Чтобы сообщить ему об этом до ввода нового пароля, вызовите `validate` на странице сброса пароля. Метод возвращает найденного пользователя. Проверка не расходует token сброса пароля. Если ссылка недействительна, можно проверить, имеет ли ошибка тип `InvalidResetToken`:

```rust
use laravel::auth::{InvalidResetToken, Passwords};
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;

#[laravel::auth::page(reset_password)]
pub async fn show_reset_password(
    passwords: Passwords<User>,
    Params(token): Params<String>,
    Query(ResetLink { email }): Query<ResetLink>,
) -> laravel::Result<Page> {
    if let Err(error) = passwords.validate(&email, &token).await {
        if error.is::<InvalidResetToken>() {
            return Ok(inertia::render("Auth/ResetLinkExpired", props! {}));
        }

        return Err(error);
    }

    Ok(inertia::render(
        "Auth/ResetPassword",
        props! { "token" => token, "email" => email },
    ))
}
```

<a name="customizing-the-reset-email"></a>
## Настройка письма для сброса пароля

По умолчанию Laravel отправляет ссылки для сброса пароля через встроенный mailable `laravel::auth::ResetPasswordEmail`. Тема письма — «Reset your password», само письмо формируется с помощью [компонентов писем](mail.md#mail-components) Laravel.

Чтобы изменить текст или оформление письма без собственного mailable, скопируйте `resources/views/auth/reset-password.html` в `resources/views/vendor/laravel/auth/reset-password.html` в вашем приложении и отредактируйте шаблон в соответствии с фирменным стилем. Шаблон получает ссылку для сброса пароля в `url`, а срок её действия в минутах — в `minutes`.

Чтобы отправить письмо через собственный [mailable](mail.md#writing-mailables), например `ResetYourPassword` с обращением к пользователю по имени, вызовите `send_reset_link_with`. Метод создаёт token сброса пароля и передаёт в ваше замыкание и пользователя, и token. В замыкании можно сформировать ссылку и поставить письмо в queue. Token привязан к адресу электронной почты, который вы передали методу, поэтому укажите в ссылке тот же адрес:

```rust
use laravel::auth::Passwords;
use laravel::mail;
use laravel::prelude::*;

pub async fn send_reset_link(
    passwords: Passwords<User>,
    Valid(form): Valid<ForgotPassword>,
) -> laravel::Result<Redirect> {
    passwords
        .send_reset_link_with(&form.email, async |user, token| {
            let url = route!(show_reset_password, token = &token, email = &form.email)?;

            mail::to(&user).queue(ResetYourPassword { name: user.name.clone(), url }).await
        })
        .await?;

    Ok(
        Redirect::back()
            .with("status", "If that email has an account, we've sent it a reset link."),
    )
}
```

Поскольку token сброса пароля позволяет изменить пароль пользователя, не храните его в незашифрованном хранилище. Ставьте письмо в queue через `mail::to(..).queue(..)`: этот вызов шифрует письма в queue. Не помещайте token сброса пароля в обычный [job в queue](queues.md).

<a name="testing"></a>
## Тестирование

Чтобы протестировать сброс пароля, [включите fake для почты](mail.md#testing), прочитайте `token` из `ResetPasswordEmail`, поставленного в queue, и отправьте форму сброса с этим token:

```rust
use app::models::User;
use laravel::auth::ResetPasswordEmail;
use laravel::mail;
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_can_reset_their_password(app: Application) -> laravel::Result<()> {
    let mail = mail::fake();
    let user = User::factory().create().await?;

    app.post("/forgot-password")
        .form([("email", user.email.as_str())])
        .await
        .assert_redirect();

    let emails = mail.queued::<ResetPasswordEmail>();
    let token = &emails[0].mailable().token;

    app.post("/reset-password")
        .form([
            ("token", token.as_str()),
            ("email", user.email.as_str()),
            ("password", "new-password"),
            ("password_confirmation", "new-password"),
        ])
        .await
        .assert_redirect_to(route!(auth::show_login)?);

    Ok(())
}
```
