# Slack

- [Введение](#introduction)
- [Настройка приложения Slack](#setting-up-a-slack-app)
- [Маршрутизация уведомлений](#routing-notifications)
    - [Отправка в своё рабочее пространство](#posting-to-your-own-workspace)
    - [Отправка в рабочие пространства пользователей](#posting-to-your-users-workspaces)
- [Создание сообщений](#writing-messages)
    - [Текст и экранирование](#text-and-escaping)
    - [Блоки](#blocks)
    - [Параметры сообщения](#message-options)
    - [Ограничения Slack](#slacks-limits)
- [Кнопки и меню](#buttons-and-menus)
    - [Приём запросов о взаимодействии](#receiving-interactions)
    - [Создание действий](#writing-actions)
    - [Меню](#menus)
    - [Ответ пользователю](#replying-to-the-user)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Во многих командах уже следят за deploy, платежами и оповещениями о работе сервисов в Slack. Туда же удобно отправлять уведомления. Laravel может отправлять в Slack [уведомления](notifications.md) в виде сообщений [Block Kit](https://docs.slack.dev/block-kit) с секциями, полями, изображениями и интерактивными кнопками. Кнопки вызывают код приложения напрямую. Например, из оповещения об оплате можно вернуть платёж по счёту.

Допустим, в приложении есть модель `Team`. Это уведомление сообщает команде, что deploy её сайта завершён:

```rust
use laravel::notification;
use laravel::slack::{self, Button, Message, Section};

pub struct Deployed {
    pub site: String,
    pub commit: String,
    pub url: String,
}

#[notification]
impl Deployed {
    fn slack(&self, _team: &Team) -> Message {
        Message::new(format!("{} was deployed", self.site))
            .header("Deployment finished")
            .section(Section::new(slack::markdown!(
                "Deployed `{}` to *{}*.",
                self.commit,
                self.site,
            )))
            .actions([Button::link("View deployment", &self.url).primary()])
    }
}
```

[Настройте приложение Slack](#setting-up-a-slack-app) и укажите для команды [маршрут в Slack](#routing-notifications). После этого отправьте уведомление вызовом `notification::to(&team).send(deployed)`.

<a name="setting-up-a-slack-app"></a>
## Настройка приложения Slack

Прежде чем отправлять сообщения в Slack, создайте приложение Slack. Оно будет ботом, который публикует ваши сообщения. Укажите его token в `SLACK_BOT_TOKEN`. Чтобы отправлять сообщения в своё рабочее пространство, например оповещения для своей команды:

1. Откройте [список приложений](https://api.slack.com/apps), выберите **Create New App**, затем **From scratch**. Задайте имя приложения и выберите своё рабочее пространство.
2. Откройте **OAuth & Permissions**. В разделе **Bot Token Scopes** добавьте `chat:write`.
3. Выберите **Install to Workspace**, затем **Allow**.
4. Скопируйте **Bot User OAuth Token**, который начинается с `xoxb-`, в `SLACK_BOT_TOKEN`.
5. Пригласите приложение в каждый канал, куда оно будет отправлять сообщения. Введите в канале `/invite @YourApp`.

Чтобы отправлять сообщения в любой открытый канал без приглашения, добавьте также разрешение `chat:write.public`. В закрытые каналы приложение нужно приглашать всегда.

Если сообщения содержат кнопки или меню, также задайте `SLACK_SIGNING_SECRET` для [приёма запросов о взаимодействии](#receiving-interactions). Если приложение отправляет сообщения только в рабочие пространства клиентов, храните отдельный token для каждого рабочего пространства и оставьте `SLACK_BOT_TOKEN` незаданным. Настройка описана в разделе об [отправке в рабочие пространства пользователей](#posting-to-your-users-workspaces).

<a name="routing-notifications"></a>
## Маршрутизация уведомлений

Получатели уведомлений реализуют trait `ReceivesSlack`, чтобы указать, куда доставлять их сообщения в Slack.

<a name="posting-to-your-own-workspace"></a>
### Отправка в своё рабочее пространство

Допустим, в таблице команд есть столбец `slack_channel_id`, который допускает NULL:

```rust
use laravel::notification::ReceivesSlack;
use laravel::slack::Route;

impl ReceivesSlack for Team {
    fn slack_route(&self) -> Option<Route> {
        self.slack_channel_id.as_deref().map(Route::channel)
    }
}
```

Если `slack_route` возвращает `None`, сообщения в Slack получателю не отправляются. В этом примере так происходит, когда команда ещё не выбрала канал.

`Route::channel` принимает ID канала, например `C0123ABCDEF`, или его имя, например `#ops`. Лучше указывать ID: он по-прежнему действует после переименования канала. В Slack ID указан внизу окна со сведениями о канале. Если передать ID пользователя, например `U0123ABCDEF`, сообщение попадёт в личную переписку этого пользователя с вашим приложением. Для этого в настройках приложения Slack включите **Messages Tab** в разделе **App Home**.

Если не нужно выбирать каналы динамически или управлять token бота, с помощью `Route::webhook` можно направлять уведомления во [входящий webhook](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks) Slack. Так клиенты смогут вставить URL webhook в настройки уведомлений, а вы сможете отправлять внутренние оповещения без настройки `SLACK_BOT_TOKEN`:

```rust
use laravel::notification::ReceivesSlack;
use laravel::slack::Route;

impl ReceivesSlack for Team {
    fn slack_route(&self) -> Option<Route> {
        self.slack_webhook_url.as_deref().map(Route::webhook)
    }
}
```

Каждый входящий webhook привязан к каналу, который выбрали при создании webhook в Slack. Laravel отправляет все сообщения прямо в этот канал. Token бота позволяет отправлять сообщения в произвольные каналы и менять имя и значок отправителя. У входящих webhook этих возможностей нет.

<a name="posting-to-your-users-workspaces"></a>
### Отправка в рабочие пространства пользователей

Если платформа отправляет уведомления клиентам, например сообщает о deploy в канале каждой команды, её приложение нужно установить в рабочем пространстве каждого клиента. Клиент добавляет приложение через OAuth в Slack, и ваше приложение получает token бота для этого рабочего пространства.

<a name="distributing-your-app"></a>
#### Распространение приложения

1. В настройках приложения откройте **OAuth & Permissions**. В разделе **Redirect URLs** добавьте URL для callback, например `https://example.com/slack/callback`. URL должен использовать HTTPS.
2. Добавьте разрешения для token бота, которые нужны вашему приложению, например `chat:write` и `incoming-webhook`. Если запрошено разрешение `incoming-webhook`, пользователь при добавлении приложения выбирает канал на экране подтверждения доступа в Slack.
3. Откройте **Manage Distribution** и включите публичное распространение. После этого приложение можно будет добавить в другие рабочие пространства даже без размещения в Slack Marketplace.
4. Скопируйте **Client ID** и **Client Secret** из раздела **Basic Information** и добавьте их в файл `.env`:

```ini
SLACK_CLIENT_ID=1234567890.1234567890
SLACK_CLIENT_SECRET=your-client-secret
```

Laravel считывает оба значения в конфигурацию `slack`. Функции `slack::authorize_url` и `slack::install` используют их автоматически.

<a name="adding-the-app-to-a-workspace"></a>
#### Добавление приложения в рабочее пространство

Для добавления приложения нужны два обработчика. Первый перенаправляет клиента в Slack, а второй принимает запрос, когда Slack перенаправляет клиента обратно. Первый сохраняет в сессии случайное значение `state`, а второй его проверяет. Так сторонний сайт не сможет подключить собственное рабочее пространство к команде вашего клиента.

Допустим, в таблице пользователей есть столбец `team_id`, а в модели `Team` объявлены столбец `slack_channel_id`, который допускает NULL, и [зашифрованный](encryption.md#encrypting-model-columns) столбец `slack_bot_token: Option<Encrypted<String>>`. Функция `slack::authorize_url` формирует URL экрана подтверждения доступа в Slack с ID клиента OAuth, запрошенными разрешениями и значением `state`. Когда клиент подтвердит добавление приложения, функция `slack::install` обменяет код, полученный от Slack, на token бота для рабочего пространства и данные о канале, который выбрал клиент. Callback сохранит token и ID канала в записи команды:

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

Если клиент отменяет добавление, Slack перенаправляет его обратно и передаёт в строке запроса параметр `error` вместо `code`. В этом случае callback отвечает кодом `400`.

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

Затем добавьте на страницу настроек команды кнопку **Add to Slack**, которая ведёт на первый маршрут:

```html
<a href="/slack/connect">Add to Slack</a>
```

<a name="routing-to-an-installation"></a>
#### Маршрутизация для установленного приложения

Когда команда подключит своё рабочее пространство, обновите реализацию `ReceivesSlack`. Для аутентификации при отправке каждого уведомления используйте token бота этой команды вместо глобального `SLACK_BOT_TOKEN`. Столбец `slack_bot_token` имеет тип `Encrypted<String>`, поэтому Laravel автоматически расшифровывает его значение при загрузке модели. Его можно передать прямо в `.token(...)`:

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

Позже команды часто хотят получать сообщения в другом канале, например в том, который выберут на вашей странице настроек. Сохраните ID нового канала в `slack_channel_id` и попросите команду пригласить туда ваше приложение командой `/invite @YourApp`. Если у приложения есть разрешение `chat:write.public`, для открытого канала приглашение не нужно.

<a name="writing-messages"></a>
## Создание сообщений

Метод уведомления `slack` возвращает `slack::Message` с резервным текстом. Slack показывает этот текст в уведомлениях на компьютерах и мобильных устройствах, а программы экранного доступа получают его вместо блоков. Следите, чтобы он передавал то же содержание, что и блоки:

```rust
use laravel::slack::Message;

let message = Message::new("Invoice #42 was paid by Taylor");
```

<a name="text-and-escaping"></a>
### Текст и экранирование

Slack воспринимает `&`, `<` и `>` как разметку. Например, `<!channel>` оповещает весь канал, а `<https://example.com|click>` создаёт ссылку. Laravel экранирует эти символы во всех строках, которые вы передаёте в сообщение. Поэтому клиент, который указал себе имя `<!channel>`, не сможет оповестить весь ваш канал. Остальное форматирование Slack в строках работает как обычно, например `*bold*`, `_italic_` и `` `code` ``.

Чтобы отправлять упоминания, ссылки и даты, сформируйте `slack::Markdown`. Laravel отправляет его без изменений:

| Функция | Что возвращает |
| --- | --- |
| `slack::markdown!("*{}* paid", name)` | Markdown, отформатированный по правилам `format!`. Подставляемые аргументы экранируются, кроме аргументов типа `Markdown` |
| `slack::mention(user_id)` | Упоминание, которое оповещает пользователя, например `<@U0123ABCDEF>` |
| `slack::link(url, label)` | Ссылка с экранированным текстом |
| `slack::date(timestamp)` | Дата и время, которые каждый читатель видит в своём часовом поясе |
| `Markdown::raw(markup)` | Разметка, написанная вручную, например `<!here>` |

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

Никогда не передавайте в `Markdown::raw` текст, который ввели пользователи.

<a name="blocks"></a>
### Блоки

![Сообщение в Slack об оплате счёта с полями суммы и тарифа и кнопками для просмотра счёта и перехода в раздел платежей](images/slack-invoice-paid.webp)

Вызывайте методы добавления блоков у `Message` цепочкой, чтобы расположить [элементы Block Kit](https://docs.slack.dev/reference/block-kit/block-elements) сверху вниз в нужном порядке:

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
| `section(section)` | Секцию `Section` или текст для неё |
| `divider()` | Линию между блоками |
| `image(url, alt_text)` | Изображение |
| `actions(elements)` | Кнопки и меню рядом друг с другом |
| `context(elements)` | Текст мелким шрифтом и изображения |
| `block(block)` | Любой блок. Для блоков без билдера можно передать `serde_json::Value`, например для `rich_text` |

`Section` может содержать текст в формате Markdown, до десяти полей в двух столбцах и один дополнительный элемент (кнопку, меню или изображение). `actions` и `context` принимают массив элементов одного типа. Если типы разные, передайте кортеж, например `.context((Image::new(avatar_url, "Taylor"), "Deployed by Taylor"))`.

Чтобы кнопка открывала URL, используйте `Button::link(label, url)`, а чтобы запускала [интерактивное действие](#writing-actions) — `Button::action(label, action)`. Добавьте к цепочке вызовов `.primary()` для зелёной кнопки, `.danger()` для красной или `.confirm("Refund $1,200?")`, чтобы перед запуском действия требовалось подтверждение.

> [!NOTE]
> Чтобы посмотреть, как выглядит сообщение, пока вы его составляете, выведите `message.builder_url()`. По этому URL откроется Block Kit Builder от Slack с уже загруженными блоками сообщения.

<a name="message-options"></a>
### Параметры сообщения

Помимо блоков, в `Message` можно настроить ответы в ветках и предпросмотр ссылок. Вызовите `thread(ts)`, чтобы ответить в существующей ветке, `reply_broadcast()`, чтобы также отправить ответ в канал, и `unfurl_links(false)` или `unfurl_media(false)`, чтобы отключить автоматический предпросмотр.

Чтобы отправить сообщение под другим именем или с другим значком, например от имени «Deploy bot» со значком ракеты, вызовите `username(name)`, `icon_emoji(":rocket:")` или `icon_url(url)`. Для этих методов нужно разрешение `chat:write.customize`. При отправке через webhook эти настройки игнорируются:

```rust
use laravel::slack::Message;

Message::new("Deploy finished.")
    .thread(&self.thread_ts)
    .unfurl_links(false)
    .username("Deploy bot")
    .icon_emoji(":rocket:")
```

<a name="slacks-limits"></a>
### Ограничения Slack

Slack отклоняет сообщения, которые превышают ограничения Block Kit. Например, в сообщении может быть до 50 блоков, в тексте секции — до 3 000 символов, а в надписи на кнопке — до 75 символов. Laravel проверяет эти ограничения перед отправкой каждого сообщения, поэтому превышение ограничения вызовет ошибку уже в тестах, а не только в production.

Если Slack отклоняет сообщение по другой причине, отправка завершается с ошибкой Slack, например `channel_not_found` или `not_in_channel`.

<a name="buttons-and-menus"></a>
## Кнопки и меню

Некоторые сообщения предлагают выполнить действие. Например, в оповещении об оплате может быть кнопка **Refund**, а в сообщении об инциденте — меню для выбора приоритета. Когда кто-то нажимает кнопку или выбирает пункт меню, Slack отправляет запрос вашему приложению. Laravel проверяет подпись Slack, затем запускает действие кнопки. Оно может обновить сообщение или ответить тому, кто нажал кнопку.

<a name="receiving-interactions"></a>
### Приём запросов о взаимодействии

Endpoint для приёма запросов о взаимодействии нужно настраивать, только если в сообщениях Slack есть кнопки, запускающие действия (`Button::action`), или меню. Если вы отправляете только уведомления без возможности ответить или кнопки со ссылками (`Button::link`), этот шаг можно пропустить.

1. Добавьте маршрут для `slack::interactions` в `routes::api`. Для маршрутов из этого файла защита от CSRF не применяется:

    ```rust
    use laravel::slack;

    pub fn routes(route: &mut Router) {
        route.post("/slack/interactions", slack::interactions);
    }
    ```

2. В настройках приложения откройте **Interactivity & Shortcuts** и включите **Interactivity**. В поле **Request URL** укажите URL маршрута, например `https://example.com/api/slack/interactions`. Если включён **Socket Mode**, сначала отключите его в разделе **Settings**: `slack::interactions` принимает запросы по HTTP.
3. Скопируйте **Signing Secret** из раздела **Basic Information** в `SLACK_SIGNING_SECRET`.

Slack ожидает ответа в течение трёх секунд, поэтому `slack::interactions` отправляет каждое действие в queue и сразу отвечает. [Запустите queue worker](queues.md#running-the-worker) или при разработке задайте `QUEUE_CONNECTION=sync`, чтобы действия выполнялись синхронно во время обработки запроса.

<a name="writing-actions"></a>
### Создание действий

Действие — это сериализуемая структура. Атрибутом `#[slack::action]` помечают её блок `impl`, в котором определён асинхронный метод `handle`. Laravel находит действия автоматически, если их модуль объявлен в `src/lib.rs`. Поэтому действие можно определить прямо рядом с уведомлением, которое выводит кнопку для этого действия (например, в `src/notifications/`). По мере роста приложения действия можно собрать в отдельном модуле `src/slack/`.

Допустим, в таблице пользователей есть столбцы `slack_id` и `is_admin`, а в таблице счетов — столбец `refunded_at`. Все три столбца допускают NULL. Это действие возвращает платёж по счёту, когда администратор нажимает кнопку:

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

Привяжите действие к кнопке, и Slack будет передавать его обратно при каждом нажатии:

```rust
use laravel::slack::Button;

Button::action("Refund", Refund { invoice_id: 42 }).danger().confirm("Refund $1,200?")
```

`handle` принимает `self`, а также может принимать `&Interaction`, сервисы `Inject<T>` и секции конфигурации `Section<T>`. Метод возвращает `()` или `laravel::Result<()>`.

Сообщение хранит поля действия, поэтому оставляйте в них только ID, а остальные данные загружайте в `handle`. Никто не может изменить эти поля, потому что Slack подписывает каждый запрос. Нажать кнопку при этом может любой, кто видит сообщение. Всегда проверяйте в `handle`, что у нажавшего есть право выполнить действие, как в примере с `Refund` выше.

Действия выполняются как [job в queue](queues.md), поэтому `#[slack::action]` принимает те же параметры, что и [`#[job]`](queues.md#job-options), например `queue`, `tries` и постоянное имя `name`:

```rust
#[slack::action(name = "refund", queue = "slack", tries = 3)]
impl Refund {
    async fn handle(self, interaction: &Interaction) -> laravel::Result<()> {
        // ...
    }
}
```

> [!NOTE]
> Чтобы заполнить `slack_id` пользователя, большинство приложений ищут ID по адресу электронной почты методом [`users.lookupByEmail`](https://docs.slack.dev/reference/methods/users.lookupByEmail) из Slack Web API и хранят его в записи пользователя либо сохраняют его, когда пользователь подключает аккаунт Slack через OAuth. Для вызова метода боту нужно разрешение `users:read.email`.

<a name="menus"></a>
### Меню

Интерактивное меню можно добавить в блок `actions` или разместить рядом с текстом секции с помощью `Section::accessory`.

`Select` показывает выпадающее меню, в котором можно задать до 100 пунктов. Все пункты связаны с действиями одного типа. При выборе пункта соответствующее действие отправляется на выполнение. Допустим, в вашем приложении определено действие `SetPriority` с полем `incident_id` и перечислением `Level`:

```rust
use laravel::slack::{Message, Select};

let priority = Select::new("Set priority")
    .option("Low", SetPriority { incident_id: 7, level: Level::Low })
    .option("High", SetPriority { incident_id: 7, level: Level::High });

Message::new("Incident #7 opened").actions([priority])
```

Если вместо полноценного выпадающего меню нужна компактная кнопка «⋯», используйте `Overflow`, в который можно добавить до пяти пунктов. Для второстепенных действий его удобно использовать вместе с `Section::accessory`:

```rust
use laravel::slack::{Overflow, Section};

let menu = Overflow::new()
    .option(
        "Acknowledge",
        ManageIncident { incident_id: 7, action: IncidentAction::Acknowledge },
    )
    .option("Close", ManageIncident { incident_id: 7, action: IncidentAction::Close });

Section::new("Incident *#7*: API latency spike").accessory(menu)
```

Чтобы пользователь мог выбрать участника рабочего пространства, используйте `UsersSelect` и передайте действие, которое нужно отправить на выполнение:

```rust
use laravel::slack::{Message, UsersSelect};

Message::new("Incident #7 opened").actions([
    UsersSelect::new("Assign to...", AssignIncident { incident_id: 7 }),
])
```

В методе действия `handle` вызовите `interaction.selected_user()`, чтобы получить ID выбранного пользователя в Slack:

```rust
if let Some(slack_user_id) = interaction.selected_user() {
    // Assign the incident...
}
```

Аналогично `ConversationsSelect` позволяет выбрать канал или переписку в рабочем пространстве Slack. Внутри `handle` метод `interaction.selected_conversation()` возвращает ID выбранного канала или переписки:

```rust
use laravel::slack::{ConversationsSelect, Message};

Message::new("Incident #7 opened").actions([
    ConversationsSelect::new("Forward to channel...", ForwardIncident { incident_id: 7 }),
])
```

<a name="replying-to-the-user"></a>
### Ответ пользователю

`Interaction` отправляет ответ по URL, который Slack передаёт вместе с payload каждого взаимодействия, поэтому token бота не нужен.

Чтобы отправить временное сообщение, которое увидит только пользователь, нажавший кнопку или выбравший пункт меню, вызовите `reply`:

```rust
interaction.reply("Only admins can refund invoices.").await?;
```

Чтобы заменить исходное сообщение с кнопкой или меню, вызовите `update`. Оба метода, `reply` и `update`, принимают обычный текст, `slack::Markdown` или полноценное сообщение `slack::Message` с блоками:

```rust
use laravel::slack::{Message, Section};

interaction
    .update(
        Message::new("Invoice #42 refunded")
            .section(Section::new("Invoice *#42* has been refunded.")),
    )
    .await?;
```

Чтобы удалить исходное сообщение целиком, вызовите `delete`:

```rust
interaction.delete().await?;
```

Slack позволяет отправить до пяти ответов на одно взаимодействие в течение 30 минут. После этого отправляйте обычное уведомление.

<a name="testing"></a>
## Тестирование

В тестах можно убедиться, что уведомления Slack отправляются с ожидаемым содержимым, не публикуя их в реальном рабочем пространстве. [Fake для уведомлений](notifications.md#testing) записывает сообщения Slack наряду с уведомлениями по другим каналам, а `message::<Slack>()` возвращает сформированное сообщение:

```rust
use laravel::model::create;
use laravel::notification::{self, Slack};
use laravel::testing::prelude::*;

#[laravel::test]
async fn deploying_notifies_the_team(app: Application) -> laravel::Result<()> {
    let team = create!(Team { name: "Forge", slack_channel_id: "C0123ABCDEF" }).await?;

    let notifications = notification::fake();

    app.post(format!("/teams/{}/deployments", team.id)).await.assert_ok();

    notifications.assert_sent_to_where::<Deployed>(&team, |sent| {
        sent.message::<Slack>().is_some_and(|message| message.text().contains("was deployed"))
    });

    Ok(())
}
```

Если сообщение превышает [ограничения Slack](#slacks-limits), тест завершится ошибкой, как и при реальной отправке. Чтобы проверить, какой JSON получает Slack, включите fake для [HTTP-клиента](http-client.md#testing) и прочитайте тело запроса к `slack.com/api/chat.postMessage`.
