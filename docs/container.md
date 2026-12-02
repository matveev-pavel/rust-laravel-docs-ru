# Контейнер сервисов

- [Введение](#introduction)
- [Регистрация сервисов](#registering-services)
    - [Регистрация сервисов в `src/app.rs`](#registering-services-in-app)
    - [Новый экземпляр при каждом обращении](#building-a-fresh-service-each-time)
    - [Зависимости от других сервисов](#depending-on-other-services)
    - [Контракты на основе trait](#trait-contracts)
    - [Замена сервиса](#replacing-a-service)
    - [Регистрация сервисов с помощью атрибутов](#service-functions)
- [Использование сервисов](#using-services)
    - [В обработчиках](#in-handlers)
    - [В остальном коде](#anywhere-else)
    - [При загрузке приложения](#when-the-application-boots)
- [Singleton и общее состояние](#services-are-shared)

<a name="introduction"></a>
## Введение

В большинстве приложений есть значения, которые достаточно создать один раз, чтобы затем использовать их повсюду. Это может быть клиент платёжного провайдера, калькулятор, который учитывает ваши налоговые ставки, или cache настроек, загруженных из базы данных. Создавать их заново в каждом обработчике — лишняя работа, а передавать через каждую функцию неудобно. Такие значения хранит контейнер сервисов. Вы один раз регистрируете сервис. Laravel создаёт его при первом обращении, и все обработчики, которые запрашивают сервис по его типу, получают один и тот же экземпляр.

Многие фреймворки на Rust хранят общие значения в одной структуре состояния приложения, например в `State` у Axum. Каждый обработчик получает её целиком. В Laravel каждый сервис регистрируется отдельно. Обработчик запрашивает только нужные ему сервисы, например через `Inject<Stripe>`. Если сервис никто не запрашивает, Laravel его не создаёт.

Обработчику, который принимает `Inject<Stripe>`, не нужно знать, откуда берётся ключ API и как создаётся клиент. В тестах можно [заменить сервис](testing.md#swapping-services) на fake, оставив обработчик без изменений.

Laravel сам регистрирует свои сервисы, например базу данных, cache и mailer. Они доступны через helper вроде `laravel::mail::to(..)`. Контейнер пригодится для сервисов, которые добавляет ваше приложение.

Оставьте контейнер для типов, которые хранят конфигурацию, клиенты внешних сервисов или общее состояние, а также для сервисов, которые вы хотите заменять в тестах через [контракт на основе trait](#trait-contracts). Для логики предметной области без сохранения состояния, например оформления заказа или подготовки выгрузки, не нужна пустая структура, зарегистрированная как singleton. Пишите обычные функции `pub async fn` в модуле, например `src/orders.rs`, и обращайтесь прямо из них к моделям, к helper вроде `laravel::mail::to(..)` или к [`laravel::resolve`](#anywhere-else).

<a name="registering-services"></a>
## Регистрация сервисов

Допустим, ваше приложение списывает деньги с карт через Stripe. Клиенту нужен ваш ключ Stripe, который [секция конфигурации](configuration.md#your-own-config-sections) считывает из окружения. В этом файле определены клиент и его секция конфигурации:

```rust
// src/services/stripe.rs
use laravel::config::Section;
use laravel::http::client;

#[derive(Clone, Section)]
pub struct StripeConfig {
    #[env("STRIPE_KEY", required)]
    pub key: String,
}

pub struct Stripe {
    key: String,
}

impl Stripe {
    pub fn new(key: &str) -> Self {
        Self { key: key.to_owned() }
    }

    pub async fn charge(&self, cents: u64) -> laravel::Result<()> {
        client::post("https://api.stripe.com/v1/payment_intents")
            .token(&self.key)
            .form([("amount", cents.to_string()), ("currency", "usd".to_owned())])
            .await?;

        Ok(())
    }
}
```

<a name="registering-services-in-app"></a>
### Регистрация сервисов в `src/app.rs`

Зарегистрируйте сервис в `src/app.rs` с помощью `with_services`. Метод `singleton` регистрирует асинхронную фабрику, которая срабатывает при первом обращении к сервису:

```rust
// src/app.rs
use laravel::Application;
use laravel::foundation::ApplicationBuilder;

use crate::services::stripe::{Stripe, StripeConfig};

pub fn configure() -> ApplicationBuilder {
    Application::configure().with_services(|app| {
        app.singleton(async |app| {
            let key = &app.config().section::<StripeConfig>().key;

            Ok(Stripe::new(key))
        });
    })
}
```

Теперь любой обработчик может принимать аргумент `Inject<Stripe>`. Фабрика получает контейнер и может прочитать конфигурацию через `app.config()`. Она возвращает `laravel::Result`, поэтому в ней можно использовать `?`. Если фабрика завершится ошибкой, эту ошибку получит код, запросивший сервис. При следующем запросе Laravel повторит попытку.

Если сервису ничего не нужно ни из конфигурации, ни от других сервисов, можно создать его самостоятельно и зарегистрировать готовый экземпляр с помощью `instance`. Этому калькулятору `Pricing` нужна только ваша налоговая ставка:

```rust
// src/app.rs
use crate::services::pricing::Pricing;

app.instance(Pricing::new(0.07));
```

Обработчики принимают аргумент `Inject<Pricing>` так же, как если бы сервис создавала фабрика. Чтобы при каждом обращении создавать новый экземпляр, используйте `bind`, как описано в разделе [«Новый экземпляр при каждом обращении»](#building-a-fresh-service-each-time).

> [!NOTE]
> Регистрируйте сам сервис, например `Stripe`, а не `Arc<Stripe>`. Контейнер уже предоставляет всем один экземпляр, а `Inject<Stripe>` ищет его по типу `Stripe`. Оставьте `Arc<T>` для полей сервисов, которые [зависят от других сервисов](#depending-on-other-services).

<a name="building-a-fresh-service-each-time"></a>
### Новый экземпляр при каждом обращении

Метод `singleton` создаёт один экземпляр сервиса для всех запросов. Это удобно для платёжного клиента и других сервисов, которые работают одинаково для всех запросов. Если сервису нужны данные текущего запроса, например tenant или вошедший пользователь, зарегистрируйте его с помощью `bind`. При каждом обращении к сервису фабрика выполняется в рамках текущего запроса и может читать его [значения контекста](context.md#adding-to-the-context). Здесь сервис `TenantReports` создаётся для tenant, к которому относится текущий запрос:

```rust
// src/app.rs
use laravel::context;

use crate::services::reports::TenantReports;

app.bind(async |_app| {
    let tenant: Option<String> = context::get("tenant");

    Ok(TenantReports::new(tenant))
});
```

Для [контракта на основе trait](#trait-contracts) используйте `bind_as`. Чтобы зарегистрировать сервис, который создаётся заново при каждом обращении, рядом с его кодом, а не в `src/app.rs`, воспользуйтесь [атрибутом `#[bind]`](#service-functions).

<a name="depending-on-other-services"></a>
### Зависимости от других сервисов

Сервисам часто нужны другие сервисы. Например, сервису оформления заказа нужен Stripe, чтобы принимать платежи. Храните нужный сервис в поле типа `Arc<T>`:

```rust
// src/services/checkout.rs
use std::sync::Arc;

use crate::services::stripe::Stripe;

pub struct Checkout {
    stripe: Arc<Stripe>,
}

impl Checkout {
    pub fn new(stripe: Arc<Stripe>) -> Self {
        Self { stripe }
    }

    pub async fn pay(&self, cents: u64) -> laravel::Result<()> {
        self.stripe.charge(cents).await
    }
}
```

Получите нужный сервис из контейнера внутри фабрики. Метод `resolve` вернёт его в виде `Arc<T>`, который можно сохранить в поле:

```rust
// src/app.rs
app.singleton(async |app| {
    let stripe = app.resolve::<Stripe>().await?;

    Ok(Checkout::new(stripe))
});
```

`Checkout` использует тот же экземпляр `Stripe`, что и все обработчики, принимающие `Inject<Stripe>`.

<a name="trait-contracts"></a>
### Контракты на основе trait

Иногда нужно использовать сервис, не указывая в коде его конкретную реализацию. Допустим, ваше приложение получает координаты по адресу через геокодер. Сейчас оно использует Mapbox, но позже может перейти на Google Maps. Зарегистрируйте геокодер по контракту на основе trait, и обработчики смогут запрашивать `Inject<dyn Geocoder>`. Тогда для перехода на Google Maps достаточно изменить одну регистрацию, не трогая обработчики.

В Rust нельзя вызывать методы trait, объявленные как `async fn`, через `dyn Trait`. Поэтому добавьте crate `async-trait` в `Cargo.toml` и укажите атрибут `#[async_trait]` для самого trait и каждой его реализации:

```toml
[dependencies]
async-trait = "0.1"
```

Определите контракт:

```rust
// src/services/geocoder.rs
use async_trait::async_trait;

pub struct Coordinates {
    pub latitude: f64,
    pub longitude: f64,
}

#[async_trait]
pub trait Geocoder: Send + Sync {
    async fn locate(&self, address: &str) -> laravel::Result<Coordinates>;
}
```

Затем реализуйте его для Mapbox:

```rust
// src/services/mapbox.rs
use async_trait::async_trait;
use laravel::config::Section;

use crate::services::geocoder::{Coordinates, Geocoder};

#[derive(Clone, Section)]
pub struct MapboxConfig {
    #[env("MAPBOX_TOKEN", required)]
    pub token: String,
}

pub struct Mapbox {
    token: String,
}

impl Mapbox {
    pub fn new(token: &str) -> Self {
        Self { token: token.to_owned() }
    }
}

#[async_trait]
impl Geocoder for Mapbox {
    async fn locate(&self, address: &str) -> laravel::Result<Coordinates> {
        // Fetch the address's coordinates from Mapbox's API...
    }
}
```

Зарегистрируйте геокодер с помощью `singleton_as`. Фабрика возвращает сервис в виде `Arc<dyn Geocoder>`:

```rust
// src/app.rs
use std::sync::Arc;

use crate::services::geocoder::Geocoder;
use crate::services::mapbox::{Mapbox, MapboxConfig};

app.singleton_as(async |app| {
    let token = &app.config().section::<MapboxConfig>().token;

    Ok(Arc::new(Mapbox::new(token)) as Arc<dyn Geocoder>)
});
```

Теперь обработчики могут запрашивать контракт, а не сам Mapbox. В этом примере обработчик получает координаты по адресу, не зная, какой сервис ему отвечает:

```rust
use laravel::prelude::*;

use crate::services::geocoder::Geocoder;

pub async fn show(geocoder: Inject<dyn Geocoder>) -> laravel::Result<String> {
    let place = geocoder.locate("1600 Pennsylvania Ave NW, Washington, DC").await?;

    Ok(format!("{}, {}", place.latitude, place.longitude))
}
```

Чтобы перейти на Google Maps, реализуйте `Geocoder` для сервиса `GoogleMaps` и измените регистрацию. Обработчики менять не нужно. Если вы регистрируете ещё и сам `Mapbox`, зарегистрируйте контракт отдельно. Контейнер никогда сам не регистрирует сервис по trait, которые реализует его структура. Если экземпляр уже создан, используйте `instance_as`.

Контракты также упрощают тесты. В тесте вместо геокодера можно использовать fake, который возвращает фиксированные координаты. Тогда тесты вообще не обращаются к Mapbox, а в его реализации не нужен код специально для тестов. В руководстве по тестированию, в разделе [о замене сервисов](testing.md#swapping-services), показано, как сделать это через `swap_as`.

<a name="replacing-a-service"></a>
### Замена сервиса

Повторная регистрация того же типа заменяет предыдущую. Сервисы приложения регистрируются после сервисов всех пакетов. Поэтому вы можете заменить сервис из пакета своим, например клиент `Stripe` из пакета для биллинга:

```rust
// src/app.rs
Application::configure().with_services(|app| {
    app.instance(Stripe::new("sk_test_..."));
})
```

<a name="service-functions"></a>
### Регистрация сервисов с помощью атрибутов

С каждым сервисом, который вы регистрируете в `src/app.rs`, в этом файле появляется ещё одна фабрика, и файл может разрастись. Атрибуты `#[singleton]` и `#[bind]` позволяют зарегистрировать сервис рядом с его кодом. Пометьте асинхронную функцию атрибутом `#[singleton]`, и она станет фабрикой для сервиса, который возвращает. Функция получает всё необходимое для сервиса через аргументы, как и обработчик: секции конфигурации в виде `Section<T>`, а другие сервисы в виде `Inject<T>`.

Эта функция регистрирует тот же сервис `Stripe` прямо в `src/services/stripe.rs`:

```rust
// src/services/stripe.rs
use laravel::container::singleton;

#[singleton]
async fn stripe(config: Section<StripeConfig>) -> laravel::Result<Stripe> {
    Ok(Stripe::new(&config.key))
}
```

Чтобы [создавать новый экземпляр при каждом обращении](#building-a-fresh-service-each-time), используйте `#[bind]`:

```rust
// src/services/reports.rs
use laravel::container::bind;

#[bind]
async fn tenant_reports() -> laravel::Result<TenantReports> {
    Ok(TenantReports::new(laravel::context::get("tenant")))
}
```

Laravel находит такие сервисы автоматически, поэтому регистрировать их в `src/app.rs` не нужно. Сервис может находиться в любом объявленном модуле. Например, модуль можно объявить строкой `pub mod services;` в `src/lib.rs`. Rust компилирует только объявленные модули, поэтому Laravel не увидит сервис в файле, который вы не объявили как модуль.

Чтобы зарегистрировать сервис ещё и по [контракту на основе trait](#trait-contracts), укажите контракт с помощью `as`. Эта функция регистрирует геокодер Mapbox из раздела о контрактах и заменяет вызов `singleton_as` в `src/app.rs`:

```rust
// src/services/mapbox.rs
use laravel::container::singleton;

#[singleton(as = dyn Geocoder)]
async fn mapbox(config: Section<MapboxConfig>) -> laravel::Result<Mapbox> {
    Ok(Mapbox::new(&config.token))
}
```

Теперь обработчики с аргументом `Inject<dyn Geocoder>` и обработчики с аргументом `Inject<Mapbox>` получают один и тот же экземпляр.

<a name="using-services"></a>
## Использование сервисов

<a name="in-handlers"></a>
### В обработчиках

Обработчик принимает аргумент `Inject<T>`. При разыменовании он даёт доступ к сервису:

```rust
use laravel::prelude::*;

use crate::services::stripe::Stripe;

pub async fn store(stripe: Inject<Stripe>) -> laravel::Result<Redirect> {
    stripe.charge(2_000).await?;

    Ok(Redirect::back())
}
```

[Функции middleware](middleware.md#middleware-arguments), [job](queues.md), [listener](events.md) и [консольные команды](console.md) точно так же получают сервисы через аргументы типа `Inject<T>`.

<a name="anywhere-else"></a>
### В остальном коде

Там, где нет аргументов обработчика, например в задаче по расписанию или в замыкании, переданном в [`once`](context.md#memoizing-with-once), можно вызвать `laravel::resolve`. При этом может потребоваться создать сервис, поэтому дождитесь результата через `.await`:

```rust
use crate::services::stripe::Stripe;

pub async fn charge_monthly_fee() -> laravel::Result<()> {
    let stripe = laravel::resolve::<Stripe>().await?;

    stripe.charge(1_000).await
}
```

`laravel::resolve` работает везде, где выполняется код приложения: при обработке запросов, в командах, в job, в hook загрузки и в тестах.

<a name="when-the-application-boots"></a>
### При загрузке приложения

Laravel создаёт каждый сервис при первом обращении к нему, а не при загрузке приложения. Если фабрика завершится ошибкой, например из-за недоступного сервера, первый запрос, которому нужен сервис, тоже завершится ошибкой. Чтобы создать сервис уже при загрузке приложения, получите его из контейнера в callback `booted` в `src/app.rs`. Этот callback выполняется один раз, после загрузки всех service provider из пакетов. Ошибка в callback прерывает загрузку приложения:

```rust
// src/app.rs
use laravel::Application;

use crate::services::stripe::Stripe;

Application::configure().booted(async |app| {
    app.resolve::<Stripe>().await?;

    Ok(())
})
```

<a name="services-are-shared"></a>
## Singleton и общее состояние

Пока приложение работает, все запросы используют один и тот же singleton. `Inject<T>` даёт каждому запросу общую ссылку на него, как и `Arc`. Поэтому храните в полях сервиса только данные, общие для всех запросов. Текущего пользователя и другие данные конкретного запроса передавайте в методы сервиса:

```rust
// src/services/checkout.rs
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};

use crate::models::User;
use crate::services::stripe::Stripe;

pub struct Checkout {
    stripe: Arc<Stripe>,
    orders: AtomicU64,
}

impl Checkout {
    pub fn new(stripe: Arc<Stripe>) -> Self {
        Self { stripe, orders: AtomicU64::new(0) }
    }

    pub async fn pay(&self, user: &User, cents: u64) -> laravel::Result<()> {
        self.stripe.charge(cents).await?;
        self.orders.fetch_add(1, Ordering::Relaxed);

        tracing::info!(user.id = user.id, cents, "Checkout complete");

        Ok(())
    }
}
```

Обработчик передаёт в сервис вошедшего пользователя. Поэтому два покупателя, которые оформляют заказы одновременно, не увидят данные друг друга:

```rust
use laravel::prelude::*;

use crate::models::User;
use crate::services::checkout::Checkout;

pub async fn store(
    user: Authenticated<User>,
    checkout: Inject<Checkout>,
) -> laravel::Result<Redirect> {
    checkout.pay(&user, 2_000).await?;

    Ok(Redirect::back())
}
```

Счётчик `orders` общий для всех запросов и учитывает каждый заказ, который принимает сервис. У метода `pay` есть доступ к сервису только через `&self`. Поэтому счётчик имеет тип `AtomicU64`: его можно обновлять через общую ссылку. Для других данных, которые сервис меняет во время работы, используйте `Mutex`, как и для любого значения, общего для нескольких потоков.

> [!NOTE]
> Код обработчика не скомпилируется, если блокировка стандартного `Mutex` остаётся захваченной на время `.await`. Сообщение об ошибке укажет на маршрут обработчика: «this function can't handle requests». Добавьте к обработчику [`#[laravel::routing::debug_handler]`](handlers.md#when-a-function-cant-handle-requests), и компилятор укажет на саму блокировку. Освободите её перед `.await` или используйте `tokio::sync::Mutex`, если блокировку нужно удерживать.
