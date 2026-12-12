# Подтверждение адреса электронной почты

- [Введение](#introduction)
- [Настройка подтверждения](#setting-up-verification)
- [Отправка ссылок для подтверждения](#sending-verification-links)
- [Подтверждение адреса](#verifying-the-email)
- [Доступ с подтверждённым адресом](#requiring-a-verified-email)
- [Смена адреса пользователя](#changing-the-email)
- [Настройка письма для подтверждения](#customizing-the-verification-email)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Во многих веб-приложениях пользователи должны подтвердить адрес электронной почты, прежде чем смогут пользоваться функциями, требующими повышенной защиты, или получать транзакционные письма. Laravel может отправить пользователю подписанную ссылку для подтверждения по почте, проверить её при переходе и защитить маршруты с помощью middleware. Страницу с напоминанием о подтверждении отображает ваше приложение.

Сначала настройте [аутентификацию](authentication.md), чтобы пользователи могли войти в приложение.

<a name="setting-up-verification"></a>
## Настройка подтверждения

Чтобы включить подтверждение адреса электронной почты, добавьте derive `MustVerifyEmail` к модели `User`. Этот derive считывает адрес пользователя из `email`, а метку времени подтверждения — из `email_verified_at`. В новых приложениях оба столбца уже есть в модели `User` и её миграции:

```rust
use laravel::auth::{Authenticatable, MustVerifyEmail};
use laravel::model::model;
use laravel::time::Timestamp;

#[model]
#[derive(Authenticatable, MustVerifyEmail)]
pub struct User {
    pub id: i64,
    pub email: String,
    pub email_verified_at: Option<Timestamp>,
    // ...
}
```

Laravel отправляет ссылки для подтверждения через систему [почты](mail.md), передавая пользователя в `mail::to(&user)`. Чтобы `User` можно было использовать как получателя, реализуйте `From<&User> for Address` в `src/models/user.rs` (см. раздел [«Получатели»](mail.md#recipients)):

```rust
use laravel::mail::Address;

impl From<&User> for Address {
    fn from(user: &User) -> Self {
        Address::new(&user.email).with_name(&user.name)
    }
}
```

Для подтверждения адреса нужны три маршрута под защитой `Authenticate`: страница с напоминанием проверить почту, маршрут повторной отправки письма для подтверждения и маршрут, который обрабатывает переход по ссылке. Ограничьте число запросов к маршрутам повторной отправки и подтверждения, задав им отдельные [корзины](rate-limiting.md#throttling-routes). Так вы защитите пользователя от потока писем, а маршрут подтверждения — от перебора, при этом пользователь, запросивший новую ссылку, сможет сразу по ней перейти:

```rust
use laravel::auth::Authenticate;
use laravel::http::middleware::Throttle;

route.middleware(Authenticate).group(|route| {
    route.get("/verify-email", verification::notice);

    route
        .post("/verify-email", verification::resend)
        .middleware(Throttle::per_minute(6).bucket("verification-resend"));

    route
        .get("/verify-email/{id}/{hash}", verification::verify)
        .middleware(Throttle::per_minute(6).bucket("verification-verify"));
});
```

Каждая ссылка для подтверждения содержит ID пользователя и хеш его адреса электронной почты в параметрах `{id}` и `{hash}` соответственно, поэтому маршруту подтверждения нужны оба параметра. Чтобы Laravel мог найти страницу с напоминанием и маршрут подтверждения, [пометьте](authentication.md#marking-pages) их обработчики атрибутом `#[laravel::auth::page(..)]`:

```rust
#[laravel::auth::page(verification_notice)]
pub async fn notice(user: Authenticated<User>) -> laravel::Result<Response> {
    // ...
}

#[laravel::auth::page(verify_email)]
pub async fn verify(verification: EmailVerification<User>) -> laravel::Result<Redirect> {
    // ...
}
```

<a name="sending-verification-links"></a>
## Отправка ссылок для подтверждения

Отправьте первую ссылку сразу после регистрации пользователя. Примите `EmailVerification<User>` как аргумент обработчика и передайте нового пользователя в `send_link`. Этот обработчик регистрации создаёт пользователя, выполняет вход от его имени и отправляет ссылку:

```rust
use laravel::auth::{Auth, EmailVerification};
use laravel::hash::Password;
use laravel::model::create;
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct SignUp {
    #[validate(required, max_length(255))]
    name: String,
    #[transform(lowercase)]
    #[validate(required, email, unique(User::email))]
    email: String,
    #[validate(required, password, confirmed)]
    password: Password,
}

pub async fn sign_up(
    auth: Auth<User>,
    verification: EmailVerification<User>,
    Valid(form): Valid<SignUp>,
) -> laravel::Result<Redirect> {
    let user = create!(User {
        name: &form.name,
        email: &form.email,
        password: &form.password,
    })
    .await?;

    auth.login(&user).await?;

    verification.send_link(&user).await?;

    Ok(redirect!(dashboard::show))
}
```

`send_link` [ставит в queue](mail.md#queueing-mail) письмо `VerificationEmail` с подписанной ссылкой, которая действует 60 минут. Если пользователь уже подтвердил адрес, метод ничего не делает.

Письма теряются, а ссылки перестают действовать, поэтому на странице с напоминанием есть форма запроса новой ссылки. Она отправляет POST-запрос обработчику `resend`. Если пользователь уже подтвердил адрес, например в другой вкладке, оба обработчика перенаправляют его на страницу, которую он хотел открыть:

```rust
use laravel::auth::{EmailVerification, MustVerifyEmail};
use laravel::inertia::{self, props};
use laravel::prelude::*;

#[laravel::auth::page(verification_notice)]
pub async fn notice(user: Authenticated<User>) -> Response {
    if user.has_verified_email() {
        return Redirect::intended(dashboard::show, ()).into_response();
    }

    inertia::render("auth/VerifyEmail", props! { "email" => &user.email }).into_response()
}

pub async fn resend(
    user: Authenticated<User>,
    verification: EmailVerification<User>,
) -> laravel::Result<Redirect> {
    if user.has_verified_email() {
        return Ok(Redirect::intended(dashboard::show, ()));
    }

    verification.send_link(&user).await?;

    Ok(Redirect::back().with("status", "We've sent you a new verification link."))
}
```

Обработчик страницы с напоминанием возвращает `Response`, чтобы в одной ветке выполнить перенаправление, а в другой отобразить страницу.

<a name="verifying-the-email"></a>
## Подтверждение адреса

Когда пользователь переходит по ссылке, запускается обработчик с атрибутом `#[laravel::auth::page(verify_email)]`. Вызовите в нём `verify`:

```rust
use laravel::auth::EmailVerification;
use laravel::prelude::*;

#[laravel::auth::page(verify_email)]
pub async fn verify(verification: EmailVerification<User>) -> laravel::Result<Redirect> {
    verification.verify().await?;

    Ok(Redirect::intended(dashboard::show, ()).with("status", "Your email is verified."))
}
```

`verify` проверяет, что ссылку не изменили, что срок её действия не истёк и что её отправили вошедшему пользователю на его текущий адрес. Затем метод записывает текущее время в `email_verified_at` и возвращает пользователя. При повторном переходе по той же ссылке пользователь получит тот же результат.

`verify` отклоняет недопустимые запросы в трёх случаях:

- Гостей перенаправляют на страницу входа. После входа `Redirect::intended` возвращает их к ссылке для подтверждения.
- Если срок действия ссылки истёк или ссылку изменили, Laravel возвращает ответ с кодом `403` и ошибкой [`InvalidSignature`](urls.md#responding-to-invalid-signed-routes).
- Если ссылка относится к другому пользователю или к прежнему адресу электронной почты, Laravel возвращает ответ с кодом `403` и ошибкой `InvalidVerificationLink`.

Чтобы не показывать страницу ошибки `403`, когда срок действия ссылки истёк или ссылка недействительна, можно перехватить ошибки `InvalidSignature` и `InvalidVerificationLink` прямо в обработчике и перенаправить пользователя обратно на страницу с напоминанием о подтверждении, передав сообщение о результате:

```rust
use laravel::auth::{EmailVerification, InvalidVerificationLink};
use laravel::prelude::*;
use laravel::url::InvalidSignature;

#[laravel::auth::page(verify_email)]
pub async fn verify(verification: EmailVerification<User>) -> laravel::Result<Redirect> {
    if let Err(error) = verification.verify().await {
        if error.is::<InvalidSignature>() || error.is::<InvalidVerificationLink>() {
            return Ok(redirect!(notice).with(
                "status",
                "That verification link has expired or is invalid. Please request a new one.",
            ));
        }

        return Err(error);
    }

    Ok(Redirect::intended(dashboard::show, ()).with("status", "Your email is verified."))
}
```

Любую из этих ошибок можно также обработать глобально, зарегистрировав свой [рендерер ошибок](errors.md#rendering-errors).

<a name="requiring-a-verified-email"></a>
## Доступ с подтверждённым адресом

Некоторые страницы, например страницу оплаты, следует показывать только после того, как пользователь подтвердит адрес электронной почты. Middleware `RequireVerifiedEmail` пропускает только пользователей с подтверждённым адресом. Добавьте его после `Authenticate`:

```rust
use laravel::auth::{Authenticate, RequireVerifiedEmail};

route.middleware(Authenticate).middleware(RequireVerifiedEmail).group(|route| {
    route.get("/billing", billing::show);
});
```

`RequireVerifiedEmail` перенаправляет пользователей с неподтверждённым адресом на страницу с напоминанием о подтверждении. Когда пользователь перейдёт по ссылке, `Redirect::intended` в обработчике `verify` вернёт его на страницу, которую он запрашивал изначально. Если запрос ожидает ответ в JSON, Laravel возвращает код `403` вместо перенаправления.

Если у `User` нет derive `MustVerifyEmail`, middleware `RequireVerifiedEmail` пропускает всех вошедших пользователей. Чтобы проверить статус подтверждения прямо в своём коде, вызовите `user.has_verified_email()`:

```rust
use laravel::auth::MustVerifyEmail;

if !user.has_verified_email() {
    // ...
}
```

Для обобщённого типа пользователя, например в коде пакета, вызовите `auth::has_verified_email(&user)`. Эта функция также возвращает `true`, если у типа пользователя нет derive `MustVerifyEmail`.

<a name="changing-the-email"></a>
## Смена адреса пользователя

Когда пользователь меняет адрес электронной почты, очистите `email_verified_at` в той же операции обновления и отправьте новую ссылку для подтверждения на обновлённый адрес:

```rust
use laravel::auth::EmailVerification;
use laravel::model::update;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct UpdateEmail {
    #[transform(lowercase)]
    #[validate(required, email)]
    email: String,
}

pub async fn update_email(
    Authenticated(mut user): Authenticated<User>,
    verification: EmailVerification<User>,
    Valid(form): Valid<UpdateEmail>,
) -> laravel::Result<Redirect> {
    update!(user { email: &form.email, email_verified_at: None }).await?;

    verification.send_link(&user).await?;

    Ok(Redirect::back())
}
```

Все ссылки для подтверждения, отправленные на прежний адрес, сразу становятся недействительными, поскольку хеш в каждой ссылке сверяется с хешем текущего адреса пользователя.

<a name="customizing-the-verification-email"></a>
## Настройка письма для подтверждения

По умолчанию Laravel отправляет ссылки для подтверждения через встроенный mailable `laravel::auth::VerificationEmail`. Он задаёт тему «Verify your email address» и формирует письмо с помощью [компонентов писем](mail.md#mail-components) Laravel.

Чтобы изменить текст или оформление письма без собственного mailable, скопируйте `resources/views/auth/verify-email.html` в `resources/views/vendor/laravel/auth/verify-email.html` в своём приложении и отредактируйте шаблон под свой бренд. Шаблон получает подписанную ссылку для подтверждения в `url`, а срок её действия в минутах — в `minutes`.

Чтобы отправить собственный [mailable](mail.md#writing-mailables), сформируйте ссылку с помощью `url` и поставьте mailable в queue там, где обычно вызывали бы `send_link`. В этом примере mailable `VerifyYourEmail` приветствует пользователя по имени и формирует письмо по шаблону `resources/views/mail/verify-your-email.html`:

```rust
use laravel::auth::{EmailVerification, MustVerifyEmail};
use laravel::mail::{self, Mailable};
use laravel::prelude::*;

#[derive(Mailable)]
#[mail(subject = "Verify your email address")]
pub struct VerifyYourEmail {
    pub name: String,
    pub url: String,
}

pub async fn resend(
    user: Authenticated<User>,
    verification: EmailVerification<User>,
) -> laravel::Result<Redirect> {
    if user.has_verified_email() {
        return Ok(Redirect::intended(dashboard::show, ()));
    }

    let url = verification.url(&user)?;

    mail::to(&user).queue(VerifyYourEmail { name: user.name.clone(), url }).await?;

    Ok(Redirect::back().with("status", "We've sent you a new verification link."))
}
```

Собственное письмо уйдёт даже пользователю, который уже подтвердил адрес, тогда как `send_link` учитывает статус подтверждения. Поэтому сначала проверьте этот статус, как в примере обработчика выше.

<a name="testing"></a>
## Тестирование

Чтобы протестировать подтверждение адреса электронной почты, [включите fake для почты](mail.md#testing), прочитайте подписанный `url` из `VerificationEmail`, поставленного в queue, и перейдите по нему от имени пользователя:

```rust
use app::models::User;
use laravel::auth::VerificationEmail;
use laravel::mail;
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_can_verify_their_email(app: Application) -> laravel::Result<()> {
    let mail = mail::fake();
    let user = User::factory().unverified().create().await?;

    app.post("/verify-email").acting_as(&user).await.assert_redirect();

    let emails = mail.queued::<VerificationEmail>();
    let link = &emails[0].mailable().url;

    app.get(link)
        .acting_as(&user)
        .await
        .assert_redirect_to(route!(dashboard::show)?);

    Ok(())
}
```

Стандартная [фабрика](factories.md) `User` создаёт пользователей с подтверждённым адресом. Для таких пользователей используйте `User::factory().create().await?`, а при тестировании учётных записей с неподтверждённым адресом — `.unverified()`.
