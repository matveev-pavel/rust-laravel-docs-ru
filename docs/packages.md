# Разработка пакетов

- [Введение](#introduction)
- [Создание пакета](#creating-a-package)
- [Service provider](#service-providers)
    - [Что может добавить service provider](#what-a-provider-can-add)
    - [Регистрация дополнительных service provider](#registering-additional-providers)
    - [Пользовательские билдеры Registrar](#custom-registrar-builders)
- [Установка пакета](#installing-a-package)
    - [Добавление crate](#adding-the-crate)
    - [Включение feature пакета](#enabling-package-features)
    - [Регистрация service provider](#registering-the-provider)
- [Конфигурация](#configuration)
- [Сервисы](#services)
- [Маршруты](#routes)
- [Middleware](#middleware)
- [Представления](#views)
- [Ассеты](#assets)
    - [Сборка ассетов с Vite](#building-assets-with-vite)
- [Миграции](#migrations)
- [Команды и задачи по расписанию](#commands)
- [Ошибки](#errors)
- [Logging](#logging)
- [Проверки при загрузке](#checks-at-boot)
- [Тестирование пакетов](#testing-packages)

<a name="introduction"></a>
## Введение

Пакеты — основной способ расширить Laravel возможностями, которые можно использовать в разных приложениях. Это может быть клиент платёжного сервиса или полноценная панель администрирования со своими маршрутами, представлениями и таблицами в базе данных.

Crate общего назначения для Rust, например `reqwest` или `chrono`, можно использовать в любом приложении: достаточно добавить его в `Cargo.toml`. У пакетов Laravel больше возможностей. Это обычные библиотечные crate Rust, которые зависят от `laravel-rust` и подключаются к приложению через [service provider](#service-providers). Так они добавляют конфигурацию, сервисы, маршруты, представления, ассеты и миграции.

Разберём каждую часть на примере `example-package`. Этот пакет выдаёт вдохновляющие цитаты и содержит собственную конфигурацию, сервис, маршруты, middleware, представления и таблицу стилей.

<a name="creating-a-package"></a>
## Создание пакета

Создайте библиотечный crate командой `cargo new --lib`, затем добавьте `laravel-rust`, отключив feature по умолчанию:

```shell
cargo add laravel-rust --no-default-features
```

Cargo объединяет включённые feature по всему графу зависимостей. Если оставить в пакете feature по умолчанию, Inertia и MiniJinja будут подключаться к каждому приложению, которое его установит. Включайте `inertia`, только если пакет использует `laravel::inertia`, а `minijinja` — только если он обращается к движку MiniJinja напрямую. Feature `database` включайте, если пакет поставляется с [миграциями](#migrations):

```shell
cargo add laravel-rust --no-default-features --features database
```

Выбор [драйвера базы данных](database.md#drivers) оставьте за приложением. Чтобы запускать тесты пакета с SQLite, подключите драйвер через зависимость для разработки:

```shell
cargo add --dev laravel-rust --no-default-features --features database-sqlite
```

<a name="service-providers"></a>
## Service provider

Service provider — это структура, которая реализует trait `ServiceProvider` и служит точкой входа для регистрации всего, что добавляет пакет:

```rust
use laravel::config::{Config, Env};
use laravel::container::{Container, Registrar};
use laravel::foundation::{Providers, ServiceProvider};

pub struct InspireServiceProvider;

impl ServiceProvider for InspireServiceProvider {
    fn providers(&self, providers: &mut Providers) {
        // Register additional providers bundled with your package...
    }

    fn config(&self, config: &mut Config, env: &Env) {
        // Register your package's default configuration...
    }

    fn register(&self, app: &mut Registrar) {
        // Register services, routes, views, commands, and more...
    }

    async fn boot(&self, app: &Container) -> laravel::Result<()> {
        // Validate configuration or run startup checks...

        Ok(())
    }
}
```

Все четыре метода необязательны. Laravel вызывает их в таком порядке:

1. **`providers`** регистрирует [дополнительные service provider](#registering-additional-providers), которые поставляются с пакетом. Laravel вызывает у каждого из них методы `config`, `register` и `boot` сразу после соответствующих методов родительского service provider.
2. **`config`** вызывается у каждого service provider и регистрирует [конфигурацию](#configuration) по умолчанию. После этого применяются настройки приложения, которые переопределяют значения пакета по умолчанию.
3. **`register`** вызывается у каждого service provider и регистрирует сервисы, маршруты, представления, команды и другие hook. К этому моменту конфигурация уже окончательная. Чтобы решить, что регистрировать, можно проверить её через `app.config()`.
4. **`boot`** вызывается один раз при загрузке приложения, прежде чем оно начнёт обрабатывать запросы или выполнять команды. В этом методе можно получить сервисы из контейнера и выполнить [проверки при загрузке](#checks-at-boot).

Метод `register` не может получить сервисы из контейнера напрямую, потому что они создаются только при первом обращении к ним. Если один сервис зависит от другого, получайте зависимость внутри фабрики сервиса или в `boot`, который вызывается после того, как все service provider завершат регистрацию.

<a name="what-a-provider-can-add"></a>
### Что может добавить service provider

Внутри `register` через `Registrar` доступны билдеры, которые соответствуют callback приложения в `src/app.rs`:

| Билдер | Что регистрирует | Аналог в `src/app.rs` |
| --- | --- | --- |
| `routing()` | [Маршруты](#routes) и встроенные [ассеты](#assets) | `with_routing` |
| `middleware()` | Глобальный [middleware](#middleware) и middleware групп `web` и `api` | `with_middleware` |
| `views()` | Пространства имён [представлений](#views), движки и общие данные | `with_views` |
| `events()` | [Listener событий](events.md) | `with_events` |
| `commands()` | [Консольные команды](#commands) | `with_commands` |
| `schedule()` | [Задачи по расписанию](#commands) | `with_schedule` |
| `ticks()` | [Тики](tasks.md#ticks), которые повторяются в процессе сервера и в процессах queue worker | `with_ticks` |
| `errors()` | Пользовательские коды состояния и функции формирования ответов для [ошибок](#errors) | `with_errors` |
| `logging()` | Пользовательские [слои `tracing`](#logging) | `with_logging` |
| `head()` | [Теги `<head>`](head.md) по умолчанию | `with_head` |
| `migrations()` | [Миграции](#migrations) пакета | `with_migrations` |
| `sessions()`, `cache()`, `storage()`, `mail()`, `queue()`, `features()` | Пользовательские драйверы, например [хранилище сессий](session.md#session-stores-of-your-own), [хранилище cache](cache.md#custom-drivers) или [драйвер хранилища](filesystem.md#custom-drivers) | `with_services` |

Пакеты не могут регистрировать [guard аутентификации](authentication.md#registering-a-guard). Это может делать только приложение через `with_auth`.

<a name="registering-additional-providers"></a>
### Регистрация дополнительных service provider

В крупных пакетах функциональность часто распределяют между несколькими небольшими service provider. В состав пакета также включают вспомогательные service provider, чтобы приложению не приходилось подключать их по одному. Например, пакет мониторинга может вынести health check и отслеживание доступности в отдельные service provider и оставить одну точку входа, которую регистрирует приложение. Подключить дочерние service provider можно в методе `providers` вашего пакета:

```rust
use laravel::foundation::{Providers, ServiceProvider};

pub struct MonitoringServiceProvider;

impl ServiceProvider for MonitoringServiceProvider {
    fn providers(&self, providers: &mut Providers) {
        providers.add(HealthServiceProvider);
        providers.add(UptimeServiceProvider);
    }
}
```

Приложению достаточно зарегистрировать `MonitoringServiceProvider` в `src/app.rs`. Laravel собирает все добавленные service provider до применения конфигурации, а затем в порядке добавления вызывает у каждого методы `config`, `register` и `boot` сразу после соответствующих методов родительского service provider. Дочерние service provider тоже могут регистрировать дополнительные. Вызов `app.providers()` возвращает список всех зарегистрированных service provider в порядке выполнения. Laravel пропускает добавленный service provider, если такой тип уже зарегистрирован. Если два пакета включают один и тот же service provider или его регистрирует ещё и приложение, Laravel вызовет его методы только один раз.

<a name="custom-registrar-builders"></a>
### Пользовательские билдеры Registrar

Иногда нужно, чтобы другие пакеты или приложение могли расширять ваш пакет при загрузке. Например, пакет для health check может дать приложению и другим пакетам возможность регистрировать свои проверки — так же, как Laravel позволяет пакетам добавлять маршруты через `app.routing()` или команды через `app.commands()`.

Внутри `register` или `with_services` вызов `app.builder::<T>()` возвращает изменяемую ссылку на билдер типа `T`. При первом вызове Laravel создаёт билдер через `T::default()`. Тип билдера должен удовлетворять ограничениям `Default + Send + Sync + 'static`. Чтобы к билдеру можно было обращаться через метод `Registrar` с понятным именем, определите в своём пакете trait расширения:

```rust
use laravel::container::Registrar;

pub struct HealthCheck {
    pub name: String,
    check: Box<dyn Fn() -> bool + Send + Sync>,
}

#[derive(Default)]
pub struct HealthChecks {
    checks: Vec<HealthCheck>,
}

impl HealthChecks {
    pub fn add(
        &mut self,
        name: impl Into<String>,
        check: impl Fn() -> bool + Send + Sync + 'static,
    ) -> &mut Self {
        self.checks.push(HealthCheck {
            name: name.into(),
            check: Box::new(check),
        });

        self
    }

    pub fn failing(&self) -> Vec<&str> {
        self.checks
            .iter()
            .filter(|entry| !(entry.check)())
            .map(|entry| entry.name.as_str())
            .collect()
    }
}

pub trait RegistersHealthChecks {
    fn health_checks(&mut self) -> &mut HealthChecks;
}

impl RegistersHealthChecks for Registrar {
    fn health_checks(&mut self) -> &mut HealthChecks {
        self.builder()
    }
}
```

Другие пакеты и приложения, которые используют ваш пакет, могут импортировать `RegistersHealthChecks` и регистрировать проверки в своём методе `register` или в callback `with_services`:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

impl ServiceProvider for QueueServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.health_checks().add("queue", || true);
    }
}
```

```rust
// src/app.rs (in the consuming application)
use laravel::Application;

Application::configure()
    .with_services(|app| {
        app.health_checks().add("disk", || true);
    })
```

Когда завершится выполнение всех service provider и callback `with_services`, Laravel зарегистрирует в контейнере каждый билдер как singleton соответствующего типа (если приложение явно не заменило регистрацию этого типа через `app.instance`, `app.singleton` или `app.bind`). Билдер можно получить из контейнера внутри фабрики сервиса или в `boot`, а также внедрить в обработчик маршрута с помощью `Inject<HealthChecks>`:

```rust
use laravel::prelude::*;

pub async fn health(checks: Inject<HealthChecks>) -> laravel::Result<&'static str> {
    if !checks.failing().is_empty() {
        return Err(laravel::abort(503));
    }

    Ok("OK")
}
```

> [!NOTE]
> Laravel добавляет билдер в контейнер, только если во время регистрации кто-то вызывает `app.builder::<T>()`. Вызовите `app.health_checks()` в методе `register` самого пакета. Тогда `HealthChecks` будет доступен в контейнере, даже если приложение не зарегистрировало ни одной проверки.

<a name="installing-a-package"></a>
## Установка пакета

Установка пакета Laravel в приложение состоит из двух явных шагов: нужно добавить crate в `Cargo.toml` и зарегистрировать его service provider в `src/app.rs`. Благодаря явной регистрации порядок загрузки приложения легко проследить, а все пакеты, которые приложение загружает, видны в одном месте.

<a name="adding-the-crate"></a>
### Добавление crate

В корневом каталоге приложения добавьте пакет командой `cargo add`:

```shell
cargo add example-package
```

Cargo выберет последнюю совместимую версию и добавит crate в секцию `[dependencies]` файла `Cargo.toml`:

```toml
[dependencies]
example-package = "0.1.0"
```

Если вы разрабатываете пакет локально вместе с приложением, можно вместо этого указать Cargo путь к локальной копии пакета командой `cargo add --path ../example-package`.

<a name="enabling-package-features"></a>
### Включение feature пакета

Чтобы сократить время компиляции и размер исполняемых файлов, пакеты часто делают дополнительные возможности доступными через Cargo feature. Например, feature `pdf` может включать экспорт цитат в PDF. Приложения тогда компилируют только то, что используют. Необязательные feature можно включить при добавлении пакета:

```shell
cargo add example-package --features pdf
```

Их также можно включить прямо в `Cargo.toml`:

```toml
[dependencies]
example-package = { version = "0.1.0", features = ["pdf"] }
```

Вручную включать feature `laravel-rust`, от которых зависит пакет, не нужно. Во время компиляции Cargo автоматически объединит необходимые пакету feature с feature приложения.

<a name="registering-the-provider"></a>
### Регистрация service provider

После добавления crate в `Cargo.toml` его типы можно импортировать, но сам пакет ещё не подключён к приложению. Чтобы приложение получило настройки пакета по умолчанию, его сервисы, маршруты, представления, middleware и миграции, зарегистрируйте его service provider в `src/app.rs` с помощью `with_providers`:

```rust
use laravel::Application;

Application::configure()
    .with_providers(|providers| {
        providers.add(example_package::InspireServiceProvider);
    })
```

Методы всех service provider вызываются в порядке добавления. Если два service provider регистрируют один и тот же сервис или задают одну и ту же настройку, более поздняя регистрация переопределяет более раннюю. Где бы ни стоял `with_providers` в цепочке `Application::configure()`, собственные callback приложения (`with_config`, `with_services`, `with_routing`, `with_middleware` и другие) всегда выполняются после всех service provider. Поэтому приложение всегда может изменить или заменить любое значение пакета по умолчанию.

<a name="configuration"></a>
## Конфигурация

Большинству пакетов нужны параметры, которые приложение может менять: ключи API, feature flag или настройки поведения по умолчанию. Определите в пакете публичную структуру [секции конфигурации](configuration.md#your-own-config-sections) с derive `Section`. Пометьте её поля атрибутами `#[env(..)]`, чтобы приложения могли настраивать их через переменные окружения:

```rust
use laravel::config::Section;

#[derive(Debug, Clone, Section)]
pub struct InspireConfig {
    #[env("INSPIRE_HEADER", default = true)]
    pub header: bool,
    #[env("INSPIRE_QUOTES", separator = "|")]
    pub quotes: Vec<String>,
}
```

Laravel автоматически находит структуры с `#[derive(Section)]` в собственном crate приложения `app`. Пакеты включают этот поиск в методе `config` своего service provider. Вызов `config.discover(env!("CARGO_CRATE_NAME"), env)` внутри метода `ServiceProvider::config` загружает из окружения настройки для всех таких секций в crate пакета:

```rust
use laravel::config::{Config, Env};
use laravel::foundation::ServiceProvider;

impl ServiceProvider for InspireServiceProvider {
    fn config(&self, config: &mut Config, env: &Env) {
        config.discover(env!("CARGO_CRATE_NAME"), env);
    }
}
```

Если вам нужно создать секцию конфигурации в коде Rust без derive `Section`, зарегистрируйте её напрямую через `config.set(..)` в методе `config` service provider пакета.

Метод `config` каждого service provider пакета выполняется до callback приложения `with_config`. Поэтому приложение может переопределить отдельные поля в `src/app.rs` и сохранить остальные значения пакета по умолчанию. Добавьте к структуре секции derive `Clone`, чтобы приложения могли изменять её через `section_mut`:

```rust
// src/app.rs (in the consuming application)
use example_package::InspireConfig;
use laravel::Application;

Application::configure()
    .with_config(|config, _| {
        config.section_mut::<InspireConfig>().header = false;
    })
```

<a name="services"></a>
## Сервисы

Регистрируйте [сервисы](container.md) пакета в методе `register`. Вот как зарегистрировать singleton `Quotes`, который инициализируется настройками из `InspireConfig`:

```rust
use laravel::container::Registrar;

#[derive(Clone)]
pub struct Quotes {
    quotes: Vec<String>,
}

impl Quotes {
    pub fn new(quotes: Vec<String>) -> Self {
        Self { quotes }
    }

    pub fn all(&self) -> &[String] {
        &self.quotes
    }
}

fn register(&self, app: &mut Registrar) {
    app.singleton(async |app| {
        let config = app.config().section::<InspireConfig>();

        Ok(Quotes::new(config.quotes.clone()))
    });
}
```

Фабрики для singleton вызываются только при первом получении сервиса из контейнера, поэтому им всегда доступна итоговая конфигурация приложения.

Сервисы можно также объявлять с помощью [`#[singleton]` или `#[bind]`](container.md#service-functions). Вызов `app.discover` зарегистрирует сразу все объявленные через атрибуты сервисы, функции команд, listener и задачи по расписанию в crate:

```rust
use laravel::config::Section;
use laravel::container::singleton;

#[singleton]
async fn quotes(config: Section<InspireConfig>) -> laravel::Result<Quotes> {
    Ok(Quotes::new(config.quotes.clone()))
}

fn register(&self, app: &mut Registrar) {
    app.discover(env!("CARGO_CRATE_NAME"));
}
```

Приложения могут внедрить ваш сервис с помощью `Inject<Quotes>` или заменить его в `with_services`.

<a name="routes"></a>
## Маршруты

Регистрируйте маршруты в группе `web` или `api` через `app.routing()`:

```rust
use laravel::container::{Inject, Registrar};

fn register(&self, app: &mut Registrar) {
    app.routing().web(|route| {
        route.get("/inspire", inspire);
    });
}

/// `GET /inspire`: every quote, one per line.
pub async fn inspire(quotes: Inject<Quotes>) -> String {
    quotes.all().join("\n")
}
```

Объявляйте обработчики маршрутов как `pub`. Поскольку [маршруты идентифицируются по их обработчикам](routing.md#routes-are-identified-by-their-handlers), приложения указывают путь к обработчику, чтобы сослаться на маршрут пакета (например, `route!(example_package::inspire)?`).

<a name="middleware"></a>
## Middleware

Пакет может добавить глобальный [middleware](middleware.md) или middleware для группы `web` либо `api` через `app.middleware()` в методе `register` своего service provider. Метод `config` каждого service provider и callback приложения `with_config` выполняются до вызова `register`. Поэтому можно проверить итоговую конфигурацию `InspireConfig` и подключить `AddInspiration`, только если включён `header`:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

impl ServiceProvider for InspireServiceProvider {
    fn register(&self, app: &mut Registrar) {
        if app.config().section::<InspireConfig>().header {
            app.middleware().web(|web| {
                web.append(AddInspiration);
            });
        }
    }
}
```

Приложение выполняет свой callback `with_middleware` после всех service provider, поэтому оно может также удалить middleware пакета в `src/app.rs` с помощью `web.remove::<AddInspiration>()`.

<a name="views"></a>
## Представления

После deploy приложение Laravel — это один исполняемый файл без исходных файлов пакета. Поэтому встройте шаблоны пакета с помощью `laravel::embed!` (путь считается относительно `Cargo.toml` пакета) и зарегистрируйте их в пространстве имён:

```rust
use laravel::container::Registrar;

fn register(&self, app: &mut Registrar) {
    app.views().namespace("inspire", laravel::embed!("resources/views"));
}
```

Для рендеринга представления из пространства имён используйте `view("inspire::quote", data! { quote })`. Приложение может переопределить любое представление пакета, поместив файл по пути `resources/views/vendor/inspire/quote.html`.

Пакету не нужно включать feature `minijinja` для представлений `.html` в production: движок предоставляет приложение. Для собственных тестов пакета включите её в зависимостях для разработки:

```shell
cargo add --dev laravel-rust --no-default-features --features minijinja
```

В отладочных сборках Laravel читает встроенные файлы прямо из каталога пакета, поэтому правки в шаблонах видны без перекомпиляции (для добавления нового файла всё же нужна повторная сборка).

<a name="assets"></a>
## Ассеты

Встройте таблицы стилей, скрипты и изображения с помощью `laravel::embed!` и зарегистрируйте их через `app.routing().assets(..)`. Laravel отдаёт эти файлы по пути `/vendor/<namespace>/<path>`:

```rust
use laravel::container::Registrar;

fn register(&self, app: &mut Registrar) {
    app.routing().assets("inspire", laravel::embed!("public"));
}
```

Чтобы сослаться на ассет пакета в коде Rust или в шаблоне, используйте [`vendor_asset`](urls.md#package-assets):

```html
<link rel="stylesheet" href="{{ vendor_asset("inspire", "inspire.css") }}">
```

Чтобы после изменения файла не использовалась старая версия из cache, Laravel добавляет к URL строку запроса с хешем содержимого (`/vendor/inspire/inspire.css?id=34b6aba9…`). Приложение может переопределить любой ассет, поместив файл на замену в `public/vendor/inspire/`.

<a name="building-assets-with-vite"></a>
### Сборка ассетов с Vite

Если пакет компилирует JavaScript или CSS с помощью Vite, соберите ассеты перед публикацией. Добавьте каталог с результатом сборки в публикуемый crate и встройте его с помощью `laravel::embed!`. Тогда приложениям, которые используют пакет, не понадобятся Node и Vite.

При одной точке входа эта конфигурация Vite 8 выдаёт детерминированные имена файлов (`dist/app.js` и `dist/style.css`):

```js
import { defineConfig } from 'vite';

export default defineConfig({
    base: '/vendor/dashboard/',
    publicDir: false,
    build: {
        outDir: 'dist',
        cssCodeSplit: false,
        rolldownOptions: {
            input: 'resources/js/app.js',
            output: {
                entryFileNames: 'app.js',
                assetFileNames: '[name][extname]',
                codeSplitting: false,
            },
        },
    },
});
```

В точке входа JavaScript импортируйте CSS (`import '../css/app.css'`) и задайте для `base` значение `/vendor/<namespace>/`, чтобы относительные URL шрифтов и изображений вели к нужным файлам. Зарегистрируйте каталог с результатом сборки и добавьте в представления ссылки на ассеты:

```rust
fn register(&self, app: &mut Registrar) {
    app.routing().assets("dashboard", laravel::embed!("dist"));
}
```

```html
<link rel="stylesheet" href="{{ vendor_asset("dashboard", "style.css") }}">
<script type="module" src="{{ vendor_asset("dashboard", "app.js") }}"></script>
```

<a name="including-the-build-in-the-published-crate"></a>
#### Включение результатов сборки в публикуемый crate

Макрос `embed!` читает собранные файлы, когда приложение компилирует пакет. Поэтому явно укажите `dist/**` в `Cargo.toml`, даже если этот путь игнорируется в `.gitignore`:

```toml
[package]
include = ["src/**", "resources/views/**", "dist/**", "Cargo.toml", "README.md", "LICENSE"]
```

Перед запуском `cargo publish` соберите ассеты фронтенда командой `npx vite build` и выполните `cargo package --list`, чтобы увидеть все файлы, которые Cargo включит в публикуемый архив `.crate`. Убедитесь, что в списке есть `dist/app.js`, `dist/style.css` и представления пакета, а `node_modules/` в нём нет:

```shell
npx vite build
cargo package --list
```

<a name="migrations"></a>
## Миграции

Пакеты, которые используют собственные таблицы в базе данных, могут поставляться с [миграциями](migrations.md) и регистрировать их через `app.migrations()`. При запуске `migrate` в приложении миграции пакета и приложения выполняются вместе в порядке сортировки по именам файлов:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

laravel::db::migrations!(fn migrations = "database/migrations");

impl ServiceProvider for InspireServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.migrations().add(migrations());
    }
}
```

Макрос `laravel::db::migrations!` сканирует каталог `database/migrations` на этапе компиляции. Поэтому Cargo автоматически заметит новые файлы миграций, только если настроить отслеживание каталога. Добавьте файл `build.rs` в корень crate, чтобы Cargo запускал повторную компиляцию при добавлении, изменении или переименовании файла миграции:

```rust
// build.rs
fn main() {
    println!("cargo::rerun-if-changed=database/migrations");
}
```

<a name="commands"></a>
## Команды и задачи по расписанию

Пакеты могут регистрировать собственные [консольные команды](console.md#writing-commands). Новые команды CLI становятся доступны приложению сразу после регистрации service provider пакета. Определите в пакете функцию команды с атрибутом `#[command]` и внедрите все нужные ей сервисы через `Inject<T>`:

```rust
use laravel::console::{Console, command};
use laravel::container::Inject;

/// List every inspiring quote.
#[command("inspire:list")]
pub async fn list_quotes(console: &mut Console, quotes: Inject<Quotes>) {
    for quote in quotes.all() {
        console.line(quote);
    }
}
```

Чтобы зарегистрировать функции пакета с атрибутом `#[command]`, вызовите `app.discover(env!("CARGO_CRATE_NAME"))` в методе `register` service provider (или явно зарегистрируйте [структуры команд](console.md#command-structs) с помощью `app.commands().add::<ListQuotes>()`). Если приложение определяет команду с тем же именем, она переопределяет команду пакета.

Если пакету нужно регулярно выполнять работу в фоне, в методе `register` его service provider можно также зарегистрировать [задачи по расписанию](scheduling.md) через `app.schedule()`:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

impl ServiceProvider for BillingServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.schedule()
            .command("billing:sync-invoices")
            .daily_at("08:00");
    }
}
```

Такие задачи пакета выполняются автоматически по расписанию, когда в приложении работает планировщик.

<a name="errors"></a>
## Ошибки

Назначьте код состояния HTTP каждой ошибке предметной области пакета с помощью [`#[derive(Status)]`](errors.md#errors-with-their-own-status). Тогда приложениям не придётся сопоставлять ошибки с кодами вручную:

```rust
use laravel::errors::Status;

#[derive(Debug, thiserror::Error, Status)]
#[error("The card was declined.")]
#[status(402)]
pub struct CardDeclined;
```

Чтобы дополнительно настроить обработку ошибок, вызовите `app.errors()` в методе `register` service provider. Так вы получите тот же билдер `Errors`, что и в callback приложения `with_errors`. Например, биллинговый пакет может не записывать в log ожидаемые отказы в оплате, исключать конфиденциальные платёжные поля из входных данных, которые временно сохраняются в сессии до следующего запроса, и формировать структурированный ответ JSON на запросы к API:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;
use laravel::prelude::*;
use serde_json::json;

impl ServiceProvider for BillingServiceProvider {
    fn register(&self, app: &mut Registrar) {
        let errors = app.errors();

        errors.dont_report::<CardDeclined>();
        errors.dont_flash(["card.number", "card.cvc"]);

        errors.render(|error: &CardDeclined, request, status| {
            if !request.wants_json() {
                return None;
            }

            let body = json!({
                "error": "card_declined",
                "message": error.to_string(),
            });

            Some((status, Json(body)).into_response())
        });
    }
}
```

Приложения выполняют собственный callback `with_errors` после всех service provider. Поэтому для одного и того же типа ошибки коды состояния и функции формирования ответов, заданные приложением, всегда имеют приоритет над настройками пакета по умолчанию.

<a name="logging"></a>
## Logging

Пакеты могут подключать собственные слои `tracing`, например систему отслеживания ошибок или экспортёр телеметрии, через `app.logging()`:

```rust
use laravel::container::Registrar;

fn register(&self, app: &mut Registrar) {
    if app.config().section::<TelemetryConfig>().enabled {
        app.logging().layer(telemetry_layer());
    }
}
```

Как создавать и фильтровать собственные слои `tracing`, описано в разделе [об отправке записей log в другие системы](logging.md#sending-logs-elsewhere) руководства по logging.

<a name="checks-at-boot"></a>
## Проверки при загрузке

Если вернуть ошибку из `boot`, приложение не запустится. Так ошибки конфигурации обнаружатся уже при deploy, а не при первом запросе:

```rust
use laravel::container::Container;
use laravel::http::HeaderValue;

async fn boot(&self, app: &Container) -> laravel::Result<()> {
    if !app.config().section::<InspireConfig>().header {
        return Ok(());
    }

    let quotes = app.resolve::<Quotes>().await?;

    if let Some(quote) = quotes
        .all()
        .iter()
        .find(|quote| HeaderValue::from_str(quote).is_err())
    {
        return Err(laravel::abort_with(
            500,
            format!("The quote `{quote}` can't be sent in a header."),
        ));
    }

    Ok(())
}
```

В сообщении об ошибке при загрузке указано имя service provider, чтобы разработчики сразу могли определить, в каком пакете произошёл сбой. Используйте `boot` только для таких проверок при загрузке. Регистрацию оставьте в `register`, а инициализацию сервисов — в их фабриках.

<a name="testing-packages"></a>
## Тестирование пакетов

Поместите интеграционные тесты пакета в каталог `tests/` в корне crate, например в `tests/package.rs`. Cargo компилирует файлы из `tests/` как отдельные crate, поэтому тесты обращаются к пакету через его публичный API так же, как приложение, которое его использует.

Если feature Laravel нужна только для тестов, включите её с опцией `--dev`. Тогда приложениям, которые устанавливают ваш пакет, не придётся компилировать эту feature. Например, для рендеринга представлений `.html` в тестах включите `minijinja`:

```shell
cargo add --dev laravel-rust --no-default-features --features minijinja
```

В пакете, в отличие от приложения, нет файлов `src/app.rs` и `src/testing.rs`. Вместо этого определите в `tests/package.rs` helper `configure` и `create`, которые собирают минимальное тестовое приложение с `for_testing(env!("CARGO_MANIFEST_DIR"))` и регистрируют ваш service provider. Затем передайте `create` в `#[laravel::test(app = create)]`:

```rust
// tests/package.rs
use example_package::{InspireConfig, InspireServiceProvider};
use laravel::foundation::ApplicationBuilder;
use laravel::testing::prelude::*;

fn configure() -> ApplicationBuilder {
    Application::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .with_providers(|providers| {
            providers.add(InspireServiceProvider);
        })
}

fn create() -> Application {
    configure().create()
}

#[laravel::test(app = create)]
async fn the_package_route_and_assets_work(app: Application) {
    let response = app.get("/inspire").await;

    response.assert_ok();
    assert!(response.header("x-inspiration").is_some());

    app.get("/vendor/inspire/inspire.css")
        .await
        .assert_ok()
        .assert_header("content-type", "text/css");
}
```

Атрибут `#[laravel::test(app = create)]` вызывает `create()` для каждого теста. Так каждый тест загружает изолированное приложение в окружении `testing` с новым ключом шифрования. Для компонентов, оставленных без настройки, приложение использует реализации в памяти. Вынесите создание приложения в отдельный helper, чтобы тесты не делили один уже загруженный экземпляр `Application`. Если у каждого теста своё приложение, то сессии, cache, часы, fake и переопределения конфигурации изолированы, поэтому тесты можно безопасно запускать параллельно.

Возвращайте `ApplicationBuilder` из `configure()`, чтобы задать общие настройки тестов в одном месте. Например, используйте `.with_envs(..)` для переменных окружения тестов, `.refresh_database()` для пакетов, которые поставляются с [миграциями](#migrations), или `.with_routing(..)`, чтобы определить маршруты приложения и проверить middleware пакета и внедрённые сервисы:

```rust
use example_package::{InspireServiceProvider, Quotes};
use laravel::container::Inject;
use laravel::foundation::ApplicationBuilder;
use laravel::testing::prelude::*;

fn configure() -> ApplicationBuilder {
    Application::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .with_providers(|providers| {
            providers.add(InspireServiceProvider);
        })
        .with_routing(|routing, _| {
            routing.web(|route| {
                route.get("/host", async |quotes: Inject<Quotes>| {
                    quotes.all().join("\n")
                });
            });
        })
}
```

Когда тесты распределены по нескольким файлам в `tests/`, Cargo компилирует каждый файл как отдельный crate. Перенесите `configure()` и `create()` в `tests/common/mod.rs` как функции с видимостью `pub`. Добавьте объявление `mod common;` в каждый файл тестов и передайте `common::create` в `#[laravel::test]`:

```rust
// tests/middleware.rs
mod common;

use laravel::testing::prelude::*;

#[laravel::test(app = common::create)]
async fn web_responses_include_the_inspiration_header(app: Application) {
    let response = app.get("/host").await;

    response.assert_ok();
    assert!(response.header("x-inspiration").is_some());
}
```

Если отдельному тесту нужны свои переменные окружения или переопределения конфигурации, не указывайте аргумент `Application` в сигнатуре теста с `#[laravel::test]`. Соберите приложение с нужными настройками из `configure()` внутри самого теста:

```rust
#[laravel::test]
async fn disabling_the_header_skips_the_middleware() {
    let response = configure()
        .with_envs([("INSPIRE_HEADER", "false")])
        .create()
        .get("/inspire")
        .await;

    response.assert_ok();
    assert_eq!(response.header("x-inspiration"), None);
}
```

Точно так же, чтобы протестировать [проверку при загрузке](#checks-at-boot), которая должна отклонять недопустимую конфигурацию, вызовите `.create().boot().await` напрямую и убедитесь, что загрузка завершается ошибкой:

```rust
#[laravel::test]
async fn invalid_quotes_stop_the_application_from_booting() {
    let error = configure()
        .with_config(|config, _| {
            config.set(InspireConfig {
                header: true,
                quotes: vec!["Line one\nLine two".to_owned()],
            });
        })
        .create()
        .boot()
        .await
        .expect_err("booting should fail")
        .to_string();

    assert!(error.contains("can't be sent in a header"));
}
```

Запустите тесты пакета командой `cargo test`. Другие assertion для HTTP-тестов, helper для аутентификации и fake для подсистем описаны в [руководстве по тестированию](testing.md).
