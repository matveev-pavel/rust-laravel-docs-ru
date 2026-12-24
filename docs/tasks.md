# Конкурентность и задачи

- [Введение](#introduction)
- [Параллельное выполнение операций](#concurrent-operations)
    - [Ограничение конкурентности](#limiting-concurrency)
- [Ограничения по времени и паузы](#time-limits-and-pauses)
    - [Тестирование пауз](#testing-pauses)
- [Фоновая работа](#managed-background-work)
- [Запущенные задачи](#spawned-tasks)
- [Блокирующие операции](#blocking-work)
- [Тики](#ticks)
    - [Где запускать тики](#choosing-where-ticks-run)
    - [Тестирование тиков](#testing-ticks)

<a name="introduction"></a>
## Введение

При обработке запроса часто нужно выполнить несколько независимых операций. Например, для дашборда нужно подсчитать пользователей и заказы. Если выполнять операции параллельно, время до ответа определяет самый медленный запрос к базе данных, а не суммарная длительность всех запросов. Некоторые операции, например уведомление через webhook после отправки заказа, вообще не требуют задерживать HTTP-ответ.

В модуле `laravel::task` доступны helper для параллельного и фонового выполнения операций. Используйте эти helper вместо `tokio::spawn`. Они передают в запущенные задачи контекст приложения и span трассировки, поэтому `resolve`, `config`, HTTP-клиент и запись в log работают как обычно.

<a name="concurrent-operations"></a>
## Параллельное выполнение операций

Чтобы выполнить несколько операций параллельно и дождаться их завершения, используйте `task::try_join!`. Макрос возвращает результаты в том же порядке, в котором вы передали операции, а при первой ошибке сразу завершает работу. Например, этот обработчик для дашборда параллельно подсчитывает пользователей и заказы:

```rust
use laravel::db;
use laravel::prelude::*;
use laravel::task;
use serde_json::json;

pub async fn show() -> laravel::Result<Json<serde_json::Value>> {
    let (users, orders) = task::try_join!(
        db::table("users").count(),
        db::table("orders").count(),
    )?;

    Ok(Json(json!({ "users": users, "orders": orders })))
}
```

Передавайте future без `.await`: макрос сам дождётся их завершения. Если операции не возвращают `Result`, используйте `task::join!`.

Чтобы запустить несколько операций и продолжить работу, как только завершится первая из них, используйте `task::select!`. Макрос выполняет ветку операции, которая завершилась первой, и уничтожает остальные future, отменяя их. Например, этот обработчик запрашивает курсы валют у двух поставщиков и возвращает первый полученный ответ:

```rust
use laravel::http::client;
use laravel::task;

pub async fn rates() -> laravel::Result<String> {
    let response = task::select! {
        response = client::get("https://rates.example.com/latest") => response?,
        response = client::get("https://backup-rates.example.com/latest") => response?,
    };

    Ok(response.text().into_owned())
}
```

Это реэкспортированные макросы Tokio. Они работают внутри текущей задачи, поэтому операции могут заимствовать локальные переменные обработчика. Пока одна операция ждёт завершения ввода-вывода, другие могут выполняться в том же потоке. Это удобно для запросов к базе данных и HTTP-запросов. Если код блокирует поток, остальные операции тоже останавливаются, поэтому переносите блокирующий код в [`spawn_blocking`](#blocking-work).

<a name="limiting-concurrency"></a>
### Ограничение конкурентности

Допустим, вам нужно обработать список элементов (например, получить на GitHub профиль каждой организации из аккаунта пользователя), а внешний API ограничивает число одновременных запросов. Передайте в `task::map` коллекцию, максимальное число одновременных операций и асинхронное замыкание:

```rust
use laravel::http::client;
use laravel::prelude::*;
use laravel::task;
use serde_json::Value;

pub async fn index() -> laravel::Result<Json<Vec<Value>>> {
    let orgs = ["laravel", "rust-lang", "tokio-rs"];

    let profiles = task::map(orgs, 5, async |org| {
        client::get("https://api.github.com/orgs/{org}")
            .url_parameters([("org", org)])
            .await?
            .json::<Value>()
    })
    .await?;

    Ok(Json(profiles))
}
```

`task::map` возвращает результаты в порядке элементов исходной коллекции. Поэтому `profiles[0]` всегда содержит профиль `laravel`, независимо от того, какой запрос завершился первым. Если какой-либо вызов вернёт ошибку, `task::map` перестанет запускать операции для оставшихся элементов, отменит уже запущенные операции, которые ещё выполняются, уничтожив их future, и вернёт эту ошибку.

<a name="time-limits-and-pauses"></a>
## Ограничения по времени и паузы

Время ожидания исходящего запроса зависит от того, как быстро ответит удалённый сервис. Если он зависнет, обработчик может так и не дождаться ответа. Чтобы ограничить время ожидания, передайте в `task::timeout` длительность и future. `Result` операции вложен в `Result` тайм-аута. Чтобы извлечь значение из двух вложенных результатов, используйте `??`:

```rust
use laravel::http::client;
use laravel::prelude::*;
use laravel::task;

pub async fn rates() -> laravel::Result<String> {
    let response = task::timeout(
        3.seconds(),
        client::get("https://rates.example.com/latest"),
    )
    .await??;

    Ok(response.text().into_owned())
}
```

Если операция не успеет завершиться, `timeout` отменит её и вернёт ошибку `task::TimedOut`. Laravel сформирует из неё ответ `504 Gateway Timeout`. Внешний `Result` содержит ошибку только при истечении тайм-аута, поэтому сопоставление с образцом позволяет выбрать запасной вариант, например вернуть курсы из cache:

```rust
use laravel::cache;
use laravel::http::client;
use laravel::prelude::*;
use laravel::task;

pub async fn rates() -> laravel::Result<String> {
    let request = client::get("https://rates.example.com/latest");

    match task::timeout(3.seconds(), request).await {
        Ok(response) => Ok(response?.text().into_owned()),
        Err(_) => Ok(cache::get::<String>("rates").await?.unwrap_or_default()),
    }
}
```

Чтобы сделать паузу без блокировки потока, например между вызовами API с ограничением частоты запросов, вызовите `task::sleep` и дождитесь её завершения. Пока задача на паузе, обработка других запросов продолжается:

```rust
use laravel::prelude::*;
use laravel::task;

task::sleep(500.milliseconds()).await;
```

<a name="testing-pauses"></a>
### Тестирование пауз

Пауза, которая в production помогает соблюдать ограничение частоты запросов, только замедляет тесты. Допустим, `import_products` получает три страницы товаров из API поставщика и после каждой страницы ждёт одну секунду. Вызовите `task::fake_sleep()` перед запуском импорта, и каждый вызов `task::sleep` в приложении завершится сразу. Fake записывает длительность каждой паузы, поэтому в тесте по-прежнему можно проверить, что импорт выдерживает интервалы между запросами:

```rust
use app::services::suppliers::import_products;
use laravel::http::client;
use laravel::task;
use laravel::testing::prelude::*;

#[laravel::test]
async fn imports_pace_their_requests(app: Application) -> laravel::Result<()> {
    let _http = client::fake();
    let sleeps = task::fake_sleep();

    import_products().await?;

    assert_eq!(sleeps.slept(), [1.seconds(), 1.seconds(), 1.seconds()]);

    Ok(())
}
```

Сохраните fake в переменной. При его уничтожении паузы снова будут занимать реальное время.

Когда включён fake, паузы не влияют на часы приложения. Если код делает паузу, а затем считывает текущее время через [`laravel::now()`](time.md#the-current-time), например в цикле, который проверяет статус платежа до истечения заданного срока, добавьте вызов `and_travel`. Тогда при каждой паузе часы будут переводиться вперёд на её длительность:

```rust
let sleeps = task::fake_sleep().and_travel();
```

Как и при [переводе времени](testing.md#time-travel), между паузами часы будут стоять, пока вы не вызовете `app.travel_back()`.

<a name="managed-background-work"></a>
## Фоновая работа

Если пользователю не нужно ждать завершения операции, запустите её через `task::background`. Задача запускается сразу, а обработчик тем временем возвращает ответ. Например, этот обработчик помечает заказ как отправленный, а затем в фоне уведомляет об этом через webhook:

```rust
use laravel::http::client;
use laravel::prelude::*;
use laravel::task;
use serde_json::json;

pub async fn ship(Params(id): Params<u64>) -> laravel::Result<Redirect> {
    // Mark the order as shipped...

    task::background(async move {
        client::post("https://example.com/webhooks/shipped")
            .json(json!({ "order_id": id }))
            .ensure_successful()
            .await?;

        Ok(())
    })?;

    Ok(Redirect::back())
}
```

Эта future возвращает `laravel::Result<()>`. Laravel [сообщает](errors.md#reporting-errors) обо всех ошибках и паниках так же, как в обработчиках. С помощью `async move` захватывайте значения, которыми задача будет владеть, например идентификаторы. Не читайте запрос или сессию внутри задачи: она может продолжить работу после отправки HTTP-ответа. Сам вызов `background` возвращает ошибку, только если приложение уже начало завершать работу. Пробросьте эту ошибку через `?`.

При штатном завершении работы сервер ждёт, пока закончатся выполняющиеся фоновые задачи, но не дольше `SERVER_SHUTDOWN_TIMEOUT`. Консольные команды тоже дожидаются фоновых задач перед выходом, поэтому `task::background` можно использовать и в [командах](console.md#background-work), и в callback, [запускаемых по расписанию](scheduling.md).

> [!WARNING]
> Фоновая работа не заменяет [queue](queues.md). Задачи при сбое не запускаются повторно, а если процесс неожиданно завершится, вся незавершённая работа будет потеряна. Если операция обязательно должна завершиться успешно, например при списании средств с карты или отправке чека, отправьте job в queue.

<a name="spawned-tasks"></a>
## Запущенные задачи

Иногда в одном обработчике нужно запустить операцию, тем временем выполнить другую работу, а затем получить результат первой операции. `task::spawn` запускает future как независимую задачу, которая может выполняться в другом рабочем потоке, и возвращает дескриптор, по которому можно дождаться результата. Как и другие helper из `laravel::task`, он передаёт в новую задачу текущий контекст приложения и span трассировки:

```rust
use laravel::db;
use laravel::prelude::*;
use laravel::task;
use serde_json::json;

pub async fn show() -> laravel::Result<Json<serde_json::Value>> {
    let orders = task::spawn(async { db::table("orders").count().await });

    let users = db::table("users").count().await?;
    let orders = orders.await??;

    Ok(Json(json!({ "users": users, "orders": orders })))
}
```

Запущенная задача должна владеть всеми данными, которые использует, поэтому захватывайте значения с помощью `async move`. Если в задаче произошла паника, ожидание по дескриптору завершится ошибкой. В остальных случаях оно вернёт результат задачи. Если результат сам имеет тип `Result`, `??` извлечёт значение из обоих уровней. Laravel не сообщает об ошибках запущенных задач автоматически, поэтому возвращайте их из обработчика или [сообщайте](errors.md#reporting-errors) о них напрямую.

Если уничтожить дескриптор, задача не отменится: она продолжит выполняться в фоне, хотя при завершении работы сервер её ждать не будет. Для операций, которых сервер должен дождаться при штатном завершении работы, используйте [`task::background`](#managed-background-work).

<a name="blocking-work"></a>
## Блокирующие операции

Операции с высокой нагрузкой на процессор и вызовы синхронных библиотек блокируют поток ОС до своего завершения. Так происходит, например, при изменении размера изображений или подготовке большой выгрузки. Другим запросам в том же потоке приходится ждать. Передайте блокирующий код в `task::spawn_blocking`. Этот helper выполнит замыкание в отдельном пуле потоков для блокирующих операций и сохранит контекст приложения и span трассировки:

```rust
use laravel::task;

pub async fn export() -> laravel::Result<String> {
    let csv = task::spawn_blocking(move || {
        // Build a large CSV report with a synchronous library...
        String::from("id,total\n1,100\n")
    })
    .await?;

    Ok(csv)
}
```

Запросы к базе данных и запросы через HTTP-клиент уже асинхронны, поэтому им не нужен `spawn_blocking`. Блокирующее замыкание нельзя отменить после того, как оно начало выполняться. Если передать его дескриптор в `task::timeout`, по истечении тайм-аута ожидание результата прекратится, но само замыкание продолжит выполняться до конца.

<a name="ticks"></a>
## Тики

Иногда каждый процесс приложения хранит состояние в памяти. Например, значения счётчиков просмотров можно накапливать в буфере и записывать в базу данных периодически, а не при каждом запросе. Тик запускает асинхронный callback с заданным интервалом в каждом процессе сервера и в каждом queue worker. Регистрируйте тики с помощью `with_ticks` в `src/app.rs`:

```rust
use laravel::prelude::*;

use crate::services::ViewCounts;

async fn flush_view_counts(counts: Inject<ViewCounts>) -> laravel::Result<()> {
    counts.flush().await
}

Application::configure()
    .with_ticks(|ticks, _| {
        ticks
            .every(10.seconds(), flush_view_counts)
            .name("flush-view-counts")
            .when(|host| host.is_server())
            .run_on_shutdown();
    })
```

Callback тика — асинхронная функция или замыкание. Он возвращает `()` или `laravel::Result<()>`. В callback можно внедрить [сервисы](container.md) через `Inject<T>` и [секции конфигурации](configuration.md#your-own-config-sections) через `Section<T>`. Каждый тик выполняется в собственном контексте приложения, где `resolve`, `config` и `once` работают так же, как при обработке запроса. Laravel сообщает обо всех ошибках и паниках в тиках и продолжает планировать следующие тики. [Service provider](packages.md#service-providers) может зарегистрировать тики через `app.ticks()` внутри `register`.

Отсчёт интервала начинается после завершения предыдущего тика, поэтому тики никогда не накладываются друг на друга. Настроить тик можно следующими методами:

| Метод | Что делает |
| --- | --- |
| `name("flush-view-counts")` | Задаёт имя тика для записей в log и [тестирования](#testing-ticks). |
| `immediately()` | Выполняет первый тик сразу при запуске процесса, без ожидания первого интервала. |
| `jitter(2.seconds())` | Случайным образом изменяет каждое ожидание не более чем на указанную длительность, чтобы одновременно запущенные процессы не выполняли тики синхронно. |
| `run_on_shutdown()` | При завершении работы выполняет тик в последний раз, когда текущие запросы или job уже завершились. Это позволяет сбросить всё, что ещё осталось в буфере. |
| `when(\|host\| host.is_server())` | Выполняет тик только в тех процессах, для которых выполняется условие в замыкании. |

Тики выполняются в HTTP-сервере (`serve`) и в каждом [queue worker](queues.md#running-the-worker) (`queue:work`). Другие консольные команды, планировщик и тесты не запускают тики автоматически.

<a name="choosing-where-ticks-run"></a>
### Где запускать тики

Некоторые тики нужны только в процессах определённого типа. Например, если значения счётчиков просмотров в буфере растут только при HTTP-запросах, ни одному queue worker нечего сбрасывать. Передайте в `when` замыкание, которое проверяет текущий `Host` и возвращает `true`, если тик нужно выполнить. Laravel вызывает замыкание перед каждым тиком, поэтому можно также проверять значения конфигурации:

```rust
use laravel::foundation::Host;
use laravel::prelude::*;

Application::configure()
    .with_ticks(|ticks, _| {
        ticks
            .every(10.seconds(), flush_view_counts)
            .when(|host| host.is_server());

        ticks
            .every(10.seconds(), flush_job_metrics)
            .when(|host| host.is_worker());

        ticks
            .every(10.seconds(), flush_priority_metrics)
            .when(|host| match host {
                Host::Worker { queues, .. } => queues.iter().any(|queue| queue == "high"),
                _ => false,
            });
    })
```

`Host::Server` обозначает HTTP-сервер. `Host::Worker` обозначает queue worker и содержит имя соединения и имена обрабатываемых им queue. Чтобы запускать тики в своих [длительно работающих консольных командах](console.md#long-running-commands), добавьте `with_ticks` в атрибут `#[command]`, например так: `#[command("feeds:watch", long_running, with_ticks)]`. Тогда хостом станет `Host::Command` с именем команды.

Узнать хост текущего процесса можно в любом месте приложения (например, в job или сервисе). Для этого вызовите `foundation::host()`. В разовых консольных командах и тестах эта функция возвращает `None`:

```rust
use laravel::foundation;

if foundation::host().is_some_and(|host| host.is_worker()) {
    // Running in a queue worker...
}
```

> [!NOTE]
> Каждый процесс сервера и каждый queue worker выполняют подходящие им тики независимо друг от друга. Чтобы выполнить операцию один раз на все экземпляры приложения или в определённое время суток, используйте [планировщик](scheduling.md).

<a name="testing-ticks"></a>
### Тестирование тиков

В тестах тики не запускаются по таймеру. Чтобы выполнить тик по имени внутри теста, вызовите `app.tick`. Этот вызов выполнит тик напрямую, без вызова замыкания `when`. Затем через assertion проверьте, что тик сделал то, что ожидалось:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn flushing_saves_view_counts(app: Application) -> laravel::Result<()> {
    app.tick("flush-view-counts").await?;

    // Assert on what the tick saved...

    Ok(())
}
```
