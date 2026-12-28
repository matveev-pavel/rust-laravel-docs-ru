# Аутентификация

- [Введение](#introduction)
- [Настройка](#setting-up)
    - [Тип пользователя](#your-user-type)
    - [Регистрация guard сессии](#registering-a-guard)
    - [Атрибуты страниц аутентификации](#marking-pages)
- [Вход пользователей](#logging-users-in)
    - [Попытка входа](#attempting-a-login)
    - [Ограничение числа попыток входа](#throttling-login-attempts)
    - [Опция «Запомнить меня»](#remembering-users)
    - [Вход по модели пользователя](#logging-in-a-user-you-already-have)
    - [Как обработать неудачный вход самостоятельно](#handling-a-failed-login-yourself)
- [Получение вошедшего пользователя](#retrieving-the-logged-in-user)
- [Защита маршрутов](#protecting-routes)
    - [Перенаправление гостей](#redirecting-guests)
    - [Страницы только для гостей](#pages-for-guests-only)
- [Выход](#logging-out)
    - [Выход на текущем устройстве](#logging-out-the-current-device)
    - [Выход на других устройствах](#logging-out-other-devices)
- [Подтверждение пароля](#password-confirmation)
- [Смена пароля](#changing-a-password)
- [Аутентификация без сохранения состояния](#request-guards)
    - [Запасные guard](#fallback-guards)
    - [Необязательная аутентификация](#optional-authentication)
- [События](#events)
    - [Отправка события Registered](#dispatching-the-registered-event)
    - [Payload событий и поведение listener](#event-payloads-and-listener-behavior)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

В Laravel есть встроенная аутентификация на основе [сессий](session.md) и cookie «Запомнить меня», а также [сброс пароля](passwords.md) и [подтверждение адреса электронной почты](verification.md). Приложение само определяет, как устроены его страницы и формы входа. Как добавить вход через Google, GitHub или Microsoft, описано в руководстве [«Вход через сторонние сервисы»](social-login.md).

Аутентификация работает через guard и провайдер пользователей. Guard определяет пользователя для каждого входящего запроса, а провайдер загружает этого пользователя из хранилища, обычно из таблицы `users`. Guard сессии использует cookie на маршрутах `web`. На маршрутах `api` можно [выпускать персональные token доступа или использовать ту же сессию, что и фронтенд](api-authentication.md).

Аутентификация устанавливает, кто отправил запрос. Затем [авторизация](authorization.md) определяет, какие действия разрешены этому пользователю.

<a name="setting-up"></a>
## Настройка

В новом приложении уже есть модель `User`, миграция `users` и guard сессии, зарегистрированный в `src/app.rs`. Маршруты входа, регистрации и выхода вы определяете сами. В следующих разделах показано, как настроить каждую из этих частей, например как разрешить вход по имени пользователя вместо адреса электронной почты.

<a name="your-user-type"></a>
### Тип пользователя

Пользователя представляет [модель](models.md) с derive `Authenticatable`. Derive-макрос читает идентификатор пользователя, хеш пароля и token для автоматического входа из полей `id`, `password` и `remember_token`. Модель `User` по умолчанию в `src/models/user.rs` выглядит так:

```rust
use laravel::auth::{Authenticatable, RememberToken};
use laravel::hash::PasswordHash;
use laravel::model::model;
use laravel::time::Timestamp;

#[model]
#[derive(Authenticatable)]
pub struct User {
    pub id: u64,
    pub name: String,
    pub email: String,
    pub email_verified_at: Option<Timestamp>,
    #[serde(skip)]
    pub password: PasswordHash,
    #[serde(skip)]
    pub remember_token: Option<RememberToken>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}
```

Ни `PasswordHash`, ни `RememberToken` не реализуют `Serialize`, поэтому `User` скомпилируется, только если исключить оба поля из сериализации. Так хеш пароля и token для автоматического входа не попадут на страницу или в ответ JSON.

Пользователи входят по адресу электронной почты. Чтобы пользователи могли входить по значению другого столбца, например по имени пользователя, пометьте соответствующее поле атрибутом `#[auth(username)]`.

В таблице `users` должны быть столбец `password` и столбец `remember_token`, допускающий NULL. Миграция по умолчанию создаёт оба:

```rust
tx.schema()
    .create("users", |table| {
        table.id();
        table.string("name");
        table.string("email").unique();
        table.timestamp("email_verified_at").nullable();
        table.string("password");
        table.remember_token();
        table.timestamps();
    })
    .await
```

<a name="registering-a-guard"></a>
### Регистрация guard сессии

Guard сессии хранит в сессии идентификатор вошедшего пользователя и при каждом запросе запрашивает его данные у провайдера. Если пользователи представлены моделью, провайдером служит `model::Users`. Он находит пользователей с помощью запросов модели. Зарегистрируйте guard с этим провайдером в `src/app.rs`:

```rust
use laravel::model;

use crate::models::User;

Application::configure()
    .with_auth(|auth, _| {
        auth.session::<model::Users<User>>();
    })
```

`model::Users` ищет пользователей по адресу электронной почты или по столбцу, поле которого помечено `#[auth(username)]`. Если нужно закрыть доступ к приложению для отдельных аккаунтов (например, заблокированных), отклоняйте их запросы в [middleware](middleware.md) или проверяйте статус аккаунта при [входе](#handling-a-failed-login-yourself).

Приложение регистрирует один guard сессии для одного типа пользователей. Если в приложении есть роли, например роль администратора, храните роль в модели `User` и проверяйте её в [policy](authorization.md).

<a name="marking-pages"></a>
### Атрибуты страниц аутентификации

Laravel должен знать, какие маршруты обслуживают основные страницы аутентификации. Это нужно, чтобы перенаправлять гостей к форме входа и генерировать ссылки для сброса пароля или подтверждения адреса электронной почты. Пометьте каждый соответствующий обработчик атрибутом `#[laravel::auth::page(..)]`:

```rust
use laravel::inertia::{self, Page, props};

#[laravel::auth::page(login)]
pub async fn show_login() -> Page {
    inertia::render("Auth/Login", props! {})
}
```

Атрибут не меняет обработчик. Связывайте обработчик с маршрутом и ссылайтесь на этот маршрут как обычно. Помечать каждую страницу не нужно: добавляйте атрибуты только для тех, которые использует ваше приложение. Например, если подтверждение адреса электронной почты не требуется, пропустите `verification_notice` и `verify_email`:

| Атрибут | Страница | Как пользователи попадают на страницу |
| --- | --- | --- |
| `#[laravel::auth::page(login)]` | Страница входа | [`Authenticate`](#redirecting-guests) перенаправляет гостей |
| `#[laravel::auth::page(home)]` | Главная страница вошедшего пользователя (например, дашборд) | [`RedirectIfAuthenticated`](#pages-for-guests-only) перенаправляет вошедших пользователей |
| `#[laravel::auth::page(reset_password)]` | Форма установки нового пароля | Ссылка в [письмах для сброса пароля](passwords.md#sending-reset-links) |
| `#[laravel::auth::page(verification_notice)]` | Страница с просьбой подтвердить адрес электронной почты | [`RequireVerifiedEmail`](verification.md#requiring-a-verified-email) перенаправляет пользователей, которые ещё не подтвердили адрес |
| `#[laravel::auth::page(verify_email)]` | Обработчик, который подтверждает адрес электронной почты | Ссылка в [письмах для подтверждения адреса](verification.md#sending-verification-links) |
| `#[laravel::auth::page(two_factor_challenge)]` | Форма ввода кода | `attempt` или `login(&user).with_two_factor()`, если пользователь включил [двухфакторную аутентификацию](two-factor-authentication.md) |
| `#[laravel::auth::page(confirm_password)]` | Форма ввода текущего пароля | [`RequirePassword`](#password-confirmation) |

<a name="logging-users-in"></a>
## Вход пользователей

Пользователи входят через форму на странице входа. Обработчик принимает данные формы по POST, проверяет адрес электронной почты и пароль, а затем сохраняет пользователя в сессии. Так обработчики смогут получить его при следующих запросах.

<a name="attempting-a-login"></a>
### Попытка входа

В этом обработчике примите аргумент `Auth<User>` и вызовите `attempt`, передав адрес электронной почты и пароль из формы. Метод находит пользователя, проверяет пароль и выполняет вход:

```rust
use laravel::auth::Auth;
use laravel::hash::Password;
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct Login {
    #[transform(lowercase)]
    #[validate(required, email)]
    email: String,
    #[validate(required)]
    password: Password,
    #[serde(default)]
    remember: bool,
}

pub async fn login(auth: Auth<User>, form: Valid<Login>) -> laravel::Result<Redirect> {
    auth.attempt(&form.email, &form.password).remember(form.remember).await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

Поле `password` в форме имеет тип `laravel::hash::Password` вместо `String`. Тип `Password` не даёт паролю в открытом виде попасть в log. Если пароль слишком длинный для хеширования, поле не проходит валидацию. Подробнее см. раздел [«Поля паролей»](hashing.md#password-fields) в руководстве по хешированию.

Если указан неверный адрес электронной почты или пароль, `attempt` возвращает ошибку [валидации](validation.md). Браузер возвращается к форме, где у поля `email` появляется сообщение «These credentials do not match our records». Клиент, ожидающий JSON, получает ответ с кодом `422`. Если в модели `User` есть поле с атрибутом `#[auth(username)]`, ошибка будет привязана к этому полю. Дайте полю формы такое же имя.

При успешной проверке `attempt` генерирует новый идентификатор сессии, сохраняет в ней пользователя и возвращает его. `Redirect::intended` возвращает пользователя на URL, который тот пытался открыть до того, как [`Authenticate`](#redirecting-guests) перенаправил его на страницу входа. Если такого URL нет, пользователь попадёт на указанный вами маршрут.

По умолчанию Laravel хеширует пароли с помощью bcrypt. Он также поддерживает Argon2i и Argon2id. Если вы смените `HASH_DRIVER` или повысите трудоёмкость хеширования, при следующем входе пользователя `attempt` автоматически заново захеширует его пароль с новыми настройками. Это описано в руководстве по [хешированию](hashing.md#determining-if-a-password-needs-to-be-rehashed).

<a name="throttling-login-attempts"></a>
### Ограничение числа попыток входа

Чтобы замедлить подбор пароля, `attempt` и `validate` допускают пять попыток в минуту для каждого логина из одной и той же [сети клиента](middleware.md#trusting-proxies). Laravel считает попытки по IPv4-адресу или по сети IPv6 с префиксом `/64`. Чтобы изменить лимит для формы входа, вызовите `throttle`:

```rust
use laravel::auth::Auth;
use laravel::prelude::*;
use laravel::rate_limit::Limit;

pub async fn login(auth: Auth<User>, form: Valid<Login>) -> laravel::Result<Redirect> {
    auth.attempt(&form.email, &form.password)
        .remember(form.remember)
        .throttle(Limit::per_minute(3))
        .await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

Laravel учитывает каждую попытку до проверки пароля и сбрасывает счётчик, если пароль верен. Когда пользователь исчерпывает лимит, Laravel возвращает его к форме и выводит у поля логина сообщение о том, сколько секунд нужно подождать. Клиенты, ожидающие JSON, получают то же сообщение с кодом состояния `429`. В этом примере одна потраченная попытка восстанавливается каждые 20 секунд.

При подсчёте попыток регистр, диакритические знаки и пробельные символы в начале и конце адреса электронной почты или имени пользователя не учитываются. Если у вас несколько серверов, используйте [общий cache](rate-limiting.md#cache-configuration), чтобы на всех серверах действовал единый лимит.

Если пользователь включил [двухфакторную аутентификацию](two-factor-authentication.md), тот же обработчик входа перенаправит его на страницу ввода кода, прежде чем выполнить вход. У двухфакторных кодов свой лимит попыток, поэтому новый вход не даёт злоумышленнику дополнительных попыток подобрать код.

<a name="remembering-users"></a>
### Опция «Запомнить меня»

Во многих приложениях в форме входа есть флажок «Запомнить меня». При вызове `attempt` передайте его логическое значение методу `remember`:

```rust
auth.attempt(&form.email, &form.password)
    .remember(form.remember)
    .await?;
```

При входе с опцией «Запомнить меня» пользователь получает зашифрованное cookie, которое действует 400 дней. Когда сессия истечёт, при следующем посещении это cookie позволит войти автоматически.

Чтобы отличить вход по cookie «Запомнить меня» от входа по существующей сессии в текущем запросе, вызовите `via_remember`:

```rust
if auth.via_remember().await? {
    // The user was authenticated from their remember cookie on this request...
}
```

Если в вашем приложении нужно, чтобы вход с опцией «Запомнить меня» сохранялся меньше времени, задайте время жизни cookie с помощью `remember_for` при регистрации guard сессии в `src/app.rs`:

```rust
use laravel::time::ToSpan;
use laravel::{Application, model};

use crate::models::User;

Application::configure()
    .with_auth(|auth, _| {
        auth.session::<model::Users<User>>().remember_for(30.days());
    })
```

<a name="logging-in-a-user-you-already-have"></a>
### Вход по модели пользователя

Чтобы выполнить вход сразу после регистрации, передайте пользователя в `login`. Метод выполнит вход без запроса пароля или кода двухфакторной аутентификации:

```rust
use laravel::auth::Auth;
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
    Valid(form): Valid<SignUp>,
) -> laravel::Result<Redirect> {
    let user = create!(User {
        name: &form.name,
        email: &form.email,
        password: &form.password,
    })
    .await?;

    auth.login(&user).await?;

    Ok(redirect!(dashboard::show))
}
```

`create!` сам хеширует пароль, поэтому пароль в открытом виде никогда не попадёт в базу данных. С `login` также можно использовать `.remember(true)`.

В PostgreSQL и SQLite строки сравниваются с учётом регистра, поэтому при регистрации или входе `Taylor@example.com` и `taylor@example.com` считаются разными адресами. Атрибут `#[transform(lowercase)]` приводит адрес электронной почты к нижнему регистру до вызова `unique(User::email)` и `attempt`. Подробнее см. раздел [«Преобразование входных полей»](validation.md#transforming-input-fields) в руководстве по валидации.

<a name="handling-a-failed-login-yourself"></a>
### Как обработать неудачный вход самостоятельно

Если вам нужно самостоятельно обработать неудачный вход, вызовите `validate` перед `login`. Метод `validate` возвращает найденного пользователя, не выполняя вход. Если адрес электронной почты и пароль не подходят, метод возвращает ошибку валидации `InvalidCredentials`.

Метод `login` сразу выполняет вход. Вызовите `with_two_factor()`, чтобы запросить код, если пользователь включил [двухфакторную аутентификацию](two-factor-authentication.md).

Допустим, в таблице `users` есть столбец `suspended_at`, допускающий NULL. Этот обработчик формы `Login` [из примера выше](#attempting-a-login) записывает в log неудачные попытки входа и объясняет владельцам заблокированных аккаунтов, почему они не могут войти:

```rust
use laravel::auth::{Auth, InvalidCredentials};
use laravel::prelude::*;
use laravel::validation::invalid;

pub async fn login(auth: Auth<User>, form: Valid<Login>) -> laravel::Result<Redirect> {
    let user = auth.validate(&form.email, &form.password).await.inspect_err(|error| {
        if error.is::<InvalidCredentials>() {
            tracing::info!(email = form.email, "failed login");
        }
    })?;

    if user.suspended_at.is_some() {
        invalid!(email => "This account has been suspended.");
    }

    auth.login(&user).with_two_factor().remember(form.remember).await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

<a name="retrieving-the-logged-in-user"></a>
## Получение вошедшего пользователя

Если обработчику обязательно нужен аутентифицированный пользователь, добавьте extractor `Authenticated<User>`. При разыменовании он даёт прямой доступ к модели `User`:

```rust
use laravel::auth::Authenticated;
use laravel::inertia::{self, Page, props};

pub async fn show(user: Authenticated<User>) -> Page {
    inertia::render("Dashboard", props! { "name" => &user.name })
}
```

Если к этому маршруту обратится гость, Laravel ещё до запуска обработчика перенаправит его на страницу входа или вернёт `401` для JSON-запроса — так же, как middleware [`Authenticate`](#redirecting-guests).

Для маршрутов, доступных и гостям, и вошедшим пользователям, используйте extractor `Option<Authenticated<User>>` (для гостей он даёт `None`) или используйте extractor `Auth<User>` и вызовите `auth.user().await?`. Этот вызов возвращает `Option<User>`:

```rust
use laravel::auth::Auth;
use laravel::inertia::{self, Page, props};

pub async fn home(auth: Auth<User>) -> laravel::Result<Page> {
    let name = auth.user().await?.map(|user| user.name);

    Ok(inertia::render("Home", props! { "name" => name }))
}
```

У `Auth<User>` также есть методы `check()` (возвращает `bool`) и `id()` (возвращает `Option<Id>`). Он доступен везде, где поддерживаются extractor, в том числе в [middleware](middleware.md):

```rust
if auth.check().await? {
    // The user is logged in...
}

if let Some(user_id) = auth.id().await? {
    // ...
}
```

Если у вас есть `&Request`, но нет доступа к extractor, как в методе [`share`](inertia.md#shared-data) вашего middleware Inertia, вызовите `request.user()` и явно укажите тип:

```rust
async fn share(&self, request: &Request) -> laravel::Result<Props> {
    let user: Option<User> = request.user().await?;

    Ok(props! { user => user })
}
```

Если нужно лишь узнать, вошёл ли пользователь, без загрузки модели, вызовите `request.authenticated()`. Метод возвращает `bool` и не требует параметра типа:

```rust
if request.authenticated().await? {
    // ...
}
```

Laravel сохраняет найденного пользователя на время обработки запроса. Для `Auth`, `Authenticated`, `request.user()` и `request.authenticated()` достаточно одного поиска пользователя.

<a name="protecting-routes"></a>
## Защита маршрутов

Middleware `Authenticate` пропускает только вошедших пользователей. Подключите его к группе маршрутов в файле маршрутов:

```rust
use laravel::auth::Authenticate;
use laravel::prelude::*;

pub fn routes(route: &mut Router) {
    route.middleware(Authenticate).group(|route| {
        route.get("/dashboard", dashboard::show);
        route.get("/settings", settings::show);
    });
}
```

<a name="redirecting-guests"></a>
### Перенаправление гостей

`Authenticate` отправляет гостя на [страницу входа](#marking-pages). Если гость открывал страницу запросом `GET`, Laravel сохранит её URL в сессии, чтобы `Redirect::intended` мог вернуть его туда после входа. Если клиент ожидает ответ в JSON или в приложении нет страницы входа, Laravel вернёт `401`.

<a name="pages-for-guests-only"></a>
### Страницы только для гостей

Middleware `RedirectIfAuthenticated` отправляет вошедших пользователей на [главную страницу](#marking-pages), а если она не задана — на `/`. Подключайте этот middleware к страницам, предназначенным только для гостей, например к странице входа:

```rust
use laravel::auth::RedirectIfAuthenticated;

route.middleware(RedirectIfAuthenticated).group(|route| {
    route.get("/login", auth::show_login);
    route.post("/login", auth::login);
});
```

<a name="logging-out"></a>
## Выход

Чтобы выполнить выход пользователя, вызовите `logout`. Метод очищает сессию, генерирует новый идентификатор сессии и новый CSRF token и делает cookie «Запомнить меня» этого пользователя недействительными на всех устройствах:

```rust
use laravel::auth::Auth;
use laravel::inertia::Inertia;
use laravel::prelude::*;

pub async fn logout(auth: Auth<User>, inertia: Inertia) -> laravel::Result<Redirect> {
    auth.logout().await?;

    inertia.clear_history();

    Ok(Redirect::to("/"))
}
```

После выхода кнопка «Назад» в браузере всё ещё может показать страницы, которые пользователь видел, пока был в системе. Если вы используете [Inertia](inertia.md#history-encryption), включите шифрование истории в middleware Inertia и вызывайте `clear_history` при выходе, как в примере выше. Тогда кнопка «Назад» не сможет восстановить эти страницы:

```rust
impl inertia::Middleware for HandleInertiaRequests {
    // ...

    fn configure(&self, config: inertia::Config) -> inertia::Config {
        config.encrypt_history(true)
    }
}
```

<a name="logging-out-the-current-device"></a>
### Выход на текущем устройстве

Чтобы пользователь вышел только на текущем устройстве, вызовите `logout_current_device`. Как и `logout`, этот метод очищает сессию, генерирует новый идентификатор сессии и новый CSRF token и удаляет cookie «Запомнить меня» в текущем браузере. На других устройствах пользователя cookie «Запомнить меня» продолжают действовать:

```rust
auth.logout_current_device().await?;
```

<a name="logging-out-other-devices"></a>
### Выход на других устройствах

Если пользователь забыл выйти из аккаунта на общем компьютере, он может завершить остальные сессии с устройства, которым сейчас пользуется. Запросите текущий пароль и передайте его в `logout_other_devices`:

```rust
use laravel::auth::Auth;
use laravel::hash::Password;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct LogoutOtherDevices {
    #[validate(required)]
    password: Password,
}

pub async fn logout_other_devices(
    auth: Auth<User>,
    Valid(form): Valid<LogoutOtherDevices>,
) -> laravel::Result<Redirect> {
    auth.logout_other_devices(&form.password).await?;

    Ok(Redirect::back().with("status", "You're logged out on your other devices."))
}
```

Если пароль неверен, Laravel возвращает ошибку валидации для поля `password`. Если пароль верен, Laravel завершает остальные сессии пользователя и делает недействительными его cookie «Запомнить меня». При этом [персональные token доступа](api-authentication.md) продолжают действовать.

<a name="password-confirmation"></a>
## Подтверждение пароля

Перед некоторыми действиями может понадобиться подтверждение пароля. Например, перед просмотром кодов восстановления, изменением настроек оплаты или удалением аккаунта. Чтобы защитить эти маршруты, подключите к ним `RequirePassword` в `src/routes/web.rs`. Маршруты самой формы подтверждения оставьте за пределами этой группы:

```rust
use laravel::auth::{Authenticate, RequirePassword};
use laravel::http::middleware::Throttle;

route.middleware(Authenticate).group(|route| {
    route.get("/confirm-password", password::show);

    route
        .post("/confirm-password", password::confirm)
        .middleware(Throttle::per_minute(5));
});

route
    .get("/settings/security", security::show)
    .middleware(RequirePassword::default());
```

`RequirePassword` отправляет гостей на страницу входа. Если вошедший пользователь не подтверждал пароль в последние три часа, Laravel перенаправляет его к обработчику с атрибутом `#[laravel::auth::page(confirm_password)]`. На запросы, ожидающие JSON, Laravel вместо перенаправления отвечает кодом `423`.

В `src/http/handlers/password.rs` выведите форму с полем `password`. Когда пользователь отправит форму, вызовите `confirm_password` и перенаправьте его на страницу, которую он запрашивал изначально:

```rust
use laravel::auth::Auth;
use laravel::hash::Password;
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;

use crate::http::handlers::dashboard;
use crate::models::User;

#[laravel::auth::page(confirm_password)]
pub async fn show() -> Page {
    inertia::render("Auth/ConfirmPassword", props! {})
}

#[laravel::input]
#[validate(authenticated)]
pub struct ConfirmPassword {
    #[validate(required)]
    password: Password,
}

pub async fn confirm(
    auth: Auth<User>,
    form: Valid<ConfirmPassword>,
) -> laravel::Result<Redirect> {
    auth.confirm_password(&form.password).await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

Если пароль неверен, Laravel возвращает ошибку валидации для поля `password`. Если пароль верен, Laravel сохраняет подтверждение в сессии. По умолчанию подтверждение действует три часа. Чтобы запрашивать его чаще, задайте более короткий интервал, например `RequirePassword::within(15.minutes())`.

Если срок подтверждения истечёт, пока пользователь заполняет форму, `Redirect::intended` вернёт его к ней, если браузер передал `Referer` с адресом на вашем сайте. Иначе пользователь попадёт на указанный вами маршрут. Laravel не повторяет исходный запрос, поэтому форму придётся отправить снова.

В тесте добавьте `password_confirmed` после `acting_as`, чтобы открыть защищённый маршрут без предварительной отправки формы подтверждения:

```rust
app.get("/settings/security")
    .acting_as(&user)
    .password_confirmed()
    .await
    .assert_ok();
```

<a name="changing-a-password"></a>
## Смена пароля

Чтобы сменить пароль вошедшего пользователя, вызовите `update_password`. Метод хеширует пароль, сохраняет хеш и оставляет пользователя в системе на текущем устройстве. Запрашивайте и текущий пароль, чтобы тот, кто найдёт разблокированный ноутбук пользователя, не смог перехватить управление аккаунтом:

```rust
use laravel::auth::Auth;
use laravel::hash::Password;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct UpdatePassword {
    #[validate(required, current_password)]
    current_password: Password,
    #[validate(required, password, confirmed)]
    password: Password,
}

pub async fn update(
    auth: Auth<User>,
    Valid(form): Valid<UpdatePassword>,
) -> laravel::Result<Redirect> {
    auth.update_password(&form.password).await?;

    Ok(Redirect::back().with("status", "Password updated."))
}
```

Смена пароля завершает все остальные сессии пользователя и делает недействительными все остальные cookie «Запомнить меня», в том числе те, которыми пользуется злоумышленник. Это происходит при любом изменении сохранённого хеша, даже если вы сохранили его другим способом (например, с помощью консольной команды).

<a name="request-guards"></a>
## Аутентификация без сохранения состояния

Для большинства мобильных приложений и интеграций достаточно [персональных token доступа](api-authentication.md). Если ваше приложение уже выдаёт собственные учётные данные, можно реализовать trait `RequestGuard` для [сервиса](container.md). Его метод `user` проверяет входящий `Request` и возвращает соответствующего пользователя или `None`, если аутентифицировать запрос не удалось.

Храните хеш каждого token API вместо самого token в открытом виде, чтобы утечка базы данных не раскрыла действующие учётные данные. Допустим, в таблице `users` есть столбец `api_token`, в котором хранится хеш SHA-256, вычисленный с помощью crate [`sha2`](https://docs.rs/sha2) и [`hex`](https://docs.rs/hex), установленных командой `cargo add sha2 hex`. Этот guard в `src/http/guards.rs` считывает Bearer token из заголовка `Authorization: Bearer`:

```rust
use laravel::auth::RequestGuard;
use laravel::container::singleton;
use laravel::prelude::*;
use sha2::{Digest, Sha256};

use crate::models::User;

#[singleton]
pub struct ApiTokens;

impl RequestGuard for ApiTokens {
    type User = User;

    async fn user(&self, request: &mut Request) -> laravel::Result<Option<User>> {
        let Some(token) = request.bearer_token() else {
            return Ok(None);
        };

        let hash = hex::encode(Sha256::digest(token));

        User::first_where(User::api_token.eq(hash)).await
    }
}
```

Чтобы защитить маршруты этим guard, используйте `Authenticate::via`. Он запускает guard для каждого запроса:

```rust
use laravel::auth::Authenticate;

route.middleware(Authenticate::via::<ApiTokens>()).group(|route| {
    route.get("/me", users::me);
});
```

Если guard возвращает `Ok(None)`, Laravel пробует запасные guard, если они есть. По умолчанию Laravel отвечает гостям кодом `401` на JSON-запросы и перенаправляет их на страницу входа при запросах из браузера. Чтобы вместо этого предложить клиенту аутентификацию по Bearer token, верните `Err(laravel::abort(401).with_header("WWW-Authenticate", "Bearer"))`. Ошибка прерывает аутентификацию, даже если маршрут доступен гостям или использует ещё один guard.

Если ваш guard проверяет дополнительные сведения об учётных данных, например запись о ключе API или поля token, добавьте их к запросу через `request.extensions_mut().insert(...)` перед тем, как вернуть `Ok(Some(user))`. Тогда их смогут прочитать обработчики и последующие middleware. Добавляйте сведения только после аутентификации пользователя, поскольку запасной guard может аутентифицировать другого пользователя.

После того как guard аутентифицирует запрос, `Authenticated<User>`, `Auth<User>` и `request.user()` дают доступ к этому пользователю:

```rust
use laravel::prelude::*;

pub async fn me(Authenticated(user): Authenticated<User>) -> Json<User> {
    Json(user)
}
```

Guard запроса работает без сессии. Если ваш guard аутентифицирует запрос без сохранения состояния, `login`, `attempt`, `logout`, `logout_current_device` и `update_password` возвращают ошибку сервера. А встроенные в Laravel [персональные token доступа](api-authentication.md) позволяют пользователям менять пароль и без сессии.

<a name="fallback-guards"></a>
### Запасные guard

Чтобы на одном маршруте можно было использовать несколько guard запроса, добавьте в цепочку `.or::<G>()`. Laravel проверяет guard по порядку и использует первого найденного пользователя:

```rust
route
    .get("/items", items::index)
    .middleware(Authenticate::via::<ApiTokens>().or::<DeviceTokens>());
```

Чтобы перейти к guard сессии, если ни один guard запроса не нашёл пользователя, добавьте в цепочку `.or_session()`. Для такой проверки нужна сессия, поэтому используйте этот метод на маршрутах с сессией, например в группе `web` или на маршрутах `api` с `EncryptCookies` и `StartSession`. На маршрутах `web` middleware `PreventRequestForgery` выполняется до middleware маршрута. Поэтому клиентам вне браузера, которые используют token, при отправке запросов, меняющих состояние (`POST`, `PUT`, `PATCH`, `DELETE`), нужно либо проходить проверку CSRF, либо обращаться к отдельному маршруту `api` без сохранения состояния:

```rust
route
    .get("/me", users::me)
    .middleware(Authenticate::via::<ApiTokens>().or_session());
```

<a name="optional-authentication"></a>
### Необязательная аутентификация

Если публичный маршрут меняет ответ при наличии учётных данных, добавьте в цепочку `.optional()`, чтобы маршрут оставался доступным и для гостей. На маршрутах без сохранения состояния для гостей extractor `Option<Authenticated<User>>` даёт `None`, а `Auth<User>::user()` возвращает `Ok(None)` вместо ошибки из-за отсутствия сессии. Без `.or_session()` метод `.optional()` игнорирует cookie сессии даже на маршрутах `web`. Добавьте в цепочку `.or_session().optional()` (порядок вызовов не важен), чтобы Laravel сначала проверял guard запроса, затем guard сессии и всё равно пропускал гостей:

```rust
// Bearer token or guest (stateless API route)...
route
    .get("/posts", posts::index)
    .middleware(Authenticate::via::<ApiTokens>().optional());

// Bearer token, browser session, or guest (web route)...
route
    .get("/feed", feed::index)
    .middleware(Authenticate::via::<ApiTokens>().or_session().optional());
```

<a name="events"></a>
## События

Вам может понадобиться записывать время входа пользователя или уведомлять его о сбросе пароля. Laravel предоставляет следующие [события](events.md) в `laravel::auth::events`. В событиях, которые передают пользователя, замените `U` на свой тип пользователя, например `LoggedIn<User>`:

| Событие | Когда отправляется |
| --- | --- |
| `AttemptingLogin` | Перед тем как `attempt` проверит учётные данные. |
| `CredentialsValidated<U>` | До входа пользователя `attempt` или `validate` подтверждает, что учётные данные верны. |
| `CurrentDeviceLoggedOut<U>` | Пользователь выходит через `logout_current_device`, или сессия перестаёт аутентифицировать его после смены пароля вне этой сессии. |
| `EmailVerified<U>` | `EmailVerification::verify` подтверждает ранее не подтверждённый адрес. |
| `LoggedIn<U>` | Пользователь входит через `login` или `attempt` либо повторно входит по cookie «Запомнить меня». |
| `LoggedOut<U>` | Пользователь выходит через `logout`. |
| `LoginFailed<U>` | Вызов `attempt` завершается ошибкой из-за неверных учётных данных. |
| `LoginThrottled` | При проверке пароля превышен лимит попыток входа. |
| `OtherDevicesLoggedOut<U>` | `logout_other_devices` или `update_password` выводит пользователя из системы на других устройствах. |
| `PasswordReset<U>` | `Passwords::reset` сбрасывает пароль по действительному token. |
| `PasswordResetLinkSent<U>` | Laravel ставит письмо для сброса пароля в queue, или ваш код успешно отправляет письмо. |
| `PasswordUpdated<U>` | `update_password` меняет пароль. |
| `RecoveryCodesGenerated<U>` | Laravel генерирует коды восстановления при настройке или заменяет набор кодов. |
| `RecoveryCodeUsed<U>` | Пользователь завершает вход с помощью кода восстановления. Поле `remaining` показывает, сколько кодов осталось. |
| `Registered<U>` | Обработчик регистрации отправляет это событие после создания аккаунта. |
| `TwoFactorChallenged<U>` | Для входа требуется второй фактор. |
| `TwoFactorDisabled<U>` | Пользователь удаляет свой аутентификатор. |
| `TwoFactorEnabled<U>` | Пользователь подтверждает настройку двухфакторной аутентификации. |
| `TwoFactorFailed<U>` | При входе Laravel отклоняет неверный или уже использованный код. |
| `TwoFactorThrottled<U>` | Пользователь превышает лимит попыток ввода кода при входе или настройке. |
| `UserAuthenticated<U>` | При загрузке пользователя из сессии или по персональному token доступа во время запроса, а также при входе через `login` или `attempt`. |

Например, если вы добавили столбец `last_login_at` в таблицу `users` и одноимённое поле в модель `User`, в `src/listeners/` можно определить [listener](events.md#defining-listeners), который будет обновлять это поле при каждом входе пользователя:

```rust
use laravel::auth::events::LoggedIn;
use laravel::event::{Event, listener};
use laravel::model::update;

use crate::models::User;

#[listener]
pub async fn record_last_login(event: Event<LoggedIn<User>>) -> laravel::Result<()> {
    let mut user = event.user.clone();

    update!(user { last_login_at: laravel::now() }).await?;

    Ok(())
}
```

<a name="dispatching-the-registered-event"></a>
### Отправка события `Registered`

Приложение само определяет, в какой момент считать пользователя зарегистрированным. В [обработчике регистрации](#logging-in-a-user-you-already-have) отправьте `Registered` после создания пользователя и до вызова `login`. При [самостоятельной отправке](events.md) события ошибки listener возвращаются в ваш обработчик, а при отправке событий самим Laravel в процессе аутентификации этого не происходит:

```rust
use laravel::auth::events::Registered;

laravel::event::dispatch(Registered { user: user.clone() }).await?;
```

<a name="event-payloads-and-listener-behavior"></a>
### Payload событий и поведение listener

В нескольких событиях вместе с пользователем передаются дополнительные поля для listener, которые регистрируют входы и проводят аудит безопасности:

- В событии `LoggedIn` есть поле `event.remember`. Его значение равно `true` и при входе с включённой опцией «Запомнить меня», и при повторном входе по cookie «Запомнить меня». Чтобы различить эти случаи, проверьте результат [`via_remember`](#remembering-users) для текущего запроса. Если пользователь включил [двухфакторную аутентификацию](two-factor-authentication.md), событие `CredentialsValidated` отправляется сразу после проверки верного пароля. Чтобы записать, что вход завершён, дождитесь `LoggedIn`.
- События `AttemptingLogin`, `LoginFailed` и `LoginThrottled` содержат в поле `event.login` адрес электронной почты или имя пользователя, указанные при входе. Пароль эти события никогда не передают. В событии `LoginFailed` поле `event.user` содержит найденного пользователя или `None`, если его не нашли. Если попытка превышает лимит, Laravel отправляет `LoginThrottled` с полями `event.ip` и `event.retry_after` вместо `AttemptingLogin` и `LoginFailed`.
- Событие `TwoFactorThrottled` содержит поля `event.user` и `event.retry_after`. Последнее показывает, сколько пользователю нужно подождать до следующей попытки. Если лимит превышен, Laravel не проверяет код и не отправляет `TwoFactorFailed`.

Laravel [сообщает](errors.md#reporting-errors) об ошибках listener, не прерывая аутентификацию, даже если listener выполняются [после commit транзакции](events.md#database-transactions). При откате транзакции Laravel отбрасывает события, которые ещё не отправлены. При аутентификации через [guard запроса](#request-guards) и при назначении пользователя через `acting_as` в тесте события входа не отправляются.

<a name="testing"></a>
## Тестирование

Чтобы отправить тестовый запрос от имени вошедшего пользователя, используйте `acting_as`:

```rust
use app::models::User;
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_dashboard_greets_the_user(app: Application) -> laravel::Result<()> {
    let user = User::factory().create().await?;

    app.get("/dashboard")
        .acting_as(&user)
        .await
        .assert_ok()
        .assert_see(&format!("Hello, {}", user.name));

    Ok(())
}
```

`acting_as` работает и на маршрутах, которые защищает [guard запроса](#request-guards). При этом guard не запускается.

Чтобы протестировать сам вход, создайте пользователя с помощью фабрики и отправьте его учётные данные POST-запросом на маршрут входа:

```rust
use app::models::User;
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn users_can_log_in(app: Application) -> laravel::Result<()> {
    let user = create!(User::factory() { password: "password" }).await?;

    let response = app
        .post("/login")
        .form([("email", user.email.as_str()), ("password", "password")])
        .await;

    response
        .assert_redirect_to("/dashboard")
        .assert_authenticated_as(&user);

    app.get("/dashboard")
        .with_cookies_from(&response)
        .await
        .assert_ok();

    Ok(())
}
```

`assert_authenticated` проверяет, что в сессии есть вошедший пользователь, `assert_authenticated_as(&user)` проверяет, какой именно пользователь вошёл, а `assert_guest` подтверждает, что ни один пользователь не аутентифицирован (например, после отправки неверного пароля). Вызов `with_cookies_from(&response)` переносит cookie сессии из ответа в следующий запрос.

Чтобы протестировать маршрут, защищённый [`RequirePassword`](#password-confirmation), без предварительной отправки формы подтверждения, добавьте `password_confirmed` после `acting_as`:

```rust
#[laravel::test]
async fn users_can_view_security_settings(
    app: Application,
) -> laravel::Result<()> {
    let user = User::factory().create().await?;

    app.get("/settings/security")
        .acting_as(&user)
        .password_confirmed()
        .await
        .assert_ok();

    Ok(())
}
```
