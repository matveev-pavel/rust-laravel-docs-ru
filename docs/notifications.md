# Уведомления

- [Введение](#introduction)
- [Создание уведомлений](#writing-notifications)
    - [Письма](#mail-messages)
    - [SMS-сообщения](#sms-messages)
    - [Сообщения в Slack](#slack-messages)
- [Получатели уведомлений](#notifiables)
- [Отправка уведомлений](#sending-notifications)
    - [Постановка уведомлений в queue](#queueing-notifications)
- [Выбор каналов для каждого получателя](#choosing-channels)
- [Каналы из пакетов](#package-channels)
    - [Отправка через канал из пакета](#sending-through-a-package-channel)
    - [Создание канала](#writing-a-channel)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Когда клиент оплачивает счёт, можно отправить ему письмо и SMS и сообщить об оплате в Slack-канале его команды. Достаточно один раз описать событие в уведомлении. Оно сформирует сообщение для каждого канала, а Laravel доставит эти сообщения всем указанным пользователям или командам.

Laravel доставляет уведомления по электронной почте, через SMS и Slack, а также через [пользовательские каналы из пакетов](#package-channels), в том числе через Discord. Для писем и SMS действуют настройки и queue, описанные в руководствах по [почте](mail.md) и [SMS](sms.md). Поэтому сначала настройте каждый канал, которым собираетесь пользоваться.

Пишите уведомления коротко и по делу. Если нужно отдельное письмо со своим макетом и вложениями (например, квитанция об оплате заказа), отправьте [mailable](mail.md) напрямую.

<a name="writing-notifications"></a>
## Создание уведомлений

Уведомление состоит из структуры с данными, необходимыми для формирования сообщений, и блока `impl` с атрибутом `#[notification]`. Для каждого поддерживаемого канала определите свой метод `mail`, `sms` или `slack`. Обычно эти методы размещают в модуле вроде `src/notifications.rs`.

Допустим, в приложении есть [модель](models.md) `Invoice` и [mailable](#mail-messages) `InvoicePaidEmail`. Следующее уведомление сообщает пользователю, что его счёт оплачен.

```rust
use laravel::mail::Mailable;
use laravel::notification;

use crate::mail::InvoicePaidEmail;

pub struct InvoicePaid {
    pub invoice: Invoice,
}

#[notification]
impl InvoicePaid {
    fn mail(&self, user: &User) -> impl Mailable {
        InvoicePaidEmail { name: user.name.clone(), invoice_id: self.invoice.id }
    }

    fn sms(&self, _user: &User) -> String {
        format!("Invoice #{} is paid. Thanks!", self.invoice.id)
    }
}
```

Второй аргумент каждого метода — получатель сообщения. В этом примере его тип — `&User`. Все методы в одном блоке `impl` принимают получателя одного и того же типа. Чтобы отправлять уведомление ещё и командам, добавьте второй блок impl с атрибутом `#[notification]`, методы которого принимают `&Team`, как в [примере со Slack](#slack-messages).

Методы каналов синхронные, поэтому загрузите нужные связанные модели и другие данные до отправки уведомления. Laravel вызывает эти методы в обработчике или в job, который отправляет уведомление. Поэтому URL маршрутов, конфигурация и [значения контекста](context.md) доступны напрямую. Если метод канала может завершиться ошибкой (например, при генерации URL маршрута), возвращайте `laravel::Result`. Любая ошибка прервёт отправку, и ни одно сообщение не будет доставлено.

Уведомление владеет своими данными, как и [mailable](mail.md#writing-mailables), поэтому [fake](#testing) может сохранить его для тестов. Если значение понадобится и после отправки, клонируйте его при создании уведомления, как в `InvoicePaid { invoice: invoice.clone() }`.

<a name="mail-messages"></a>
### Письма

Метод `mail` возвращает письмо для одного получателя. Он может вернуть mailable с derive, mailable, который [сам формирует сообщение](mail.md#building-the-message-yourself), или `Message`. В этом примере `InvoicePaidEmail` — это mailable с derive. Он рендерит представление `resources/views/mail/invoice-paid-email.html` с данными из полей `name` и `invoice_id`.

```rust
use laravel::mail::Mailable;

#[derive(Mailable)]
#[mail(subject = "Invoice #{invoice_id} is paid")]
pub struct InvoicePaidEmail {
    pub name: String,
    pub invoice_id: i64,
}
```

Laravel автоматически подставляет адрес электронной почты получателя, поэтому в mailable можно оставить `to` незаданным. Подробнее о представлениях, темах писем и вложениях читайте в [руководстве по почте](mail.md#writing-mailables).

<a name="sms-messages"></a>
### SMS-сообщения

Метод `sms` возвращает текст в виде `String` или `&str`. Сообщение отправляется с номера `SMS_FROM`. Чтобы отправить его с другого номера, верните `sms::Message`, как в следующем примере.

```rust
use laravel::sms;

fn sms(&self, _user: &User) -> sms::Message {
    sms::Message::new(format!("Invoice #{} is paid.", self.invoice.id)).from("+15555550199")
}
```

<a name="slack-messages"></a>
### Сообщения в Slack

Метод `slack` возвращает [`slack::Message`](slack.md#writing-messages) с блоками вроде секций и кнопок. Сообщения в Slack обычно отправляют в канал команды, а не отдельному пользователю. В следующем примере у модели `Team` есть столбец `slack_channel_id`.

```rust
use laravel::notification;
use laravel::prelude::*;
use laravel::slack::{Button, Message, Section};

#[notification]
impl InvoicePaid {
    fn slack(&self, _team: &Team) -> laravel::Result<Message> {
        let url = route!(invoices::show, &self.invoice)?;
        let amount = format!("${:.2}", self.invoice.total as f64 / 100.0);

        Ok(Message::new(format!("Invoice #{} is paid", self.invoice.id))
            .section(Section::new("Invoice paid.").field("Amount", amount))
            .actions([Button::link("View invoice", url)]))
    }
}
```

Laravel отправляет сообщение по [маршруту в Slack](#notifiables), указанному для команды. Как настроить приложение Slack и обрабатывать нажатия кнопок, описано в [руководстве по Slack](slack.md).

<a name="notifiables"></a>
## Получатели уведомлений

Уведомления могут получать типы вроде `User` и `Team`. Такие типы называются получателями. Для каждого поддерживаемого канала реализуйте соответствующий trait (`ReceivesMail`, `ReceivesSms` или `ReceivesSlack`), чтобы указать адрес электронной почты, номер телефона или [маршрут в Slack](slack.md#routing-notifications). В следующем примере значение в столбце `phone` таблицы пользователей может отсутствовать.

```rust
use laravel::mail::Address;
use laravel::notification::{ReceivesMail, ReceivesSlack, ReceivesSms};
use laravel::slack::Route;
use laravel::sms::PhoneNumber;

impl ReceivesMail for User {
    fn mail_address(&self) -> Option<Address> {
        Some(Address::new(&self.email).with_name(&self.name))
    }
}

impl ReceivesSms for User {
    fn sms_number(&self) -> Option<PhoneNumber> {
        self.phone.as_deref().map(PhoneNumber::new)
    }
}

impl ReceivesSlack for Team {
    fn slack_route(&self) -> Option<Route> {
        self.slack_channel_id.as_deref().map(Route::channel)
    }
}
```

Если один из этих методов возвращает `None`, Laravel пропускает канал при отправке этому получателю и не возвращает ошибку. Пользователь, который зарегистрировался без номера телефона, всё равно получит письмо.

Тип получателя должен реализовать соответствующий trait для каждого канала, по которому уведомление может отправить сообщение. Код отправки `InvoicePaid` получателю, тип которого не реализует `ReceivesSms`, не скомпилируется.

<a name="sending-notifications"></a>
## Отправка уведомлений

Чтобы отправить уведомление, укажите получателей через `notification::to`, затем вызовите `queue` или `send`. В большинстве обработчиков уведомления следует [ставить в queue](#queueing-notifications), чтобы HTTP-ответы не задерживались в ожидании внешних провайдеров. Следующий обработчик проводит оплату счёта и уведомляет клиента.

```rust
use laravel::notification;
use laravel::prelude::*;

use crate::models::Invoice;
use crate::notifications::InvoicePaid;

pub async fn pay(Params(id): Params<i64>) -> laravel::Result<Redirect> {
    let invoice = Invoice::query()
        .with(Invoice::user)
        .find_or_fail(id)
        .await?;

    // Charge the invoice...

    notification::to(&invoice.user)
        .queue(InvoicePaid { invoice: invoice.clone() })
        .await?;

    Ok(Redirect::back())
}
```

Метод `send` отправляет сообщения сразу и дожидается, пока каждый провайдер их примет. Функция `to` принимает ссылку на одного получателя, срез или `Vec` получателей, `Vec` ссылок, [`Authenticated<User>`](authentication.md#retrieving-the-logged-in-user) или загруженное [отношение](model-relationships.md#eager-loading) (например, `&invoice.user` или `&team.members`). В следующем примере уведомление отправляется сразу нескольким командам.

```rust
let teams = Team::all().await?;

notification::to(&teams).send(WeeklySummary { report }).await?;
```

Если у одного уведомления есть блоки с атрибутом `#[notification]` для нескольких типов получателей, Rust не может вывести тип получателя из `&Vec<T>`, `&Authenticated<T>` или обёртки загруженного отношения. В таком случае передайте срез или разыменуйте обёртку.

```rust
let teams = Team::all().await?;

notification::to(teams.as_slice()).send(InvoicePaid { invoice }).await?;
```

<a name="queueing-notifications"></a>
### Постановка уведомлений в queue

При вызове `queue` сообщения отправляет [queue worker](queues.md#running-the-worker). Он повторяет отправку каждого сообщения при сбое у его провайдера. Поэтому запустите worker, прежде чем ставить уведомления в queue. Прежде чем дождаться `queue`, можно задать задержку отправки и выбрать, в какую queue попадут job.

```rust
use laravel::time::ToSpan;

notification::to(&user)
    .queue(InvoicePaid { invoice })
    .delay(5.minutes())
    .on_queue("notifications")
    .await?;
```

Метод `queue` отправляет по одному job на каждую пару «получатель — канал», как при постановке в queue [писем](mail.md#queueing-mail) и [SMS](sms.md#queueing-messages). Для трёх пользователей и двух каналов получится шесть job. Если отправить SMS не удалось, worker повторит отправку только этого сообщения. Письмо он повторно не отправит.

Если не задать `on_connection` и `on_queue`, job для писем используют `MAIL_QUEUE_CONNECTION` и `MAIL_QUEUE`, job для SMS — `SMS_QUEUE_CONNECTION` и `SMS_QUEUE`, а job для Slack и каналов из пакетов — соединение и queue по умолчанию. Job для писем также учитывают настройки [`MAIL_TRIES` и `MAIL_BACKOFF`](mail.md#queueing-mail).

Если поставить уведомление в queue внутри [транзакции базы данных](database.md#transactions), Laravel отправит job в queue только после commit транзакции. При откате транзакции Laravel отбросит эти уведомления, и пользователи не получат сообщений о несохранённых изменениях.

<a name="choosing-channels"></a>
## Выбор каналов для каждого получателя

По умолчанию уведомление доставляется по всем каналам, которые определены в его блоке `#[notification]`. Однако иногда нужно, чтобы отдельные пользователи могли включать и отключать конкретные каналы или чтобы набор каналов зависел от данных уведомления. Чтобы управлять доставкой для каждого получателя, добавьте в уведомление метод `channels`. В следующем примере в таблице пользователей есть столбец `sms_alerts`, значение которого задаётся на странице настроек.

```rust
use laravel::notification;
use laravel::notification::{Mail, Selected, Sms};

#[notification]
impl InvoicePaid {
    // `mail` and `sms` as before...

    fn channels(&self, user: &User, channels: &mut Selected<Self, User>) {
        channels.add(Mail);

        if user.sms_alerts && self.invoice.total >= 10_000 {
            channels.add(Sms);
        }
    }
}
```

Laravel вызывает `channels` один раз для каждого получателя, прежде чем сформировать сообщения. В этом методе нельзя ждать завершения асинхронных операций или возвращать ошибку, поэтому он не может обращаться к базе данных. Перед отправкой загрузите нужные данные в объект получателя или в уведомление.

<a name="package-channels"></a>
## Каналы из пакетов

Пользователи могут захотеть получать уведомления там, где у Laravel нет своего канала, например в Discord. Такой канал можно добавить с помощью пакета. Тогда уведомления будут формировать сообщения для него наряду с письмами и SMS.

<a name="sending-through-a-package-channel"></a>
### Отправка через канал из пакета

Для отправки через канал из пакета добавьте к методу в блоке impl с атрибутом `#[notification]` атрибут `#[via(..)]` с типом канала. Допустим, пакет `discord_notifications` предоставляет канал `Discord`, который отправляет сообщение `DiscordMessage` на URL webhook.

```rust
use discord_notifications::{Discord, DiscordMessage};
use laravel::notification;
use laravel::notification::Receives;

#[notification]
impl InvoicePaid {
    // `mail` and `sms` as before...

    #[via(Discord)]
    fn discord(&self, _user: &User) -> DiscordMessage {
        DiscordMessage::new(format!("Invoice #{} is paid.", self.invoice.id))
    }
}
```

Получатель реализует trait `Receives<Discord>`. Его метод `route` возвращает адрес назначения в формате, который определяет пакет. В следующем примере значение в столбце `discord_webhook_url` таблицы пользователей может отсутствовать.

```rust
impl Receives<Discord> for User {
    fn route(&self) -> Option<String> {
        self.discord_webhook_url.clone()
    }
}
```

Как и встроенный канал, канал из пакета используется по умолчанию, если `Receives<Discord>::route` возвращает `Some`. Если в уведомлении есть метод [`channels`](#choosing-channels) для выбора каналов отдельно для каждого получателя, передайте тип канала из пакета в `channels.add`, чтобы его задействовать.

```rust
use discord_notifications::Discord;
use laravel::notification;
use laravel::notification::{Mail, Selected};

#[notification]
impl InvoicePaid {
    // `mail`, `sms`, and `discord` as before...

    fn channels(&self, user: &User, channels: &mut Selected<Self, User>) {
        channels.add(Mail);

        if user.discord_alerts {
            channels.add(Discord);
        }
    }
}
```

Компилятор проверяет тип канала, переданного в `channels.add`. Код скомпилируется, только если в уведомлении есть метод с атрибутом `#[via(Discord)]`, а получатель реализует `Receives<Discord>`.

<a name="writing-a-channel"></a>
### Создание канала

Канал — это структура без полей, у блока `impl` которой есть атрибут `#[notification::channel]`. В блоке `impl` определите асинхронную функцию `send`. Она принимает маршрут и сообщение и возвращает результат, как только провайдер примет сообщение. Вот как пакет может определить канал Discord.

```rust
use laravel::http::client;
use laravel::notification;
use serde::{Deserialize, Serialize};

#[derive(Clone, Copy)]
pub struct Discord;

#[derive(Serialize, Deserialize)]
pub struct DiscordMessage {
    pub content: String,
}

impl DiscordMessage {
    pub fn new(content: impl Into<String>) -> Self {
        Self { content: content.into() }
    }
}

#[notification::channel(name = "discord")]
impl Discord {
    async fn send(webhook_url: String, message: DiscordMessage) -> laravel::Result<()> {
        client::post(webhook_url)
            .redact_url()
            .json(&message)
            .ensure_successful()
            .await?;

        Ok(())
    }

    fn check(message: &DiscordMessage) -> laravel::Result<()> {
        if message.content.chars().count() > 2000 {
            return Err(laravel::abort_with(
                500,
                "a Discord message holds at most 2,000 characters",
            ));
        }

        Ok(())
    }
}
```

Типы аргументов `send` задают типы маршрута и сообщения для канала. Оба типа должны реализовать `Serialize` и `Deserialize`, поскольку job, поставленный в queue, хранит эти данные. Функция `send` выполняется в контексте приложения, поэтому может получать сервисы и читать конфигурацию, в том числе [секцию конфигурации](configuration.md#your-own-config-sections) с token для API.

Необязательная функция `check` проверяет каждое сообщение при его формировании. Тогда сообщение, которое отклонил бы провайдер, вызовет ошибку уже в коде отправки и в тестах, а не в queue worker. Проверяйте в этой функции ограничения из документации провайдера, например лимит Discord в 2 000 символов.

Если `send` возвращает ошибку, Laravel повторяет отправку уведомления из queue, кроме случаев, когда ошибка вызвана ответом с кодом `4xx`, отличным от `408`, `409` и `429`. Ошибка, которую `ensure_successful` возвращает при ответе `404` после удаления webhook, уже останавливает повторы. Если ваш канал использует для отправки клиентский crate провайдера или провайдер сообщает о сбоях другим способом, возвращайте ошибку `laravel::queue::Refused`, когда сообщение заведомо невозможно доставить. Например, если в ответе чат-сервиса есть поле `error`, из которого видно, что пользователь заблокировал вашего бота, функция `send` может проверить это поле перед возвратом результата:

```rust
use laravel::queue::Refused;

if reply.error.as_deref() == Some("bot_blocked") {
    return Err(Refused::new("the user blocked the bot").into());
}
```

Причина, которую вы передаёте в `Refused::new`, появится в log и в сведениях о job, завершившемся ошибкой. Поэтому не указывайте в ней секреты, например URL webhook.

Когда вы ставите в queue уведомление для пользовательского канала, Laravel записывает `name` канала в payload соответствующего job. По этому имени worker находит функцию `send` нужного канала. Без `name` Laravel использует полный путь к структуре в дереве модулей Rust (например, `discord_notifications::channels::Discord`).

Если задать каналу `name` явно, job в queue не будут зависеть от структуры модулей. Если позже вы перенесёте структуру в другой модуль или переименуете её, job, которые уже стоят в queue, продолжат выполняться без ошибок.

```rust
#[notification::channel(name = "discord")]
impl DiscordWebhook {
    async fn send(webhook_url: String, message: DiscordMessage) -> laravel::Result<()> {
        // ...
    }
}
```

<a name="testing"></a>
## Тестирование

В большинстве тестов нужно проверять, что ваш код отправил уведомление, а не что провайдер его доставил. `notification::fake()` записывает уведомления вместо отправки. Fake по-прежнему формирует и рендерит каждое сообщение, как при реальной отправке, поэтому при ошибке в шаблоне или недопустимом номере телефона тест завершится ошибкой.

```rust
use laravel::model::create;
use laravel::notification;
use laravel::testing::prelude::*;

#[laravel::test]
async fn paying_an_invoice_notifies_the_customer(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    let invoice = create!(Invoice { user_id: user.id, total: 120_000 }).await?;

    let notifications = notification::fake();

    app.post(format!("/invoices/{}/pay", invoice.id)).await.assert_redirect();

    notifications.assert_sent_to_where::<InvoicePaid>(&user, |sent| {
        sent.notification().invoice.id == invoice.id && sent.sms().is_none()
    });

    Ok(())
}
```

Предикат получает объекты `SentNotification`. У каждого из них метод `notification()` даёт доступ к исходному уведомлению, а метод `queued()` позволяет проверить, было ли оно поставлено в queue или отправлено синхронно. Через `mail()` можно проверить письмо после рендеринга, а через `mailable::<M>()` — структуру mailable, которая его сформировала.

```rust
notifications.assert_sent_to_where::<InvoicePaid>(&user, |sent| {
    sent.queued()
        && sent
            .mail()
            .is_some_and(|email| email.subject() == format!("Invoice #{} is paid", invoice.id))
        && sent.mailable::<InvoicePaidEmail>().is_some_and(|mail| mail.name == user.name)
});
```

Метод доступа к сообщению канала возвращает `None`, если этот канал пропустили для получателя. Например, у пользователя Taylor из примера нет номера телефона, поэтому `sent.sms()` возвращает `None`. Если SMS было отправлено, его содержимое можно проверить через `sms()`.

```rust
notifications.assert_sent_to_where::<InvoicePaid>(&user, |sent| {
    sent.sms().is_some_and(|sms| sms.text().contains("Thanks!"))
});
```

Для Slack и пользовательских каналов из пакетов передайте тип канала в `message::<C>()`, чтобы проверить сформированное сообщение.

```rust
use discord_notifications::Discord;
use laravel::notification::Slack;

notifications.assert_sent_to_where::<InvoicePaid>(&team, |sent| {
    sent.message::<Slack>()
        .is_some_and(|message| message.text().contains(&format!("Invoice #{}", invoice.id)))
});

notifications.assert_sent_to_where::<InvoicePaid>(&user, |sent| {
    sent.message::<Discord>()
        .is_some_and(|message| message.content.contains(&format!("Invoice #{}", invoice.id)))
});
```

В таблице перечислены assertion, доступные в fake.

| Метод | Что проверяет или возвращает |
| --- | --- |
| `assert_sent::<T>()` | Уведомление типа `T` хотя бы раз отправили или поставили в queue |
| `assert_sent_to::<T>(&notifiable)` | Для этого получателя уведомление типа `T` отправили или поставили в queue |
| `assert_sent_to_where::<T>(&notifiable, predicate)` | Уведомление типа `T` для этого получателя удовлетворяет предикату |
| `assert_not_sent_to::<T>(&notifiable)` | Для этого получателя ни одного уведомления типа `T` не отправили и не поставили в queue |
| `assert_sent_where::<T>(predicate)` | Есть уведомление типа `T` для одного получателя, которое удовлетворяет предикату |
| `assert_sent_times::<T>(count)` | Уведомления типа `T` дошли ровно до `count` получателей |
| `assert_not_sent::<T>()` | Ни одного уведомления типа `T` не отправили и не поставили в queue |
| `assert_nothing_sent()` | Ни одного уведомления не отправили и не поставили в queue |
| `sent::<T>()` | Все записи `SentNotification` для уведомлений типа `T` в порядке записи, вместе с самими уведомлениями |

Fake записывает и отправленные уведомления, и уведомления, поставленные в queue. Их можно различить с помощью `SentNotification::queued()`.

Пока действует fake для уведомлений, уведомления не попадают в [fake для почты](mail.md#testing) или [fake для SMS](sms.md#testing). Если fake для уведомлений не включён, оба fake записывают сообщения уведомлений вместе с обычными письмами и SMS.
