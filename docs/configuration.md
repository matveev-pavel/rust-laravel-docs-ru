# Конфигурация

- [Введение](#introduction)
- [Конфигурация окружения](#environment-configuration)
    - [Определение текущего окружения](#determining-the-current-environment)
- [Файлы конфигурации](#config-files)
    - [Чтение переменных окружения](#reading-environment-variables)
    - [Доступ к значениям конфигурации](#accessing-configuration-values)
- [Собственные секции конфигурации](#your-own-config-sections)
- [Режим отладки](#debug-mode)
- [Базовый путь](#the-base-path)
- [Конфигурация в тестах](#configuration-in-tests)

<a name="introduction"></a>
## Введение

Приложению нужны настройки, которые различаются на вашем компьютере и на серверах. Среди них учётные данные базы данных, почтовый сервер и ключи сервисов, к которым обращается приложение. Laravel читает большинство этих настроек из переменных окружения, поэтому писать код для конфигурации приходится редко.

Если настройку нельзя задать одной переменной окружения, как в случае со вторым соединением с базой данных, измените один из файлов конфигурации в `src/config/` или добавьте свой. Каждая настройка — типизированное поле, поэтому опечатка в её имени станет ошибкой компиляции, а не останется незамеченной.

<a name="environment-configuration"></a>
## Конфигурация окружения

Часто удобно менять настройки в зависимости от того, где работает приложение. Например, на своём компьютере можно использовать cache в памяти, а в production — Redis.

Laravel читает переменные окружения из файла `.env` вашего приложения. В новом приложении есть файл `.env.example` с самыми распространёнными переменными. Установщик копирует его в `.env`. Если вы работаете в команде, поддерживайте `.env.example` в актуальном состоянии и указывайте в нём условные значения, чтобы все видели, какие переменные нужны приложению.

Переменные, заданные на сервере или в менеджере процессов, имеют приоритет над значениями из `.env`, поэтому в production их можно задавать там, а не в файле.

> [!WARNING]
> В файле `.env` хранятся секреты, например ключ шифрования и пароль к базе данных. Поэтому не добавляйте этот файл в commit.

Значение с пробелами заключайте в двойные кавычки. Чтобы сослаться в значении на другую переменную, используйте запись `${NAME}`. Если в значении есть символ `$` (такое бывает, например, в паролях), заключите всё значение в одинарные кавычки, чтобы сохранить его без изменений:

```ini
APP_NAME="My Application"
MAIL_FROM_NAME="${APP_NAME} Support"
DATABASE_URL='postgres://app:s3cr$t@127.0.0.1/app'
```

<a name="determining-the-current-environment"></a>
### Определение текущего окружения

Переменная `APP_ENV` задаёт окружение, в котором работает приложение. На своём компьютере задайте `local`, а на серверах — `production`. Если переменная `APP_ENV` не задана, приложение работает в окружении `production`.

В production Laravel действует осторожнее. Например:

- Команды, которые могут уничтожить данные, например [`migrate`](migrations.md#running-migrations-in-production), запрашивают подтверждение перед запуском.
- Laravel [отвечает только на запросы](middleware.md#trusting-hosts) к хосту, указанному в `APP_URL`, и его поддоменам.

Можно также ограничить [выполнение задач по расписанию](scheduling.md#additional-constraints) определёнными окружениями. Тесты всегда выполняются в окружении `testing`.

Проверить текущее окружение можно в любом месте приложения, в том числе в обработчике:

```rust
use laravel::config::app::Environment;

let environment = &laravel::config().app.env;

if environment.is_local() {
    // The environment is local...
}

if matches!(environment, Environment::Local | Environment::Staging) {
    // The environment is either local or staging...
}
```

<a name="config-files"></a>
## Файлы конфигурации

Для большинства настроек хватает переменных окружения. Для некоторых нужен код (например, чтобы добавить ещё одно хранилище cache или второе соединение с базой данных). Для таких настроек создайте файл конфигурации в `src/config/`. В приложении уже есть файлы конфигурации базы данных и CORS, их тоже можно редактировать.

В файле конфигурации задают функцию с атрибутом `#[config::section]`. Функция принимает окружение и возвращает одну из секций конфигурации фреймворка. Например, чтобы добавить в `src/config/database.rs` второе соединение с базой данных для отчётности, возьмите за основу `Database::from_env(env)` и зарегистрируйте дополнительное соединение:

```rust
// src/config/database.rs
use laravel::config::database::{ConnectionConfig, Database};
use laravel::config::{self, Env};

#[config::section]
fn database(env: &Env) -> Database {
    let mut database = Database::from_env(env);

    database.add_connection(
        "reporting",
        ConnectionConfig::new(env.get::<String>("REPORTING_DATABASE_URL").unwrap_or_default()),
    );

    database
}
```

`Database::from_env` читает настройки соединения по умолчанию из переменных `DB_CONNECTION`, `DATABASE_URL` и `DB_MAX_CONNECTIONS`. Подробнее о соединениях читайте в [руководстве по работе с базой данных](database.md#configuration).

Если вы создаёте новый файл конфигурации (например, `src/config/cache.rs`), добавьте для него строку с `mod` в `src/config/mod.rs`:

```rust
// src/config/mod.rs
mod cache;
```

<a name="reading-environment-variables"></a>
### Чтение переменных окружения

Функция в файле конфигурации читает переменные через аргумент `Env`. Метод `get` преобразует значение переменной к нужному типу, например к числовому типу, `bool` или `Driver`. Если переменная не задана, метод возвращает `None`, поэтому можно указать значение по умолчанию:

```rust
let lifetime: u64 = env.get("SESSION_LIFETIME").unwrap_or(120);
let domain: Option<String> = env.get("SESSION_DOMAIN");
```

<a name="required-variables"></a>
Если без переменной приложение не может работать (например, когда в ней хранится ключ API), читайте её вместо этого через `require`:

```rust
let stripe_key: String = env.require("STRIPE_KEY");
```

Если обязательная переменная не задана или у какой-либо переменной недопустимое значение (например, `APP_DEBUG=maybe`), приложение не запустится и перечислит все ошибки:

```text
the environment is invalid:
  - `APP_DEBUG` is set to `maybe`, which is invalid: provided string was not `true` or `false`
  - `STRIPE_KEY` is required, but isn't set
```

<a name="accessing-configuration-values"></a>
### Доступ к значениям конфигурации

Вызов `laravel::config()` позволяет прочитать конфигурацию в любом месте приложения (в обработчике, middleware или консольной команде). У каждой части фреймворка своя секция конфигурации (`app`, `session`, `mail` и так далее). Каждая настройка — отдельное поле секции:

```rust
use laravel::prelude::*;

pub async fn show() -> String {
    let config = laravel::config();

    format!("Welcome to {}", config.app.name)
}
```

Настройки приложения, которые вы добавляете сами, например ключи Stripe, хранятся в [собственных секциях конфигурации](#your-own-config-sections). Такие секции получают по их типу. В обработчике для этого используют `Section<Stripe>`, а в других местах — `laravel::config().section::<Stripe>()`. Секции фреймворка доступны так же. Например, через `Section<App>` обработчик получает секцию `app`.

Исключение — [service provider](packages.md#service-providers), через которые пакеты подключаются к приложению. Они выполняются при запуске приложения, когда `laravel::config()` ещё нельзя вызвать, поэтому читают конфигурацию из переданного им `app`. К этому моменту конфигурация уже готова, так что service provider может по ней решить, что зарегистрировать, например маршрут, который нужен только на вашем компьютере:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

pub struct MailPreviewServiceProvider;

impl ServiceProvider for MailPreviewServiceProvider {
    fn register(&self, app: &mut Registrar) {
        if app.config().app.env.is_local() {
            app.routing().web(|route| {
                route.get("/mail-preview", mail_preview::show);
            });
        }
    }
}
```

<a name="your-own-config-sections"></a>
## Собственные секции конфигурации

Когда приложение обращается к стороннему сервису, например Stripe, ему нужен ключ сервиса, а иногда и дополнительные настройки (например, время ожидания ответа). Выделите для этих настроек собственную секцию конфигурации. Это структура с derive `Section`, в которой для каждого поля указано имя переменной окружения, из которой оно получает значение.

В файле `src/config/services.rs` изначально есть секция для Sentry, которая показывает, как объявлять такие секции. В этом файле удобно хранить учётные данные сервисов, к которым обращается приложение, но пользоваться им необязательно. Чтобы добавить Stripe, объявите для него секцию рядом с секцией Sentry:

```rust
// src/config/services.rs
use laravel::config::Section;
use laravel::time::ExactDuration;

#[derive(Clone, Section)]
pub struct Stripe {
    /// Stripe's secret key.
    #[env("STRIPE_KEY", required)]
    pub key: String,

    /// The account to send payouts to, if any.
    #[env("STRIPE_ACCOUNT")]
    pub account: Option<String>,

    /// How long to wait for Stripe before giving up.
    #[env("STRIPE_TIMEOUT", seconds, default = 10)]
    pub timeout: ExactDuration,
}
```

Регистрировать секцию не нужно. Laravel читает её из окружения при запуске приложения. Переменная `STRIPE_KEY` [обязательна](#required-variables), поэтому без неё приложение не запустится.

На примере поля `timeout` видно, как секция читает длительность. В переменных окружения хранится обычный текст, поэтому опция `seconds` указывает, что `STRIPE_TIMEOUT=30` означает 30 секунд. Если переменная не задана, действует тайм-аут по умолчанию в 10 секунд, заданный через `default = 10`. В обоих случаях поле содержит значение типа [`ExactDuration`](time.md#lengths-of-time). Его можно передать напрямую [HTTP-клиенту](http-client.md), как в обработчике ниже.

В атрибуте `#[env(..)]` каждого поля укажите имя переменной, а после него — любые из этих опций:

| Опция | Что означает | Пример |
| --- | --- | --- |
| `required` | Без этой переменной приложение не запустится | `#[env("STRIPE_KEY", required)]` |
| `default = ..` | Значение, которое используется, если переменная не задана | `#[env("STRIPE_REGION", default = "us")]` даёт `"us"` |
| `seconds`, `minutes` | Переменная задаёт целое число секунд или минут | `#[env("STRIPE_TIMEOUT", seconds)]` читает `STRIPE_TIMEOUT=30` как 30 секунд |
| `separator = ","` | Значение переменной разбивается по разделителю на элементы списка для поля типа `Vec<String>` | `#[env("ADMIN_ROLES", separator = ",")]` читает `ADMIN_ROLES=admin,editor` как `["admin", "editor"]` |

Чтобы использовать свою секцию в обработчике, добавьте аргумент типа `Section`:

```rust
use laravel::config::Section;
use laravel::http::client;
use laravel::prelude::*;

use crate::config::services::Stripe;

pub async fn store(stripe: Section<Stripe>) -> laravel::Result<Redirect> {
    client::post("https://api.stripe.com/v1/payment_intents")
        .token(&stripe.key)
        .timeout(stripe.timeout)
        .form([("amount", "2000"), ("currency", "usd")])
        .ensure_successful()
        .await?;

    Ok(Redirect::back())
}
```

Вне обработчика, например в job или консольной команде, прочитайте секцию из конфигурации методом `section`:

```rust
let key = &laravel::config().section::<Stripe>().key;
```

<a name="debug-mode"></a>
## Режим отладки

Переменная `APP_DEBUG` определяет, сколько подробностей увидит пользователь, если что-то пойдёт не так. Когда режим отладки включён, при серверной ошибке пользователь видит подробную страницу. На ней показаны сама ошибка, её причины, маршрут и запрос. В этом режиме Laravel также подхватывает изменения в представлениях без перезапуска приложения. Файл `.env.example` включает режим отладки для локальной разработки.

> [!WARNING]
> В production всегда задавайте для `APP_DEBUG` значение `false`. На страницах отладки пользователи могут увидеть конфиденциальные сведения о приложении.

<a name="the-base-path"></a>
## Базовый путь

Приложение хранит свои файлы в каталогах `public`, `storage` и `resources`. Чтобы построить путь к одному из этих каталогов, используйте helper секции `app`:

```rust
let app = &laravel::config().app;

let invoice = app.storage_path("app/invoices/1234.pdf");
let logo = app.public_path("images/logo.svg");
```

Laravel ищет эти каталоги в рабочем каталоге, из которого запущено приложение. Если менеджер процессов запускает приложение из другого каталога, задайте `APP_BASE_PATH` в окружении менеджера процессов:

```ini
APP_BASE_PATH=/srv/my-app
```

Задать `APP_BASE_PATH` в файле `.env` не получится, поскольку Laravel читает `.env` из рабочего каталога, из которого запущено приложение. Вместо этого можно запускать приложение из его собственного каталога, задав, например, `WorkingDirectory=` в systemd или `WORKDIR` в контейнере.

<a name="configuration-in-tests"></a>
## Конфигурация в тестах

У каждого теста своя конфигурация, поэтому изменение настройки в одном тесте никогда не влияет на другой. Тесты читают файл `.env` (или `.env.testing`, если он есть) и применяют настройки из `src/testing.rs` поверх значений из файла. В [руководстве по тестированию](testing.md#configuring-your-tests) перечислено, какие настройки переопределяются в новых приложениях.

Чтобы изменить переменную для одного теста, напишите в файле теста функцию, которая создаёт приложение с помощью `with_env`, и укажите имя этой функции в атрибуте теста:

```rust
use laravel::testing::prelude::*;

fn short_sessions() -> Application {
    app::testing::configure().with_env("SESSION_LIFETIME", "5").create()
}

#[laravel::test(app = short_sessions)]
async fn sessions_expire_after_five_minutes(app: Application) {
    assert_eq!(app.config().session.lifetime, 5.minutes());
}
```

`with_env` меняет только указанную переменную. Все остальные настройки сохраняют значения из `.env` и `src/testing.rs`.
