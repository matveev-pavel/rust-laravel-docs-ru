# Планирование задач

- [Введение](#introduction)
- [Как задать расписание](#defining-schedules)
    - [Планирование команд и программ](#scheduling-commands-and-programs)
    - [Планирование job в queue](#scheduling-queued-jobs)
- [Запуск планировщика](#running-the-scheduler)
    - [Локальный запуск планировщика](#running-the-scheduler-locally)
    - [Список задач](#listing-tasks)
- [Периодичность и ограничения](#frequencies-and-constraints)
    - [Дополнительные ограничения](#additional-constraints)
    - [Часовые пояса](#timezones)
- [Защита от одновременных запусков одной задачи](#preventing-overlap)
- [Выполнение задачи на одном сервере](#running-on-one-runner)
    - [Имена задач](#naming-tasks)
- [Порядок выполнения задач](#concurrent-tasks)
- [Задачи с интервалом меньше минуты](#sub-minute-tasks)
    - [Прерывание задач с интервалом меньше минуты](#interrupting-sub-minute-tasks)
- [Вывод задач](#output-and-hooks)
- [Hook для задач](#task-hooks)
- [События](#lifecycle-events)
- [Планирование задач в пакетах](#scheduling-from-packages)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Во многих приложениях есть повторяющиеся задачи, которые запускаются по расписанию, а не в ответ на HTTP-запрос, например еженедельная рассылка дайджеста или ночное удаление устаревших записей. Возможно, раньше вы создавали на сервере отдельную запись cron для каждой задачи. Тогда расписание хранилось вне системы контроля версий, а для каждого изменения приходилось подключаться к серверу по SSH.

Планировщик Laravel позволяет описать всё расписание цепочками вызовов прямо в коде приложения, рядом с командами, которые он запускает. Расписание хранится в системе контроля версий и при deploy попадает на сервер вместе с приложением. На сервере нужна только одна запись cron, которая вызывает `schedule:run` каждую минуту.

<a name="defining-schedules"></a>
## Как задать расписание

В новых приложениях расписание задают в `src/console/mod.rs` с помощью атрибута `#[schedule::tasks]`, который Laravel обнаруживает автоматически. Например, по этому расписанию каждый день в полночь вызывается асинхронная функция для очистки таблицы:

```rust
use laravel::db;
use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.call(prune_recent_users).daily();
}

async fn prune_recent_users() -> laravel::Result<()> {
    db::table("recent_users").delete().await?;

    Ok(())
}
```

Запланированные callback могут быть асинхронными функциями или замыканиями, которые возвращают `()` или `laravel::Result<()>`. Они также могут принимать внедрённые сервисы через `Inject<T>` и [секции конфигурации](configuration.md#your-own-config-sections) через `Section<T>`. Laravel заново получает сервисы и секции для каждого запуска в новом [контексте приложения](context.md):

```rust
use laravel::config::Section;
use laravel::container::Inject;
use laravel::schedule::{self, Schedule};

use crate::config::billing::Billing;
use crate::services::BillingService;

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.call(sync_invoices).hourly();
}

async fn sync_invoices(
    billing: Inject<BillingService>,
    config: Section<Billing>,
) -> laravel::Result<()> {
    billing.sync_due_invoices(&config.account_id).await?;

    Ok(())
}
```

Если само расписание зависит от конфигурации, функция `schedule` может принимать `&Config` вторым параметром:

```rust
use laravel::config::Config;
use laravel::schedule::{self, Schedule};

use crate::config::billing::Billing;

#[schedule::tasks]
fn schedule(schedule: &mut Schedule, config: &Config) {
    let billing = config.section::<Billing>();

    if billing.sync_enabled {
        schedule.call(sync_invoices).daily_at(&billing.sync_at);
    }
}
```

<a name="scheduling-commands-and-programs"></a>
### Планирование команд и программ

Помимо callback, по расписанию можно запускать [консольные команды](console.md#writing-commands) и внешние программы. Метод `command` запускает одну из команд приложения в новом процессе. Запишите командную строку так же, как в терминале. Планировщик разделяет строку на аргументы по правилам кавычек командной оболочки, но саму оболочку не запускает. Поэтому переменные вроде `$HOME` и подстановочные знаки вроде `*` передаются как есть:

```rust
schedule.command("emails:send Taylor --force").daily_at("08:00");
```

Если значение аргумента определяется во время выполнения, например берётся из конфигурации, добавьте его через `args`. Тогда пробелы, кавычки и `$` не нужно экранировать. Для запуска внешних программ по расписанию используйте `exec`. Аргументы также можно передать через `args`:

```rust
use laravel::config::Config;
use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule, config: &Config) {
    schedule.command("backup:run --disk").args([&config.filesystems.default]).daily();

    schedule.exec("node").args(["scripts/report.js"]).hourly();
}
```

Чтобы выполнить через оболочку команду с конвейерами или перенаправлениями, используйте `shell`:

```rust
schedule.shell("node scripts/report.js | gzip > storage/report.gz").daily();
```

Передавайте в `shell` только строки команд из доверенных источников. Никогда не передавайте туда пользовательский ввод. Рабочим каталогом всех процессов, запущенных по расписанию, служит корневой каталог приложения.

<a name="scheduling-queued-jobs"></a>
### Планирование job в queue

Планировщик выполняет callback внутри процесса `schedule:run`, поэтому deploy или сбой могут прервать длительную работу. Для задач, которые занимают больше нескольких секунд, запланируйте [job в queue](queues.md) с помощью `job`. Queue worker обработает его в фоновом режиме:

```rust
use laravel::schedule::{self, Schedule, Weekday};

use crate::jobs::SendWeeklyDigest;

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule
        .job(SendWeeklyDigest)
        .weekly_on(Weekday::Monday, "08:00");
}
```

Используйте `on_queue` и `on_connection`, чтобы переопределить queue или соединение queue, которые используются для этого job по умолчанию:

```rust
schedule
    .job(SendWeeklyDigest)
    .on_connection("redis")
    .on_queue("emails")
    .weekly_on(Weekday::Monday, "08:00");
```

<a name="running-the-scheduler"></a>
## Запуск планировщика

Команда `schedule:run` проверяет расписание и запускает все задачи, назначенные на текущую минуту. Добавьте на сервере одну запись cron, которая каждую минуту запускает скомпилированный исполняемый файл:

```cron
* * * * * cd /path/to/your-app && ./your-app schedule:run >> /dev/null 2>&1
```

Планировщик выполняет задачи, назначенные на текущую минуту, параллельно. Команда `schedule:run` дожидается завершения всех таких задач и выходит. Если задача завершается ошибкой, Laravel сообщает об ошибке вашему [обработчику ошибок](errors.md#reporting-errors) и продолжает выполнять оставшиеся задачи. После простоя планировщик не запускает задачи за пропущенные минуты.

> [!NOTE]
> При deploy в [Laravel Cloud](https://laravel.com/cloud) платформа может автоматически управлять планировщиком приложения и запускать его. Добавлять запись cron вручную не нужно.

<a name="running-the-scheduler-locally"></a>
### Локальный запуск планировщика

При локальной разработке настраивать cron не нужно. Запустите `schedule:work`. Эта команда будет вызывать `schedule:run` в начале каждой минуты, пока вы её не остановите:

```shell
laravel schedule:work
```

<a name="listing-tasks"></a>
### Список задач

Запустите `schedule:list`, чтобы увидеть все запланированные задачи, их выражения cron и время следующего запуска в UTC. Опция `-v` добавляет полные командные строки, а `--json` выводит данные в машиночитаемом формате:

```shell
laravel schedule:list
```

<a name="frequencies-and-constraints"></a>
## Периодичность и ограничения

По умолчанию запланированные задачи выполняются каждую минуту. Время запуска всегда рассчитывается в UTC. Чтобы задать периодичность, используйте один из этих методов:

| Метод | Расписание |
| --- | --- |
| `cron("*/5 8-17 * * MON-FRI")` | По произвольному выражению cron из пяти полей |
| `every_second()`, `every_five_seconds()`, `every_thirty_seconds()` и другие | Несколько раз в минуту, как описано в разделе [«Задачи с интервалом меньше минуты»](#sub-minute-tasks) |
| `every_minute()` | Каждую минуту |
| `every_two_minutes()`, `every_five_minutes()`, `every_fifteen_minutes()` и другие | Каждые несколько минут |
| `hourly()`, `hourly_at(17)` | Каждый час, в начале часа или на указанной минуте |
| `every_two_hours()`, `every_six_hours()` и другие | Каждые несколько часов, считая от полуночи |
| `daily()`, `daily_at("13:00")` | Каждый день в полночь или в указанное время |
| `twice_daily(1, 13)`, `twice_daily_at(1, 13, 15)` | Дважды в день в указанные часы, в начале каждого часа или на указанной минуте |
| `weekly()`, `weekly_on(Weekday::Monday, "08:00")` | В воскресенье в полночь или в заданное время указанного дня недели |
| `monthly()`, `monthly_on(4, "15:00")` | В полночь первого дня месяца или в заданное время указанного дня месяца |
| `days_of_month([1, 10, 20])` | В указанные дни месяца в полночь |
| `twice_monthly(1, 16, "13:00")` | Дважды в месяц в заданные дни и время |
| `last_day_of_month("15:00")` | В последний день месяца в указанное время |
| `quarterly()`, `quarterly_on(4, "14:00")` | В январе, апреле, июле и октябре, в первый день месяца в полночь или в заданные день и время |
| `yearly()`, `yearly_on(6, 1, "17:00")` | 1 января в полночь или в указанные месяц, день и время |

Чтобы ограничить расписание определёнными днями недели, используйте `weekdays`, `weekends` или методы от `mondays` до `sundays`. Метод `days([Weekday::Sunday, Weekday::Wednesday])` выбирает конкретные дни недели, а `at("13:00")` задаёт время суток. Эта задача запускается каждый понедельник в 13:00:

```rust
schedule.command("reports:generate").weekly().mondays().at("13:00");
```

<a name="additional-constraints"></a>
### Дополнительные ограничения

Используйте `between`, чтобы запускать задачу только в заданном интервале времени, или `unless_between`, чтобы пропускать её в этом интервале. Обе границы входят в интервал. Интервал может пересекать полночь, например с `23:00` до `04:00`:

```rust
schedule.command("emails:send").hourly().between("08:00", "17:00");
```

Используйте `environments`, чтобы запускать задачу только в тех [окружениях](configuration.md#determining-the-current-environment), где значение `APP_ENV` совпадает с одним из указанных:

```rust
schedule.command("emails:send")
    .daily()
    .environments(["staging", "production"]);
```

Используйте `when`, чтобы запустить задачу, только если асинхронный предикат возвращает `true`, или `skip`, чтобы пропустить задачу, если предикат возвращает `true`. Предикаты возвращают `bool` или `laravel::Result<bool>` и могут принимать сервисы через `Inject<T>` и секции конфигурации через `Section<T>`. Если задано несколько предикатов `when`, каждый из них должен вернуть `true`:

```rust
schedule
    .command("emails:send")
    .daily()
    .skip(async || {
        let today = laravel::now();

        today.month() == 12 && today.day() == 25
    });
```

<a name="timezones"></a>
### Часовые пояса

Планировщик рассчитывает время в UTC. Если задача должна выполняться по местному времени с учётом переходов на летнее и зимнее время, например отправлять отчёт в 8:00 по времени Чикаго круглый год, укажите в расписании оба возможных часа по UTC и проверьте час по местному времени в предикате `when`:

```rust
schedule
    .command("reports:send")
    .twice_daily(13, 14)
    .when(async || -> laravel::Result<bool> {
        Ok(laravel::now().in_tz("America/Chicago")?.hour() == 8)
    });
```

<a name="preventing-overlap"></a>
## Защита от одновременных запусков одной задачи

По умолчанию задача запускается по расписанию, даже если предыдущий запуск ещё не завершился. Чтобы пропустить новый запуск, пока не завершился предыдущий, добавьте вызов `without_overlapping`:

```rust
schedule.command("emails:send").every_minute().without_overlapping();
```

Метод `without_overlapping` особенно полезен, если длительность задачи трудно предсказать. Он захватывает блокировку в хранилище [cache](cache.md) на время выполнения задачи. Каждый вызов `schedule:run` выполняется в отдельном процессе, поэтому настройте общее хранилище cache, например `database` или `redis`. Хранилище по умолчанию, `memory`, доступно только внутри одного процесса, поэтому через него нельзя согласовать запуски.

Если ваше хранилище cache по умолчанию не общее, вызовите `use_cache`, чтобы выбрать общее хранилище для всех запланированных задач. Для хранилища `database` нужна [таблица блокировок](cache.md#the-database-store):

```rust
#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.use_cache("database");

    schedule.command("emails:send").every_minute().without_overlapping();
}
```

Блокировки от одновременных запусков автоматически истекают через 24 часа, поэтому сбой процесса не заблокирует задачу навсегда. Чтобы сократить срок действия блокировки, вызовите `without_overlapping_for` и передайте длительность, которая превышает ожидаемое максимальное время выполнения задачи:

```rust
use laravel::time::ToSpan;

schedule
    .call(prune_recent_users)
    .name("prune-recent-users")
    .every_minute()
    .without_overlapping_for(10.minutes());
```

Для callback, которые используют `without_overlapping`, нужно задать `name`, чтобы планировщик мог сформировать стабильный ключ блокировки.

Если после сбоя осталась блокировка от одновременных запусков, вызовите `schedule:clear-cache`, чтобы снять все такие блокировки. Используйте эту команду только для восстановления после сбоя, потому что она снимает блокировки и у задач, которые ещё выполняются:

```shell
laravel schedule:clear-cache
```

<a name="running-on-one-runner"></a>
## Выполнение задачи на одном сервере

Если приложение запускает `schedule:run` на нескольких серверах, без координации каждый из них выполнит все задачи, время которых наступило. Например, если планировщик работает на трёх серверах, каждый из них сформирует пятничный вечерний отчёт. Добавьте вызов `on_one_runner`, чтобы в заданную минуту задачу выполнял только один сервер:

```rust
schedule.command("reports:generate")
    .fridays()
    .at("17:00")
    .on_one_runner();
```

Сервер, который первым дойдёт до задачи, захватывает блокировку в cache на эту минуту, и остальные серверы пропускают задачу. Все серверы должны использовать одно и то же хранилище cache, как описано в разделе [«Защита от одновременных запусков одной задачи»](#preventing-overlap).

Метод `on_one_runner` устраняет дублирование запусков между серверами только в пределах одной минуты. Если задача может выполняться дольше минуты, используйте его вместе с `without_overlapping`.

<a name="naming-tasks"></a>
### Имена задач

Серверы различают задачи по имени, расписанию и команде. Для callback с `on_one_runner` нужно явно задать `name`, потому что имена типов функций Rust могут различаться в разных сборках. Если вы добавляете в расписание один и тот же callback несколько раз с разными аргументами, при каждой регистрации задавайте уникальное имя:

```rust
for account in [42, 84] {
    schedule
        .call(move || async move { tracing::info!(account, "Checking account") })
        .name(format!("check-account-{account}"))
        .hourly()
        .on_one_runner();
}
```

<a name="concurrent-tasks"></a>
## Порядок выполнения задач

Планировщик запускает задачи, назначенные на текущую минуту, в порядке их объявления. Они выполняются параллельно, поэтому могут завершиться в любом порядке. Если последующие задачи должны дождаться завершения предыдущей, пометьте эту предыдущую задачу как `blocking`:

```rust
schedule.command("reports:generate").hourly();
schedule.command("accounts:reconcile").hourly().blocking();
schedule.command("statements:send").hourly();
```

Здесь `statements:send` дожидается завершения `accounts:reconcile`, а `accounts:reconcile` выполняется параллельно с `reports:generate`. Если несколько шагов всегда должны выполняться строго по порядку, объедините их в одном callback или команде.

<a name="sub-minute-tasks"></a>
## Задачи с интервалом меньше минуты

Cron вызывает `schedule:run` раз в минуту, но задачи можно запланировать с интервалом вплоть до одной секунды:

```rust
schedule.command("orders:sync").every_second();
```

Когда подходит время запуска задачи с интервалом меньше минуты, `schedule:run` продолжает работать до конца минуты и запускает задачу повторно по расписанию. Дополнительные ограничения по-прежнему проверяются для минуты в целом, поэтому `every_ten_seconds().weekdays()` запускает задачу только по будням. Если к началу следующего интервала предыдущий запуск ещё не завершился, планировщик пропускает этот тик. Чтобы такие задачи выполнялись быстро, для трудоёмкой работы [отправляйте job в queue](#scheduling-queued-jobs), а при запуске на нескольких серверах используйте [`on_one_runner`](#running-on-one-runner).

Для периодической работы, которую нужно выполнять в каждом серверном процессе или queue worker, например для сброса буферов из памяти, используйте [тик](tasks.md#ticks). Тики выполняются внутри `serve` и `queue:work` и не требуют cron.

<a name="interrupting-sub-minute-tasks"></a>
### Прерывание задач с интервалом меньше минуты

Если на текущую минуту назначена задача с интервалом меньше минуты, `schedule:run` продолжает работать до конца этой минуты. Если команда запустилась до deploy, она до конца минуты продолжит повторно запускать задачи из предыдущей сборки. Чтобы остановить её раньше, добавьте в скрипт для deploy команду `schedule:interrupt` после установки новой сборки:

```shell
./your-app schedule:interrupt
```

Каждый выполняющийся процесс `schedule:run` на каждом сервере обнаружит сигнал в течение секунды. Он больше не будет повторно запускать задачи, дождётся завершения уже запущенных и выйдет. В следующую минуту `schedule:run` будет работать на новой сборке. Сигнал передаётся через то же хранилище cache, что и [блокировки от одновременных запусков](#preventing-overlap). Поэтому это хранилище должно быть общим для всех процессов. Подойдут `database` или `redis`. Хранилище `memory` для этого не подходит.

<a name="output-and-hooks"></a>
## Вывод задач

По умолчанию планировщик отбрасывает консольный вывод запланированных команд и внешних процессов. Чтобы сохранить вывод в файл, используйте `send_output_to` для перезаписи или `append_output_to` для записи в конец файла. Убедитесь заранее, что целевой каталог существует:

```rust
schedule
    .command("emails:send")
    .daily()
    .send_output_to("storage/logs/emails.log");

schedule
    .command("emails:send")
    .daily()
    .append_output_to("storage/logs/emails.log");
```

Записи в log и сообщения об ошибках от запланированных команд приложения автоматически поступают в настроенные [каналы log](logging.md#channels), даже без `send_output_to`. У запланированных замыканий нет вывода процесса, который можно перехватить, поэтому внутри них также [пишите в log](logging.md).

<a name="task-hooks"></a>
## Hook для задач

Используйте `before`, `after`, `on_success` и `on_failure`, чтобы выполнять код до запуска запланированной задачи или после её завершения. Сбоем считается возврат ошибки, паника или завершение задачи с ненулевым кодом состояния. Если hook `before` завершается ошибкой, сама задача не запускается. Те hook, которые срабатывают после выполнения задачи, получают `Event<TaskResult>` с полями `error`, `exit_code`, `duration` и `output`:

```rust
use laravel::event::Event;
use laravel::schedule::TaskResult;

schedule
    .command("emails:send")
    .daily()
    .before(async || tracing::info!("Sending emails"))
    .on_success(async |result: Event<TaskResult>| {
        tracing::info!(duration = %result.duration, "Sent emails");
    })
    .on_failure(async |result: Event<TaskResult>| {
        tracing::error!(error = ?result.error, "Couldn't send emails");
    });
```

Если вывод задачи сохраняется через `send_output_to` или `append_output_to`, поле `result.output` содержит `TaskOutput`. Методы `text()` и `bytes()` читают файл в память. С помощью `stream()` можно передать файл в [файловое хранилище](filesystem.md) по частям, не загружая его целиком в буфер, а с помощью `path()` можно напрямую передать путь к файлу при [добавлении вложения к письму](mail.md#attachments):

```rust
use laravel::event::Event;
use laravel::schedule::TaskResult;
use laravel::storage;

schedule
    .command("reports:generate")
    .daily()
    .send_output_to("storage/logs/report.log")
    .on_success(async |result: Event<TaskResult>| -> laravel::Result<()> {
        if let Some(output) = &result.output {
            let stream = output.stream().await?;

            storage::disk("s3")?.write_stream("logs/report.log", stream).await?;
        }

        Ok(())
    });
```

В hook `after` вызовите `result.succeeded()`, чтобы проверить, завершилась ли задача без ошибок. Как и запланированные callback, любой hook может принимать сервисы через `Inject<T>` и секции конфигурации через `Section<T>`.

<a name="lifecycle-events"></a>
## События

На разных этапах жизненного цикла каждой задачи планировщик отправляет [события](events.md) из `laravel::schedule::events`. Если слушать событие `ScheduledTaskFailed`, можно настроить оповещения о сбоях всех запланированных задач в одном месте:

| Событие | Когда отправляется |
| --- | --- |
| `ScheduledTaskStarting` | Задача запускается. |
| `ScheduledTaskFinished` | Задача и все её hook завершаются независимо от результата. |
| `ScheduledTaskSkipped` | Планировщик пропускает задачу, назначенную на текущую минуту, из-за предиката `when` или `skip`, блокировки другого сервера или блокировки от одновременных запусков. |
| `ScheduledTaskFailed` | При выполнении задачи, проверке предиката, захвате блокировки или выполнении hook произошёл сбой. |

Определите [listener](events.md#defining-listeners) в `src/listeners/`, чтобы отслеживать выполнение задач или получать оповещения о сбоях:

```rust
use laravel::event::{Event, listener};
use laravel::schedule::events::ScheduledTaskFailed;

#[listener]
pub async fn log_failed_task(event: Event<ScheduledTaskFailed>) {
    tracing::error!(
        task = %event.result.task.name,
        error = ?event.result.error,
        "Scheduled task failed",
    );
}
```

<a name="scheduling-from-packages"></a>
## Планирование задач в пакетах

Пакеты могут добавлять собственные задачи в расписание через свой [service provider](packages.md#service-providers), в его методе `register`. Так можно запланировать, например, ночную очистку или подготовку утреннего отчёта:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

impl ServiceProvider for ReportsProvider {
    fn register(&self, app: &mut Registrar) {
        app.commands().add::<GenerateReport>();

        app.schedule().command("reports:generate").daily_at("06:00");
    }
}
```

Здесь `ReportsProvider` — service provider пакета, а `GenerateReport` — его [структура команды](console.md#command-structs).

<a name="testing"></a>
## Тестирование

Планировщик только определяет, когда запускать задачи, поэтому в тестах его запускать не нужно. Каждая задача представляет собой команду, job или асинхронную функцию. Всё это можно тестировать напрямую. Пишите для каждой задачи такой же тест, какой написали бы, если бы она не запускалась по расписанию.

Замыкание, объявленное прямо в `schedule`, нельзя вызвать из теста. Вынесите код, который передаёте в `call`, в именованную функцию, объявленную как `pub async fn`, и укажите её имя в расписании. Например, сделайте `prune_recent_users` из раздела [«Как задать расписание»](#defining-schedules) публичной с помощью `pub` в `src/console/mod.rs` и добавьте объявление `pub mod console;` в `src/lib.rs`, чтобы функцию можно было импортировать в интеграционных тестах:

```rust
// src/console/mod.rs
use laravel::db;
use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.call(prune_recent_users).daily();
}

pub async fn prune_recent_users() -> laravel::Result<()> {
    db::table("recent_users").delete().await?;

    Ok(())
}
```

Затем вызовите функцию напрямую в тесте с атрибутом `#[laravel::test]`. Тест выполнится в контексте тестового приложения и его базы данных:

```rust
// tests/scheduling.rs
use laravel::db;
use laravel::testing::prelude::*;

#[laravel::test]
async fn pruning_recent_users_empties_the_table(app: Application) -> laravel::Result<()> {
    db::table("recent_users")
        .insert(db::values! { name: "Taylor" })
        .await?;

    app::console::prune_recent_users().await?;

    app.assert_database_count("recent_users", 0).await;

    Ok(())
}
```

Чтобы протестировать запланированную команду, передайте её командную строку в `app.command`, как показано в разделе [о тестировании команд](console.md#testing-commands) руководства по консольным командам. Чтобы протестировать запланированный job, запустите одну попытку его выполнения через `app.job`, как показано в разделе [о тестировании job](queues.md#testing-a-job) руководства по queue:

```rust
app.command("emails:send Taylor --force").await.assert_successful();

app.job(SendWeeklyDigest).await.assert_succeeded();
```

Если поведение задачи зависит от даты, например задача формирует отчёт за предыдущий месяц, [переведите время на нужную дату](testing.md#time-travel) перед вызовом функции, команды или job. Чтобы проверить, когда запускаются задачи, выполните [`schedule:list`](#listing-tasks). Эта команда показывает время следующего запуска каждой задачи.
