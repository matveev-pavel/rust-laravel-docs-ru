# Ограничение частоты

- [Введение](#introduction)
    - [Конфигурация cache](#cache-configuration)
- [Ограничение частоты запросов к маршрутам](#throttling-routes)
    - [Как считаются запросы](#how-requests-are-counted)
    - [Несколько лимитов](#several-limits)
    - [Один лимит на всех клиентов](#one-limit-for-every-client)
    - [Выбор лимита для каждого запроса](#choosing-a-limit-for-each-request)
    - [Ответы](#responses)
- [Ограничение частоты действий в своём коде](#limiting-your-own-code)
    - [Сброс счётчика попыток](#clearing-attempts)
    - [Учёт только части попыток](#counting-only-some-attempts)
    - [Вне обработки запроса](#outside-a-request)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Ограничение частоты задаёт, сколько раз можно выполнить действие за определённый интервал времени. Например, можно разрешить каждому пользователю отправлять 60 сообщений в минуту. Когда пользователь превышает этот лимит, Laravel отклоняет последующие запросы и возвращает ответ с кодом `429 Too Many Requests`.

Лимиты также помогают защитить приложение от подбора паролей при входе, сохранить производительность для остальных пользователей, когда клиенты API отправляют много запросов, и соблюдать квоты сторонних API в фоновых job.

<a name="cache-configuration"></a>
### Конфигурация cache

Laravel учитывает попытки в [хранилище cache](cache.md) по умолчанию. Ограничение частоты поддерживают хранилища в памяти, в базе данных и в Redis. Хранилище в памяти доступно только внутри одного процесса и очищается при его перезапуске. Используйте его только для локальной разработки и тестов. В production используйте хранилище в базе данных или Redis, чтобы счётчики сохранялись между deploy и были общими для всех серверов приложения.

<a name="throttling-routes"></a>
## Ограничение частоты запросов к маршрутам

Чтобы ограничить частоту обращений к маршруту, подключите middleware `Throttle` в файле маршрутов. Например, маршрут ниже принимает до 60 сообщений в минуту от каждого клиента.

```rust
use laravel::http::middleware::Throttle;

pub fn routes(route: &mut Router) {
    route
        .post("/messages", messages::store)
        .middleware(Throttle::per_minute(60));
}
```

Помимо `per_minute`, у `Throttle` есть методы `per_second`, `per_hour` и `per_day`, а также `per` для произвольного интервала, например `Throttle::per(100, 5.minutes())`. Создать `Throttle` из [`Limit`](#limiting-your-own-code) можно с помощью `Throttle::new(limit)`.

В конце интервала квота не восстанавливается разом. Laravel использует алгоритм [token bucket](https://en.wikipedia.org/wiki/Token_bucket). Клиент может сразу израсходовать всю квоту, после чего она будет равномерно пополняться. При лимите в 60 запросов в минуту клиент, отправивший 60 запросов за несколько секунд, сможет отправить следующий примерно через секунду и затем отправлять ещё по одному запросу каждую секунду.

`Throttle` — стандартный [middleware](middleware.md), поэтому его можно подключать к группам маршрутов и включать в стеки middleware. Чтобы ограничить частоту запросов ко всем маршрутам API, добавьте его в конец группы middleware `api` в файле `src/app.rs`.

```rust
.with_middleware(|middleware, _| {
    middleware.api(|api| {
        api.append(Throttle::per_minute(60));
    });
})
```

У маршрутов с одинаковым лимитом один общий счётчик на каждого клиента. Например, клиент, отправивший 60 запросов к показанному выше маршруту `/messages`, исчерпает квоту и на любом другом маршруте с лимитом `per_minute(60)`. Чтобы у маршрута был отдельный счётчик, задайте имя корзины в middleware.

```rust
route
    .post("/uploads", uploads::store)
    .middleware(Throttle::per_minute(60).bucket("uploads"));
```

Если маршрут входит в несколько групп и в каждой задан свой middleware для ограничения частоты, каждый из них проверит запрос. Чтобы отключить унаследованный middleware на конкретном маршруте (например, на endpoint для health check, к которому регулярно обращается сервис мониторинга), используйте [`without_middleware`](middleware.md#excluding-middleware).

```rust
route.get("/status", status::show).without_middleware::<Throttle>();
```

<a name="how-requests-are-counted"></a>
### Как считаются запросы

Для аутентифицированных пользователей Laravel считает запросы по ID пользователя независимо от устройства и IP-адреса. Для гостей Laravel использует адрес клиента, который сообщают [доверенные прокси](middleware.md#trusting-proxies). Для каждого IPv4-адреса действует отдельный лимит. IPv6-адреса в одной сети `/64` делят общий лимит, поэтому смена адреса в пределах этой сети не сбрасывает счётчик.

Laravel определяет аутентифицированного пользователя по сессии или через [guard запроса](authentication.md#request-guards), например `ApiTokens`. Поскольку такие guard выполняют аутентификацию внутри `Authenticate::via`, подключите `Throttle` после него, чтобы middleware мог определить пользователя, а не считал его гостем.

```rust
use laravel::auth::Authenticate;

route
    .get("/api/me", users::me)
    .middleware(Authenticate::via::<ApiTokens>())
    .middleware(Throttle::per_minute(60));
```

<a name="several-limits"></a>
### Несколько лимитов

Иногда одного временного интервала мало. Например, маршрут может разрешать до 10 операций экспорта в минуту с возможностью выполнить их подряд, но не больше 100 за сутки. Добавляйте лимиты в цепочку с помощью `and`. Запрос пройдёт, только если он укладывается во все лимиты.

```rust
use laravel::http::middleware::Throttle;
use laravel::rate_limit::Limit;

route
    .prefix("/exports")
    .middleware(Throttle::per_minute(10).and(Limit::per_day(100)))
    .group(|route| {
        // ...
    });
```

<a name="one-limit-for-every-client"></a>
### Один лимит на всех клиентов

Некоторые лимиты защищают приложение целиком, а не действуют на каждого пользователя отдельно. Например, можно ограничить общее число регистраций в минуту по всем запросам. Вызовите `global`, чтобы использовать один счётчик для всех клиентов, и задайте имя корзины, чтобы этот счётчик оставался отдельным от счётчиков других глобальных лимитов.

```rust
route
    .post("/signups", signups::store)
    .middleware(Throttle::per_minute(1_000).bucket("signups").global());
```

<a name="choosing-a-limit-for-each-request"></a>
### Выбор лимита для каждого запроса

Если лимит зависит от того, кто отправил запрос (например, если на платных тарифах квоты API выше), напишите [функцию с атрибутом `#[middleware]`](middleware.md#defining-middleware), которая создаёт `Throttle` на лету и передаёт обработку запроса его методу `handle`.

Допустим, каждый `User` состоит в команде `Team`, для которой тариф задаёт `api_requests_per_minute`. Этот middleware вызывает `by`, чтобы все участники команды вошедшего пользователя делили один лимит. Для гостей действует более низкий лимит.

```rust
use laravel::auth::Auth;
use laravel::http::middleware::Throttle;
use laravel::http::{Middleware, Next, middleware};
use laravel::prelude::*;

use crate::models::{Team, User};

#[middleware]
pub async fn throttle_api(
    auth: Auth<User>,
    request: Request,
    next: Next,
) -> laravel::Result<Response> {
    match auth.user().await? {
        Some(user) => {
            let team = Team::find_or_fail(user.team_id).await?;

            Throttle::per_minute(team.api_requests_per_minute)
                .by(format!("team:{}", team.id))
                .handle(request, next)
                .await
        }
        None => {
            Throttle::per_minute(10)
                .handle(request, next)
                .await
        }
    }
}
```

`bucket` задаёт имя возможности приложения или группы маршрутов, для которой ведётся подсчёт. `by` позволяет задать свой ключ счётчика вместо ID аутентифицированного пользователя или сети клиента, а `global` делает счётчик общим для всех клиентов. Можно использовать `bucket` вместе с `by`, чтобы вести отдельные счётчики для разных возможностей приложения при одном и том же ключе или сохранить число уже учтённых запросов команды при изменении лимита по тарифу.

Затем подключите `throttle_api` к маршрутам или группам маршрутов, как в примере ниже.

```rust
use laravel::routing::Router;

use crate::http::middleware::throttle_api;
use crate::http::handlers::projects;

pub fn routes(route: &mut Router) {
    route
        .prefix("/api")
        .middleware(throttle_api)
        .group(|route| {
            route.get("/projects", projects::index);
            route.post("/projects", projects::store);
        });
}
```

<a name="responses"></a>
### Ответы

В каждый ответ маршрута с ограничением частоты Laravel добавляет два заголовка. В них указаны настроенный лимит и число оставшихся попыток.

```text
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
```

Запросы сверх лимита до обработчика не доходят. Laravel возвращает ответ с кодом `429 Too Many Requests` и заголовком `Retry-After`, в котором указано, сколько секунд клиенту следует подождать перед повторной попыткой.

Ответ с кодом `429` формируется из [ошибки](errors.md) `TooManyAttempts`, поэтому на запросы к API Laravel отвечает в формате JSON, а на запросы из браузера возвращает страницу ошибки. Чтобы вернуть свой ответ, например страницу Inertia с оставшимся временем ожидания, зарегистрируйте функцию рендеринга для `TooManyAttempts` в файле `src/app.rs`. Laravel по-прежнему автоматически добавляет заголовки с информацией о лимите.

```rust
use laravel::inertia::props;
use laravel::rate_limit::TooManyAttempts;

.with_errors(|errors, _| {
    errors.render(|error: &TooManyAttempts, request, status| {
        let seconds = error.retry_after().as_secs().max(1);

        Some(
            request
                .inertia()?
                .render("Errors/TooManyAttempts", props! { seconds => seconds })
                .with_status(status),
        )
    });
})
```

<a name="limiting-your-own-code"></a>
## Ограничение частоты действий в своём коде

Лимит можно задать и для отдельного действия. Например, внутри обработчика, который выполняет и другие операции, можно разрешить пользователю отправлять не более 5 сообщений в минуту. А в фоновом job можно ограничить частоту вызовов стороннего API. В таких случаях вызывайте функции из `laravel::rate_limit` напрямую. Каждая функция принимает строковый ключ, который определяет, что именно ограничивается, например `messages:` с ID пользователя после двоеточия. Каждому ключу соответствует один счётчик, поэтому для лимитов с разными интервалами на одно и то же действие используйте разные ключи.

`attempt` записывает попытку и проверяет, укладывается ли она в лимит. Функция возвращает вложенный результат. Внешний `Result` сообщает об ошибках cache, а внутренний `Result` содержит `Ok(Quota)`, если попытка разрешена, или `Err(TooManyAttempts)`, если лимит превышен. В обработчике `??` раскрывает оба уровня результата, поэтому при превышении лимита возвращается такой же ответ с кодом `429`, как при использовании `Throttle`.

```rust
use laravel::prelude::*;
use laravel::rate_limit::{self, Limit};

pub async fn store(user: Authenticated<User>) -> laravel::Result<Redirect> {
    rate_limit::attempt(&format!("messages:{}", user.id), Limit::per_minute(5)).await??;

    // Send the message...

    Ok(Redirect::back())
}
```

<a name="clearing-attempts"></a>
### Сброс счётчика попыток

Иногда после успешного действия нужно сбросить счётчик попыток клиента. Например, в форме входа [вызов `throttle` при попытке входа](authentication.md#throttling-login-attempts) сбрасывает счётчик после успешного входа. Если нужно подождать, время ожидания указывается в сообщении об ошибке валидации.

Если вы хотите вернуть ответ с кодом `429`, можно вести счётчик самостоятельно. Вызовите `rate_limit::attempt` до проверки пароля, чтобы одновременные запросы не могли обойти лимит. После успешного входа вызовите `rate_limit::clear`.

```rust
use laravel::auth::Auth;
use laravel::hash::Password;
use laravel::prelude::*;
use laravel::rate_limit::{self, Limit};
use laravel::validation::ValidRequest;

#[laravel::input]
#[validate(anyone)]
pub struct Login {
    #[validate(required, email)]
    email: String,
    #[validate(required)]
    password: Password,
}

pub async fn login(auth: Auth<User>, login: ValidRequest<Login>) -> laravel::Result<Redirect> {
    let limit = Limit::per_minute(5);

    let key = format!("login:{}|{}", login.email.ascii().to_lowercase(), login.request().ip_network());

    rate_limit::attempt(&key, limit).await??;

    auth.attempt(&login.email, &login.password).await?;

    rate_limit::clear(&key).await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

Обработчик извлекает [`ValidRequest`](validation.md#reading-the-request-with-the-input) вместо `Valid`, чтобы получить и прошедшие валидацию поля `Login`, и сведения о сети клиента. Метод `ip_network()` возвращает IPv4-адрес или сеть IPv6 с префиксом `/64`, например `2001:db8::/64`.

<a name="counting-only-some-attempts"></a>
### Учёт только части попыток

В других случаях в лимите нужно учитывать только неудачные попытки и сохранять их число после успешного запроса. Например, при применении купона действительный код не должен ни расходовать квоту пользователя, ни сбрасывать счётчик неудачных попыток. Вызовите `check`, чтобы проверить остаток квоты без увеличения счётчика. Вызывайте `hit` только после неудачной попытки.

Показанный ниже обработчик позволяет каждому пользователю ввести до 5 недействительных кодов купонов в час.

```rust
use laravel::prelude::*;
use laravel::rate_limit::{self, Limit};
use laravel::validation::invalid;

use crate::models::{Coupon, User};

#[laravel::input]
#[validate(authenticated)]
pub struct RedeemCoupon {
    #[validate(required, max_length(64))]
    code: String,
}

pub async fn redeem(
    user: Authenticated<User>,
    input: Valid<RedeemCoupon>,
) -> laravel::Result<Redirect> {
    let limit = Limit::per_hour(5);

    let key = format!("coupon-failures:{}", user.id);

    rate_limit::check(&key, limit).await??;

    let Some(coupon) = Coupon::query()
        .filter(Coupon::code.eq(&input.code))
        .first()
        .await?
    else {
        rate_limit::hit(&key, limit).await?;
        invalid!(code => "That coupon code is invalid.");
    };

    // Apply the coupon...

    Ok(Redirect::back())
}
```

<a name="outside-a-request"></a>
### Вне обработки запроса

Если из [job в queue](queues.md) пробросить `TooManyAttempts` через `??`, Laravel автоматически вернёт job в queue и отложит выполнение до тех пор, пока лимит не позволит его запустить. Такой возврат сам по себе не считается сбоем этого job. Например, показанный ниже job соблюдает лимит почтового провайдера в 14 отправок в секунду.

```rust
use laravel::prelude::*;
use laravel::queue::{Queueable, job};
use laravel::rate_limit::{self, Limit};

#[derive(Queueable)]
pub struct SendNewsletter {
    pub user_id: i64,
}

#[job(retry_for = 1.hours())]
impl SendNewsletter {
    async fn handle(self) -> laravel::Result<()> {
        rate_limit::attempt("newsletter", Limit::per_second(14)).await??;

        // Send the newsletter...

        Ok(())
    }
}
```

Job, на который действует лимит, может много раз вернуться в queue, прежде чем выполнится. Поэтому задайте период повторов через `retry_for` вместо фиксированного числа попыток `tries`. Если следующая возможность выполнить job появится уже за пределами периода `retry_for`, Laravel сразу завершит job с ошибкой `TooManyAttempts`, а не оставит его ждать. Чтобы при этом ограничить число реальных сбоев, сохранив возможность возвращать job в queue, настройте `max_errors` по инструкции в разделе [об ограничении числа ошибок](queues.md#limiting-errors).

Если при превышении лимита нужно обработать job иначе (например, удалить его), разберите внутренний результат с помощью сопоставления с образцом вместо `??`.

```rust
use laravel::queue::Attempt;

async fn handle(self, attempt: &Attempt) -> laravel::Result<()> {
    match rate_limit::attempt("newsletter", Limit::per_second(14)).await? {
        Ok(_) => {
            // Send the newsletter...
        }
        Err(_) => attempt.delete(),
    }

    Ok(())
}
```

<a name="testing"></a>
## Тестирование

Каждый тест запускается с изолированным экземпляром приложения и собственным cache в памяти, поэтому счётчики не переносятся между тестами. Чтобы проверить, как со временем пополняется квота, [переведите время вперёд](testing.md#time-travel) вместо паузы.

```rust
use laravel::rate_limit::TooManyAttempts;
use laravel::testing::prelude::*;

#[laravel::test]
async fn messages_are_throttled(app: Application) {
    for _ in 0..60 {
        app.post("/messages").await.assert_ok();
    }

    app.post("/messages")
        .await
        .assert_status(429)
        .assert_header("x-ratelimit-remaining", "0")
        .assert_error::<TooManyAttempts>();

    app.travel(2.minutes());

    app.post("/messages").await.assert_ok();
}
```

По умолчанию тестовые запросы отправляются с адреса `127.0.0.1`. Используйте `with_ip`, чтобы имитировать запросы от разных гостей, или `acting_as`, чтобы проверить лимиты для отдельных пользователей.

```rust
app.post("/messages").with_ip([203, 0, 113, 7]).await.assert_ok();

app.post("/messages").acting_as(&user).await.assert_ok();
```
