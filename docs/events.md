# События

- [Введение](#introduction)
- [Определение событий](#defining-events)
- [Определение listener](#defining-listeners)
    - [Поиск listener по атрибуту](#discovering-tagged-listeners)
    - [Регистрация listener](#registering-listeners)
    - [Список listener](#listing-listeners)
- [Отправка событий](#dispatching-events)
    - [Сбои](#failures-and-cancellation)
    - [Отправка в фоновом режиме](#background-dispatch)
- [Listener в queue](#queued-listeners)
    - [Опции queue](#queue-options)
    - [Структуры listener](#listener-structs)
    - [Подавление повторных запусков listener](#debouncing-listeners)
- [Транзакции базы данных](#database-transactions)
    - [Запуск listener внутри транзакции](#running-listeners-in-the-transaction)
- [Тестирование событий](#testing-events)
    - [Fake для отдельных событий](#faking-selected-events)
    - [Тестирование одного listener](#testing-a-listener)
    - [Тестирование listener в queue](#testing-queued-listeners)

<a name="introduction"></a>
## Введение

События помогают ослабить связь между частями приложения, чтобы одно действие могло вызвать несколько побочных эффектов. Когда клиент оформляет заказ, может понадобиться отправить ему квитанцию по почте, сделать запись в журнале аудита и уведомить склад. Чтобы не дополнять логику оформления заказа при каждом новом шаге, отправьте событие `OrderPlaced` и дайте независимым listener отреагировать на него.

Событие — обычная структура Rust, а listener — асинхронная функция с атрибутом `#[listener]`. Laravel автоматически находит listener при загрузке приложения, поэтому регистрировать их вручную не нужно. Модели также отправляют [события модели](models.md#events) при создании, обновлении и удалении. [Broadcasting](broadcasting.md) позволяет отправлять события в браузер по протоколу WebSocket.

<a name="defining-events"></a>
## Определение событий

Событие — это структура с derive `Event`. В новых приложениях события размещают в `src/events/`:

```rust
use laravel::event::Event;

#[derive(Event)]
pub struct OrderPlaced {
    pub order_id: i64,
    pub email: String,
    pub total: i64,
}
```

Событие владеет своими значениями, например хранит `String` вместо `&str`. Поэтому клонируйте или копируйте данные, которые нужны вашим listener, вместо того чтобы заимствовать их из запроса.

<a name="defining-listeners"></a>
## Определение listener

Listener — асинхронная функция с атрибутом `#[listener]`. Его первый параметр имеет тип `Event<T>`, который разыменовывается до структуры события. Функция возвращает `()` или `laravel::Result<()>`. В новых приложениях listener находятся в `src/listeners/`. Вот пример listener, который отправляет по почте `OrderReceipt` ([mailable](mail.md#writing-mailables)):

```rust
use laravel::event::{Event, listener};
use laravel::mail;

use crate::events::OrderPlaced;
use crate::mail::OrderReceipt;

#[listener]
pub async fn send_receipt(event: Event<OrderPlaced>) -> laravel::Result<()> {
    mail::to(&event.email)
        .send(OrderReceipt {
            order_id: event.order_id,
        })
        .await?;

    Ok(())
}
```

Как и HTTP-обработчики, listener могут принимать [сервисы](container.md) через `Inject<T>` и [секции конфигурации](configuration.md#your-own-config-sections) через `Section<T>`. Эти параметры можно указать в любом порядке после параметра события.

<a name="discovering-tagged-listeners"></a>
### Поиск listener по атрибуту

Laravel автоматически находит функции с атрибутом `#[listener]` в библиотечном crate `app` вашего приложения. Эти функции можно разместить в любом модуле, если он объявлен в `src/lib.rs` и поэтому компилируется. В новых приложениях модуль объявляют как `pub mod listeners`, а listener помечают как `pub`, чтобы к ним можно было обращаться напрямую из тестов.

Чтобы Laravel находил listener в пакете, включите их поиск в методе `register` у service provider пакета:

```rust
use laravel::container::Registrar;

fn register(&self, app: &mut Registrar) {
    app.events().discover(env!("CARGO_CRATE_NAME"));
}
```

Если библиотечный crate приложения называется иначе, чем `app`, вызовите `events.discover(env!("CARGO_CRATE_NAME"))` внутри `with_events` в `src/app.rs`.

<a name="registering-listeners"></a>
### Регистрация listener

Чтобы зарегистрировать listener без атрибута `#[listener]`, например замыкание, объявленное на месте, или функцию из другого crate, вызовите `events.listen` внутри `with_events` в `src/app.rs`. Laravel определяет тип события по первому аргументу listener:

```rust
use laravel::event::Event;

Application::configure()
    .with_events(|events, _config| {
        events.listen(async |event: Event<OrderPlaced>| {
            tracing::info!(order_id = event.order_id, "Order placed");
        });
    })
```

В методе `register` у service provider пакета можно вручную зарегистрировать listener с помощью `app.events().listen(..)`.

> [!WARNING]
> Не передавайте функцию с атрибутом `#[listener]` ещё и в `events.listen`, иначе она будет выполняться дважды при каждой отправке события.

<a name="listing-listeners"></a>
### Список listener

Команда `event:list` показывает все зарегистрированные listener по событиям. Для каждого события listener перечислены в порядке выполнения. Команда отмечает listener, которые выполняются [в момент отправки события](#running-listeners-in-the-transaction), и [listener в queue](#queued-listeners):

```shell
laravel event:list
```

В именах остаются только последние сегменты путей. Укажите `-vv`, чтобы вывести полные пути, `--event`, чтобы показать только события, в имени которых есть заданный текст, или `--json`, чтобы вывести список listener в формате JSON:

```shell
laravel event:list --event=OrderPlaced
```

Если один и тот же listener указан в списке дважды, он выполнится дважды. Это легко заметить в выводе `event:list`.

<a name="dispatching-events"></a>
## Отправка событий

Чтобы уведомить listener, вызовите `dispatch` у экземпляра события. Например, если в приложении есть [модель](models.md) `Order`, следующая функция создаёт заказ и отправляет событие `OrderPlaced`:

```rust
use laravel::model::create;

use crate::events::OrderPlaced;
use crate::models::{Order, User};

pub async fn place_order(user: &User, total: i64) -> laravel::Result<Order> {
    let order = create!(Order {
        user_id: user.id,
        total,
    })
    .await?;

    OrderPlaced {
        order_id: order.id,
        email: user.email.clone(),
        total,
    }
    .dispatch()
    .await?;

    Ok(order)
}
```

`dispatch` вызывает listener события последовательно и завершается, когда все они отработают.

Чтобы проверить, зарегистрирован ли для события хотя бы один listener, вызовите функцию `has_listeners`:

```rust
use laravel::event;

if event::has_listeners::<OrderPlaced>() {
    // ...
}
```

<a name="failures-and-cancellation"></a>
### Сбои

Если listener возвращает ошибку, остальные listener пропускаются, а `dispatch` возвращает эту ошибку. Если обработчик пробрасывает её через `?`, он возвращает [ответ с ошибкой](errors.md). Чтобы ошибка в listener не прерывала обработку запроса, сообщите об ошибке вместо того, чтобы возвращать её:

```rust
let event = OrderPlaced {
    order_id: order.id,
    email: user.email.clone(),
    total,
};

if let Err(error) = event.dispatch().await {
    laravel::report(error);
}
```

Если событие отправлено внутри [транзакции базы данных](#database-transactions), его listener выполняются после commit этой транзакции, поэтому ошибки от listener возвращает уже `db::transaction`.

<a name="background-dispatch"></a>
### Отправка в фоновом режиме

Если для ответа на запрос не нужно ждать, пока все listener завершат работу, вызовите `dispatch_background`. Он запускает listener в фоновой задаче внутри текущего процесса и сразу возвращает управление без `.await`:

```rust
OrderPlaced {
    order_id: order.id,
    email: user.email.clone(),
    total,
}
.dispatch_background()?;
```

Поскольку вызывающий код не дожидается завершения задачи, Laravel автоматически [сообщает](errors.md) обо всех ошибках listener. Если событие отправлено внутри [транзакции базы данных](#database-transactions), фоновая задача запускается только после commit транзакции, а при откате отбрасывается. При штатном завершении работы сервер ждёт окончания обработки фоновых событий не дольше `SERVER_SHUTDOWN_TIMEOUT`.

> [!WARNING]
> События, отправленные в фоновом режиме, хранятся только в памяти и при ошибке не обрабатываются повторно, поэтому при сбое или перезапуске их можно потерять. Если важно довести работу до конца, используйте [listener в queue](#queued-listeners).

<a name="queued-listeners"></a>
## Listener в queue

Если listener выполняет долгую операцию, например отправляет письмо или обращается к стороннему API, запускайте его через [queue](queues.md) с помощью `#[listener(queued)]`. В queue событие хранится в сериализованном виде, пока его не обработает worker, поэтому у структуры события также должен быть derive `Queueable`:

```rust
use laravel::event::{Event, listener};
use laravel::mail;
use laravel::queue::Queueable;

use crate::mail::OrderReceipt;

#[derive(Event, Queueable)]
pub struct OrderPlaced {
    pub order_id: i64,
    pub email: String,
    pub total: i64,
}

#[listener(queued)]
pub async fn send_receipt(event: Event<OrderPlaced>) -> laravel::Result<()> {
    mail::to(&event.email)
        .send(OrderReceipt {
            order_id: event.order_id,
        })
        .await?;

    Ok(())
}
```

Теперь при отправке события в queue попадает job с этим событием. [Queue worker](queues.md#running-the-worker) выполняет listener асинхронно, а listener, которые не ставятся в queue, по-прежнему выполняются прямо в вызове отправки. Если событие отправлено внутри транзакции базы данных, job попадёт в queue только после её commit, как и любой другой [job в queue](queues.md#database-transactions).

Listener в queue ведут себя как [job](queues.md#inside-a-job). После `Event<T>` они могут принимать сервисы через `Inject<T>`, секции конфигурации через `Section<T>` и `&Attempt`, чтобы вернуть job в queue, удалить его или пометить как завершившийся ошибкой. В полях события также могут храниться [модели](queues.md#models-in-jobs). Worker заново загружает их из базы данных перед вызовом listener. Если к тому времени строка, соответствующая модели, удалена, worker удаляет job без вызова listener, если для этого listener не задана опция `fail_when_missing_models`.

<a name="queue-options"></a>
### Опции queue

`#[listener(queued, ..)]` поддерживает все [опции `#[job]`](queues.md#job-options) (в том числе `queue`, `tries`, `backoff` и `timeout`), а также `connection` и `delay`:

```rust
#[listener(
    queued,
    connection = "redis",
    queue = "emails",
    delay = 10.minutes(),
    tries = 3,
    backoff = 1.minutes(),
)]
pub async fn send_receipt(event: Event<OrderPlaced>) -> laravel::Result<()> {
    // Email the receipt...
    todo!()
}
```

Laravel определяет job в queue по пути к listener в дереве модулей (например, `app::listeners::send_receipt`). Если у этого listener ещё могут быть незавершённые job в queue, перед его переименованием или перемещением задайте `name = "app::listeners::send_receipt"`, чтобы сохранить совместимость.

<a name="listener-structs"></a>
### Структуры listener

Если для listener в queue нужны дополнительные hook помимо `handle`, добавьте атрибут `#[listener(queued)]` к блоку `impl` единичной структуры без полей. Реализуйте асинхронную функцию `handle` и нужные hook из таблицы. Ни одна из этих функций не принимает `self`:

| Функция | Параметры | Назначение |
| --- | --- | --- |
| `handle` | `Event<T>`, а также сервисы, секции конфигурации и `&Attempt` | Запускает listener на worker. |
| `failed` | `Event<T>`, `&laravel::Error`, а также сервисы, секции конфигурации и `&Attempt` | Выполняет очистку, если job [окончательно завершился ошибкой](queues.md#handling-failures). |
| `should_queue` | `&T` | Возвращает `false`, чтобы не ставить listener в queue для этого события. |
| `middleware` | `&T` | Возвращает [middleware для job](queues.md#job-middleware), оборачивающий вызов listener. |
| `debounce_id` | `&T` | Группирует запуски listener, чтобы [подавлять повторные](#debouncing-listeners). |

Например, этот listener выдаёт подарочную карту за заказ на сумму от 50 долларов (`total` указан в центах) и записывает предупреждение в log, если все повторы заканчиваются ошибкой:

```rust
use laravel::event::{Event, listener};
use laravel::model::create;

use crate::events::OrderPlaced;
use crate::models::GiftCard;

pub struct RewardGiftCard;

#[listener(queued, queue = "rewards", tries = 3)]
impl RewardGiftCard {
    fn should_queue(event: &OrderPlaced) -> bool {
        event.total >= 5000
    }

    async fn handle(event: Event<OrderPlaced>) -> laravel::Result<()> {
        create!(GiftCard {
            order_id: event.order_id,
            amount: 500,
        })
        .await?;

        Ok(())
    }

    async fn failed(event: Event<OrderPlaced>, error: &laravel::Error) {
        tracing::warn!(
            order_id = event.order_id,
            %error,
            "Couldn't reward a gift card",
        );
    }
}
```

Laravel вызывает `should_queue` до постановки job в queue, поэтому для пропущенных listener туда ничего не попадает.

<a name="debouncing-listeners"></a>
### Подавление повторных запусков listener

Если одно и то же событие происходит несколько раз подряд за короткое время, бывает достаточно обработать только последнее. Например, если пользователь за минуту пять раз сохраняет профиль, он должен получить всего одно письмо с подтверждением. Слушайте событие модели [`Updated<User>`](models.md#events), указав `debounce_for` и `debounce_id`, который группирует связанные события:

```rust
use laravel::event::{Event, listener};
use laravel::mail;
use laravel::model::Updated;

use crate::mail::ProfileUpdated;
use crate::models::User;

pub struct SendProfileUpdatedEmail;

#[listener(queued, debounce_for = 1.minutes())]
impl SendProfileUpdatedEmail {
    fn debounce_id(event: &Updated<User>) -> i64 {
        event.model.id
    }

    async fn handle(event: Event<Updated<User>>) -> laravel::Result<()> {
        mail::to(&event.model.email)
            .send(ProfileUpdated {
                user: event.model.clone(),
            })
            .await?;

        Ok(())
    }
}
```

Теперь каждый пользователь получает одно письмо через минуту после последнего обновления. Без `debounce_id` все события `Updated<User>` использовали бы один общий ключ подавления повторных запусков для всех пользователей. Чтобы listener сработал, даже если пользователь продолжает сохранять профиль без перерыва, ограничьте время ожидания с помощью `max_wait` (`#[listener(queued, debounce_for = 1.minutes(), max_wait = 5.minutes())]`).

Сведения о job с подавлением повторных отправок хранятся в хранилище [cache](cache.md) по умолчанию. Поэтому, если у вас несколько серверов, используйте общее хранилище, например `database` или `redis`. Подробнее об опциях подавления повторных отправок читайте в документации о [job с подавлением повторных отправок](queues.md#debounced-jobs).

<a name="database-transactions"></a>
## Транзакции базы данных

Если отправить событие внутри [транзакции базы данных](database.md#transactions), его listener запустятся только после commit транзакции верхнего уровня. При откате отложенные события отбрасываются, поэтому listener не отправят квитанции и не прочитают строки, изменения в которых ещё не прошли commit. Вне транзакции `dispatch` запускает listener сразу. [Job](queues.md#database-transactions) и [отправка через broadcasting](broadcasting.md#delivery-and-transactions) тоже откладываются до commit транзакции.

Например, эта версия `place_order` атомарно сохраняет заказ и платёж по нему, а событие `OrderPlaced` отправляется только после commit транзакции с обеими записями:

```rust
use laravel::db;
use laravel::model::create;

use crate::events::OrderPlaced;
use crate::models::{Order, Payment, User};

pub async fn place_order(user: &User, total: i64) -> laravel::Result<Order> {
    let order = db::transaction(async |_| {
        let order = create!(Order {
            user_id: user.id,
            total,
        })
        .await?;

        create!(Payment {
            order_id: order.id,
            amount: total,
        })
        .await?;

        OrderPlaced {
            order_id: order.id,
            email: user.email.clone(),
            total,
        }
        .dispatch()
        .await?;

        Ok(order)
    })
    .await?;

    Ok(order)
}
```

Внутри транзакции `dispatch` сразу возвращает `Ok` и откладывает запуск listener до commit. Если отложенный listener завершится ошибкой после commit, `db::transaction` вернёт `AfterCommitError`, а изменения, прошедшие commit, сохранятся в базе данных. Избегайте повторного запуска транзакции: заказ уже сохранён. Подробнее об обработке сбоев после commit читайте в документации о [транзакциях базы данных](database.md#after-commit-work-from-business-logic).

<a name="running-listeners-in-the-transaction"></a>
### Запуск listener внутри транзакции

Некоторые listener должны выполняться внутри самой транзакции. Например, резервирование товара на складе должно сохраняться или откатываться вместе с заказом. Пометьте таких listener атрибутом `#[listener(at_dispatch)]`, чтобы они запускались сразу при вызове `dispatch`, не дожидаясь commit:

```rust
use laravel::event::{Event, listener};
use laravel::model::create;

use crate::events::OrderPlaced;
use crate::models::Reservation;

#[listener(at_dispatch)]
pub async fn reserve_stock(event: Event<OrderPlaced>) -> laravel::Result<()> {
    create!(Reservation {
        order_id: event.order_id,
    })
    .await?;

    Ok(())
}
```

`dispatch` запускает listener `at_dispatch` до возврата управления, поэтому их записи в базу данных проходят commit или откатываются вместе с транзакцией, в которой они запущены. Если пробросить ошибку через `?`, транзакция откатится. Все остальные listener этого события по-прежнему ждут commit. Следите, чтобы listener `at_dispatch` выполнялись быстро: во время их работы транзакция удерживает блокировки строк.

Чтобы все listener события запускались в момент отправки, пометьте структуру события атрибутом `#[event(at_dispatch)]`. При ручной регистрации listener внутри `with_events` вызовите `events.listen_at_dispatch(reserve_stock)`.

<a name="testing-events"></a>
## Тестирование событий

При тестировании кода, который отправляет события, обычно нужно проверить, что ожидаемое событие было отправлено, а listener протестировать отдельно. Вызовите `event::fake()`, чтобы записывать отправленные события без запуска их listener, а затем проверьте возвращённый fake через assertion:

```rust
use laravel::event;
use laravel::model::create;
use laravel::testing::prelude::*;
use serde_json::json;

use app::events::OrderPlaced;
use app::models::User;

#[laravel::test]
async fn placing_an_order_dispatches_an_event(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@example.com",
        password: "password",
    })
    .await?;

    let events = event::fake();

    app.post("/orders")
        .acting_as(&user)
        .json(json!({ "total": 2500 }))
        .await
        .assert_created();

    events.assert_dispatched::<OrderPlaced>();

    events.assert_dispatched_where::<OrderPlaced>(|event| {
        event.email == "taylor@example.com" && event.total == 2500
    });

    events.assert_dispatched_times::<OrderPlaced>(1);

    Ok(())
}
```

Также можно вызвать `assert_not_dispatched::<T>()`, `assert_not_dispatched_where` и `assert_nothing_dispatched()`. Если нужно посмотреть сами записанные события, `events.dispatched::<OrderPlaced>()` возвращает их в порядке отправки.

Fake действует, пока существует его дескриптор. При уничтожении дескриптора восстанавливается обычная отправка событий. У каждого тестового приложения свой fake, поэтому одновременные тесты не видят события друг друга.

<a name="faking-selected-events"></a>
### Fake для отдельных событий

Чтобы включить fake только для указанных событий и по-прежнему запускать listener для всех остальных, добавьте вызовы `.only::<T>()` в цепочку до того, как запустите проверяемый код приложения:

```rust
let events = event::fake()
    .only::<OrderPlaced>()
    .only::<OrderCancelled>();
```

Чтобы включить fake для всех событий, кроме указанных, добавьте в цепочку вызов `.except::<T>()` (например, `event::fake().except::<OrderShipped>()`).

<a name="testing-a-listener"></a>
### Тестирование одного listener

Чтобы протестировать один listener изолированно, без запуска других listener того же события, передайте listener и экземпляр события в `app.listener`. При этом listener получает внедрённые сервисы как обычно, поэтому [fake, подставленные вместо сервисов](testing.md#swapping-services), и такие helper, как [fake для почты](mail.md#testing), работают и в таком тесте:

```rust
use laravel::mail;
use laravel::testing::prelude::*;

use app::events::OrderPlaced;
use app::listeners::send_receipt;
use app::mail::OrderReceipt;

#[laravel::test]
async fn customers_get_a_receipt(app: Application) -> laravel::Result<()> {
    let mail = mail::fake();

    app.listener(
        send_receipt,
        OrderPlaced {
            order_id: 42,
            email: "taylor@example.com".into(),
            total: 2500,
        },
    )
    .await?;

    mail.assert_sent_where::<OrderReceipt>(|email| email.has_to("taylor@example.com"));

    Ok(())
}
```

`app.listener` возвращает любую ошибку от listener. Если listener работает через queue, `app.listener` отправляет туда его job. Тесты используют соединение queue `sync`, даже если для listener задано другое соединение через `connection`. Поэтому job выполняется до того, как `app.listener` вернёт управление.

<a name="testing-queued-listeners"></a>
### Тестирование listener в queue

Listener в queue помещает в неё job `Queued<L>`, который разыменовывается до события. Чтобы проверить, что отправка события поставила listener в queue, используйте [fake для queue](queues.md#faking-the-queue):

```rust
use laravel::event::Queued;
use laravel::model::create;
use laravel::queue;
use laravel::testing::prelude::*;
use serde_json::json;

use app::listeners::send_receipt;
use app::models::User;

#[laravel::test]
async fn placing_an_order_queues_the_receipt(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@example.com",
        password: "password",
    })
    .await?;

    let queue = queue::fake();

    app.post("/orders")
        .acting_as(&user)
        .json(json!({ "total": 2500 }))
        .await
        .assert_created();

    queue.assert_pushed_where::<Queued<send_receipt>>(|job| {
        job.email == "taylor@example.com" && job.queue() == "emails"
    });

    Ok(())
}
```

`event::fake()` полностью отключает запуск listener, поэтому, если fake включён и для событий, и для queue, в queue ничего не попадёт. При тестировании listener в queue используйте только `queue::fake()`.

Чтобы проверить, как проходит отдельная попытка выполнения job, например возвращается ли он в queue или завершается ошибкой, запустите job для listener напрямую через [`app.job`](queues.md#testing-a-job):

```rust
app.job(Queued::<send_receipt>::new(OrderPlaced {
    order_id: 42,
    email: "taylor@example.com".into(),
    total: 2500,
}))
.await
.assert_succeeded();
```
