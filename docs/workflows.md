# Workflows

- [Введение](#introduction)
    - [Как продвигается run](#how-a-run-advances)
- [Настройка](#setup)
    - [Таблицы workflow](#the-workflow-tables)
    - [Выбор хранилища](#choosing-a-store)
- [Определение workflow](#defining-workflows)
- [Создание run](#starting-runs)
    - [Уникальный запуск](#starting-a-run-once)
    - [Атрибуты](#attributes)
    - [Удаление данных run](#deleting-a-runs-data)
- [Шаги](#steps)
    - [Повторы и тайм-ауты](#retries-and-timeouts)
    - [Окончательные сбои шагов](#permanent-step-failures)
    - [Параллельные шаги](#parallel-steps)
- [Правила для `handle`](#rules-for-handle)
    - [Изменение workflow при незавершённых run](#changing-a-workflow-with-runs-in-flight)
- [Sleep](#sleeping)
- [Ожидание и возобновление](#waiting-and-resuming)
    - [Ранние возобновления](#early-resumes)
    - [Типизированные token](#typed-tokens)
    - [URL возобновления](#resume-urls)
    - [Inbox](#inboxes)
- [Просмотр и отмена run](#inspecting-and-cancelling-runs)
    - [Команды](#commands)
- [События](#events)
- [Реализация хранилища](#writing-a-store)
- [Тестирование](#testing)
    - [Fake для запуска workflow](#faking-starts)
    - [Запуск workflow в тесте](#running-a-workflow-in-a-test)
    - [Тестирование ожиданий и возобновлений](#testing-waits-and-resumes)

<a name="introduction"></a>
## Введение

Некоторые процессы в приложении занимают дни, а не секунды. Например, при онбординге нового пользователя можно отправить приветственное письмо, подождать три дня и прислать советы для начала работы, если пользователь ещё не создал ни одного проекта. Чтобы реализовать такой сценарий с помощью одних только [queue](queues.md), придётся выстроить цепочку отложенных job, отслеживать прогресс по столбцам со статусами и по расписанию запускать команды, которые ищут пользователей, застрявших на одном из этапов.

С помощью workflow весь этот сценарий можно описать одной асинхронной функцией. Laravel выполняет каждый шаг один раз, сохраняет его результат и возобновляет выполнение после sleep, по внешним webhook, после deploy и после перезапуска worker:

```rust
// src/workflows/onboard_user.rs
use laravel::queue::Queueable;
use laravel::time::ToSpan;
use laravel::workflow::{Run, workflow};

#[derive(Queueable)]
pub struct OnboardUser {
    pub user_id: i64,
}

#[workflow]
impl OnboardUser {
    async fn handle(self, run: &Run) -> laravel::Result<()> {
        run.step("send welcome email", self.send_welcome_email()).await?;

        run.sleep(3.days()).await?;

        if run.step("count projects", self.count_projects()).await? == 0 {
            run.step("send tips", self.send_tips()).await?;
        }

        Ok(())
    }
}
```

<a name="how-a-run-advances"></a>
### Как продвигается run

Workflow используют существующие соединения и queue worker, поэтому выкладывать дополнительную инфраструктуру не нужно. Каждое продвижение выполняется как job в queue. Worker вызывает `handle` с самого начала, при replay сразу подставляет сохранённые результаты шагов, а затем выполняет следующий незаписанный шаг.

Когда выполнение доходит до sleep, ожидания или backoff перед повтором шага, run приостанавливается. Worker завершает текущий job и планирует следующее продвижение с нужной задержкой. Пока workflow находится в sleep, он не занимает worker. Поэтому run, который ждёт две недели, за это время не расходует ресурсы.

<a name="setup"></a>
## Настройка

Для workflow нужен [queue worker](queues.md#running-the-worker) с соединением, которое поддерживает отложенные job (`database`, `redis` или `sqs`).

<a name="the-workflow-tables"></a>
### Таблицы workflow

Хранилище workflow `database` сохраняет run в пяти таблицах, используя соединение с базой данных по умолчанию. В новых приложениях этих таблиц по умолчанию нет, поэтому перед запуском workflow добавьте [миграцию](migrations.md), которая содержит только макрос `workflow::tables!`. Он создаёт все пять таблиц:

```rust
// database/migrations/2026_01_01_000000_create_workflow_tables.rs
laravel::workflow::tables!();
```

Если вы хотите изменить таблицы (например, добавить индекс), замените макрос кодом миграции, который он подставляет, и отредактируйте его:

```rust
// database/migrations/2026_01_01_000000_create_workflow_tables.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("workflow_runs", |table| {
            table.string("id").length(36).primary();
            table.string("workflow");
            table.long_text("input");
            table.long_text("context");
            table.string("connection");
            table.string("queue");
            table.string("status").length(16);
            table.long_text("output").nullable();
            table.text("error").nullable();
            table.timestamp("wake_at").nullable();
            table.timestamp("leased_until").nullable();
            table.string("lease_token").length(36).nullable();
            table.timestamp("created_at");
            table.timestamp("finished_at").nullable();
            table.string("unique_key").nullable().unique();
            table.boolean("purge_data").default(false);

            table.index(["workflow", "id"]);
            table.index(["status", "wake_at"]);
            table.index("finished_at");
        })
        .await?;

    tx.schema()
        .create("workflow_steps", |table| {
            table.id();
            table.string("run_id").length(36);
            table.string("kind").length(8);
            table.string("name");
            table.string("status").length(16);
            table.integer("tries");
            table.long_text("output").nullable();
            table.text("error").nullable();
            table.timestamp("wake_at").nullable();
            table.timestamp("started_at");
            table.timestamp("finished_at").nullable();

            table.unique(["run_id", "kind", "name"]);
        })
        .await?;

    tx.schema()
        .create("workflow_waits", |table| {
            table.string("token").primary();
            table.string("run_id").length(36);
            table.integer("number").nullable();
            table.timestamp("resumed_at").nullable();

            table.index("run_id");
        })
        .await?;

    tx.schema()
        .create("workflow_resumes", |table| {
            table.string("run_id").length(36);
            table.string("token");
            table.big_integer("number");
            table.long_text("value");
            table.timestamp("created_at");

            table.primary(["run_id", "token", "number"]);
        })
        .await?;

    tx.schema()
        .create("workflow_attributes", |table| {
            table.string("run_id").length(36);
            table.string("name");
            table.string("value");

            table.primary(["run_id", "name"]);
            table.index(["name", "value"]);
        })
        .await
}
```

Чтобы использовать для этих таблиц отдельное соединение с базой данных, задайте `DB_WORKFLOW_CONNECTION`.

<a name="choosing-a-store"></a>
### Выбор хранилища

По умолчанию Laravel сохраняет run для workflow в хранилище `database`. В тестах он переключается на хранилище `memory`, поэтому таблицы для тестирования workflow не нужны. Чтобы выбрать другое хранилище, задайте `WORKFLOW_STORE`. Хранилище `memory` теряет всё состояние при завершении процесса, поэтому никогда не используйте его в production.

В `src/config/workflow.rs` можно определить дополнительные хранилища, например хранилище с другим соединением с базой данных или собственное хранилище из пакета:

```rust
// src/config/workflow.rs
use laravel::config::workflow::{DatabaseStore, Workflow};
use laravel::config::{self, Env};

#[config::section]
fn workflow(env: &Env) -> Workflow {
    let mut workflow = Workflow::from_env(env);

    workflow.add_store("database", DatabaseStore::new().connection("workflows"));

    workflow
}
```

<a name="defining-workflows"></a>
## Определение workflow

Как и [job](queues.md#creating-jobs), workflow определяется структурой с derive `Queueable` и блоком impl с атрибутом `#[workflow]`. Помещайте каждый workflow в отдельный файл в каталоге `src/workflows/`.

Поля структуры образуют входные данные workflow. Laravel сохраняет их при старте run и при каждом продвижении передаёт в `handle` заново десериализованную копию. Из полей с моделями сериализуются только первичные ключи. При каждом продвижении Laravel заново загружает модели, поэтому они отражают текущее состояние базы данных, а не состояние на момент старта run. Если ветвление зависит от значений изменяемых столбцов модели, оно должно происходить только внутри записываемого шага. Если строки могут измениться, пока run находится в sleep, лучше хранить ID, а не модели.

Метод `handle` принимает `self` и `&Run`, а также нужные сервисы `Inject<T>` и секции конфигурации `Section<T>` в любом порядке. Метод возвращает `laravel::Result<T>`, где `T` — это `()` или любой сериализуемый тип результата.

У атрибута `#[workflow]` два параметра:

| Параметр | Описание |
| --- | --- |
| `name = "users.onboard"` | Стабильный идентификатор, который сохраняется вместе с каждым run. По умолчанию используется путь к типу в дереве модулей |
| `queue = "workflows"` | Queue по умолчанию для job этого run, если при старте не задано `on_queue` |

Laravel ищет реализацию workflow для незавершённых run по имени. Если переименовать или переместить структуру без явно заданного `name`, активные run останутся без реализации. Задайте стабильное значение `name`, прежде чем выкладывать workflow в production.

В workflow можно также определить метод `failed`. Он выполняется один раз, когда run окончательно завершается ошибкой. Метод принимает `&laravel::Error`, а также нужные сервисы `Inject<T>` и секции конфигурации `Section<T>`. Он возвращает `()` или `laravel::Result<()>`. Laravel сообщает о любой возвращённой ошибке. Метод `failed` восстанавливает workflow из сохранённых входных данных, поэтому он не выполнится, если удалена строка модели, на которую ссылается одно из полей. Чтобы отслеживать все сбои, прослушивайте событие [`RunFailed`](#events):

```rust
use laravel::container::Inject;
use laravel::workflow::{Run, workflow};

#[workflow(name = "orders.checkout")]
impl Checkout {
    async fn handle(self, run: &Run, payments: Inject<Payments>) -> laravel::Result<()> {
        run.step("charge card", payments.charge(self.order_id)).await?;

        Ok(())
    }

    async fn failed(self, error: &laravel::Error, slack: Inject<Slack>) {
        slack.alert(format!("checkout {} failed: {error}", self.order_id)).await;
    }
}
```

<a name="starting-runs"></a>
## Создание run

Атрибут `#[workflow]` генерирует метод `start`, аналогичный методу `dispatch` у job. Если дождаться результата этого метода, Laravel сохранит run, поставит job для первого продвижения в queue и вернёт `RunId`:

```rust
use laravel::prelude::*;

use crate::workflows::OnboardUser;

pub async fn store(user: User) -> laravel::Result<Redirect> {
    OnboardUser { user_id: user.id }.start().await?;

    Ok(Redirect::to("/dashboard"))
}
```

Для job этого run можно выбрать конкретное соединение с queue или саму queue. Сам старт можно отложить. Выбранные при старте соединение и queue используются на протяжении всего run:

```rust
use laravel::time::ToSpan;

let run_id = OnboardUser { user_id: user.id }
    .start()
    .on_connection("redis")
    .on_queue("workflows")
    .delay(1.hours())
    .await?;
```

Внутри `db::transaction` запуск workflow откладывается до commit транзакции. При откате он отбрасывается, как и при [отправке job](queues.md#database-transactions). Laravel запоминает текущие [значения контекста](context.md), например активного tenant, и восстанавливает их при каждом продвижении.

<a name="starting-a-run-once"></a>
### Уникальный запуск

Повторная отправка формы или webhook может дважды запустить один и тот же workflow. Чтобы избежать дублирования run, передайте ключ уникальности в `unique`. Если этот ключ уже занят активным run, `start` вернёт существующий run, не создавая новый:

```rust
use laravel::prelude::*;
use laravel::workflow::Started;

pub async fn submit(Params(expense_id): Params<i64>) -> laravel::Result<Redirect> {
    let started = ApproveExpense { expense_id }
        .start()
        .unique(format!("expenses.{expense_id}"))
        .await?;

    if let Started::Existing(run_id) = started {
        tracing::info!(%run_id, "the expense is already waiting for approval");
    }

    Ok(Redirect::to("/expenses"))
}
```

Уникальный запуск возвращает `Started::New(run_id)` или `Started::Existing(run_id)`. Чтобы получить `RunId` без сопоставления с вариантом перечисления, вызовите `started.id()`. Run освобождает ключ после завершения, сбоя или отмены, поэтому повторная подача отклонённого расхода на согласование создаёт новый run. Внутри `db::transaction` метод `start` возвращает `Started::Pending` и проверяет уникальность при commit транзакции.

<a name="attributes"></a>
### Атрибуты

Атрибуты позволяют добавить к run метаданные для поиска, например tenant или текущий этап. По ним можно фильтровать run через `workflow:list --attribute`, а посмотреть их можно через `workflow:show` или `RunInfo::attributes()`. Начальные значения атрибутов задаются при старте run:

```rust
let run_id = OnboardUser { user_id: user.id }
    .start()
    .attribute("tenant", "acme")
    .attribute("plan", "pro")
    .await?;
```

Атрибуты можно обновлять по ходу выполнения workflow, чтобы операторы видели текущий этап run без просмотра отдельных шагов. Если присвоить атрибуту с тем же именем новое значение, оно заменит прежнее:

```rust
run.step("charge card", self.charge_card()).await?;
run.set_attribute("phase", "shipping");
```

Атрибуты сохраняются, когда продвижение заканчивается переходом в sleep, ожиданием, завершением run или сбоем. При replay они применяются повторно в том же порядке, без дополнительных записей в хранилище.

Используйте короткие значения атрибутов без конфиденциальных данных, поскольку они хранятся, пока существует запись о run.

<a name="deleting-a-runs-data"></a>
### Удаление данных run

Входные данные, результаты шагов и итоговый результат хранятся, пока `workflow:prune` не удалит run. Если workflow обрабатывает конфиденциальные данные, например банковские реквизиты, добавьте в цепочку вызов `purge_when_finished`, чтобы стереть все эти payload сразу после завершения, сбоя или отмены run:

```rust
let run_id = VerifyBankAccount { account_id }
    .start()
    .purge_when_finished()
    .await?;
```

У run остаются ID, статус, атрибуты, а также имена шагов и их метки времени. Поэтому `workflow:list` и `workflow:show` по-прежнему выводят этот run, показывая `<data deleted>` вместо входных данных. Метод `RunInfo::purged()` возвращает `true`, а `output()` возвращает `None`. Поэтому, если результат workflow вам нужен, сохраните его внутри шага. Если run завершился ошибкой и его данные стёрты, повторить его нельзя.

<a name="steps"></a>
## Шаги

Метод `run.step(name, work)` выполняет `work` один раз и сохраняет результат под именем `name`. Можно передать любую future, которая возвращает `laravel::Result<T>` с сериализуемым `T`, например асинхронный метод структуры workflow или асинхронный блок прямо на месте вызова:

```rust
let receipt = run.step("charge card", self.charge_card()).await?;

let total = run
    .step("total the order", async {
        let order = Order::find_or_fail(self.order_id).await?;

        order.total().await
    })
    .await?;
```

Передайте future, не дожидаясь её результата. Laravel дожидается результата `work`, только если шаг ещё не записан. При последующих продвижениях он сразу возвращает сохранённый результат.

По именам шагов Laravel находит записанные результаты при replay. Эти имена отображаются в `workflow:show` и позволяют подставлять заглушки для отдельных шагов в тестах. Имя каждого шага должно быть уникальным в пределах одного run, поэтому при вызове шагов в цикле добавляйте к имени индекс или ключ, по которому можно различить вызовы:

```rust
for day in [1, 3, 7] {
    run.sleep(day.days()).await?;
    run.step(format!("send reminder {day}"), self.send_reminder(day)).await?;
}
```

<a name="retries-and-timeouts"></a>
### Повторы и тайм-ауты

По умолчанию шаг, завершившийся ошибкой, повторяется до трёх раз с backoff в 10 секунд и 1 минуту. Паника считается неудачной попыткой. Для шага можно настроить число повторов, последовательность backoff и тайм-аут:

```rust
let receipt = run
    .step("charge card", self.charge_card())
    .tries(5)
    .backoff([10.seconds(), 1.minutes(), 10.minutes()])
    .timeout(30.seconds())
    .await?;
```

На время каждого backoff выполнение run приостанавливается, чтобы worker не был занят ожиданием. Если `backoff` задан списком, для всех оставшихся повторов используется последняя задержка из списка.

При некоторых внешних сбоях известно, когда стоит повторить попытку. Например, API может вернуть заголовок `Retry-After`. Верните `workflow::retry_after(when, error)`, чтобы вместо заданного для шага backoff использовать конкретный промежуток времени или метку времени. Такой повтор тоже учитывается в числе попыток `tries`:

```rust
use laravel::http::client;
use laravel::prelude::*;
use laravel::workflow;

#[derive(Debug, thiserror::Error)]
#[error("the CRM is busy")]
struct CrmBusy;

async fn sync_contacts(&self) -> laravel::Result<()> {
    let response = client::post("https://crm.example.com/contacts/sync").await?;

    if response.status() == StatusCode::TOO_MANY_REQUESTS {
        let seconds: i64 = response
            .header("retry-after")
            .and_then(|seconds| seconds.parse().ok())
            .unwrap_or(60);

        return Err(workflow::retry_after(seconds.seconds(), CrmBusy));
    }

    Ok(())
}
```

Если worker аварийно завершится после того, как шаг выполнит работу во внешней системе, но до того, как Laravel запишет результат, шаг выполнится снова. Поэтому проектируйте шаги так, чтобы они были идемпотентными. Внутри шага `workflow::current_step()` возвращает дескриптор активного шага. Его метод `key()` формирует ключ из ID run и имени шага, и при повторах ключ остаётся прежним. Передавайте `step.key()` платёжным шлюзам и внешним API как ключ идемпотентности, чтобы избежать повторных побочных эффектов:

```rust
use serde_json::json;

async fn charge_card(&self) -> laravel::Result<()> {
    let step = workflow::current_step();

    client::post("https://payments.example.com/charges")
        .header("Idempotency-Key", step.key())
        .json(json!({ "order_id": self.order_id }))
        .await?;

    Ok(())
}
```

Метод `step.attempt()` возвращает номер попытки с нумерацией от единицы. Это пригодится, если на последнем повторе нужно изменить поведение шага.

<a name="permanent-step-failures"></a>
### Окончательные сбои шагов

Чтобы шаг сразу завершился ошибкой без повторов (например, если банк отклонил платёж по карте), оберните ошибку в `workflow::fatal`:

```rust
use laravel::workflow;

async fn charge_card(&self) -> laravel::Result<Receipt> {
    self.gateway.charge(self.order_id).await.map_err(workflow::fatal)
}
```

Когда шаг исчерпывает повторы или возвращает `fatal`, результатом `run.step(..).await` становится ошибка `workflow::StepFailed` с именем шага и последней ошибкой. Если пробросить её через `?`, run завершится ошибкой. При каждом последующем replay шаг возвращает записанную ошибку, поэтому обработка ошибок и ветвление при разных replay работают одинаково.

Компенсирующие транзакции можно описать обычным кодом на Rust. Например, workflow бронирования поездки может отменить бронь авиабилета, если забронировать гостиницу не удалось:

```rust
let flight = run.step("book flight", self.book_flight()).await?;

if let Err(error) = run.step("book hotel", self.book_hotel()).await {
    run.step("cancel flight", self.cancel_flight(&flight)).await?;

    return Err(error);
}
```

`"cancel flight"` — обычный шаг workflow, поэтому Laravel повторяет и записывает его так же, как `"book flight"` и `"book hotel"`.

<a name="parallel-steps"></a>
### Параллельные шаги

Чтобы выполнить несколько шагов параллельно на текущем worker, используйте `task::try_join!`. Если один шаг окончательно завершится ошибкой, `task::try_join!` отменит остальные шаги и вернёт эту ошибку:

```rust
use laravel::task;

let (projects, teammates) = task::try_join!(
    run.step("count projects", self.count_projects()),
    run.step("count teammates", self.count_teammates()),
)?;
```

Чтобы распределить работу между несколькими queue worker и дождаться её завершения, [закрепите](#early-resumes) token завершения за новым run при старте workflow. Так результат batch сохранится, даже если batch завершится до вызова `wait_for`. Отправьте [batch](queues.md#job-batches), в котором callback `finally` вызывает [`workflow::resume`](#waiting-and-resuming) и передаёт, успешно ли завершился batch. Затем приостановите workflow с помощью `run.wait_for`:

```rust
use laravel::queue::{self, Batch, callback};
use laravel::workflow::{self, Run};

#[callback]
async fn batch_finished(token: String, batch: &Batch) -> laravel::Result<()> {
    workflow::resume(token, batch.failed_jobs() == 0).await?;

    Ok(())
}

// Claim the token before starting so early completions are buffered:
// ImportContacts { import_id, chunks }
//     .start()
//     .claim(format!("imports.{import_id}.done"))
//     .await?;

async fn handle(self, run: &Run) -> laravel::Result<()> {
    let token = format!("imports.{}.done", self.import_id);

    run.step("dispatch batch", async {
        let jobs = self.chunks.iter().cloned().map(|rows| ImportCsv { rows });

        queue::batch(jobs).finally(batch_finished(token.clone())).await?;

        Ok(())
    })
    .await?;

    let succeeded = run.wait_for::<bool>(&token).await?;

    if !succeeded {
        return Err(laravel::Error::msg("one or more import jobs failed"));
    }

    run.step("mark import complete", self.mark_complete()).await?;

    Ok(())
}
```

<a name="rules-for-handle"></a>
## Правила для `handle`

Поскольку при каждом продвижении Laravel выполняет replay с начала `handle`, поток управления в нём должен быть детерминированным. Laravel проверяет всё, что может. Если он обнаружит нарушение правила, run завершится ошибкой с описанием причины:

- **Выполняйте все операции ввода-вывода внутри шагов.** Запрос к базе данных или HTTP-запрос вне шага при replay может вернуть другой результат. Если `handle` дожидается результата чего-либо, кроме операции с `&Run`, run завершится ошибкой, в которой будет указан последний пройденный шаг.
- **Ветвитесь только по входным данным workflow и записанным результатам шагов, sleep или ожиданий.** Получайте текущее время и случайные значения внутри шагов. Методы `run.id()` и `run.started_at()` при replay возвращают те же значения, поэтому их можно вызывать где угодно.
- **Используйте уникальные имена шагов и token ожидания в пределах одного run.** Run завершится ошибкой, если повторно использовать имя шага или token ожидания либо читать сообщения из inbox с одним и тем же token через два разных дескриптора `Inbox`.
- **Избегайте `task::select!` и не оборачивайте шаги в отдельные задачи.** При отмене ветви выполнение прерывается посреди шага и начинается заново при следующем продвижении. Чтобы ожидание истекало через заданное время, добавьте `.timeout(..)` к вызову `wait_for` вместо того, чтобы объединять его с `run.sleep` в `task::select!`.

<a name="changing-a-workflow-with-runs-in-flight"></a>
### Изменение workflow при незавершённых run

Workflow могут находиться в sleep или в ожидании несколько дней, поэтому часто приходится выкладывать изменения, пока прежние run ещё не завершились. Когда run пробуждается после sleep, Laravel вызывает метод `handle` из только что выложенной версии и сопоставляет каждый вызов `run.step` с именами шагов, записанных для этого run. Поэтому добавлять и удалять шаги обычно безопасно, а переименовывать их или менять типы возвращаемых значений, которые сохраняются в хранилище, нужно осторожно:

| Изменение | Влияние на незавершённые run |
| --- | --- |
| Добавить шаг | Новый шаг выполнится, когда run до него дойдёт |
| Удалить шаг | Ранее записанный результат будет проигнорирован |
| Переименовать шаг | Шаг выполнится заново под новым именем, поэтому избегайте переименования шагов с побочными эффектами |
| Изменить тип результата шага | Если сохранённый JSON больше не десериализуется, run завершится ошибкой с именем шага. Используйте `#[serde(default)]` и `#[serde(alias)]` |
| Переписать сценарий | Введите новую структуру workflow и сохраните старую, пока все существующие run не завершатся |

<a name="sleeping"></a>
## Sleep

Вызовите `run.sleep`, чтобы приостановить run на заданное время, или `run.sleep_until`, чтобы ждать до заданного `Timestamp` или `ZonedDateTime`. Последовательные sleep нумеруются автоматически и отображаются в `workflow:show` как `sleep 1`, `sleep 2` и так далее. Для любого sleep можно задать имя с помощью `named`:

```rust
use laravel::time::ToSpan;

run.sleep(3.days()).await?;

run.sleep(1.hours()).named("trial grace period").await?;

run.sleep_until(self.trial_ends_at).await?;
```

Для sleep используются отложенные job в queue, поэтому нужно соединение queue с поддержкой задержек. Queue типа SQS FIFO задержки не поддерживают, а соединение `sync` выполняет job сразу. При таком соединении run приостанавливается на первом sleep и ждёт, пока его не продвинет тест или `workflow:recover`.

<a name="waiting-and-resuming"></a>
## Ожидание и возобновление

Вызов `run.wait_for::<T>(token)` приостанавливает run, пока другая часть приложения не передаст значение через `workflow::resume(token, value)`. Например, этот workflow приостанавливается, пока руководитель не одобрит или не отклонит расход:

```rust
use laravel::workflow::{Run, workflow};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub enum Decision {
    Approved,
    Rejected { reason: String },
}

#[workflow]
impl ApproveExpense {
    async fn handle(self, run: &Run) -> laravel::Result<()> {
        run.step("ask the manager", self.ask_manager()).await?;

        let decision = run
            .wait_for::<Decision>(format!("expenses.{}.decision", self.expense_id))
            .await?;

        match decision {
            Decision::Approved => run.step("pay out", self.pay_out()).await,
            Decision::Rejected { reason } => {
                run.step("notify the employee", self.reject(&reason)).await
            }
        }
    }
}
```

Когда run доходит до `wait_for`, он закрепляет за собой token `expenses.42.decision` вплоть до завершения, сбоя или отмены. В этом примере письмо с просьбой о согласовании содержит ссылку на маршрут, обработчик которого возобновляет ожидающий run:

```rust
use laravel::prelude::*;
use laravel::workflow::{self, Resumed};

pub async fn approve(Params(expense_id): Params<i64>) -> laravel::Result<Redirect> {
    let resumed =
        workflow::resume(format!("expenses.{expense_id}.decision"), Decision::Approved).await?;

    if resumed == Resumed::NotFound {
        return Ok(
            Redirect::to("/expenses")
                .with("status", "This expense was already decided."),
        );
    }

    Ok(Redirect::to("/expenses"))
}
```

Функция `workflow::resume` возвращает `Resumed::Delivered`, когда активный run владеет token и получает значение, или `Resumed::NotFound`, когда ни один активный run не владеет этим token. Во втором случае значение не сохраняется, поэтому повторный щелчок по ссылке для уже согласованного или отклонённого расхода случайно не возобновит будущий run. Внутри `db::transaction` функция `workflow::resume` откладывает доставку до commit транзакции и возвращает `Resumed::Pending`.

Token ожидания служит идентификатором, а не секретом. Возобновить run может любой, у кого есть доступ к маршруту. Защитите маршрут с помощью [policy](authorization.md) авторизации, например проверьте, что вошедший пользователь отвечает за этот расход. Можно также использовать [подписанный URL](urls.md#signed-urls).

Token, привязанный к записи, например `expenses.42.decision`, всегда указывает на run, который сейчас активен для этого расхода. Поэтому со страницы согласования, оставшейся открытой в старой вкладке, можно принять решение уже для нового run. Если страница должна возобновлять только тот run, для которого её сформировали, включите в token `run.id()` и передайте этот token в форме или ссылке. Можно также использовать [URL возобновления](#resume-urls), в который token встраивается автоматически:

```rust
let token = format!("expenses.{}.decision.{}", self.expense_id, run.id());

let decision = run.wait_for::<Decision>(token).await?;
```

Одним token одновременно может владеть только один активный run. Если второй run вызовет `wait_for` с token, которым уже владеет другой активный run, второй run завершится ошибкой с указанием владельца. Включайте ID записи в каждый token и используйте [уникальный запуск](#starting-a-run-once), если для одной записи в каждый момент должен быть активен только один run.

Вызов `.timeout(span)` меняет тип результата ожидания на `Option<T>`. Если время истечёт до возобновления, ожидание вернёт `None`:

```rust
let decision = run
    .wait_for::<Decision>(format!("expenses.{}.decision", self.expense_id))
    .timeout(3.days())
    .await?;
```

Чтобы посмотреть сведения об ожидающем run перед возобновлением, например проверить его атрибуты, вызовите `workflow::waiting_for(token)`. Функция возвращает `Some(RunInfo)`, если run уже приостановлен в ожидании значения по этому token, или `None`, если такого run нет. Так будет и в случае, когда run уже [закрепил](#early-resumes) за собой token, но ещё не дошёл до `wait_for`:

```rust
let waiting = workflow::waiting_for(format!("expenses.{expense_id}.decision")).await?;

if let Some(run) = waiting {
    // Check run.attributes() before resuming...
}
```

<a name="early-resumes"></a>
### Ранние возобновления

Иногда запрос на возобновление приходит до того, как workflow доходит до `wait_for`. Например, шаг может попросить платёжный шлюз списать деньги с карты, а webhook шлюза может прийти в приложение ещё до того, как шаг завершится и workflow дойдёт до `run.wait_for`. Поскольку token пока не закреплён ни за одним run, `workflow::resume` возвращает `Resumed::NotFound`.

Чтобы сохранять ранние возобновления для run, закрепите token за ним при старте. Run сразу становится владельцем этого token. Все значения, отправленные до того, как он дойдёт до `wait_for`, встают в очередь и доставляются по порядку:

```rust
let run_id = ChargeOrder { order_id }
    .start()
    .claim(format!("orders.{order_id}.charged"))
    .await?;
```

Если token уже принадлежит другому активному run, при создании нового run возникнет ошибка. В цепочку можно добавить по одному вызову `claim` для каждого token, по которому run будет ждать.

Если token неизвестен при старте и `workflow::resume` возвращает `Resumed::NotFound`, верните из обработчика webhook код состояния вне диапазона 2xx. Тогда поставщик повторит запрос, когда run уже будет ждать. [URL для webhook](#webhook-urls) делают это автоматически, отвечая кодом `404 Not Found`. В собственном обработчике маршрута разберите результат:

```rust
use laravel::prelude::*;
use laravel::workflow::{self, Resumed};

pub async fn charged(
    Params(order_id): Params<i64>,
    Json(charge): Json<Charge>,
) -> StatusCode {
    match workflow::resume(format!("orders.{order_id}.charged"), charge).await {
        Ok(Resumed::NotFound) => StatusCode::NOT_FOUND,
        Ok(_) => StatusCode::ACCEPTED,
        Err(_) => StatusCode::INTERNAL_SERVER_ERROR,
    }
}
```

<a name="typed-tokens"></a>
### Типизированные token

Строковые token не связывают workflow с обработчиком, который его возобновляет. Обработчик может отправить значение неверного типа и вызвать ошибку десериализации во время выполнения. Определите helper, возвращающий `workflow::Token<T>`, чтобы обе стороны использовали одну и ту же строку token и один и тот же тип payload, проверяемый на этапе компиляции:

```rust
use laravel::workflow::Token;

pub fn decision(expense_id: i64) -> Token<Decision> {
    Token::new(format!("expenses.{expense_id}.decision"))
}
```

Теперь workflow может ждать без turbofish, а компилятор проверит, что обработчик передаёт значение типа `Decision`:

```rust
// In the workflow...
let decided = run.wait_for(decision(self.expense_id)).await?;

// In the route's handler...
workflow::resume(decision(expense_id), Decision::Approved).await?;
```

Обычные строки по-прежнему поддерживаются везде, где принимается token. Тип `Token<T>` сериализуется в строку, которая лежит в его основе, поэтому такие token можно хранить в полях моделей или структур workflow.

<a name="resume-urls"></a>
### URL возобновления

Если маршрут нужен только для возобновления workflow, как обработчик `approve` выше, Laravel может сгенерировать подписанный URL одного из двух видов.

Функция `workflow::resume_url(token, value)` возвращает `ResumeUrl` — подписанную ссылку со встроенным фиксированным payload. Такую ссылку можно использовать, например, для кнопки «Одобрить» в письме. Тип `ResumeUrl` реализует `Display` и `Serialize`, поэтому можно вызвать `.to_string()` или передать его напрямую в mailable, шаблон или payload в JSON:

```rust
use laravel::mail;
use laravel::time::ToSpan;
use laravel::workflow;

let token = format!("expenses.{}.decision", self.expense_id);

run.step("email the manager", async {
    let approval_url = workflow::resume_url(&token, Decision::Approved)?
        .expires(3.days())
        .to_string();

    mail::to(&self.manager_email)
        .send(ApproveExpenseMail { approval_url })
        .await
})
.await?;

let decision = run.wait_for::<Decision>(&token).await?;
```

<a name="webhook-urls"></a>
#### URL для webhook

Функция `workflow::webhook_url(token)` генерирует подписанный URL для callback. Внешний сервис может отправить туда JSON методом POST, чтобы возобновить workflow. Например, в шаге ниже мы передаём внешнему сервису сканирования чеков URL загруженного чека вместе с подписанным URL для callback. Затем приостанавливаем workflow, пока сервис не пришлёт распознанную сумму в центах POST-запросом:

```rust
use laravel::http::client;
use serde::Deserialize;
use serde_json::json;

#[derive(Deserialize)]
pub struct Scan {
    pub total_cents: i64,
}

let token = format!("expenses.{}.scan", self.expense_id);

run.step("request receipt scan", async {
    let callback_url = workflow::webhook_url(&token)?.to_string();

    client::post("https://scanner.example.com/scans")
        .json(json!({ "receipt_url": self.receipt_url, "callback_url": callback_url }))
        .ensure_successful()
        .await?;

    Ok(())
})
.await?;

let scan = run.wait_for::<Scan>(&token).await?;
```

Если тело запроса к webhook содержит невалидный JSON, Laravel отвечает кодом `400`, а run продолжает ждать. По умолчанию при следующем продвижении workflow десериализует тело запроса в тип `T`. Если схема не совпадает, run завершается ошибкой.

<a name="customizing-the-resume-response"></a>
#### Настройка ответа

По умолчанию Laravel автоматически обслуживает эти URL и отвечает кодом `202 Accepted` (или `404 Not Found`, если ни один активный run не владеет token). Чтобы возвращать своё представление, payload в JSON или перенаправление, добавьте в цепочку вызов `respond` и передайте ему один из своих обработчиков маршрутов с его параметрами. Последним параметром обработчика должен быть `workflow::Resume<T>`:

```rust
use laravel::prelude::*;
use laravel::view::View;
use laravel::workflow::{self, Resume, Resumed};

pub async fn decided(
    Params(expense_id): Params<i64>,
    resume: Resume<Decision>,
) -> View {
    let approved = matches!(resume.value, Decision::Approved);
    let already_decided = resume.outcome == Resumed::NotFound;

    view(
        "expenses.decided",
        data! {
            expense_id => expense_id,
            approved => approved,
            already_decided => already_decided,
        },
    )
}
```

```rust
let approval_url = workflow::resume_url("expenses.42.decision", Decision::Approved)?
    .expires(3.days())
    .respond(expenses::decided, 42)?;
```

При извлечении `Resume<T>` Laravel проверяет подпись, возобновляет workflow до вызова обработчика и передаёт ему десериализованный payload. Если подпись недействительна или её срок истёк, Laravel возвращает `403` без вызова обработчика. Поле `resume.outcome` равно `Resumed::NotFound`, если ни один незавершённый run не владеет token (например, если пользователь повторно нажал на ссылку после завершения run). Маршруты, которые не извлекают `Resume<T>`, не компилируются при использовании с `respond`. Middleware маршрута выполняется до извлечения, поэтому подключение `Authenticate` позволяет возобновлять run только вошедшим пользователям.

Подпись подтверждает лишь то, что URL сгенерирован Laravel, и ничего не говорит о том, кто его открыл. Ссылку может активировать любой, у кого она есть, в том числе автоматический сканер ссылок в письмах. Если согласование касается чувствительных операций, защитите маршрут с помощью `Authenticate` или дайте ссылку на страницу подтверждения, которая вызывает `workflow::resume` при отправке формы.

<a name="inboxes"></a>
### Inbox

Метод `run.wait_for` ждёт одно значение, а `run.inbox_for::<T>(token)` позволяет workflow получать несколько сообщений по мере их поступления. Каждый вызов `next()` приостанавливает run до получения очередного сообщения с этим token. Сообщения доставляются в порядке поступления.

Допустим, крупный расход должны согласовать два разных руководителя. Workflow ниже уведомляет согласующих и перебирает в цикле входящие сообщения `Vote`. Он сразу отклоняет расход, если кто-то проголосовал против, одобряет его, как только два разных руководителя проголосуют за, или завершается по истечении срока ожидания, если между голосами проходит пять дней:

```rust
use std::collections::HashSet;

use laravel::queue::Queueable;
use laravel::time::ToSpan;
use laravel::workflow::{Run, workflow};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub struct Vote {
    pub approver_id: i64,
    pub approve: bool,
}

#[derive(Serialize, Deserialize)]
pub enum Outcome {
    Approved,
    Rejected,
    Expired,
}

#[derive(Queueable)]
pub struct ApproveLargeExpense {
    pub expense_id: i64,
}

#[workflow]
impl ApproveLargeExpense {
    async fn handle(self, run: &Run) -> laravel::Result<Outcome> {
        let mut votes = run.inbox_for::<Vote>(format!("expenses.{}.votes", self.expense_id));

        run.step("ask the approvers", self.ask_approvers()).await?;

        let mut approvers = HashSet::new();

        while let Some(vote) = votes.next().timeout(5.days()).await? {
            if !vote.approve {
                return Ok(Outcome::Rejected);
            }

            approvers.insert(vote.approver_id);

            if approvers.len() == 2 {
                return Ok(Outcome::Approved);
            }
        }

        Ok(Outcome::Expired)
    }
}
```

Голос каждого согласующего доставляется вызовом `workflow::resume(format!("expenses.{expense_id}.votes"), vote)` в обработчике маршрута. Цикл заканчивается, когда код возвращает результат или прерывает цикл либо когда истекает время, заданное через `.timeout(span)`, и `next()` возвращает `None`.

Если время ожидания при чтении истекло, Laravel записывает этот тайм-аут, поэтому выполнение как обычно продолжается с шагов после цикла, а при replay выход из цикла происходит в том же месте, даже если позже пришли сообщения. Тайм-аут действует на каждое чтение отдельно, поэтому повторный вызов `next()` после тайм-аута снова ждёт сообщения и получает всё, что приходит позже, без пропусков.

Для token у inbox также можно создать [URL возобновления и URL для webhook](#resume-urls). Каждый запрос добавляет ещё одно сообщение, поэтому два нажатия на ссылку отправят два голоса. Учитывайте только один голос на ID согласующего, как это делает `HashSet` в примере выше, а не считайте все сообщения подряд.

Первый вызов `next()`, как и `wait_for`, закрепляет token за run. После этого inbox доставляет все сообщения, отправленные на этот token, в том числе те, что поступили, пока run был занят выполнением шага. Чтобы сохранить сообщения, отправленные до первого чтения, [закрепите token при старте](#early-resumes). При replay Laravel возвращает те же сообщения на каждом продвижении, поэтому run может читать из одного inbox не более 1 000 раз. При превышении этого лимита run завершается ошибкой.

<a name="inspecting-and-cancelling-runs"></a>
## Просмотр и отмена run

Функция `workflow::find` загружает run по ID и возвращает его статус, шаги и результат или ошибку. Тип `RunInfo` реализует `Serialize`, поэтому обработчик может вернуть его напрямую в виде JSON для страницы прогресса:

```rust
use laravel::prelude::*;
use laravel::workflow::{self, RunId, RunInfo};

pub async fn show(Params(run_id): Params<RunId>) -> laravel::Result<Json<RunInfo>> {
    let run = workflow::find(run_id).await?.or_abort(404)?;

    Ok(Json(run))
}
```

Тип `RunInfo` предоставляет методы `status()`, `steps()` со сведениями о числе попыток и времени выполнения, `output::<T>()`, `error()`, `attributes()` и `waiting_for()`. Метод `timed_out()` у записи ожидания позволяет отличить ожидание, которое истекло, от ожидания, после которого run возобновился.

С помощью `workflow::runs()` можно получить список недавних run, начиная с самых новых. По умолчанию Laravel возвращает до 50 run, соответствующих фильтрам. Чтобы изменить это число, используйте `limit`. Например, можно показать только десять последних неудачных списаний для конкретного tenant:

```rust
use laravel::workflow::{self, RunSummary, Status};

pub async fn failed_charges() -> laravel::Result<Vec<RunSummary>> {
    workflow::runs()
        .workflow("orders.charge")
        .status(Status::Failed)
        .attribute("tenant", "acme")
        .limit(10)
        .await
}
```

В каждом `RunSummary` есть ID run, имя workflow, статус, атрибуты и метки времени. Чтобы получить шаги, результат или ошибку, передайте `summary.id` в `workflow::find`.

Вызовите `workflow::cancel(run_id)`, чтобы остановить активный run и отправить событие `RunCancelled`. Так же работает команда `workflow:cancel`. Шаг, который уже выполняется, завершится, а новые шаги не начнутся. Можно указать причину отмены. Она будет видна в `workflow:show`, `RunInfo::error()` и событии `RunCancelled`:

```rust
workflow::cancel(run_id).reason("the customer closed their account").await?;
```

Если run завершился ошибкой, пока сервис был недоступен, его можно повторить, когда сервис снова заработает. Функция `workflow::retry` возвращает run в queue и повторно использует результаты уже завершённых шагов. Она возвращает `false`, если run не существует, не завершился ошибкой или Laravel стёр его данные:

```rust
if !laravel::workflow::retry(run_id).await? {
    return Err(laravel::abort_with(409, "This run can't be retried."));
}
```

Тип `RunId` представляет UUID. Его можно напрямую записать в столбец базы данных типа `uuid` и прочитать из него. Поэтому ID можно хранить в модели, чтобы позже отслеживать run или просматривать сведения о нём. Добавьте в миграцию столбец `table.uuid("onboarding_run_id").nullable()`, а затем добавьте в модель поле типа `RunId`:

```rust
use laravel::model::{model, update};
use laravel::workflow::{self, RunId};

#[model]
pub struct User {
    pub id: i64,
    pub onboarding_run_id: Option<RunId>,
}

// When starting the workflow...
let run_id = OnboardUser { user_id: user.id }.start().await?;

update!(user { onboarding_run_id: Some(run_id) }).await?;

// Later, when inspecting or cancelling the run...
if let Some(run_id) = user.onboarding_run_id {
    let run = workflow::find(run_id).await?;
}
```

<a name="commands"></a>
### Команды

| Команда | Описание |
| --- | --- |
| `workflow:list` | Выводит run, начиная с самых новых. Для фильтрации используйте `--status=failed`, `--name=users.onboard` и `--attribute tenant=acme` |
| `workflow:show {id}` | Показывает входные данные, статус, атрибуты, результат или ошибку run, а также попытки, сведения о времени выполнения и ошибки каждого шага |
| `workflow:retry {id}` | Возобновляет run, завершившийся ошибкой, с шага, на котором произошёл сбой. Ранее записанные шаги сохраняются, а счётчик попыток этого шага сбрасывается |
| `workflow:cancel {id}` | Отменяет активные run. Передайте `--reason="..."`, чтобы записать причину |
| `workflow:recover` | Возвращает в queue те run, у которых старт, выход из sleep, обработка тайм-аута или повтор должны были произойти как минимум 15 минут назад. Также возвращает возобновлённые run, выполнение которых не продолжилось |
| `workflow:prune` | Удаляет run, завершившиеся более 24 часов назад, вместе с их шагами и значениями, переданными при возобновлении. Чтобы изменить срок хранения, используйте `--hours=72` |

Передайте `--json` команде `workflow:list` или `workflow:show {id}`, чтобы получить результат в виде однострочного JSON для скриптов и дашбордов.

При вызове без ID команда `workflow:cancel` выбирает незавершённые run по фильтрам `--status`, `--name` и `--attribute`. Их число ограничено опцией `--limit`, по умолчанию 50. Команда запрашивает подтверждение, если не передать `--force`:

```shell
laravel workflow:cancel --attribute tenant=acme --reason="the tenant closed their account"
```

Пробуждения ставятся в queue как отложенные job. Run может зависнуть, если worker аварийно завершится после сохранения run, но до постановки job в queue, или если queue очистят. [Запланируйте](scheduling.md) команды `workflow:recover` и `workflow:prune` в `src/console/mod.rs`, чтобы восстанавливать зависшие run и очищать таблицы workflow:

```rust
use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.command("workflow:recover").every_five_minutes();
    schedule.command("workflow:prune").daily();
}
```

<a name="events"></a>
## События

Laravel отправляет [события](events.md) из `laravel::workflow::events`: `RunCompleted` при завершении workflow, `RunFailed` после окончательного сбоя и выполнения hook `failed`, а также `RunCancelled` с указанием `reason` при отмене run. Laravel также сообщает вашему обработчику ошибок о каждом run, завершившемся ошибкой. Все [значения контекста](context.md), сохранённые при старте run (например, активный tenant), восстанавливаются до вызова ваших [listener](events.md#defining-listeners). Благодаря этому эти значения автоматически появляются в записях log:

```rust
use laravel::event::{Event, listener};
use laravel::workflow::events::RunFailed;

#[listener]
pub async fn log_failed_workflow(event: Event<RunFailed>) {
    tracing::error!(run = %event.run_id, error = %event.error, "A workflow run failed");
}
```

При каждом продвижении run Laravel создаёт span [трассировки](tracing.md), названный по имени workflow (`workflow users.onboard`). Для каждой попытки выполнить шаг создаётся дочерний span (`step charge card`). В нём записываются ID run, имя шага и номер попытки. При ошибке Laravel отмечает сбой в обоих span. При старте или возобновлении run Laravel продолжает trace вызывающего кода, поэтому HTTP-запрос, запустивший или возобновивший workflow, и само выполнение workflow видны в одном trace.

<a name="writing-a-store"></a>
## Реализация хранилища

Чтобы сохранять run для workflow в другом бэкенде, например в DynamoDB, реализуйте `laravel::workflow::store::Store`. Laravel берёт на себя оркестрацию replay, повторы шагов, сериализацию и отправку job, поэтому собственное хранилище отвечает только за сохранение данных и атомарную координацию. Атомарными должны быть четыре операции: получение lease для run с выдачей нового token `Lease`, закрепление token за одним активным run, нумерация значений при добавлении в очередь владельца token и сопоставление ожидания с ещё не обработанным возобновлением. Каждая операция записи во время продвижения (`record`, `wait`, `stop_waiting`, `set_attributes`, `renew` и `release`) получает этот token `Lease` и должна отклонить запись без изменения состояния, если lease уже недействителен. Если ни один активный run не владеет token, `resume` должен отбросить значение, ничего не сохраняя:

```rust
use std::collections::BTreeMap;
use std::time::Duration;

use laravel::time::Timestamp;
use laravel::workflow::RunId;
use laravel::workflow::store::{
    Claim, Created, Delivery, Entry, Filter, Lease, NewRun, Outcome, RunRecord, Store, Waited,
};

#[derive(Debug)]
pub struct DynamoSettings {
    pub table: String,
}

pub struct DynamoStore {
    table: String,
    // DynamoDB client...
}

impl DynamoStore {
    pub async fn connect(table: &str) -> laravel::Result<Self> {
        Ok(Self { table: table.to_owned() })
    }
}

impl Store for DynamoStore {
    async fn create(&self, run: NewRun) -> laravel::Result<Created> {
        // Save the run and claim `run.tokens` unless unique or token conflicts...
        Ok(Created::Saved)
    }

    async fn claim(&self, id: RunId, lease: Duration) -> laravel::Result<Claim> {
        // Acquire the lease with a fresh `Lease` token and return the run...
        Ok(Claim::Ended)
    }

    async fn record(
        &self,
        id: RunId,
        lease: &Lease,
        entry: Entry,
    ) -> laravel::Result<bool> {
        // Upsert the step, sleep, or wait entry while `lease` is active...
        Ok(true)
    }

    async fn wait(
        &self,
        id: RunId,
        lease: &Lease,
        token: &str,
        number: u32,
    ) -> laravel::Result<Waited> {
        // Claim `token`, register the wait, or return a value while `lease` is active...
        Ok(Waited::Waiting)
    }

    async fn stop_waiting(
        &self,
        id: RunId,
        lease: &Lease,
        token: &str,
    ) -> laravel::Result<bool> {
        // Clear the run's wait on `token` after a timeout while `lease` is active...
        Ok(true)
    }

    async fn resume(&self, token: &str, value: String) -> laravel::Result<Delivery> {
        // Append `value` to the token owner's queue, or discard if unowned...
        Ok(Delivery::NotFound)
    }

    async fn waiting(&self, token: &str) -> laravel::Result<Option<RunId>> {
        // Return the ID of the run currently waiting on `token`...
        Ok(None)
    }

    async fn set_attributes(
        &self,
        id: RunId,
        lease: &Lease,
        attributes: BTreeMap<String, String>,
    ) -> laravel::Result<bool> {
        // Replace the run's stored attributes while `lease` is active...
        Ok(true)
    }

    async fn renew(
        &self,
        id: RunId,
        lease: &Lease,
        duration: Duration,
    ) -> laravel::Result<bool> {
        // Extend the run's lease while `lease` is active...
        Ok(true)
    }

    async fn release(
        &self,
        id: RunId,
        lease: &Lease,
        outcome: Outcome,
        now: Timestamp,
    ) -> laravel::Result<bool> {
        // Apply `outcome`, clear the lease, and free tokens while `lease` is active...
        Ok(true)
    }

    async fn find(&self, id: RunId) -> laravel::Result<Option<RunRecord>> {
        // Load a run record by ID...
        Ok(None)
    }

    async fn entries(&self, id: RunId) -> laravel::Result<Vec<Entry>> {
        // Load all recorded entries for the run in order...
        Ok(Vec::new())
    }

    async fn list(&self, filter: Filter) -> laravel::Result<Vec<RunRecord>> {
        // Query runs matching `filter`, newest first...
        Ok(Vec::new())
    }

    async fn cancel(
        &self,
        id: RunId,
        reason: Option<String>,
        now: Timestamp,
    ) -> laravel::Result<bool> {
        // Cancel the run via `RunRecord::cancel` and release its keys...
        Ok(false)
    }

    async fn retry(&self, id: RunId, now: Timestamp) -> laravel::Result<bool> {
        // Reset a failed run to pending at `now` and clear failed entries...
        Ok(false)
    }

    async fn overdue(&self, now: Timestamp) -> laravel::Result<Vec<RunRecord>> {
        // Return runs with an expired `wake_at`, lease, or ready wait...
        Ok(Vec::new())
    }

    async fn prune(&self, before: Timestamp) -> laravel::Result<u64> {
        // Delete runs finished before `before` with their entries and values...
        Ok(0)
    }
}
```

Зарегистрируйте драйвер хранилища по имени в `src/app.rs` или в service provider пакета:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

impl ServiceProvider for DynamoWorkflowServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.workflow().extend("dynamodb", async |_app, definition| {
            let settings = definition.settings::<DynamoSettings>()?;

            DynamoStore::connect(&settings.table).await
        });
    }
}
```

Затем настройте хранилище с этим драйвером и выберите его через `WORKFLOW_STORE=dynamodb`:

```rust
// src/config/workflow.rs
use laravel::config::workflow::{StoreConfig, Workflow};
use laravel::config::{self, Env};

#[config::section]
fn workflow(env: &Env) -> Workflow {
    let mut workflow = Workflow::from_env(env);

    workflow.add_store(
        "dynamodb",
        StoreConfig::custom("dynamodb").settings(DynamoSettings { table: "workflows".into() }),
    );

    workflow
}
```

<a name="testing"></a>
## Тестирование

По умолчанию в тестах Laravel использует хранилище workflow `memory` и соединение с queue `sync`, поэтому для тестов workflow не нужны ни таблицы базы данных, ни работающий worker.

<a name="faking-starts"></a>
### Fake для запуска workflow

Если в тесте обработчика маршрута нужно только проверить, что workflow был запущен, вызовите `workflow::fake()`. Этот вызов регистрирует запуски, не сохраняя и не выполняя их:

```rust
use laravel::testing::prelude::*;
use laravel::workflow;

#[laravel::test]
async fn registering_starts_onboarding(app: Application) {
    let workflows = workflow::fake();

    app.post("/register")
        .json(json!({ "email": "taylor@laravel.com" }))
        .await
        .assert_redirect();

    workflows.assert_started::<OnboardUser>();
    workflows.assert_started_where::<OnboardUser>(|run| run.user_id == 1);
}
```

Для fake также доступны методы `assert_started_times::<T>(count)` и `assert_nothing_started()`. Fake действует, пока его дескриптор не уничтожен.

<a name="running-a-workflow-in-a-test"></a>
### Запуск workflow в тесте

Вызов `app.workflow(..)` создаёт run и продвигает его до завершения или приостановки. Затем можно перевести часы с помощью `app.travel` и вызвать `run.advance()`, чтобы имитировать работу worker, который пробуждает run:

```rust
use laravel::mail;
use laravel::testing::prelude::*;

#[laravel::test]
async fn onboarding_sends_tips_when_user_has_no_projects(
    app: Application,
) -> laravel::Result<()> {
    let mail = mail::fake();
    let user = User::factory().create().await?;

    let run = app.workflow(OnboardUser { user_id: user.id }).await;

    mail.assert_sent::<Welcome>();
    run.assert_sleeping();

    app.travel(3.days());
    run.advance().await;

    mail.assert_sent::<GettingStartedTips>();
    run.assert_completed();

    Ok(())
}
```

Для возвращённого run доступны и другие assertion: `assert_completed`, `assert_completed_with`, `assert_failed`, `assert_failed_with(message)`, `assert_retrying(name)`, `assert_step_ran(name)`, `assert_step_not_ran(name)` и `assert_step_tries(name, count)`.

У шагов есть имена, поэтому в тесте можно подставить заглушку прямо для результата шага без fake для сервиса, который этот шаг использует:

```rust
let run = app
    .workflow(Checkout { order_id: 1 })
    .with_step("charge card", Receipt { id: "re_1".into() })
    .await;
```

Шаги с заглушками записываются как завершённые с нулём попыток. Поэтому `run.assert_step_tries("charge card", 0)` проверяет, что использовалась заглушка.

<a name="testing-waits-and-resumes"></a>
### Тестирование ожиданий и возобновлений

Когда workflow приостанавливается на `run.wait_for` или `run.inbox_for`, проверьте token ожидания с помощью `run.assert_waiting_for(token)`. Затем вызовите `run.resume(token, value)`, чтобы передать payload и сразу продвинуть run. Оба метода принимают обычную строку или [типизированный `Token<T>`](#typed-tokens):

```rust
use laravel::testing::prelude::*;

use crate::workflows::approve_expense::{ApproveExpense, Decision, decision};

#[laravel::test]
async fn approved_expenses_are_paid_out(app: Application) -> laravel::Result<()> {
    let token = decision(42);

    let run = app.workflow(ApproveExpense { expense_id: 42 }).await;

    run.assert_waiting_for(&token);

    run.resume(token, Decision::Approved)
        .await
        .assert_step_ran("pay out")
        .assert_completed();

    Ok(())
}
```

Для [inbox](#inboxes) вызывайте `run.resume` один раз для каждого входящего сообщения в порядке их поступления:

```rust
use crate::workflows::approve_large_expense::{ApproveLargeExpense, Outcome, Vote};

let token = "expenses.42.votes";
let run = app.workflow(ApproveLargeExpense { expense_id: 42 }).await;

run.assert_waiting_for(token);

run.resume(token, Vote { approver_id: 1, approve: true })
    .await
    .assert_waiting_for(token);

run.resume(token, Vote { approver_id: 2, approve: true })
    .await
    .assert_completed_with(Outcome::Approved);
```

Чтобы проверить [раннее возобновление](#early-resumes), когда данные приходят до того, как run доходит до `wait_for`, закрепите token при старте тестового run:

```rust
let run = app
    .workflow(ChargeOrder { order_id: 42 })
    .claim("orders.42.charged")
    .await;
```

Чтобы проверить ветвь `.timeout(..)` при ожидании, переведите часы вперёд, чтобы тайм-аут истёк, и вызовите `run.advance()` без возобновления:

```rust
let run = app.workflow(ApproveExpense { expense_id: 42 }).await;

app.travel(4.days());
run.advance().await.assert_completed();
```
