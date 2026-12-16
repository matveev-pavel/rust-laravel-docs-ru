# Вход через сторонние сервисы

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Google](#google)
    - [GitHub](#github)
    - [Microsoft](#microsoft)
- [Подготовка таблицы пользователей](#preparing-your-users-table)
- [Аутентификация](#authentication)
    - [Маршрутизация](#routing)
    - [Вход пользователя](#logging-the-user-in)
    - [Привязка существующих аккаунтов](#linking-existing-accounts)
    - [Если пользователь отменил вход](#when-the-user-cancels)
    - [Области доступа и необязательные параметры](#access-scopes-and-optional-parameters)
    - [Динамическая загрузка учётных данных клиента](#dynamic-client-credentials)
- [Получение данных пользователя](#retrieving-user-details)
    - [Вход только для аккаунтов вашей организации](#restricting-logins-to-your-organization)
- [Добавление провайдеров](#adding-providers)
    - [Получение профилей через API провайдера](#reading-profiles-from-the-providers-api)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Вход через существующий аккаунт Google, GitHub или Microsoft избавляет пользователя от необходимости придумывать ещё один пароль. Можно также [добавить других провайдеров](#adding-providers), например GitLab, Discord или собственный OAuth-сервер вашей компании. Модуль `laravel::auth::social` выполняет перенаправление OAuth, проверяет состояние и запрашивает профиль. Он возвращает идентификатор пользователя у провайдера, имя и адрес электронной почты, чтобы приложение могло сохранить нужные данные и аутентифицировать пользователя с помощью [`Auth`](authentication.md#logging-in-a-user-you-already-have).

При входе через сторонние сервисы состояние OAuth хранится в [сессии](session.md), поэтому зарегистрируйте маршруты входа в группе middleware `web`.

<a name="configuration"></a>
## Конфигурация

Чтобы пользователи могли войти через провайдера, создайте OAuth-приложение в его консоли разработчика. Консоль выдаст идентификатор и секрет клиента. Добавьте их в файл `.env`. Укажите только тех провайдеров, через которых можно войти в ваше приложение.

```ini
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

При создании приложения консоль также запросит URL для callback. По этому адресу провайдер возвращает пользователя после того, как тот даст приложению разрешение. Laravel ожидает путь `/auth/{provider}/callback` по адресу вашего приложения (например, `https://example.com/auth/google/callback`). Для локальной разработки зарегистрируйте также `http://localhost:8000/auth/google/callback`.

Чтобы использовать другой URL для callback, укажите в `GOOGLE_REDIRECT_URI`, `GITHUB_REDIRECT_URI` или `MICROSOFT_REDIRECT_URI` URL, который вы зарегистрировали у провайдера. Задайте тот же путь в [маршруте для callback](#routing). Если указать только путь, Laravel сформирует полный URL на основе URL приложения.

```ini
GOOGLE_REDIRECT_URI=/login/google/callback
```

<a name="google"></a>
### Google

В [консоли Google Cloud](https://console.cloud.google.com/apis/credentials) создайте **идентификатор клиента OAuth** типа **Веб-приложение** и добавьте URL для callback в список **Разрешённые URI перенаправления**.

<a name="github"></a>
### GitHub

В настройках GitHub откройте **Developer settings**, затем **OAuth Apps** и создайте новое приложение. Укажите URL для callback в поле **Authorization callback URL**.

Если в вашей компании используется GitHub Enterprise Server, создайте OAuth-приложение на этом сервере и укажите его адрес в `GITHUB_URL`. Laravel будет перенаправлять пользователей на этот сервер для входа и получать их профили через его API `/api/v3`.

```ini
GITHUB_URL=https://github.example.com
```

<a name="microsoft"></a>
### Microsoft

В центре администрирования Microsoft Entra откройте раздел **Регистрация приложений** и зарегистрируйте новое приложение. Добавьте URL для callback как URI перенаправления для платформы **Веб**, затем создайте секрет клиента в разделе **Сертификаты и секреты**.

Выбранные **Поддерживаемые типы учётных записей** должны соответствовать значению `MICROSOFT_TENANT`.

| `MICROSOFT_TENANT` | Кто может войти |
| --- | --- |
| `common` | Все, у кого есть рабочий, учебный или личный аккаунт Microsoft. Значение по умолчанию |
| `organizations` | Все, у кого есть рабочий или учебный аккаунт |
| `consumers` | Все, у кого есть личный аккаунт Microsoft |
| Идентификатор tenant | Только пользователи этой организации |

В разделе **Конфигурация токенов** добавьте в token идентификации необязательное утверждение `xms_edov`. Оно подтверждает, что Microsoft проверила адрес электронной почты рабочего или учебного аккаунта. Без этого утверждения Laravel считает такие адреса неподтверждёнными и не будет [привязывать такие аккаунты](#linking-existing-accounts) к существующим пользователям. Для личных аккаунтов Microsoft это утверждение не нужно.

<a name="preparing-your-users-table"></a>
## Подготовка таблицы пользователей

Добавьте в таблицу `users` столбцы `provider` и `provider_id`, чтобы хранить данные о привязанном аккаунте пользователя у провайдера. Столбец `password` должен допускать отсутствие значения для пользователей, которые регистрируются без пароля. Эта миграция обновляет стандартную таблицу `users`.

```rust
// database/migrations/2026_11_06_120000_add_social_login_to_users_table.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .alter("users", |table| {
            table.string("password").nullable().change();
            table.string("provider").nullable();
            table.string("provider_id").nullable();

            table.unique(["provider", "provider_id"]);
        })
        .await
}
```

Затем добавьте поля в модель `User` и укажите для пароля тип `Option`. Поле типа `Provider` хранит имя провайдера, например `google` или `github`.

```rust
// src/models/user.rs
use laravel::auth::social::Provider;
use laravel::auth::{Authenticatable, RememberToken};
use laravel::hash::PasswordHash;
use laravel::model::model;
use laravel::time::Timestamp;

#[model]
#[derive(Authenticatable)]
pub struct User {
    pub id: i64,
    pub name: String,
    pub email: String,
    pub email_verified_at: Option<Timestamp>,
    #[serde(skip)]
    pub password: Option<PasswordHash>,
    #[serde(skip)]
    pub remember_token: Option<RememberToken>,
    pub provider: Option<Provider>,
    pub provider_id: Option<String>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}
```

Пользователи, у которых есть пароль, по-прежнему могут пользоваться формой входа. Пользователь, зарегистрировавшийся через провайдера, сможет войти через форму, только когда задаст пароль через [сброс пароля](passwords.md).

<a name="authentication"></a>
## Аутентификация

<a name="routing"></a>
### Маршрутизация

Для входа через провайдера нужны два маршрута. Первый перенаправляет пользователя к провайдеру, второй принимает его по возвращении. Благодаря параметру `{provider}` одна пара маршрутов подходит для всех провайдеров. Добавьте их в `src/routes/web.rs` в группу [`RedirectIfAuthenticated`](authentication.md#pages-for-guests-only) вместе с остальными страницами, доступными только гостям.

```rust
use laravel::auth::RedirectIfAuthenticated;
use laravel::prelude::*;

use crate::http::handlers::social;

pub fn routes(route: &mut Router) {
    route.middleware(RedirectIfAuthenticated).group(|route| {
        route.get("/auth/{provider}/redirect", social::redirect);
        route.get("/auth/{provider}/callback", social::callback);
    });
}
```

Обработчик маршрута перенаправления передаёт провайдера функции `social::redirect`, которая перенаправляет пользователя на страницу входа провайдера.

```rust
// src/http/handlers/social.rs
use laravel::auth::social::{self, Provider};
use laravel::prelude::*;

pub async fn redirect(Params(provider): Params<Provider>) -> laravel::Result<Redirect> {
    social::redirect(provider)
}
```

`social::redirect` принимает `google`, `github`, `microsoft` и имена [добавленных вами провайдеров](#adding-providers). Если в URL указано другое имя, функция возвращает `404`. Если у провайдера не задан идентификатор или секрет клиента, функция также возвращает `404` и записывает в log предупреждение с именами недостающих переменных окружения.

На странице входа добавьте ссылку на маршрут перенаправления. Подойдёт и компонент `<Link>` из Inertia, и обычный тег `<a>`. При переходе через `<Link>` Inertia получает от `social::redirect` команду перейти за пределы приложения с полной загрузкой страницы, поскольку фоновый запрос не может перейти по перенаправлению к провайдеру.

```tsx
import { Link } from "@inertiajs/react";

<Link href="/auth/google/redirect">Continue with Google</Link>
<Link href="/auth/microsoft/redirect">Continue with Microsoft</Link>
```

<a name="logging-the-user-in"></a>
### Вход пользователя

Когда пользователь даёт приложению разрешение, провайдер перенаправляет его обратно на маршрут для callback. Функция `social::user` проверяет, что состояние OAuth в callback соответствует попытке входа в текущей сессии, и получает профиль пользователя у провайдера. Этот обработчик callback создаёт аккаунт при первом входе и аутентифицирует пользователя.

```rust
use laravel::auth::Auth;
use laravel::auth::social::{self, Provider};
use laravel::model::{create, update};
use laravel::prelude::*;

use crate::http::handlers::{dashboard, login};
use crate::models::User;

pub async fn callback(
    Params(provider): Params<Provider>,
    auth: Auth<User>,
) -> laravel::Result<Redirect> {
    let profile = social::user(provider).await?;

    let Some(user) = find_or_create_user(&profile).await? else {
        return Ok(
            redirect!(login::show)
                .with("status", "We couldn't confirm your email address."),
        );
    };

    auth.login(&user).remember(true).await?;

    Ok(Redirect::intended(dashboard::show, ()))
}

async fn find_or_create_user(profile: &social::User) -> laravel::Result<Option<User>> {
    let linked = User::first_where(
        User::provider.eq(&profile.provider) & User::provider_id.eq(&profile.id),
    )
    .await?;

    if linked.is_some() {
        return Ok(linked);
    }

    let Some(email) = profile.verified_email().map(str::to_lowercase) else {
        return Ok(None);
    };

    if let Some(mut user) = User::first_where(User::email.eq(&email)).await? {
        if user.email_verified_at.is_none() {
            update!(user { password: None, email_verified_at: laravel::now() }).await?;
        }

        if user.provider.is_none() {
            update!(user { provider: &profile.provider, provider_id: &profile.id }).await?;
        }

        return Ok(Some(user));
    }

    let user = create!(User {
        name: profile.name.as_deref().unwrap_or(&email),
        email: &email,
        email_verified_at: laravel::now(),
        provider: &profile.provider,
        provider_id: &profile.id,
    })
    .await?;

    Ok(Some(user))
}
```

При повторном входе обработчик находит пользователя по его идентификатору у провайдера. Идентификатор сохраняется, даже если пользователь поменяет адрес электронной почты у провайдера. Всегда ищите пользователя сначала по `profile.provider` и `profile.id`. Никогда не опирайтесь только на адрес электронной почты.

Провайдер уже подтвердил адрес электронной почты нового пользователя, поэтому обработчик помечает адрес как подтверждённый, и пользователь не получает [письмо для подтверждения адреса](verification.md). Если провайдер не передал подтверждённый адрес, обработчик возвращает пользователя на страницу входа и выводит сообщение.

<a name="linking-existing-accounts"></a>
### Привязка существующих аккаунтов

Пользователь, который зарегистрировался с паролем, может позже нажать **Continue with Google**. Обработчик из примера выше найдёт его аккаунт по адресу электронной почты, привяжет к нему аккаунт Google и аутентифицирует пользователя.

Перед привязкой аккаунта с адресом электронной почты, который ни разу не подтверждали, обработчик удаляет пароль этого аккаунта. Иначе злоумышленник мог бы зарегистрироваться с чужим адресом и своим паролем, дождаться, пока настоящий владелец войдёт через Google, и затем войти с этим паролем. Удаление пароля также делает недействительными все существующие сессии и cookie функции «Запомнить меня». Провайдер уже подтвердил, что адрес электронной почты принадлежит пользователю, поэтому обработчик помечает адрес как подтверждённый. Если пользователь позже захочет задать пароль, он сможет сделать это через [сброс пароля](passwords.md).

Привязывайте аккаунты только по адресу электронной почты, который вернул `verified_email`. Метод возвращает адрес, только если провайдер подтвердил, что его контролирует пользователь. Неподтверждённый адрес может принадлежать кому угодно. Например, администратор любой организации Microsoft может указать адрес вашего пользователя в одном из аккаунтов этой организации. Привязка по такому адресу позволит администратору войти от имени вашего пользователя.

Если адрес нужен не для привязки аккаунтов, а для отображения или связи с пользователем, возьмите его из `profile.email`. Это поле содержит даже неподтверждённый адрес, а `verified` показывает, подтвердил ли провайдер, что адрес принадлежит пользователю.

<a name="when-the-user-cancels"></a>
### Если пользователь отменил вход

Если пользователь отказывает приложению в доступе на экране запроса разрешений у провайдера, `social::user` возвращает `social::Error::Denied`. Ответ будет с кодом `403`, если пробросить эту ошибку через `?`. Чтобы вместо этого перенаправить пользователя обратно на страницу входа, разберите результат в обработчике callback:

```rust
let profile = match social::user(provider).await {
    Ok(profile) => profile,
    Err(social::Error::Denied) => return Ok(redirect!(login::show)),
    Err(error) => return Err(error.into()),
};
```

Остальные ошибки пробрасывайте через `?`. Ошибка `Error::InvalidState` даёт ответ с кодом `403`, если состояние OAuth в callback не соответствует попытке входа, начатой в этой сессии (например, если снова открыть старый URL для callback). Ошибка `Error::Provider` даёт ответ с кодом `502`, если провайдер вернул ошибку или ответ, которому нельзя доверять. Laravel автоматически записывает подробности в log.

<a name="access-scopes-and-optional-parameters"></a>
### Области доступа и необязательные параметры

По умолчанию каждый провайдер запрашивает профиль и адрес электронной почты пользователя. Если нужны дополнительные права, например доступ к репозиториям пользователя на GitHub, вызовите `social::provider` и добавьте нужные области доступа перед перенаправлением. Они дополнят области доступа по умолчанию.

```rust
use laravel::auth::social::{self, Provider};
use laravel::prelude::*;

pub async fn connect_github() -> laravel::Result<Redirect> {
    social::provider(Provider::GITHUB).scopes(["repo"]).redirect()
}
```

Некоторые провайдеры принимают дополнительные параметры при перенаправлении. Например, с параметром `prompt=select_account` Google и Microsoft показывают экран выбора аккаунта, даже если пользователь вошёл только в один аккаунт.

```rust
social::provider(Provider::GOOGLE).with([("prompt", "select_account")]).redirect()
```

Модуль входа через сторонние сервисы сам задаёт `state`, `scope`, `redirect_uri` и ещё несколько параметров. Если передать любой из них, `with` вызовет панику. Запрашивайте области доступа через `scopes`.

<a name="dynamic-client-credentials"></a>
### Динамическая загрузка учётных данных клиента

По умолчанию Laravel читает учётные данные OAuth для каждого провайдера из файла `.env`. Если приложению нужно динамически загружать учётные данные во время выполнения (например, в мультитенантном приложении, где каждая команда хранит свой OAuth-клиент в базе данных), передайте структуру `Credentials` методу `client` как при перенаправлении, так и в callback:

```rust
use laravel::auth::social::{self, Provider};
use laravel::config::social::Credentials;

let credentials = Credentials {
    client_id: team.google_client_id.clone(),
    client_secret: team.google_client_secret.clone(),
    redirect: Some(format!("/auth/google/callback?team={}", team.id)),
};

// Redirect...
social::provider(Provider::GOOGLE)
    .client(credentials)
    .redirect()

// Callback...
let profile = social::provider(Provider::GOOGLE)
    .client(credentials)
    .user()
    .await?;
```

При вызове `client` Laravel игнорирует переменные окружения провайдера, поэтому их можно оставить незаданными. Убедитесь, что все указанные вами URL для callback зарегистрированы у вашего OAuth-провайдера.

<a name="retrieving-user-details"></a>
## Получение данных пользователя

Функция `social::user` возвращает `social::User` с полями профиля, полученными от провайдера.

| Поле | Тип | Описание |
| --- | --- | --- |
| `provider` | `Provider` | Провайдер, через которого вошёл пользователь |
| `id` | `String` | Неизменный идентификатор пользователя у провайдера |
| `name` | `Option<String>` | Полное имя пользователя |
| `nickname` | `Option<String>` | Имя пользователя в сервисе, например его логин на GitHub (`None` для Google и Microsoft) |
| `email` | `Option<Email>` | Адрес электронной почты (`email.address`) и признак подтверждения адреса провайдером (`email.verified`) |
| `avatar` | `Option<String>` | URL аватара пользователя (`None` для Microsoft) |
| `token` | `Token` | Token доступа OAuth для вызовов API провайдера от имени пользователя |
| `raw` | `serde_json::Value` | Необработанные утверждения или payload профиля, которые вернул провайдер |

В `Token` хранятся учётные данные OAuth. Это `access` (`String`), `refresh` (`Option<String>`), `expires_at` (`Option<Timestamp>`) и `scopes` (`Vec<String>`). Если вам понадобится обращаться к API провайдера позже, сохраните `Token` в [зашифрованном столбце](encryption.md#encrypted-lists-and-structs).

```rust
// src/models/user.rs
use laravel::auth::social::Token;
use laravel::crypt::Encrypted;
use laravel::model::model;

#[model]
pub struct User {
    pub id: i64,
    // ...
    #[serde(skip)]
    pub github_token: Option<Encrypted<Token>>,
}
```

Сохраните `profile.token` в callback. Когда понадобится обратиться к API провайдера, прочитайте `token.access`.

```rust
use laravel::http::client;
use laravel::model::update;

// Store the encrypted token in your callback...
update!(user { github_token: profile.token }).await?;

// Later, read the decrypted token to call the provider's API...
if let Some(token) = &user.github_token {
    let repos = client::get("https://api.github.com/user/repos")
        .token(&token.access)
        .await?;
}
```

Остальные данные от провайдера читайте из `raw` в callback. Для Google и Microsoft в `raw` хранятся утверждения из token идентификации пользователя. Для GitHub там хранится ответ API GitHub на запрос к `/user`. В этом ответе указана компания пользователя.

```rust
let company = profile.raw["company"].as_str();
```

<a name="restricting-logins-to-your-organization"></a>
### Вход только для аккаунтов вашей организации

Чтобы разрешить вход только через аккаунты Microsoft вашей организации, укажите идентификатор своего tenant в [`MICROSOFT_TENANT`](#microsoft). Microsoft откажет всем остальным.

Для Google добавьте проверку в обработчик callback сразу после того, как `social::user` вернёт профиль. У аккаунтов Google Workspace домен указан в утверждении `hd`. У личных аккаунтов этого утверждения нет.

```rust
laravel::abort_if(profile.provider == Provider::GOOGLE && profile.raw["hd"] != "example.com", 403)?;
```

Можно также передать `("hd", "example.com")` в [`with`](#access-scopes-and-optional-parameters), чтобы Google предлагал на экране выбора только аккаунты вашей организации. Проверку всё равно оставьте, поскольку любой может убрать параметр из URL.

<a name="adding-providers"></a>
## Добавление провайдеров

Если пользователи входят через сервис, который Laravel не поддерживает из коробки (GitLab, Okta, Keycloak и другие), можно зарегистрировать собственного провайдера OAuth 2.0 под любым именем. После регистрации `social::redirect`, `social::user` и `social::fake` будут принимать это имя наряду с `google`, поэтому маршруты, обработчик callback и тесты с этой страницы будут работать без изменений. Зарегистрируйте `/auth/gitlab/callback` как URL для callback у провайдера, как и для Google.

Для собственных провайдеров Laravel автоматически обрабатывает состояние OAuth и PKCE, проверяет сессию и обменивает код на token.

Чтобы добавить провайдера, реализуйте trait `social::Driver`. Драйвер задаёт URL авторизации, URL для запроса token и области доступа по умолчанию, а его метод `user` получает профиль пользователя с помощью выданных token. Например, этот драйвер GitLab читает адрес сервера из поля и потому работает и с `gitlab.com`, и с экземпляром GitLab на собственном сервере.

```rust
// src/social.rs
use laravel::auth::social::{self, Driver, Profile, Tokens};

pub struct GitLab {
    pub url: String,
}

impl Driver for GitLab {
    fn authorize_url(&self) -> String {
        format!("{}/oauth/authorize", self.url)
    }

    fn token_url(&self) -> String {
        format!("{}/oauth/token", self.url)
    }

    fn scopes(&self) -> &[&str] {
        &["openid", "profile", "email"]
    }

    async fn user(&self, tokens: &Tokens<'_>) -> Result<Profile, social::Error> {
        tokens.user_info(format!("{}/oauth/userinfo", self.url)).await
    }
}
```

Метод `tokens.user_info` получает профиль через endpoint OpenID Connect, который возвращает сведения о пользователе. Такой endpoint есть у GitLab, Okta, Keycloak и Auth0. Метод переносит `sub` в `id`, `preferred_username` в `nickname`, `picture` в `avatar`, а `name`, `email` и `email_verified` — в одноимённые поля. В `raw` сохраняются все утверждения. Оттуда можно прочитать и дополнительные, например `groups` у GitLab. Включите область доступа `openid` в `scopes`, чтобы провайдер вернул эти стандартные утверждения.

Вынесите адрес сервера в отдельную [секцию конфигурации](configuration.md#your-own-config-sections) рядом с настройками других сервисов. Так вы сможете задать его в `.env` для каждого окружения.

```rust
// src/config/services.rs
use laravel::config::Section;

#[derive(Debug, Clone, Section)]
pub struct GitLabConfig {
    #[env("GITLAB_URL", default = "https://gitlab.com")]
    pub url: String,
}
```

Затем зарегистрируйте драйвер под выбранным именем в `src/app.rs`. Замыкание, которое вы передаёте в `social().extend`, получает конфигурацию приложения и может прочитать эту секцию.

```rust
// src/app.rs
use crate::config::services::GitLabConfig;
use crate::social::GitLab;

pub fn configure() -> ApplicationBuilder {
    Application::configure()
        .with_services(|app| {
            app.social().extend("gitlab", |config| GitLab {
                url: config.section::<GitLabConfig>().url.clone(),
            });
        })
        // ...
}
```

Laravel читает идентификатор и секрет клиента из переменных окружения, названных по имени провайдера. При этом `-` заменяется на `_`, поэтому, например, для `gitlab-work` Laravel читает `GITLAB_WORK_CLIENT_ID`.

```ini
GITLAB_URL=https://gitlab.example.com
GITLAB_CLIENT_ID=
GITLAB_CLIENT_SECRET=
```

Если не задан идентификатор или секрет клиента, маршруты провайдера возвращают `404` и записывают в log предупреждение с именами недостающих переменных. Чтобы запросить дополнительные области доступа для одной попытки входа, передайте их в [`scopes`](#access-scopes-and-optional-parameters).

Регистрация провайдера под именем `google`, `github` или `microsoft` заменяет встроенный драйвер Laravel. Если вы поставляете провайдера в [пакете](packages.md), вызывайте `app.social().extend(..)` из метода `register` вашего service provider. Провайдеры приложения регистрируются после провайдеров пакетов, поэтому приложение всегда может заменить провайдера из пакета своим, зарегистрировав его под тем же именем.

> [!WARNING]
> `verified_email` доверяет утверждению `email_verified`, которое вернул провайдер. Если провайдером управляет кто-то другой, например администратор организации клиента в Okta, именно этот администратор решает, какие адреса считать подтверждёнными. [Привязывайте существующие аккаунты](#linking-existing-accounts) по адресу электронной почты только через тех провайдеров, чьим администраторам вы доверяете.

<a name="reading-profiles-from-the-providers-api"></a>
### Получение профилей через API провайдера

Некоторые провайдеры возвращают данные в собственном формате JSON вместо стандартных утверждений OpenID Connect. Например, Discord хранит имя пользователя в поле `username`, а в поле `verified` указывает, подтверждён ли адрес электронной почты. Для такого провайдера получите профиль с помощью [HTTP-клиента](http-client.md) внутри метода `user` и перенесите поля в `social::Profile`.

```rust
// src/social.rs
use laravel::auth::social::{self, Driver, Email, Profile, Tokens};
use laravel::http::client;
use serde_json::Value;

pub struct Discord;

impl Driver for Discord {
    fn authorize_url(&self) -> String {
        "https://discord.com/oauth2/authorize".to_owned()
    }

    fn token_url(&self) -> String {
        "https://discord.com/api/oauth2/token".to_owned()
    }

    fn scopes(&self) -> &[&str] {
        &["identify", "email"]
    }

    async fn user(&self, tokens: &Tokens<'_>) -> Result<Profile, social::Error> {
        let user: Value = client::get("https://discord.com/api/users/@me")
            .token(tokens.access_token())
            .ensure_successful()
            .await
            .and_then(|response| response.json())
            .map_err(|error| social::Error::Provider(error.to_string()))?;

        Ok(Profile {
            id: user["id"].as_str().unwrap_or_default().to_owned(),
            name: user["global_name"].as_str().map(str::to_owned),
            nickname: user["username"].as_str().map(str::to_owned),
            email: user["email"].as_str().map(|address| Email {
                address: address.to_owned(),
                verified: user["verified"] == true,
            }),
            avatar: None,
            raw: user,
        })
    }
}
```

Laravel добавляет к вашему `Profile` имя провайдера и token доступа, формируя `social::User`, который возвращает `social::user`. Если `user` возвращает ошибку или пустой `id`, Laravel прерывает вход, возвращает ответ с кодом `502` и сообщает об ошибке. Устанавливайте `verified: true`, только если провайдер явно сообщил, что подтвердил адрес электронной почты, поскольку от этого признака зависит [привязка аккаунтов](#linking-existing-accounts).

Если провайдер, как Google, возвращает token идентификации OpenID Connect вместе с token доступа, утверждения из token идентификации можно декодировать с помощью `tokens.id_token()` без вызова API. Laravel проверяет, что token идентификации выдан для вашего идентификатора клиента, а метод `user` должен проверить утверждение `iss` (кто выдал token).

<a name="testing"></a>
## Тестирование

Тесты не должны выполнять вход в Google. Вызов `social::fake()` включает fake для всех провайдеров на всё время жизни возвращённого дескриптора. На это время `social::redirect` перенаправляет пользователя на подставной URL, а `social::user` возвращает заданного вами пользователя без обращения к провайдеру и проверки сессии.

Создайте такого пользователя с помощью `social::User::fake`, передав идентификатор пользователя у провайдера.

```rust
use laravel::auth::social::{self, Provider};
use laravel::testing::prelude::*;

#[laravel::test]
async fn people_can_sign_up_with_google(app: Application) {
    let social = social::fake().with(
        Provider::GOOGLE,
        social::User::fake("google-123")
            .name("Taylor Otwell")
            .verified_email("taylor@laravel.com"),
    );

    app.get("/auth/google/redirect").await.assert_redirect();

    social.assert_redirected(Provider::GOOGLE);

    let response = app.get("/auth/google/callback").await;

    response.assert_redirect_to("/dashboard");

    app.get("/dashboard").with_cookies_from(&response).await.assert_ok();

    app.assert_database_has(
        "users",
        json!({ "email": "taylor@laravel.com", "provider_id": "google-123" }),
    ).await;
}
```

У подставного пользователя поле `raw` равно `null`. Код, который читает это поле (например, [проверка `hd`](#restricting-logins-to-your-organization)), не находит утверждений и отказывает во входе. Укажите через `raw` утверждения, которые провайдер вернул бы для такого пользователя.

```rust
let _social = social::fake().with(
    Provider::GOOGLE,
    social::User::fake("google-123")
        .verified_email("taylor@example.com")
        .raw(json!({ "hd": "example.com" })),
);
```

Чтобы проверить вход пользователя с неподтверждённым адресом электронной почты, используйте `unverified_email` вместо `verified_email`. Чтобы проверить, что произойдёт при отмене входа, используйте `denied`. Этот тест рассчитан на callback из раздела [«Если пользователь отменил вход»](#when-the-user-cancels), который возвращает пользователя на страницу входа.

```rust
let _social = social::fake().denied(Provider::MICROSOFT);

app.get("/auth/microsoft/callback").await.assert_redirect_to("/login");
```

При настройке `social::fake()` также можно указать имя любого из [добавленных вами провайдеров](#adding-providers), например через `.with("gitlab", social::User::fake("1234"))`.
