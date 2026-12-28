# Уведомления

- [Введение](#introduction)
- [Создание уведомлений](#writing-notifications)
- [Получатели уведомлений](#notifiables)
- [Отправка уведомлений](#sending-notifications)
    - [Постановка уведомлений в queue](#queueing-notifications)
- [Выбор каналов для каждого получателя](#choosing-channels)
- [Почтовые уведомления](#mail-notifications)
- [SMS-уведомления](#sms-notifications)
    - [Настройка Telnyx](#configuring-telnyx)
    - [Отправка SMS без уведомления](#sending-a-text-without-a-notification)
- [Уведомления в Slack](#slack-notifications)
    - [Настройка приложения Slack](#setting-up-a-slack-app)
    - [Маршрутизация уведомлений в Slack](#routing-slack-notifications)
    - [Создание сообщений для Slack](#writing-slack-messages)
    - [Кнопки и меню](#buttons-and-menus)
    - [Отправка сообщений в рабочие пространства пользователей](#posting-to-your-users-workspaces)
- [Каналы из пакетов](#package-channels)
    - [Отправка через канал из пакета](#sending-through-a-package-channel)
    - [Создание канала](#writing-a-channel)
- [Тестирование](#testing)
    - [Почтовые уведомления](#testing-mail-notifications)
    - [SMS-уведомления](#testing-sms-notifications)
    - [Уведомления в Slack](#testing-slack-notifications)
    - [Каналы из пакетов](#testing-package-channels)

<a name="introduction"></a>
## Введение

Когда клиент оплачивает счёт, можно отправить ему письмо и SMS и сообщить об оплате в Slack-канале его команды. Достаточно один раз описать событие в уведомлении. Оно сформирует сообщение для каждого канала, а Laravel доставит эти сообщения всем указанным пользователям или командам.

Laravel доставляет уведомления по [электронной почте](#mail-notifications), через [SMS](#sms-notifications) и [Slack](#slack-notifications), а также через [каналы из пакетов](#package-channels), например через Discord. В первой половине руководства описано то, что относится ко всем уведомлениям. Дальше рассказывается, как настроить каждый канал и составлять для него сообщения. Достаточно прочитать разделы о тех каналах, которыми вы пользуетесь.

Пишите уведомления коротко и по делу. Если нужно отдельное письмо со своим макетом и вложениями (например, квитанция об оплате заказа), отправьте [mailable](mail.md) напрямую.

<a name="writing-notifications"></a>
## Создание уведомлений

Уведомление состоит из структуры с данными, необходимыми для формирования сообщений, и блока `impl` с атрибутом `#[notification]`. Для каждого поддерживаемого канала определите свой метод `mail`, `sms` или `slack`. Обычно уведомления размещают в модуле вроде `src/notifications.rs`.

Допустим, в приложении есть [модель](models.md) `Invoice` и [mailable](#mail-notifications) `InvoicePaidEmail`. Следующее уведомление сообщает пользователю, что его счёт оплачен:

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

Второй аргумент каждого метода — получатель сообщения. В этом примере его тип — `&User`. Все методы в одном блоке `impl` принимают получателя одного и того же типа. Чтобы отправлять уведомление ещё и командам, добавьте второй блок impl с атрибутом `#[notification]`, методы которого принимают `&Team`, как в [примере со Slack](#slack-notifications).

Методы каналов синхронные, поэтому загрузите нужные связанные модели и другие данные до отправки уведомления. Laravel вызывает эти методы в обработчике или в job, который отправляет уведомление. Поэтому URL маршрутов, конфигурация и [значения контекста](context.md) доступны напрямую. Если метод канала может завершиться ошибкой (например, при генерации URL маршрута), возвращайте `laravel::Result`. Любая ошибка прервёт отправку, и ни одно сообщение не будет доставлено.

Уведомление владеет своими данными, как и [mailable](mail.md#writing-mailables), поэтому [fake](#testing) может сохранить его для тестов. Если значение понадобится и после отправки, клонируйте его при создании уведомления, как в `InvoicePaid { invoice: invoice.clone() }`.

<a name="notifiables"></a>
## Получатели уведомлений

Уведомления могут получать типы вроде `User` и `Team`. Такие типы называются получателями. Для каждого поддерживаемого канала реализуйте соответствующий trait (`ReceivesMail`, `ReceivesSms` или `ReceivesSlack`), чтобы указать адрес электронной почты, номер телефона или [маршрут в Slack](#routing-slack-notifications). Допустим, значение в столбце `phone` таблицы пользователей может отсутствовать:

```rust
use laravel::mail::Address;
use laravel::notification::{ReceivesMail, ReceivesSms};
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

Метод `queue` отправляет по одному job на каждую пару «получатель — канал», как при [постановке писем в queue](mail.md#queueing-mail). Для трёх пользователей и двух каналов получится шесть job. Если отправить SMS не удалось, worker повторит отправку только этого сообщения. Письмо он повторно не отправит.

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

<a name="mail-notifications"></a>
## Почтовые уведомления

Письма с уведомлениями отправляются через mailer, который вы настроили по [руководству по почте](mail.md#configuration). Метод `mail` возвращает письмо для одного получателя. Он может вернуть mailable с derive, mailable, который [сам формирует сообщение](mail.md#building-the-message-yourself), или `Message`. В этом примере `InvoicePaidEmail` — это mailable с derive. Он рендерит представление `resources/views/mail/invoice-paid-email.html` с данными из полей `name` и `invoice_id`:

```rust
use laravel::mail::Mailable;

#[derive(Mailable)]
#[mail(subject = "Invoice #{invoice_id} is paid")]
pub struct InvoicePaidEmail {
    pub name: String,
    pub invoice_id: i64,
}
```

Laravel автоматически подставляет адрес электронной почты получателя, поэтому в mailable можно оставить `to` незаданным. Подробнее о представлениях, темах писем и вложениях читайте в разделе [о создании mailable](mail.md#writing-mailables).

<a name="sms-notifications"></a>
## SMS-уведомления

SMS доходят до пользователей, даже когда те не проверяют почту. Поэтому SMS подходят для кодов входа и срочных оповещений. В production Laravel отправляет SMS через [Telnyx](https://telnyx.com), а при разработке записывает их в log.

Метод `sms` возвращает текст в виде `String` или `&str`. Сообщение отправляется с номера `SMS_FROM`. Чтобы отправить его с другого номера, верните `sms::Message`:

```rust
use laravel::sms;

fn sms(&self, _user: &User) -> sms::Message {
    sms::Message::new(format!("Invoice #{} is paid.", self.invoice.id)).from("+15555550199")
}
```

Пишите короткие SMS. Telnyx разбивает длинные сообщения на сегменты и берёт плату за каждый. В сегмент помещается 160 символов, а если в тексте есть эмодзи или другие специальные символы — 70.

<a name="configuring-telnyx"></a>
### Настройка Telnyx

В новых приложениях SMS записываются в log, поэтому случайно отправить кому-нибудь сообщение не получится. В log виден получатель каждого сообщения, но его текст скрыт. Чтобы видеть текст при разработке, повысьте детализацию log для SMS:

```ini
LOG_LEVEL=info,laravel::sms=debug
```

Чтобы отправлять настоящие SMS, создайте ключ API на портале Telnyx, затем укажите отправителя `telnyx`:

```ini
SMS_SENDER=telnyx
SMS_FROM=+15555550100
TELNYX_KEY=KEY0123
```

Telnyx должен знать, с какого номера отправлять сообщения. Задайте `SMS_FROM`, `TELNYX_MESSAGING_PROFILE_ID` или обе переменные. Если задан только профиль обмена сообщениями, Telnyx выбирает номер из пула этого профиля.

Отправка считается успешной, как только Telnyx примет сообщение, но оператор связи всё ещё может отказать в доставке. Например, операторы в США блокируют сообщения с номеров, которые не зарегистрированы для 10DLC. Такие сбои видны на портале Telnyx, а Laravel не возвращает ошибку.

<a name="phone-numbers"></a>
#### Номера телефонов

Сохраняйте номера телефонов пользователей со знаком `+` и кодом страны, как в `+15555550123`. Без них Laravel не сможет определить страну, и отправка завершится ошибкой. Формат остальной части номера не важен. Например, `+1 (555) 555-0123` тоже подойдёт.

<a name="sending-a-text-without-a-notification"></a>
### Отправка SMS без уведомления

Для некоторых SMS уведомление не нужно. Например, код входа всегда отправляется только на один номер. Передайте номер в `sms::to`, затем вызовите `send` или `queue`:

```rust
use laravel::sms;

sms::to("+15555550123").send("Your sign-in code is 913642.").await?;

sms::to("+15555550123").queue("Your order shipped.").await?;
```

SMS в queue шифруются ключом приложения, поэтому в queue можно ставить и коды входа. Как и любой job, SMS ждёт commit текущей [транзакции базы данных](queues.md#database-transactions). При откате транзакции сообщение отбрасывается. При повторной попытке клиент не получит SMS дважды, поскольку при каждой попытке Telnyx получает один и тот же ключ идемпотентности.

Чтобы отправлять SMS из другого аккаунта Telnyx или профиля обмена сообщениями, зарегистрируйте именованного отправителя в `src/app.rs`:

```rust
use laravel::config::sms::Telnyx;

Application::configure()
    .with_config(|config, env| {
        let key: String = env.get("TELNYX_ALERTS_KEY").unwrap_or_default();

        config.sms.add_sender(
            "alerts",
            Telnyx::new(key)
                .messaging_profile_id("40017f8e-49bd-4f6a-a7a2-9c1b5d7a2f61")
                .from("+15555550150"),
        );
    })
```

Для сообщений этого отправителя номер `from` используется вместо `SMS_FROM`. Если номер отправителя не задан, используется `SMS_FROM`. Номер, указанный в самом сообщении, имеет приоритет над обоими.

Затем укажите имя отправителя при отправке SMS. Уведомления всегда используют отправителя по умолчанию:

```rust
sms::to("+15555550123").sender("alerts").send("The deploy finished.").await?;
```

В тестах `sms::fake()` записывает такие SMS вместо отправки:

```rust
let sms = sms::fake();

app.post(format!("/orders/{}/ship", order.id)).await.assert_redirect();

sms.assert_sent_where(|message| {
    message.to() == "+15555550123" && message.text().contains("has shipped")
});
```

Для SMS, поставленных в queue, используйте `assert_queued_where`. Чтобы проверить, что ни одного сообщения не отправили и не поставили в queue, используйте `assert_nothing_sent`.

<a name="slack-notifications"></a>
## Уведомления в Slack

Многие команды уже следят в Slack за deploy, платежами и оповещениями о работе сервисов, поэтому туда удобно отправлять уведомления. Laravel отправляет их в виде сообщений [Block Kit](https://docs.slack.dev/block-kit) с секциями, полями, изображениями и интерактивными кнопками. Кнопки запускают код приложения: например, оформить возврат по счёту можно прямо из уведомления об оплате.

Метод `slack` возвращает `slack::Message`. Сообщения в Slack обычно отправляют в канал команды, а не отдельному пользователю. Поэтому в этом примере получатель — `Team`:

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

Перед отправкой [настройте приложение Slack](#setting-up-a-slack-app) и укажите Laravel, [какой канал использует каждая команда](#routing-slack-notifications).

<a name="setting-up-a-slack-app"></a>
### Настройка приложения Slack

Приложение Slack — это бот, который публикует ваши сообщения. Его token укажите в `SLACK_BOT_TOKEN`. Чтобы публиковать сообщения в своём рабочем пространстве Slack, например оповещения для своей команды:

1. Откройте [страницу приложений](https://api.slack.com/apps), выберите **Create New App**, затем **From scratch**. Назовите приложение и выберите своё рабочее пространство.
2. Откройте **OAuth & Permissions**. В разделе **Bot Token Scopes** добавьте `chat:write`.
3. Выберите **Install to Workspace**, затем **Allow**.
4. Скопируйте значение **Bot User OAuth Token**, которое начинается с `xoxb-`, в `SLACK_BOT_TOKEN`.
5. Пригласите приложение в каждый канал, где оно будет публиковать сообщения. Для этого введите `/invite @YourApp` в самом канале.

Чтобы публиковать сообщения в любом публичном канале без приглашения, добавьте также разрешение `chat:write.public`. В закрытые каналы приложение всегда нужно приглашать.

Если в сообщениях есть кнопки или меню, настройте также `SLACK_SIGNING_SECRET` для [приёма событий взаимодействия](#receiving-interactions). Если вы публикуете сообщения только в рабочих пространствах клиентов, оставьте `SLACK_BOT_TOKEN` незаданным и следуйте [инструкции по отправке сообщений в рабочие пространства пользователей](#posting-to-your-users-workspaces).

<a name="routing-slack-notifications"></a>
### Маршрутизация уведомлений в Slack

Получатель реализует `ReceivesSlack`, чтобы указать, куда отправлять его сообщения в Slack. Допустим, значение в столбце `slack_channel_id` таблицы команд может отсутствовать:

```rust
use laravel::notification::ReceivesSlack;
use laravel::slack::Route;

impl ReceivesSlack for Team {
    fn slack_route(&self) -> Option<Route> {
        self.slack_channel_id.as_deref().map(Route::channel)
    }
}
```

Метод `Route::channel` принимает ID канала (`C0123ABCDEF`) или его имя (`#ops`). Лучше использовать ID: он продолжит работать, если канал переименуют. ID канала указан внизу окна сведений о канале в Slack. Если передать ID пользователя (`U0123ABCDEF`), сообщение попадёт в его личную переписку с приложением. Для этого сначала включите **Messages Tab** в разделе **App Home** в настройках приложения Slack.

Если вы не хотите управлять token бота, передайте URL [входящего webhook](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks) Slack в `Route::webhook`. Тогда клиент сможет вставить URL webhook в настройки уведомлений. Каждый webhook публикует сообщения только в канале, выбранном при его создании, и всегда использует имя и значок вашего приложения.

<a name="writing-slack-messages"></a>
### Создание сообщений для Slack

Каждое сообщение начинается с обычного текста. Если в сообщении есть ещё и блоки, Slack показывает этот текст в оповещениях на компьютере и телефоне и передаёт его программам чтения с экрана. Поэтому текст должен передавать то же, что и блоки:

```rust
use laravel::slack::Message;

let message = Message::new("Invoice #42 was paid by Taylor");
```

<a name="blocks"></a>
#### Блоки

Для простого оповещения достаточно строки текста, но некоторым сообщениям нужна более сложная структура. Сообщения Slack можно собирать из блоков: заголовков, секций, изображений и рядов кнопок. Например, в сообщении об оплаченном счёте можно показать сумму и тариф рядом, а под ними разместить кнопку просмотра счёта:

![Сообщение Slack об оплате счёта с полями суммы и тарифа и кнопками для просмотра счёта и перехода в раздел оплаты](images/slack-invoice-paid.webp)

Чтобы добавить блоки в сообщение, вызовите соответствующие методы `Message` цепочкой. Slack показывает блоки сверху вниз в порядке добавления:

```rust
use laravel::slack::{Button, Image, Message, Section};

let message = Message::new("Invoice #42 was paid")
    .header("Invoice paid")
    .section(
        Section::new("Taylor paid invoice *#42*.")
            .field("Amount", "$1,200")
            .field("Plan", "Pro")
            .accessory(Image::new("https://example.com/avatars/taylor.png", "Taylor")),
    )
    .divider()
    .image("https://example.com/charts/revenue.png", "Revenue this month")
    .actions([
        Button::link("View invoice", "https://example.com/invoices/42").primary(),
        Button::link("Billing", "https://example.com/billing"),
    ])
    .context(["Sent by Example"]);
```

| Метод | Что добавляет |
| --- | --- |
| `header(text)` | Обычный текст крупным полужирным шрифтом |
| `section(section)` | Объект `Section` или текст для секции |
| `divider()` | Линию между блоками |
| `image(url, alt_text)` | Изображение |
| `actions(elements)` | Кнопки и меню в один ряд |
| `context(elements)` | Мелкий текст и изображения |
| `block(block)` | Любой [блок Block Kit](https://docs.slack.dev/reference/block-kit/blocks), в том числе `serde_json::Value` для блоков без конструктора (например, `rich_text`) |

В `Section` могут быть текст Markdown, до десяти полей в двух столбцах и один дополнительный элемент: кнопка, меню или изображение. Методы `actions` и `context` принимают массив элементов одного типа. Чтобы смешать типы, передайте кортеж (например, `.context((Image::new(avatar_url, "Taylor"), "Deployed by Taylor"))`).

Используйте `Button::link(label, url)`, чтобы открыть URL, и `Button::action(label, action)`, чтобы запустить [интерактивное действие](#writing-actions). Добавьте к цепочке вызов `.primary()` для зелёной кнопки, `.danger()` для красной и `.confirm("Refund $1,200?")`, чтобы запросить подтверждение перед выполнением действия.

> [!NOTE]
> Чтобы посмотреть, как будет выглядеть сообщение, выведите `message.builder_url()`. По этому URL откроется Block Kit Builder от Slack с уже загруженными блоками сообщения.

<a name="text-and-escaping"></a>
#### Текст и экранирование

Slack воспринимает `&`, `<` и `>` как разметку. Например, `<!channel>` оповещает весь канал, а `<https://example.com|click>` превращается в ссылку. Laravel экранирует эти символы во всех строках, которые вы передаёте в сообщение. Поэтому клиент, указавший имя `<!channel>`, не сможет оповестить весь канал. Остальное форматирование Slack в строках продолжает работать, в том числе `*bold*`, `_italic_` и `` `code` ``.

Чтобы отправить упоминания, ссылки и даты, сформируйте `slack::Markdown`. Laravel отправит его как есть:

| Функция | Что возвращает |
| --- | --- |
| `slack::markdown!("*{}* paid", name)` | Текст Markdown, отформатированный как в `format!`, с экранированием подставляемых аргументов, кроме аргументов типа `Markdown` |
| `slack::mention(user_id)` | Упоминание, которое оповещает пользователя (`<@U0123ABCDEF>`) |
| `slack::link(url, label)` | Ссылку с экранированным текстом |
| `slack::date(timestamp)` | Дату и время, которые каждый читатель видит в своём часовом поясе |
| `Markdown::raw(markup)` | Разметку, которую вы пишете сами (например, `<!here>`) |

Объединяйте эти элементы с помощью `markdown!`:

```rust
use laravel::slack;

let text = slack::markdown!(
    "{} deployed {} at {}",
    slack::mention("U0123ABCDEF"),
    slack::link("https://forge.test", "forge.test"),
    slack::date(laravel::now()),
);
```

Никогда не передавайте в `Markdown::raw` текст, который написали пользователи.

<a name="message-options"></a>
#### Параметры сообщения

Помимо блоков, `Message` поддерживает настройки веток обсуждения и предпросмотра ссылок. Вызовите `thread(ts)`, чтобы ответить в существующей ветке, `reply_broadcast()`, чтобы продублировать ответ и в канале, или `unfurl_links(false)` либо `unfurl_media(false)`, чтобы отключить автоматический предпросмотр.

Чтобы публиковать сообщения от другого имени или с другим значком (например, от имени «Deploy bot» со значком ракеты), вызовите `username(name)`, `icon_emoji(":rocket:")` или `icon_url(url)`. Для этих параметров нужно разрешение `chat:write.customize`. При отправке через webhook эти параметры игнорируются:

```rust
use laravel::slack::Message;

Message::new("Deploy finished.")
    .thread(&self.thread_ts)
    .unfurl_links(false)
    .username("Deploy bot")
    .icon_emoji(":rocket:")
```

Slack ограничивает размер сообщений. Например, в сообщении может быть не более 50 блоков, а в секции — не более 3 000 символов текста. Laravel проверяет эти ограничения до отправки, поэтому слишком большое сообщение вызовет ошибку и в тестах.

Если Slack отклоняет сообщение по другой причине, отправка завершается ошибкой Slack, например `channel_not_found` или `not_in_channel`.

<a name="buttons-and-menus"></a>
### Кнопки и меню

Некоторые сообщения предполагают ответ. Например, в оповещении об оплате может быть кнопка **Возврат**, а в сообщении об инциденте — меню для выбора приоритета. Когда кто-то нажимает кнопку или выбирает пункт меню, Slack отправляет запрос вашему приложению. Laravel проверяет подпись Slack и запускает действие кнопки. Оно может обновить сообщение или ответить тому, кто нажал кнопку.

<a name="receiving-interactions"></a>
#### Приём событий взаимодействия

Настраивайте endpoint для событий взаимодействия, только если в сообщениях Slack есть кнопки с интерактивными действиями (`Button::action`) или меню. Если вы отправляете только односторонние уведомления или кнопки со ссылками (`Button::link`), этот шаг можно пропустить.

1. Добавьте маршрут для `slack::interactions` в `routes::api`, где для маршрутов не применяется защита от CSRF:

    ```rust
    use laravel::slack;

    pub fn routes(route: &mut Router) {
        route.post("/slack/interactions", slack::interactions);
    }
    ```

2. В настройках приложения откройте **Interactivity & Shortcuts** и включите **Interactivity**. В поле **Request URL** укажите URL маршрута (например, `https://example.com/api/slack/interactions`). Если включён **Socket Mode**, сначала отключите его в разделе **Settings**, поскольку `slack::interactions` получает запросы по HTTP.
3. Скопируйте значение **Signing Secret** из раздела **Basic Information** в `SLACK_SIGNING_SECRET`.

Slack ждёт ответа не более трёх секунд, поэтому `slack::interactions` ставит каждое действие в queue и отвечает сразу. [Запустите queue worker](queues.md#running-the-worker) или задайте `QUEUE_CONNECTION=sync` в окружении разработки, чтобы выполнять действия синхронно во время запроса.

<a name="writing-actions"></a>
#### Создание действий

Действие — это сериализуемая структура. Атрибут `#[slack::action]` ставится на блок `impl`, в котором определён асинхронный метод `handle`. Laravel автоматически обнаруживает действия, если их модуль объявлен в `src/lib.rs`. Поэтому действие можно определить рядом с уведомлением, которое формирует его кнопку (например, в `src/notifications/`). По мере роста приложения действия можно собрать в отдельном модуле `src/slack/`.

Допустим, в таблице пользователей есть столбец `slack_id`, значение в котором может отсутствовать, и столбец `is_admin`, а в таблице счетов — столбец `refunded_at`, значение в котором тоже может отсутствовать. Это действие оформляет возврат по счёту, когда администратор нажимает кнопку:

```rust
use laravel::model::update;
use laravel::slack::{self, Interaction};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub struct Refund {
    pub invoice_id: i64,
}

#[slack::action]
impl Refund {
    async fn handle(self, interaction: &Interaction) -> laravel::Result<()> {
        let user = User::first_where(User::slack_id.eq(interaction.user_id())).await?;

        let Some(user) = user else {
            return interaction.reply("Connect your Slack account to refund invoices.").await;
        };

        if !user.is_admin {
            return interaction.reply("Only admins can refund invoices.").await;
        }

        let mut invoice = Invoice::find_or_fail(self.invoice_id).await?;

        update!(invoice { refunded_at: laravel::now() }).await?;

        let message = slack::markdown!(
            "Invoice #{} refunded by {}",
            self.invoice_id,
            slack::mention(interaction.user_id()),
        );

        interaction.update(message).await
    }
}
```

Передайте действие в кнопку, и Slack будет присылать его при каждом нажатии:

```rust
use laravel::slack::Button;

Button::action("Refund", Refund { invoice_id: 42 }).danger().confirm("Refund $1,200?")
```

Метод `handle` принимает `self`, а также может принимать `&Interaction`, сервисы `Inject<T>` и секции конфигурации `Section<T>`. Он возвращает `()` или `laravel::Result<()>`.

Поля действия хранятся в сообщении, поэтому оставьте в них только ID, а остальные данные загружайте в `handle`. Изменить поля нельзя, потому что Slack подписывает каждый запрос. Нажать кнопку при этом может любой, кто видит сообщение. Всегда проверяйте в `handle`, разрешено ли этому пользователю выполнять действие, как в примере с `Refund` выше.

Действия выполняются как [job в queue](queues.md), поэтому `#[slack::action]` принимает те же параметры, что и [`#[job]`](queues.md#job-options), например `queue`, `tries` и неизменное имя `name`:

```rust
#[slack::action(name = "refund", queue = "slack", tries = 3)]
impl Refund {
    async fn handle(self, interaction: &Interaction) -> laravel::Result<()> {
        // ...
    }
}
```

> [!NOTE]
> Чтобы заполнить `slack_id` пользователя, большинство приложений ищут ID по адресу электронной почты методом Web API Slack [`users.lookupByEmail`](https://docs.slack.dev/reference/methods/users.lookupByEmail) и сохраняют его в записи пользователя. Для этого боту нужно разрешение `users:read.email`. Другой вариант — сохранить ID, когда пользователь подключит свой аккаунт Slack через OAuth.

<a name="replying-to-the-user"></a>
#### Ответ пользователю

Нажав кнопку, пользователь захочет узнать результат. Действие `Refund` из примера выше сообщает о результате двумя способами. Если пользователю нельзя оформлять возврат по счёту, действие вызывает `reply`. Это сообщение видит только сам пользователь. Если возврат прошёл, действие вызывает `update` и заменяет исходное сообщение вместе с кнопкой, так что результат виден всему каналу.

В оба метода `Refund` передаёт текст, но можно передать и `slack::Message` с блоками:

```rust
use laravel::slack::{Message, Section};

interaction
    .update(
        Message::new("Invoice #42 refunded")
            .section(Section::new("Invoice *#42* has been refunded.")),
    )
    .await?;
```

Чтобы удалить исходное сообщение, вызовите `interaction.delete()`. Slack принимает до пяти ответов на каждое нажатие в течение 30 минут. После этого отправьте новое уведомление.

<a name="menus"></a>
#### Меню

Чтобы предложить несколько вариантов на выбор, добавьте меню в `actions` или разместите его рядом с текстом секции через `Section::accessory`. Меню `Select` показывает выпадающий список из 100 вариантов или меньше. Каждый вариант содержит действие, которое выполняется при выборе. Допустим, в вашем приложении определено действие `SetPriority` с полем `incident_id` и перечислением `Level`:

```rust
use laravel::slack::{Message, Select};

let priority = Select::new("Set priority")
    .option("Low", SetPriority { incident_id: 7, level: Level::Low })
    .option("High", SetPriority { incident_id: 7, level: Level::High });

Message::new("Incident #7 opened").actions([priority])
```

В Slack есть и другие меню:

| Меню | Что показывает |
| --- | --- |
| `Overflow::new()` | Компактную кнопку «⋯» с меню из пяти пунктов или меньше. Пункты добавляются так же, как в `Select`. |
| `UsersSelect::new(label, action)` | Пользователей рабочего пространства. Чтобы получить ID выбранного пользователя, вызовите `interaction.selected_user()` в `handle`. |
| `ConversationsSelect::new(label, action)` | Каналы и беседы рабочего пространства. Чтобы получить ID выбранного канала или беседы, вызовите `interaction.selected_conversation()` в `handle`. |

<a name="posting-to-your-users-workspaces"></a>
### Отправка сообщений в рабочие пространства пользователей

Если платформа рассылает уведомления клиентам, например сообщает о deploy в канале каждой команды, её приложение должно быть установлено в рабочем пространстве каждого клиента. Клиент добавляет приложение через OAuth в Slack, а ваше приложение получает token бота для рабочего пространства этого клиента.

<a name="distributing-your-app"></a>
#### Распространение приложения

1. В настройках приложения откройте **OAuth & Permissions**. В разделе **Redirect URLs** добавьте URL для callback (например, `https://example.com/slack/callback`). URL должен использовать HTTPS.
2. Добавьте разрешения для token бота, например `chat:write` и `incoming-webhook`. С разрешением `incoming-webhook` пользователь, который добавляет приложение, выбирает канал на экране запроса разрешений Slack.
3. Откройте **Manage Distribution** и включите публичное распространение. После этого приложение можно будет добавлять в другие рабочие пространства без публикации в Slack Marketplace.
4. Скопируйте значения **Client ID** и **Client Secret** из раздела **Basic Information** и добавьте их в файл `.env`:

```ini
SLACK_CLIENT_ID=1234567890.1234567890
SLACK_CLIENT_SECRET=your-client-secret
```

Laravel считывает оба значения в конфигурацию `slack`. Функции `slack::authorize_url` и `slack::install` используют их автоматически.

<a name="adding-the-app-to-a-workspace"></a>
#### Добавление приложения в рабочее пространство

Для добавления приложения нужны два обработчика. Первый перенаправляет клиента в Slack, а ко второму Slack возвращает клиента. Первый сохраняет случайное значение `state` в сессии, а второй проверяет его, чтобы другой сайт не мог подключить своё рабочее пространство к команде вашего клиента.

Допустим, у каждого пользователя есть столбец `team_id`, а у модели `Team` есть столбец `slack_channel_id`, значение которого может отсутствовать, и [зашифрованный](encryption.md#encrypting-model-columns) столбец `slack_bot_token: Option<Encrypted<String>>`. Функция `slack::authorize_url` строит URL экрана запроса разрешений Slack с ID клиента OAuth, запрашиваемыми разрешениями и значением `state`. Когда клиент одобрит добавление приложения, `slack::install` обменяет код, полученный от Slack, на token бота для этого рабочего пространства и данные канала, выбранного клиентом. Затем callback сохранит оба значения в записи команды:

```rust
use laravel::auth::Authenticated;
use laravel::model::update;
use laravel::prelude::*;
use laravel::slack;

pub async fn connect(session: Session) -> laravel::Result<Redirect> {
    let state = laravel::str::random(40);

    session.put("slack_state", &state);

    Ok(Redirect::to(slack::authorize_url(
        &state,
        ["chat:write", "incoming-webhook"],
    )?))
}

#[laravel::query]
pub struct Callback {
    code: String,
    state: String,
}

pub async fn callback(
    user: Authenticated<User>,
    session: Session,
    Query(Callback { code, state: sent }): Query<Callback>,
) -> laravel::Result<Redirect> {
    let state = session.pull::<String>("slack_state");
    laravel::abort_unless(state.as_deref() == Some(sent.as_str()), 403)?;

    let installation = slack::install(&code).await?;

    let mut team = Team::find_or_fail(user.team_id).await?;

    update!(team {
        slack_channel_id: installation.webhook.map(|webhook| webhook.channel_id),
        slack_bot_token: installation.bot_token,
    })
    .await?;

    Ok(Redirect::to("/settings/notifications"))
}
```

Если клиент отменит операцию, Slack вернёт его с параметром запроса `error` вместо `code`, поэтому callback вернёт ответ с кодом `400`.

Зарегистрируйте оба обработчика в `routes::web` для аутентифицированных пользователей, чтобы срабатывал middleware сессии. Допустим, обработчики находятся в `http::handlers::slack_app`:

```rust
use laravel::auth::Authenticate;

pub fn routes(route: &mut Router) {
    route.middleware(Authenticate).group(|route| {
        route.get("/slack/connect", slack_app::connect);
        route.get("/slack/callback", slack_app::callback);
    });
}
```

Затем на странице настроек команды добавьте кнопку **Add to Slack**, которая ведёт на первый маршрут:

```html
<a href="/slack/connect">Add to Slack</a>
```

<a name="routing-to-an-installation"></a>
#### Маршрутизация в подключённое рабочее пространство

Когда команда подключит своё рабочее пространство, обновите реализацию `ReceivesSlack`, чтобы при отправке каждого уведомления использовать для аутентификации собственный token бота этой команды вместо общего `SLACK_BOT_TOKEN`. Тип столбца `slack_bot_token` — `Encrypted<String>`, поэтому Laravel автоматически расшифровывает значение при загрузке модели. Его можно передать сразу в `.token(...)`:

```rust
use laravel::notification::ReceivesSlack;
use laravel::slack::Route;

impl ReceivesSlack for Team {
    fn slack_route(&self) -> Option<Route> {
        Some(
            Route::channel(self.slack_channel_id.as_deref()?)
                .token(self.slack_bot_token.as_ref()?.as_str()),
        )
    }
}
```

Команды часто хотят перенести уведомления в другой канал, например в тот, который они выбрали на странице настроек. Сохраните ID нового канала в `slack_channel_id` и попросите команду пригласить туда приложение с помощью `/invite @YourApp`. Для публичного канала приглашение не нужно, если у приложения есть разрешение `chat:write.public`.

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

Предикат получает объект `SentNotification`. Вызовите `notification()`, чтобы получить исходное уведомление, или `queued()`, чтобы проверить, поставили ли его в queue или отправили сразу. Также можно получить сообщение каждого канала, как показано в следующих разделах. Если канал пропустили, его сообщение — `None`. В этом тесте у Taylor нет номера телефона, поэтому `sent.sms()` возвращает `None`.

В таблице перечислены assertion, доступные в fake. Они учитывают и отправленные уведомления, и уведомления, поставленные в queue:

| Метод | Что проверяет или возвращает |
| --- | --- |
| `assert_sent::<T>()` | Уведомление типа `T` хотя бы раз отправили или поставили в queue |
| `assert_sent_to::<T>(&notifiable)` | Для этого получателя уведомление типа `T` отправили или поставили в queue |
| `assert_sent_to_where::<T>(&notifiable, predicate)` | Уведомление типа `T` для этого получателя удовлетворяет предикату |
| `assert_not_sent_to::<T>(&notifiable)` | Для этого получателя ни одного уведомления типа `T` не отправили и не поставили в queue |
| `assert_sent_where::<T>(predicate)` | Есть уведомление типа `T` для какого-либо получателя, которое удовлетворяет предикату |
| `assert_sent_times::<T>(count)` | Уведомления типа `T` дошли ровно до `count` получателей |
| `assert_not_sent::<T>()` | Ни одного уведомления типа `T` не отправили и не поставили в queue |
| `assert_nothing_sent()` | Ни одного уведомления не отправили и не поставили в queue |
| `sent::<T>()` | Все записи `SentNotification` для уведомлений типа `T` в порядке отправки, вместе с самими уведомлениями |

Пока действует fake для уведомлений, уведомления не попадают в [fake для почты](mail.md#testing) или [fake для SMS](#sending-a-text-without-a-notification). Если fake для уведомлений не включён, оба fake записывают сообщения уведомлений вместе с обычными письмами и SMS.

<a name="testing-mail-notifications"></a>
### Почтовые уведомления

Чтобы проверить письмо, которое получает пользователь, вызовите `mail()` для готового письма после рендеринга или `mailable::<M>()` для mailable, который его сформировал:

```rust
notifications.assert_sent_to_where::<InvoicePaid>(&user, |sent| {
    sent.mail()
        .is_some_and(|email| email.subject() == format!("Invoice #{} is paid", invoice.id))
        && sent.mailable::<InvoicePaidEmail>().is_some_and(|mail| mail.name == user.name)
});
```

<a name="testing-sms-notifications"></a>
### SMS-уведомления

Чтобы проверить SMS, вызовите `sms()`. У пользователя в тесте должен быть номер телефона, иначе Laravel пропустит отправку SMS:

```rust
notifications.assert_sent_to_where::<InvoicePaid>(&user, |sent| {
    sent.sms().is_some_and(|sms| sms.text().contains("Thanks!"))
});
```

<a name="testing-slack-notifications"></a>
### Уведомления в Slack

Чтобы проверить сообщение в Slack, передайте канал `Slack` в `message`. Метод `text()` возвращает текст, который вы передали в `Message::new`, с экранированными символами `&`, `<` и `>`. В этом примере `team` — это `Team` со значением в столбце `slack_channel_id`:

```rust
use laravel::notification::Slack;

notifications.assert_sent_to_where::<InvoicePaid>(&team, |sent| {
    sent.message::<Slack>()
        .is_some_and(|message| message.text().contains(&format!("Invoice #{}", invoice.id)))
});
```

Чтобы проверить блоки сообщения, включите fake для [HTTP-клиента](http-client.md#testing) вместо fake для уведомлений и прочитайте JSON в запросе к `slack.com/api/chat.postMessage`.

<a name="testing-package-channels"></a>
### Каналы из пакетов

Каналы из пакетов работают так же. Передайте канал из пакета в `message`, чтобы получить сообщение того типа, который определён в пакете:

```rust
use discord_notifications::Discord;

notifications.assert_sent_to_where::<InvoicePaid>(&user, |sent| {
    sent.message::<Discord>()
        .is_some_and(|message| message.content.contains(&format!("Invoice #{}", invoice.id)))
});
```
