# Даты и время

- [Введение](#introduction)
- [Текущее время](#the-current-time)
    - [Часовые пояса](#timezones)
- [Форматирование дат](#formatting-dates)
    - [Даты в представлениях](#dates-in-views)
- [Арифметика дат](#date-arithmetic)
    - [Сравнение дат](#comparing-dates)
    - [Время между датами](#the-time-between-dates)
- [Длительность](#lengths-of-time)
- [Разбор дат](#parsing-dates)
- [Хранение дат](#storing-and-serializing-dates)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Веб-приложения постоянно работают с датами и метками времени. Например, они показывают, когда вышел пост, и определяют, когда истекает срок действия приглашений и заканчиваются пробные периоды. Laravel реэкспортирует библиотеку для работы с датами и временем [Jiff](https://docs.rs/jiff) под именем `laravel::time`, поэтому отдельную зависимость добавлять не нужно. Jiff преобразует даты из одного часового пояса в другой, учитывает переходы на летнее и зимнее время и выполняет вычисления по календарю: если к 31 января прибавить месяц, получится последний день февраля.

В большинстве случаев в коде приложения достаточно трёх типов:

| Тип | Для чего нужен |
| --- | --- |
| `ZonedDateTime` | Момент времени с часовым поясом. Подходит для форматирования и вычислений по календарю (`laravel::now()` возвращает значение этого типа). |
| `Timestamp` | Момент времени, который не зависит от часового пояса. Удобен для хранения в базе данных и сравнения. |
| `civil::Date` | Календарная дата без времени суток, например дата рождения. |

Trait `Dates` из `laravel::time` добавляет всем трём типам удобные helper (`is_past`, `plus`, `minus`, `diff_in_days`, `format`) и входит в [прелюдию](prelude.md).

<a name="the-current-time"></a>
## Текущее время

`laravel::now()` возвращает текущее время в UTC как `ZonedDateTime`. Эту функцию можно вызвать в любом месте приложения, в том числе в обработчике или в job:

```rust
let now = laravel::now();

now.year();          // 2026
now.date();          // 2026-10-05
now.weekday();       // Monday
```

Чтобы в [тестах](#testing) можно было переводить часы, всегда получайте текущее время через `laravel::now()`. Вызовы `ZonedDateTime::now()` из Jiff и `SystemTime::now()` из стандартной библиотеки для этого не подходят. Если нужна сегодняшняя дата без времени суток, вызовите `laravel::time::today()`: функция возвращает `civil::Date` по UTC.

<a name="timezones"></a>
### Часовые пояса

В Laravel нет настройки часового пояса для всего приложения. Часы приложения, перевод времени в тестах и [задачи по расписанию](scheduling.md#timezones) используют UTC. Выполняйте вычисления и храните даты в UTC, а для показа местного времени пользователя преобразуйте их с помощью `in_tz`:

```rust
let chicago = laravel::now().in_tz("America/Chicago")?;
```

В Jiff встроена база часовых поясов IANA, поэтому имена вроде `America/Chicago` работают и на серверах, где эта база не установлена.

<a name="formatting-dates"></a>
## Форматирование дат

Чтобы отобразить дату, вызовите `format` и задайте формат с помощью директив `%` из `strftime`:

```rust
use laravel::time::Dates;

let now = laravel::now();

now.format("%B %-d, %Y");        // October 5, 2026
now.format("%b %-d, %H:%M");     // Oct 5, 14:30
now.format("%A, %-I:%M %p");     // Monday, 2:30 PM
now.format("%Y-%m-%d");          // 2026-10-05
```

В документации Jiff перечислены [все директивы](https://docs.rs/jiff/latest/jiff/fmt/strtime/). При неверном формате `format` вызывает панику, поэтому проверяйте свои форматы тестом. `Timestamp` форматируется в UTC. Чтобы показать местное время пользователя, сначала преобразуйте метку времени с помощью `in_tz`.

<a name="dates-in-views"></a>
### Даты в представлениях

В [шаблонах](templates.md) фильтр `date` форматирует дату с помощью тех же директив. Фильтр `for_humans` выводит время относительно текущего момента в том же виде, что и [`for_humans`](#the-time-between-dates) в Rust. Если не указать формат, `date` выводит даты в виде `October 5, 2026`. Даты отображаются в UTC, если не передать параметр `tz`:

```html
<time datetime="{{ post.created_at }}">{{ post.created_at|date }}</time>   {# October 5, 2026 #}
{{ post.created_at|date("%b %-d, %H:%M") }}                               {# Oct 5, 14:30 #}
{{ post.created_at|date(tz="America/Chicago") }}                          {# October 5, 2026 #}
{{ post.created_at|for_humans }}                                           {# 3 minutes ago #}
```

<a name="date-arithmetic"></a>
## Арифметика дат

Чтобы узнать, какая дата будет через неделю или какая была три дня назад, передайте нужный промежуток времени в `plus` или `minus`. Оба метода возвращают новую дату, оставляя исходную без изменений. Trait `ToSpan`, который тоже входит в прелюдию, позволяет задавать промежутки времени целыми числами в любой единице измерения:

```rust
use laravel::time::{Dates, ToSpan};

let now = laravel::now();

now.plus(1.week());
now.minus(3.days());
now.plus(2.hours().minutes(30));
now.plus(1.month());   // A month after January 31 is February 28
```

Дни, недели и месяцы отсчитываются по календарю в часовом поясе даты. Поэтому, если при прибавлении дня происходит переход на летнее или зимнее время, время суток остаётся прежним. Если промежуток времени задаёт пользователь, прибавляйте и вычитайте его методами Jiff `checked_add` и `checked_sub`. Если получившаяся дата окажется за пределами диапазона от −9999 до 9999 года, эти методы вернут ошибку вместо паники.

Чтобы сдвинуть дату к началу или концу периода (например, для подсчёта заказов, оформленных сегодня), воспользуйтесь следующими методами Jiff. Каждый из них возвращает `Result`:

```rust
use laravel::time::Unit;

now.start_of_day()?;
now.end_of_day()?;
now.first_of_month()?;
now.last_of_month()?;
now.round(Unit::Minute)?;
```

<a name="comparing-dates"></a>
### Сравнение дат

Чтобы проверить, прошла ли дата, используйте `is_past`. Чтобы узнать, относится ли она к будущему, используйте `is_future`. Оба метода сравнивают дату с `laravel::now()`. Этот обработчик перенаправляет пользователей на страницу оплаты, как только истекает их 30-дневный пробный период:

```rust
use laravel::prelude::*;

pub async fn show(user: Authenticated<User>) -> laravel::Result<Response> {
    if user.created_at.plus(30.days()).is_past() {
        return Ok(Redirect::to("/billing").into_response());
    }

    Ok(view("dashboard", data! { name => &user.name }).into_response())
}
```

Есть и другие методы проверки: `is_today`, `is_tomorrow`, `is_yesterday`, `is_weekend` и `is_weekday`. Для `ZonedDateTime` они используют его часовой пояс, а для `Timestamp` — UTC. Сразу после полуночи по UTC в Чикаго ещё вчерашний день, поэтому перед такой проверкой приведите дату к часовому поясу пользователя:

```rust
user.created_at.in_tz("America/Chicago")?.is_today();
```

Чтобы сравнить две даты, используйте стандартные операторы вроде `<` и `==` или методы `is_same_day` и `is_between` (`is_between` включает обе границы диапазона):

```rust
let starts_at = laravel::now();
let ends_at = starts_at.plus(7.days());

if invoice.paid_at < invoice.due_at {
    // Paid before the due date...
}

if event.starts_at.is_same_day(&event.ends_at) {
    // Single-day event...
}

if laravel::now().is_between(&starts_at, &ends_at) {
    // Promotion is currently active...
}
```

<a name="the-time-between-dates"></a>
### Время между датами

Чтобы показать, сколько дней осталось до конца пробного периода, посчитайте полные дни с помощью `diff_in_days`. Методы `diff_in_hours`, `diff_in_minutes` и `diff_in_seconds` считают разницу в других единицах. Если дата, переданная в метод, раньше исходной, результат отрицательный:

```rust
let trial_ends_at = user.created_at.plus(30.days());

let days_left = laravel::now().timestamp().diff_in_days(&trial_ends_at);
```

Чтобы выразить промежуток времени в нескольких единицах (например, 2 часа 30 минут), используйте методы Jiff `until` и `since`. Чтобы задать самую крупную единицу измерения, передайте кортеж `(Unit, &date)`:

```rust
use laravel::time::Unit;

let elapsed = finished_at.since(&started_at)?;

elapsed.get_hours();    // 2
elapsed.get_minutes();  // 30

let remaining = laravel::now().until((Unit::Day, &deadline))?;

remaining.get_days();   // 4
remaining.get_hours();  // 6
```

`for_humans` возвращает строку, по которой легко понять, сколько времени прошло с указанной даты или сколько осталось до неё:

```rust
user.created_at.for_humans();                   // 3 minutes ago
user.created_at.plus(30.days()).for_humans();   // in 4 weeks
laravel::time::today().for_humans();            // today
```

В таблице или ленте активности используйте `compact_for_humans`. Он сокращает обозначение единицы измерения, но сохраняет слова `ago` или `in`:

```rust
user.created_at.compact_for_humans();   // 3m ago
```

<a name="lengths-of-time"></a>
## Длительность

Если API Laravel принимает длительность, например время жизни записи в cache или задержку для job, передавайте промежуток времени вроде `10.minutes()`. В этом примере количество пользователей сохраняется в cache на десять минут:

```rust
use laravel::cache;
use laravel::time::ToSpan;

let count = User::query().count().await?;

cache::put("users:count", count, 10.minutes()).await?;
```

Для отложенного job можно также указать дату и время, с которых он будет доступен для выполнения, а для временного URL — дату и время окончания срока действия. В обоих случаях можно передать, например, `laravel::now().end_of_day()?`.

Laravel хранит и выдаёт заданные в конфигурации значения длительности (например, время жизни сессии) в виде `ExactDuration`. Такое значение можно напрямую сравнить с промежутком времени (`lifetime > 1.hour()`). При разыменовании получается `std::time::Duration`, который можно передать в API стандартной или сторонней библиотеки. Чтобы задать длительность в [конфигурации](configuration.md), вызовите `.into()` у промежутка времени в `src/app.rs`:

```rust
Application::configure()
    .with_config(|config, _| {
        config.session.lifetime = 2.hours().into();
    })
```

<a name="parsing-dates"></a>
## Разбор дат

Если даты приходят из формы, API или файла в виде строк, вызовите `parse` и укажите нужный тип:

```rust
use laravel::time::{Timestamp, ZonedDateTime, civil};

let timestamp: Timestamp = "2026-10-05T19:30:00Z".parse()?;
let zoned: ZonedDateTime = "2026-10-05T14:30:00-05:00[America/Chicago]".parse()?;
let date: civil::Date = "2026-10-05".parse()?;
```

Чтобы собрать дату из отдельных компонентов, например получить дату и время встречи, назначенной на 14:30 по времени Чикаго, начните с `civil::date`:

```rust
let meeting = civil::date(2026, 10, 5).at(14, 30, 0, 0).in_tz("America/Chicago")?;
```

[Входные данные](requests.md#retrieving-input) запроса десериализуются напрямую в эти типы. При [валидации формы](validation.md#calendar-dates) проверяется, что значение поля типа `civil::Date` — календарная дата, а значение поля типа `Timestamp` — [метка времени со смещением относительно UTC](validation.md#date-times). Если нужен свой формат, примените [`date_format`](validation.md#date-formats) к полю типа `String` и разберите строку с помощью `civil::Date::strptime("%d/%m/%Y", &input)?`.

<a name="storing-and-serializing-dates"></a>
## Хранение дат

Храните моменты времени, такие как `created_at` у поста, в виде `Timestamp`. Для вывода даты в местном часовом поясе пользователя преобразуйте значение в `ZonedDateTime`. Тип `Timestamp` соответствует столбцам, созданным методами [`timestamps()`](schema.md#column-types) и `soft_deletes()`, а тип `civil::Date` — столбцам `date`:

```rust
use laravel::db;
use laravel::time::{Timestamp, civil::Date};

#[derive(db::FromRow)]
pub struct Post {
    pub title: String,
    pub published_on: Option<Date>,
    pub created_at: Timestamp,
}

let recent: Vec<Post> = db::table("posts")
    .filter(db::col("created_at").gt(laravel::now().minus(7.days()).timestamp()))
    .get()
    .await?;
```

По умолчанию Laravel хранит метки времени с точностью до микросекунд (6 знаков после десятичного разделителя) и перед записью в базу данных усекает исходящие значения до этой точности. Эту точность можно настроить через `DB_TIME_PRECISION`. Подробнее в разделе [о точности меток времени](database.md#time-precision) руководства по работе с базами данных.

Типы Jiff поддерживают Serde. `Timestamp` сериализуется в строку в формате RFC 3339 (`"2026-10-05T19:30:00Z"`). Поэтому после передачи через JSON или через props [Inertia](inertia.md) можно восстановить исходное значение. О том, как разные СУБД хранят даты и метки времени, читайте в разделе [«Даты и метки времени»](database.md#dates-and-timestamps) руководства по работе с базами данных.

<a name="testing"></a>
## Тестирование

Если код зависит от времени, как в примере с пробным периодом в разделе [«Сравнение дат»](#comparing-dates), переведите часы приложения вперёд с помощью `travel`, чтобы проверить результат без ожидания:

```rust
use app::models::User;
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_dashboard_redirects_to_billing_after_the_trial(
    app: Application,
) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor Otwell",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    app.travel(31.days());

    app.get("/dashboard").acting_as(&user).await.assert_redirect_to("/billing");

    Ok(())
}
```

Другие helper для работы с часами и подробности о том, как заморозить время между вызовами, приведены в разделе [о переводе времени](testing.md#time-travel) руководства по тестированию.
