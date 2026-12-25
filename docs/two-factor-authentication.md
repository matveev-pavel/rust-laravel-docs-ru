# Двухфакторная аутентификация

- [Введение](#introduction)
- [Настройка](#setting-up)
- [Запрос кода при входе](#challenging-users-at-login)
- [Управление двухфакторной аутентификацией](#managing-two-factor-authentication)
    - [Отображение QR-кода](#displaying-the-qr-code)
    - [Подтверждение настройки](#confirming-setup)
    - [Создание новых кодов восстановления](#regenerating-recovery-codes)
    - [Отключение двухфакторной аутентификации](#disabling-two-factor-authentication)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Двухфакторная аутентификация добавляет второй уровень защиты учётных записей. Даже если кто-то узнает пароль пользователя, войти без шестизначного кода из приложения-аутентификатора на телефоне пользователя не получится. Если пользователь потеряет доступ к приложению-аутентификатору, он сможет войти с одним из кодов восстановления.

Laravel создаёт QR-код, который пользователь сканирует, чтобы подключить приложение-аутентификатор, и проверяет как коды, сгенерированные по текущему времени, так и коды восстановления. В вашем приложении должна быть страница настроек, где пользователи могут управлять подключением приложения-аутентификатора, и страница ввода кода, где они завершают вход.

<a name="setting-up"></a>
## Настройка

Когда настроите [аутентификацию через сессию](authentication.md), добавьте в таблицу `users` текстовый столбец, допускающий NULL, с помощью [миграции](migrations.md):

```rust
tx.schema()
    .alter("users", |table| {
        table.text("two_factor").nullable();
    })
    .await
```

Затем добавьте соответствующее поле в модель `User` в файле `src/models/user.rs`. Derive-макрос `Authenticatable` распознаёт поле `two_factor` по имени. В этом [зашифрованном столбце](encryption.md) хранятся секретный ключ приложения-аутентификатора и неиспользованные коды восстановления. Значение поля остаётся `None`, пока пользователь не подтвердит настройку:

```rust
use laravel::auth::{Authenticatable, RememberToken, TwoFactorCredentials};
use laravel::crypt::Encrypted;
use laravel::hash::PasswordHash;
use laravel::model::model;

#[model]
#[derive(Authenticatable)]
pub struct User {
    pub id: u64,
    pub name: String,
    pub email: String,
    #[serde(skip)]
    pub password: PasswordHash,
    #[serde(skip)]
    pub remember_token: Option<RememberToken>,
    #[serde(skip)]
    pub two_factor: Option<Encrypted<TwoFactorCredentials>>,
    // ...
}
```

Чтобы узнать, включил ли пользователь двухфакторную аутентификацию, вызовите `user.has_two_factor()`. Метод возвращает `false`, пока пользователь не подтвердит настройку.

<a name="challenging-users-at-login"></a>
## Запрос кода при входе

[Обработчик входа](authentication.md#attempting-a-login) менять не нужно. Если пользователь включил двухфакторную аутентификацию, `attempt` перенаправит его на страницу ввода кода. Пока пользователь не введёт действительный код, он останется гостем.

При прямом вызове `login` пользователь входит сразу. Если вы выполняете вход пользователя вручную, например в [обработчике сброса пароля](passwords.md#logging-in-after-a-reset), используйте `auth.login(&user).with_two_factor().await?`, чтобы запросить код у пользователя, который включил двухфакторную аутентификацию.

Добавьте маршруты для ввода и проверки кода рядом с маршрутами входа в файле `src/routes/web.rs`:

```rust
use laravel::auth::RedirectIfAuthenticated;

route.middleware(RedirectIfAuthenticated).group(|route| {
    route.get("/two-factor-challenge", two_factor::show_challenge);
    route.post("/two-factor-challenge", two_factor::challenge);
});
```

Пометьте обработчик, который показывает форму ввода кода, атрибутом `#[laravel::auth::page(two_factor_challenge)]`. Тогда Laravel перенаправит пользователя на эту форму после отправки пароля. В файле `src/http/handlers/two_factor.rs` добавьте `TwoFactor<User>` в аргументы обработчика и передайте полученный код в `challenge`:

```rust
use laravel::auth::TwoFactor;
use laravel::hash::Password;
use laravel::inertia::{self, props};
use laravel::prelude::*;

use crate::http::handlers::{auth, dashboard};
use crate::models::User;

#[laravel::auth::page(two_factor_challenge)]
pub async fn show_challenge(
    two_factor: TwoFactor<User>,
) -> laravel::Result<Response> {
    if two_factor.challenged_user().await?.is_none() {
        return Ok(redirect!(auth::show_login).into_response());
    }

    Ok(inertia::render("Auth/TwoFactorChallenge", props! {}).into_response())
}

#[laravel::input]
#[validate(anyone)]
pub struct Challenge {
    #[validate(required)]
    code: Password,
}

pub async fn challenge(
    two_factor: TwoFactor<User>,
    form: Valid<Challenge>,
) -> laravel::Result<Redirect> {
    two_factor.challenge(&form.code).await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

Используйте в форме текстовое поле, чтобы пользователь мог ввести код с ведущим нулём или вставить код восстановления. Объявите поле `code` с типом [`Password`](hashing.md#password-fields), чтобы код не попадал в log и не сохранялся среди ранее введённых данных формы. Каждый код можно использовать только один раз. Если код действителен, Laravel завершит вход и учтёт, выбрал ли пользователь «Запомнить меня» в форме входа.

Показывайте ошибки валидации у поля `code`. Laravel разрешает не более пяти попыток ввода кода в минуту для каждой учётной записи, даже если пользователь заново начинает вход. Через десять минут срок ожидания кода истекает и `challenged_user` возвращает `None`. Чтобы пользователь понял, почему нужно снова войти, показывайте на странице входа сообщение `status` из сессии.

Если запрос на вход предполагает ответ в JSON, Laravel возвращает `{"two_factor": true}` вместо перенаправления. Затем клиент должен отправить код на маршрут проверки кода в той же сессии. Если код неверен, Laravel возвращает ответ с кодом `422`, а если попыток слишком много, — с кодом `429`. Ответ при успешной проверке определяет ваш обработчик (например, он может вернуть JSON вместо перенаправления из примера выше).

<a name="managing-two-factor-authentication"></a>
## Управление двухфакторной аутентификацией

Чтобы пользователи могли включать и отключать двухфакторную аутентификацию, подтверждать её настройку и просматривать коды восстановления, зарегистрируйте маршруты настроек безопасности в файле `src/routes/web.rs`. Эти маршруты позволяют менять настройки, от которых зависит безопасность учётной записи, поэтому их можно защитить [подтверждением пароля](authentication.md#password-confirmation) с помощью middleware `RequirePassword`:

```rust
use laravel::auth::RequirePassword;

route.middleware(RequirePassword::default()).group(|route| {
    route.get("/settings/two-factor", two_factor::show);
    route.post("/settings/two-factor", two_factor::enable);
    route.post("/settings/two-factor/confirm", two_factor::confirm);

    route.post(
        "/settings/two-factor/recovery-codes",
        two_factor::regenerate_recovery_codes,
    );

    route.delete("/settings/two-factor", two_factor::disable);
});
```

В следующих разделах показано, как реализовать каждый из этих обработчиков.

<a name="displaying-the-qr-code"></a>
### Отображение QR-кода

Когда пользователь решит включить двухфакторную аутентификацию, вызовите `enable`, чтобы начать настройку. Laravel хранит данные незавершённой настройки в сессии, поэтому после обновления страницы QR-код останется прежним. В файле `src/http/handlers/two_factor.rs` передайте на страницу QR-код и ключ для ручной настройки:

```rust
use laravel::auth::TwoFactor;
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;
use serde_json::json;

use crate::models::User;

pub async fn enable(two_factor: TwoFactor<User>) -> laravel::Result<Redirect> {
    two_factor.enable().await?;

    Ok(Redirect::back())
}

pub async fn show(
    user: Authenticated<User>,
    two_factor: TwoFactor<User>,
) -> laravel::Result<Page> {
    let setup = match two_factor.pending()? {
        Some(setup) => Some(json!({
            "qrCode": setup.qr_code_svg()?,
            "key": setup.secret(),
        })),
        None => None,
    };

    let recovery_codes = user
        .two_factor
        .as_ref()
        .map(|credentials| credentials.recovery_codes());

    Ok(inertia::render("Settings/TwoFactor", props! {
        setup => setup,
        recoveryCodes => recovery_codes,
    }))
}
```

Если `setup` содержит данные, покажите SVG и предложите пользователю отсканировать его приложением-аутентификатором. Если код не удаётся отсканировать, предложите ввести ключ настройки вручную. Значение `null` в `recoveryCodes` означает, что пользователь ещё не включил двухфакторную аутентификацию. Пустой список означает, что он использовал все коды восстановления.

Если вы используете Inertia, включите [шифрование истории](inertia.md#history-encryption) и очищайте историю при выходе, чтобы эти данные нельзя было увидеть, нажав кнопку «Назад» в браузере.

<a name="confirming-setup"></a>
### Подтверждение настройки

Прежде чем запрашивать код при входе, убедитесь, что пользователь может его сгенерировать. Попросите пользователя ввести первый код из приложения-аутентификатора и передайте его в `confirm`:

```rust
use laravel::auth::TwoFactor;
use laravel::hash::Password;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct ConfirmTwoFactor {
    #[validate(required)]
    code: Password,
}

pub async fn confirm(
    two_factor: TwoFactor<User>,
    form: Valid<ConfirmTwoFactor>,
) -> laravel::Result<Redirect> {
    two_factor.confirm(&form.code).await?;

    Ok(Redirect::back())
}
```

Если код совпадёт, Laravel включит двухфакторную аутентификацию и создаст восемь кодов восстановления. Поскольку обработчик `confirm` перенаправляет пользователя обратно на страницу настроек, коды теперь доступны в `user.two_factor` через `recovery_codes()`:

```rust
if let Some(credentials) = &user.two_factor {
    let codes = credentials.recovery_codes();
    // ...
}
```

Как правило, в интерфейсе следует показывать коды восстановления только сразу после подтверждения настройки (или когда пользователь сам решит посмотреть их или создать новые). Попросите пользователя сохранить коды там, где он сможет получить к ним доступ без телефона.

<a name="regenerating-recovery-codes"></a>
### Создание новых кодов восстановления

Если пользователь потерял коды или использовал последний из них, вызовите `regenerate_recovery_codes`. Новые коды сразу заменят все предыдущие:

```rust
use laravel::auth::TwoFactor;
use laravel::prelude::*;

pub async fn regenerate_recovery_codes(
    two_factor: TwoFactor<User>,
) -> laravel::Result<Redirect> {
    two_factor.regenerate_recovery_codes().await?;

    Ok(Redirect::back())
}
```

<a name="disabling-two-factor-authentication"></a>
### Отключение двухфакторной аутентификации

Чтобы отменить незавершённую настройку или отключить двухфакторную аутентификацию, вызовите `disable`. Если пользователь уже подтвердил настройку, Laravel удалит секретный ключ приложения-аутентификатора и оставшиеся коды восстановления, а также завершит остальные браузерные сессии пользователя:

```rust
use laravel::auth::TwoFactor;
use laravel::prelude::*;

pub async fn disable(two_factor: TwoFactor<User>) -> laravel::Result<Redirect> {
    two_factor.disable().await?;

    Ok(Redirect::back())
}
```

Чтобы подключить новый телефон, пользователь должен сначала отключить двухфакторную аутентификацию. Вызов `enable` не создаст новый QR-код, если двухфакторная аутентификация уже включена. Когда пользователь [включит её снова](#displaying-the-qr-code), попросите его отсканировать QR-код новым телефоном и [подтвердить настройку](#confirming-setup). До подтверждения для входа достаточно пароля.

<a name="testing"></a>
## Тестирование

Чтобы протестировать настройку без сканирования QR-кода, вызовите `two_factor_code` у ответа на запрос, который начал настройку. Метод возвращает шестизначный код, который приложение-аутентификатор пользователя показало бы в этот момент. Отправьте cookie из ответа вместе с кодом, чтобы Laravel нашёл данные незавершённой настройки в той же сессии:

```rust
use app::models::User;
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_can_enable_two_factor(app: Application) -> laravel::Result<()> {
    let user = User::factory().create().await?;

    let setup = app
        .post("/settings/two-factor")
        .acting_as(&user)
        .password_confirmed()
        .await;

    app.post("/settings/two-factor/confirm")
        .acting_as(&user)
        .with_cookies_from(&setup)
        .form([("code", setup.two_factor_code())])
        .await
        .assert_redirect()
        .assert_valid(&["code"]);

    assert!(User::find_or_fail(user.id).await?.has_two_factor());

    Ok(())
}
```

Если вы тестируете вход, настройку можно пропустить. Создайте пользователя с помощью `TwoFactorCredentials::generate()` и отправьте код, который возвращает `current_code`:

```rust
use app::models::User;
use laravel::auth::TwoFactorCredentials;
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn a_login_requires_both_factors(app: Application) -> laravel::Result<()> {
    let credentials = TwoFactorCredentials::generate()?;

    let user = create!(User::factory() {
        password: "password",
        two_factor: &credentials,
    })
    .await?;

    let response = app
        .post("/login")
        .form([("email", user.email.as_str()), ("password", "password")])
        .await;

    response
        .assert_redirect_to("/two-factor-challenge")
        .assert_guest();

    app.post("/two-factor-challenge")
        .with_cookies_from(&response)
        .form([("code", credentials.current_code())])
        .await
        .assert_authenticated_as(&user);

    Ok(())
}
```
