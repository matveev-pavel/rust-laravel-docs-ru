# Почта

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Mailer](#mailers)
    - [Resend](#resend)
        - [Шаблоны и темы подписки](#transport-options)
    - [Amazon SES](#amazon-ses)
    - [Переключение на резервный mailer](#failing-over)
    - [Настройка собственных mailer](#defining-your-own-mailers)
- [Создание mailable](#writing-mailables)
    - [Сборка сообщения вручную](#building-the-message-yourself)
- [Представления писем](#mail-views)
    - [Компоненты писем](#mail-components)
    - [Текстовые версии](#plain-text-versions)
    - [Настройка макета](#customizing-the-layout)
    - [Настройка компонентов](#customizing-the-components)
    - [Предпросмотр писем](#previewing-mail)
- [Отправка писем](#sending-mail)
    - [Получатели](#recipients)
    - [Постановка писем в queue](#queueing-mail)
    - [Отправка в фоне](#sending-in-the-background)
- [Вложения](#attachments)
    - [Встроенные изображения](#inline-images)
- [Трассировка и logging](#tracing-and-logging)
- [Создание транспорта](#writing-a-transport)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Отправка транзакционных писем, например подтверждений заказа и писем для сброса пароля, должна быть простой и предсказуемой. В `laravel::mail` каждому типу письма соответствует структура mailable. Её поля передаются в [представление](views.md) письма, а само письмо отправляется через Resend, Amazon SES или собственный транспорт.

В Laravel нет встроенного SMTP-транспорта, но приложения и пакеты могут добавить его, [реализовав собственный транспорт](#writing-a-transport).

<a name="configuration"></a>
## Конфигурация

В конфигурации почты задаются mailer по умолчанию, отправитель и сами mailer. Для начала задайте эти переменные в `.env`:

| Переменная | Что задаёт | По умолчанию |
| --- | --- | --- |
| `MAIL_MAILER` | Mailer по умолчанию | `log` |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Отправитель для писем, в которых он не указан | Адрес `hello@example.com`, имя из `APP_NAME` |
| `MAIL_QUEUE_CONNECTION`, `MAIL_QUEUE` | Куда попадают [письма при постановке в queue](#queueing-mail) | Соединение для queue и сама queue, заданные по умолчанию |
| `MAIL_TRIES`, `MAIL_BACKOFF` | Сколько раз worker пытается отправить каждое [письмо в queue](#queueing-mail) и сколько секунд ждёт между попытками. Интервалы указываются через запятую | `3` и `10,60` |
| `MAIL_LOGO_URL` | Изображение в [шапке письма](#mail-views) | Изображения нет, поэтому в шапке показывается `APP_NAME` |

<a name="mailers"></a>
### Mailer

Каждый mailer отправляет письма через транспорт:

| Транспорт | Описание |
| --- | --- |
| `resend` | Отправляет письма через [API Resend](#resend). |
| `ses` | Отправляет письма через [Amazon SES](#amazon-ses). Требует feature `ses`. |
| `log` | Записывает каждое письмо в log приложения вместо отправки. |
| `failover` | При [переключении на резервный mailer](#failing-over) пробует mailer по порядку, пока один из них не отправит письмо. |

По умолчанию используется mailer `log`, поэтому новое приложение не отправляет письма, пока вы не выберете провайдера. Оставьте этот mailer для локальной разработки. Он записывает в log отправителя, получателей, тему и текстовое тело каждого письма на уровне `info`, а HTML-тело — на уровне `debug`. Так можно посмотреть, что отправило бы приложение.

Чтобы для одного письма переопределить mailer по умолчанию (например, выбрать `ses`), начните с `mail::mailer` вместо `mail::to`:

```rust
mail::mailer("ses").to(&customer).send(OrderShipped::new(order)?).await?;
```

<a name="resend"></a>
### Resend

Для [Resend](https://resend.com) достаточно ключа API, Cargo feature не нужна. Это самый быстрый способ перейти с mailer `log` на реальную отправку писем. Укажите свой ключ API в `RESEND_API_KEY` и выберите mailer:

```ini
MAIL_MAILER=resend
RESEND_API_KEY=re_123
```

<a name="transport-options"></a>
#### Шаблоны и темы подписки

Resend может хранить оформление письма у себя в виде шаблона и позволяет получателям отписываться от писем по отдельным темам подписки. Метод `with` добавляет опцию, которую читает только транспорт `resend`:

```rust
use laravel::mail::{Message, resend};
use laravel::view::{data, view};

Message::new()
    .subject("Welcome to Acme")
    .with(
        resend::Template::new("welcome")
            .variable("CTA_LINK", "https://acme.test/start"),
    );

Message::new()
    .subject("What's new in October")
    .view(view("mail.changelog", data! { month => "October" }))
    .with(resend::Topic::new("product-updates"));
```

Тело письма берётся из шаблона Resend, поэтому в первом сообщении нет `view`, `html` или `text`. Другие транспорты игнорируют опции Resend, поэтому через SES такое письмо отправить не получится: у письма нет тела.

<a name="amazon-ses"></a>
### Amazon SES

Чтобы отправлять письма через Amazon SES, включите feature `ses` для Laravel в своём `Cargo.toml`:

```toml
laravel-rust = { version = "0.1", features = ["ses"] }
```

Mailer `ses` читает `AWS_DEFAULT_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` и `AWS_SESSION_TOKEN`. Если эти переменные не заданы, он использует настройки AWS SDK по умолчанию, например роль IAM сервера. Если вы подтвердили домен в регионе, отличном от указанного в `AWS_DEFAULT_REGION`, укажите этот регион в `SES_REGION`. Можно также задать `SES_CONFIGURATION_SET`, чтобы каждое письмо отправлялось с указанным набором конфигурации:

```ini
MAIL_MAILER=ses
SES_REGION=eu-west-1
SES_CONFIGURATION_SET=transactional
```

<a name="failing-over"></a>
### Переключение на резервный mailer

Если у провайдера сбой, mailer с резервированием отправляет почту через запасного провайдера. Встроенный mailer `failover` сначала пробует `resend`, затем `ses`. При неудачной попытке он пишет предупреждение в log, прежде чем перейти к следующему mailer. Чтобы включить переключение, выберите этот mailer как используемый по умолчанию:

```ini
MAIL_MAILER=failover
```

Чтобы перебирать mailer в другом порядке или использовать другие, [настройте собственный](#defining-your-own-mailers) mailer `failover`:

```rust
mail.add_mailer("failover", MailerConfig::failover(["ses", "resend"]));
```

<a name="defining-your-own-mailers"></a>
### Настройка собственных mailer

Если нужен дополнительный mailer, например для отправки маркетинговых писем через второй аккаунт Resend, создайте [файл конфигурации](configuration.md#config-files) `src/config/mail.rs`. Возьмите за основу `Mail::from_env`, где уже есть перечисленные выше mailer, и добавьте свой:

```rust
// src/config/mail.rs
use laravel::config::mail::{Mail, Resend};
use laravel::config::{self, Env};

#[config::section]
fn mail(env: &Env) -> Mail {
    let mut mail = Mail::from_env(env);

    mail.add_mailer("marketing", Resend::new(env.require::<String>("RESEND_MARKETING_KEY")));

    mail
}
```

Затем подключите этот файл в `src/config/mod.rs`:

```rust
mod mail;
```

Теперь при отправке можно выбрать mailer по имени с помощью `mail::mailer("marketing")`.

<a name="writing-mailables"></a>
## Создание mailable

Mailable — это структура, которая описывает один тип письма. Обычно её размещают в `src/mail.rs`. Чтобы поля структуры были доступны прямо в представлении письма, добавьте derive `Mailable`. Допустим, в приложении есть [модель](models.md) `Order`:

```rust
use laravel::mail::Mailable;

#[derive(Mailable)]
#[mail(subject = "Your order has shipped")]
pub struct OrderShipped {
    pub order: Order,
    pub url: String,
}
```

Имя представления письма берётся из имени структуры в формате kebab-case, поэтому для `OrderShipped` используется представление `resources/views/mail/order-shipped.html`. Представление обращается к каждому полю по имени (`{{ order.id }}`), поэтому тип поля должен реализовывать `Serialize`.

По умолчанию `#[derive(Mailable)]` формирует HTML-тело письма из этого представления и автоматически создаёт на его основе соответствующую [текстовую версию](#plain-text-versions). Почтовые клиенты и спам-фильтры получают письмо в обоих форматах, а вам не приходится поддерживать два отдельных шаблона.

В `#[mail(..)]` можно задать тему письма, HTML-представление и текстовое представление. Если опустить `subject`, Laravel разобьёт имя структуры на слова (`"Order Shipped"`). В тему можно подставить значения полей структуры, указав заполнители вида `{field}`. Опция `view` переопределяет путь к шаблону по умолчанию:

```rust
#[derive(Mailable)]
#[mail(subject = "Order #{order_id} has shipped", view = "mail.shipped")]
pub struct OrderShipped {
    pub order_id: i64,
    pub url: String,
}
```

Если одних заполнителей для темы письма недостаточно (например, нужно учесть условие или выбрать [форму слова по числу](localization.md#plurals)), определите метод и укажите его в `subject`:

```rust
use laravel::lang;

#[derive(Mailable)]
#[mail(subject = Self::subject)]
pub struct CartReminder {
    pub name: String,
    pub items: u32,
}

impl CartReminder {
    fn subject(&self) -> String {
        lang::choice!(
            self.items,
            ":name, you left :count item in your cart",
            ":name, you left :count items in your cart",
            name = self.name,
        )
    }
}
```

Если вместо сгенерированного текстового тела нужен отдельный текстовый шаблон, укажите `text` вместе с `view`. Чтобы отправить письмо только в текстовом формате, укажите лишь `text`:

```rust
#[derive(Mailable)]
#[mail(
    subject = "Your order has shipped",
    view = "mail.shipped",
    text = "mail.shipped-text",
)]
pub struct OrderShipped {
    pub order: Order,
    pub url: String,
}
```

Если для mailable нужны вычисляемые поля (например, URL маршрута или отформатированная итоговая сумма), определите конструктор структуры. Тогда вызывающему коду не придётся вычислять эти значения при каждой отправке. Поскольку вы создаёте mailable в обработчике или в job, конструктору доступны `route!`, `laravel::config()` и контекст текущего запроса:

```rust
use laravel::prelude::*;

impl OrderShipped {
    pub fn new(order: Order) -> laravel::Result<Self> {
        let url = route!(orders::show, &order)?;

        Ok(Self { order, url })
    }
}
```

Получателей и вложения можно задать прямо в mailable с помощью атрибутов полей. Атрибуты `#[mail(to)]`, `#[mail(cc)]`, `#[mail(bcc)]` и `#[mail(reply_to)]` подходят для полей любого типа, из которого можно получить [адреса получателей](#recipients). Эти поля по-прежнему доступны в шаблоне. Атрибут `#[mail(attach)]` добавляет вложение [`Attachment`](#attachments), не передавая его в шаблон:

```rust
use laravel::mail::{Attachment, Mailable};

#[derive(Mailable)]
pub struct InvoicePaid {
    #[mail(to)]
    pub user: User,
    pub total: String,
    #[mail(attach)]
    pub pdf: Attachment,
}
```

<a name="building-the-message-yourself"></a>
### Сборка сообщения вручную

Если нужны теги, заголовки или сообщение, которое меняется в зависимости от данных, реализуйте `Mailable` вручную. Метод `build` возвращает `Message` для отправки:

```rust
use laravel::mail::{Mailable, Message};
use laravel::prelude::*;
use laravel::view::{data, view};

pub struct OrderShipped {
    pub order: Order,
}

impl Mailable for OrderShipped {
    fn build(&self) -> laravel::Result<Message> {
        let url = route!(orders::show, &self.order)?;

        Ok(Message::new()
            .subject(format!("Order #{} has shipped", self.order.id))
            .view(view("mail.order-shipped", data! { order => self.order, url }))
            .tag("category", "shipping"))
    }
}
```

Для сборки сообщения `Message` предоставляет следующие методы:

| Метод | Что задаёт |
| --- | --- |
| `from` | Отправитель вместо указанного в `MAIL_FROM_ADDRESS`. |
| `reply_to` | Адреса, на которые приходят ответы. |
| `to`, `cc`, `bcc` | Получатели, которые добавляются к указанным при отправке. |
| `subject` | Тема письма. |
| `view` | HTML-тело и текстовое тело, сгенерированное из того же представления. |
| `html`, `text` | Только HTML-тело или только текстовое тело из `View` или строки. |
| `attach` | [Вложение](#attachments). |
| `embed` | [Встроенное изображение](#inline-images). |
| `header` | Пользовательский заголовок, например `List-Unsubscribe`. |
| `tag` | Имя и значение, которые провайдер хранит вместе с письмом для фильтрации и для webhook. |
| `with` | Опция для конкретного провайдера, например [шаблон Resend](#transport-options). |

Метод `build` заимствует экземпляр через `&self`, чтобы [fake для почты](#testing) мог сохранить mailable для assertion в тестах. Передавайте поля по ссылке (`.to(&self.user)` и `.text(&self.summary)`) и при необходимости клонируйте значения, которыми владеет структура. Например, `.attach(self.pdf.clone())` почти не требует затрат, потому что копии `Attachment` используют одни и те же байты.

Тип `Message` сам реализует `Mailable`, поэтому для разового письма можно обойтись без отдельной структуры:

```rust
use laravel::mail::{self, Message};

mail::to("ops@example.com")
    .send(Message::new().subject("Import finished").text("The nightly import finished."))
    .await?;
```

<a name="mail-views"></a>
## Представления писем

Для писем используются обычные [представления](views.md) из каталога `resources/views`. Если унаследовать `laravel::mail.message`, письмо получит стандартный адаптивный макет Laravel. В нём есть фирменная шапка и нижний колонтитул, а логотип или название из `APP_NAME` в шапке ведут на `APP_URL`. Поместите тело письма в блок `content`:

```html
<!-- resources/views/mail/order-shipped.html -->
{% extends "laravel::mail.message" %}
{% import "laravel::mail.components" as mail %}

{% block content %}
    <h1>Your order shipped</h1>
    <p>
        Thanks for shopping with us! We've packed up order #{{ order.id }} and handed it
        to the carrier.
    </p>
    <p>
        Use the tracking link below for the latest updates. It may take a few hours for
        the first scan to appear.
    </p>

    {% call mail.panel() %}
        <strong>Estimated delivery</strong><br>
        {{ order.eta }}
    {% endcall %}

    {{ mail.button("Track your order", url) }}
{% endblock %}
```

Представления писем рендерятся без текущего запроса, поэтому им недоступны сессия, ошибки валидации и данные, переданные через `laravel::view::share`.

Чтобы показать логотип в шапке, укажите общедоступный URL в `MAIL_LOGO_URL`. Используйте PNG высотой 64 пикселя и шириной не более 400 пикселей, поскольку Gmail и Outlook не показывают изображения SVG.

<a name="mail-components"></a>
### Компоненты писем

![Письмо об отправке заказа с диапазоном ожидаемых дат доставки и кнопкой «Отследить заказ»](images/mail-order-shipped.webp)

Встроенные компоненты писем Laravel придают письмам аккуратный современный вид без дополнительной настройки. Они подходят большинству приложений, и вам не придётся вручную править HTML писем и стили в разметке. Импортируйте [компоненты на основе макросов](templates.md#components-with-macros) из `laravel::mail.components` в каждом представлении, где они используются, как в примере выше:

| Компонент | Что показывает |
| --- | --- |
| `mail.button(label, url, color="primary", align="left")` | Ссылка в виде кнопки. По умолчанию кнопка чёрная. Если `color` задан как `"secondary"`, она белая с рамкой. Параметр `align` также принимает `"center"` и `"right"` |
| `{% call mail.panel() %}..{% endcall %}` | Панель, которая выделяет содержимое |
| `{% call mail.table() %}..{% endcall %}` | Обёртка для HTML-элемента `<table>` |
| `{% call mail.subcopy() %}..{% endcall %}` | Мелкий текст под телом письма. Поместите его в блок `subcopy` |
| `mail.header(name, url, logo=none)` | Шапка, которую выводит `laravel::mail.message` |
| `{% call mail.footer() %}..{% endcall %}` | Нижний колонтитул, который выводит `laravel::mail.message` |

В `laravel::mail.message` есть следующие блоки:

| Блок | Содержимое | По умолчанию |
| --- | --- | --- |
| `content` | Тело письма | Пусто |
| `subcopy` | Мелкий текст, например URL кнопки | Пусто |
| `header` | Шапка | `mail.header(app_name, app_url, logo=mail_logo)` |
| `footer` | Нижний колонтитул | `© {{ app_name }}. All rights reserved.` |
| `head` | Дополнительные теги в `<head>` | Пусто |

В каждом представлении письма доступны `app_name`, `app_url` и `mail_logo`. Их значения берутся из `APP_NAME`, `APP_URL` и `MAIL_LOGO_URL` соответственно.

<a name="plain-text-versions"></a>
### Текстовые версии

Некоторые получатели читают письма в виде обычного текста, а спам-фильтры больше доверяют письмам с текстовым телом. Метод `view` создаёт текстовое тело для каждого письма. Он рендерит шаблон с упрощённой разметкой компонентов и преобразует полученный HTML в обычный текст. Письмо о заказе из примера выше будет выглядеть так:

```text
Acme: https://acme.test

Your order shipped
==================

Order #42 is on its way.

    Arriving Friday

Track your order: https://acme.test/orders/42/track

© Acme. All rights reserved.
```

При втором рендеринге переменная `mail_text` имеет истинное значение, поэтому в своих представлениях можно пропустить разметку, которая не нужна в текстовой версии (`{% if not mail_text %}<img src="..." alt="">{% endif %}`). Если хотите написать текстовое тело вручную, передайте представление или строку в `text` либо задайте опцию `text` в mailable с derive.

<a name="customizing-the-layout"></a>
### Настройка макета

Чтобы у всех писем были одинаковые нижний колонтитул, шапка или дополнительные стили CSS, создайте своё базовое представление. Унаследуйте `laravel::mail.message` и переопределите его блоки:

```html
<!-- resources/views/mail/base.html -->
{% extends "laravel::mail.message" %}
{% import "laravel::mail.components" as mail %}

{% block footer %}
    {% call mail.footer() %}
        Acme Inc. · <a href="{{ url('/settings/email') }}">Email preferences</a>
    {% endcall %}
{% endblock %}

{% block head %}
    <style>.content h1 { font-size: 20px; }</style>
{% endblock %}
```

Затем наследуйте своё базовое представление вместо `laravel::mail.message`:

```html
<!-- resources/views/mail/order-shipped.html -->
{% extends "mail.base" %}
{% import "laravel::mail.components" as mail %}

{% block content %}
    <h1>Your order shipped</h1>

    {{ mail.button("Track your order", url) }}
{% endblock %}
```

При генерации текстового тела Laravel тоже использует ваши блоки. С помощью CSS в блоке `head` можно менять оформление заголовков, абзацев, ссылок, списков и таблиц. Цвета компонентов таким способом не изменить: некоторые почтовые клиенты игнорируют блоки `<style>`, поэтому стили компонентов задаются прямо в разметке. Чтобы изменить эти стили, [скопируйте компоненты](#customizing-the-components).

<a name="customizing-the-components"></a>
### Настройка компонентов

Чтобы изменить компоненты или общий каркас письма, скопируйте представление фреймворка из его каталога `resources/views/mail/` в `resources/views/vendor/laravel/mail/`. Сохраните имя файла и внесите изменения в копию. Laravel будет использовать вашу копию вместо своего представления:

| Представление фреймворка | Ваша копия |
| --- | --- |
| `laravel::mail.components` | `resources/views/vendor/laravel/mail/components.html` |
| `laravel::mail.message` | `resources/views/vendor/laravel/mail/message.html` |
| `laravel::mail.layout` | `resources/views/vendor/laravel/mail/layout.html` |

Копия `components.html` заменяет все компоненты сразу, поэтому сохраните и те, которые вы не меняете. Внутри компонента условие `{% if mail_text %}` позволяет выбрать разметку для текстовой версии.

<a name="previewing-mail"></a>
### Предпросмотр писем

Когда вы оформляете письмо, его можно посмотреть прямо в браузере без отправки. Структуры с derive `Mailable` автоматически реализуют `IntoResponse`, поэтому маршрут для разработки может возвращать mailable напрямую:

```rust
use laravel::prelude::*;

pub async fn preview(order: Order) -> laravel::Result<OrderShipped> {
    OrderShipped::new(order)
}
```

Типы `Message` и `Email` тоже реализуют `IntoResponse`. Если mailable реализует `Mailable` вручную (без `#[derive(Mailable)]`), передайте его в `mail::render` и верните сформированный `Email`:

```rust
use laravel::mail::{self, Email};
use laravel::prelude::*;

pub async fn preview(order: Order) -> laravel::Result<Email> {
    mail::render(OrderShipped::new(order)?)
}
```

В обоих случаях выводится HTML-тело письма, если оно есть. Для писем без HTML выводится текстовое тело.

<a name="sending-mail"></a>
## Отправка писем

Чтобы отправить mailable, укажите получателей через `mail::to` и вызовите `queue`, `send` или `send_background`. В большинстве обработчиков стоит ставить письма в queue через `queue`. Тогда HTTP-ответы не будут ждать провайдера почты, а queue worker сможет повторить отправку при временном сбое:

```rust
use laravel::mail;
use laravel::prelude::*;

use crate::mail::OrderShipped;
use crate::models::Order;

pub async fn ship(Params(id): Params<i64>) -> laravel::Result<Redirect> {
    let order = Order::query().with(Order::user).find_or_fail(id).await?;

    // Ship the order...

    mail::to(&order.user).queue(OrderShipped::new(order)?).await?;

    Ok(Redirect::back())
}
```

Метод отправки принимает mailable во владение. Если значение понадобится после отправки, передайте в mailable его клон (`OrderShipped::new(order.clone())?`).

Все три метода доставки сразу рендерят и валидируют письмо, прежде чем вернуть результат. Поэтому об ошибках в шаблоне или недопустимых адресах вы узнаете в месте вызова, ещё до обращения к почтовому провайдеру:

- **`queue`** ставит готовое письмо в [queue](#queueing-mail) и сразу возвращает управление. Письмо доставляют queue worker, а автоматические повторы не теряются даже при сбоях и deploy.
- **`send`** отправляет письмо синхронно и ждёт ответа провайдера. Это удобно в консольной команде или в фоновом job, который уже управляет повторами:

```rust
mail::to(&order.user).send(OrderShipped::new(order)?).await?;
```

- **`send_background`** запускает задачу доставки письма внутри процесса. Метод не ждёт ответа провайдера, и queue worker ему не нужен. При сбое попытка не повторяется, а при перезапуске задача пропадает.

Если в mailable уже указан получатель через `#[mail(to)]`, можно обойтись без `mail::to` и передать mailable напрямую в `mail::queue`, `mail::send` или `mail::send_background`:

```rust
mail::queue(InvoicePaid { user, total, pdf }).await?;
```

<a name="recipients"></a>
### Получатели

Методы `to`, `cc` и `bcc` принимают `&str`, `String`, пару `(email, name)`, `Address`, а также массив, `Vec` или срез из таких значений. Чтобы передавать пользователей напрямую, один раз реализуйте `From<&User> for Address`, например в `src/models/user.rs`:

```rust
use laravel::mail::Address;

impl From<&User> for Address {
    fn from(user: &User) -> Self {
        Address::new(&user.email).with_name(&user.name)
    }
}
```

После этого в методы можно передавать `&User`, загруженные отношения вроде `&order.user` или `&team.members`, строки с адресами, пары `(email, name)` или коллекции таких значений. Всё это принимают `to`, `cc` и `bcc`:

```rust
mail::to(&user);
mail::to(&order.user);
mail::to(("taylor@laravel.com", "Taylor Otwell"));
mail::to(["taylor@laravel.com", "james@laravel.com"]);
mail::to(&user).cc("sales@example.com").bcc("audit@example.com");
```

То же преобразование работает для [`Authenticated<User>`](authentication.md#retrieving-the-logged-in-user), поэтому обработчики могут отправлять письма вошедшему пользователю напрямую. Допустим, в приложении определён mailable `Welcome`:

```rust
use laravel::auth::Authenticated;

pub async fn resend_welcome(user: Authenticated<User>) -> laravel::Result<&'static str> {
    mail::to(&user).queue(Welcome).await?;

    Ok("We've sent the welcome email again.")
}
```

<a name="queueing-mail"></a>
### Постановка писем в queue

При вызове `queue` письмо отправляет [queue worker](queues.md#running-the-worker). Он повторяет попытку при сбое у провайдера. Прежде чем дождаться результата, можно отложить отправку письма и указать, куда поставить job. Вот как это выглядит в обработчике `ship` из примера выше:

```rust
use laravel::time::ToSpan;

mail::to(&order.user)
    .queue(OrderShipped::new(order)?)
    .delay(10.minutes())
    .on_connection("redis")
    .on_queue("mail")
    .await?;
```

Worker делает три попытки отправить каждое письмо из queue. Перед второй попыткой он ждёт 10 секунд, перед третьей — минуту. Если почтовый провайдер не восстановит работу за это время, job для письма [завершится ошибкой](queues.md#failed-jobs), и клиент не получит письмо. Чтобы worker продолжал попытки дольше, задайте `MAIL_TRIES` и `MAIL_BACKOFF` в `.env`. Эти переменные действуют для всех писем в queue, включая письма для сброса пароля и подтверждения адреса, которые отправляет Laravel:

```ini
MAIL_TRIES=8
MAIL_BACKOFF=10,60,600
```

С этими настройками worker ждёт 10 секунд перед второй попыткой, минуту перед третьей и по 10 минут перед каждой оставшейся. Чтобы задать другие значения для отдельного письма, вызовите `tries` и `backoff` при постановке письма в queue:

```rust
mail::to(&order.user)
    .queue(OrderShipped::new(order)?)
    .tries(5)
    .backoff([30.seconds(), 5.minutes()])
    .await?;
```

Laravel рендерит письмо при постановке в queue и шифрует его ключом приложения. Так ссылки для сброса пароля и другие секреты остаются защищёнными в queue. Как и любой job, письмо ждёт commit текущей [транзакции базы данных](queues.md#database-transactions). При откате письмо отбрасывается.

Содержимое письма не меняется после постановки в queue, поэтому в отложенном письме будут данные заказа на момент постановки. Если письмо должно содержать данные на момент отправки, отправьте в queue собственный [job](queues.md), который загрузит данные и вызовет `send`:

```rust
use laravel::mail;
use laravel::queue::{Queueable, job};

#[derive(Queueable)]
pub struct SendDeliveryUpdate {
    pub order_id: i64,
}

#[job]
impl SendDeliveryUpdate {
    async fn handle(self) -> laravel::Result<()> {
        let order = Order::query()
            .with(Order::user)
            .find_or_fail(self.order_id)
            .await?;

        mail::to(&order.user).send(OrderShipped::new(order)?).await?;

        Ok(())
    }
}
```

<a name="sending-in-the-background"></a>
### Отправка в фоне

Если нужно отправить письмо, не дожидаясь ответа почтового провайдера и не запуская queue worker, вызовите `send_background`. В отличие от `send` и `queue`, метод `send_background` синхронный (без `.await`), поскольку сразу рендерит письмо и передаёт доставку фоновой задаче внутри процесса:

```rust
mail::to(&order.user).send_background(OrderShipped::new(order)?)?;
```

При вызове внутри транзакции базы данных фоновая отправка ждёт commit транзакции и только потом доставляет письмо. О любых ошибках доставки Laravel сообщает автоматически. Фоновые задачи не сохраняются, поэтому при сбое они не запускаются повторно и пропадают при перезапуске процесса или при deploy. Для писем, которые нужно доставить надёжно, используйте [`queue`](#queueing-mail).

<a name="attachments"></a>
## Вложения

Чтобы прикрепить файлы к mailable с derive, добавьте поле типа `Attachment` с атрибутом `#[mail(attach)]`. Либо добавьте в цепочку вызов `.attach(..)`, если [собираете `Message` вручную](#building-the-message-yourself):

```rust
use laravel::mail::{self, Attachment, Mailable};

#[derive(Mailable)]
#[mail(subject = "Invoice #{number}")]
pub struct InvoicePaid {
    pub number: i64,
    #[mail(attach)]
    pub invoice: Attachment,
    #[mail(attach)]
    pub terms: Attachment,
}

mail::to(&user)
    .queue(InvoicePaid {
        number,
        invoice: Attachment::from_bytes(pdf, format!("Invoice-{number}.pdf")),
        terms: Attachment::from_path("resources/terms.pdf"),
    })
    .await?;
```

Общий размер вложений письма не должен превышать 25 МиБ. Вызовите `.name(..)` и `.content_type(..)` в цепочке для любого `Attachment`, чтобы переопределить имя файла и MIME-тип, которые увидит получатель. По умолчанию имя берётся из пути или URL, а MIME-тип определяется по расширению файла.

#### Вложения с диска и по URL

Чтобы прикрепить файл, который поставляется вместе с приложением, используйте `Attachment::from_path` и укажите путь относительно корневого каталога приложения. Чтобы прикрепить удалённый файл по HTTPS, используйте `Attachment::from_url`. Оба метода считывают файл при отправке письма:

```rust
let terms = Attachment::from_path("resources/terms.pdf");

let guide = Attachment::from_url("https://acme.test/guides/onboarding.pdf")
    .name("Onboarding.pdf")
    .content_type("application/pdf");
```

#### Вложения из памяти и загруженные файлы

Используйте `Attachment::from_bytes`, если содержимое файла уже в памяти (например, в виде сгенерированного `Vec<u8>` или `String`). Метод `Attachment::from_upload` прикрепляет [загруженный файл](requests.md#files), например из поля `receipt` формы, прошедшей валидацию:

```rust
let invoice = Attachment::from_bytes(pdf, format!("Invoice-{number}.pdf"));

let receipt = Attachment::from_upload(&form.receipt).await?;
```

#### Вложения из хранилища

Чтобы прикрепить файл с диска или из S3, используйте `Attachment::from_storage` для [диска хранилища](filesystem.md) по умолчанию или `Attachment::from_storage_disk`.

Методы `from_bytes` и `from_upload` сериализуют все байты файла в payload для job, когда письмо ставится в queue. Для вложения из хранилища в job сохраняется только путь к файлу, а worker читает сам файл при отправке письма. Если вы ставите в queue письмо с большим вложением, сначала сохраните загруженный файл на общем диске, а затем прикрепите его через `from_storage_disk`:

```rust
use laravel::auth::Authenticated;
use laravel::http::UploadedFile;
use laravel::mail::{self, Attachment, Mailable};
use laravel::prelude::*;

#[derive(Mailable)]
pub struct ContractReceived {
    #[mail(attach)]
    pub contract: Attachment,
}

#[laravel::input]
#[validate(authenticated)]
pub struct StoreContract {
    #[validate(required, mimes("pdf"))]
    contract: UploadedFile,
}

pub async fn store(
    user: Authenticated<User>,
    Valid(form): Valid<StoreContract>,
) -> laravel::Result<Redirect> {
    let path = form.contract.store("mail-attachments").disk("s3").await?;

    mail::to(&user)
        .queue(ContractReceived {
            contract: Attachment::from_storage_disk("s3", path)
                .name("Contract.pdf"),
        })
        .await?;

    Ok(Redirect::back())
}
```

Метод `store` генерирует случайное имя файла, поэтому добавьте в цепочку `.name(..)`, чтобы получатель увидел понятное имя. Убедитесь, что файл останется на диске до завершения отправки письма и всех повторных попыток. Старые вложения можно удалять по правилу жизненного цикла хранилища или с помощью [задачи по расписанию](scheduling.md).

<a name="inline-images"></a>
### Встроенные изображения

Чтобы показать изображение прямо в письме, а не во вложении, встройте его через `embed` и задайте идентификатор содержимого. В HTML-теле или представлении письма укажите URL с `cid:`, чтобы показать изображение:

```rust
use laravel::mail::{Attachment, Message};

Message::new()
    .subject("Welcome to Acme")
    .embed("logo", Attachment::from_path("resources/images/logo.png"))
    .html(r#"<img src="cid:logo" alt="Acme"><p>Thanks for signing up.</p>"#)
```

<a name="tracing-and-logging"></a>
## Трассировка и logging

Laravel [трассирует](tracing.md) каждое письмо в двух span: `mail.render` и `mail.send`. В этих span указаны тип mailable, mailer и идентификаторы. Адреса, темы и тела писем в span не попадают. Job, который отправляет письмо из queue, продолжает trace кода, поставившего туда это письмо. После каждой успешной отправки Laravel также делает запись уровня `debug` с источником `laravel::mail`, как описано в разделе [«Записи фреймворка в log»](logging.md#framework-log-lines).

<a name="writing-a-transport"></a>
## Создание транспорта

Чтобы отправлять письма через другого провайдера, реализуйте trait `laravel::mail::Transport`. Например, этот транспорт для Postmark использует [HTTP-клиент](http-client.md) Laravel, поэтому его легко тестировать с помощью fake для HTTP-запросов:

```rust
use laravel::http::client;
use laravel::mail::{Email, SentMessage, Transport};
use serde::Deserialize;
use serde_json::json;

pub struct PostmarkTransport {
    pub token: String,
}

#[derive(Deserialize)]
struct Accepted {
    #[serde(rename = "MessageID")]
    id: String,
}

impl Transport for PostmarkTransport {
    async fn send(&self, email: &Email) -> laravel::Result<SentMessage> {
        let to: Vec<String> = email.to().iter().map(ToString::to_string).collect();

        let accepted: Accepted = client::post("https://api.postmarkapp.com/email")
            .header("X-Postmark-Server-Token", &self.token)
            .json(json!({
                "From": email.from().to_string(),
                "To": to.join(","),
                "Subject": email.subject(),
                "HtmlBody": email.html(),
                "TextBody": email.text(),
            }))
            .ensure_successful()
            .await?
            .json()?;

        Ok(SentMessage::new(accepted.id))
    }
}
```

Транспорт получает письмо, которое Laravel уже отрендерил и валидировал. Возвращайте ошибки провайдера из `send`, чтобы queue worker повторял неудачные попытки доставки. Ответ `4xx` от `ensure_successful`, кроме `408`, `409` или `429`, сразу завершает отправку с ошибкой. Повторной попытки не будет, потому что на повторный запрос придёт тот же отказ.

Некоторые провайдеры принимают запрос и отвечают кодом `200`, а в теле ответа сообщают, что не могут доставить письмо. Такое бывает, например, если письмо на адрес получателя уже возвращалось. Чтобы завершить отправку таких писем с ошибкой без повторных попыток, возвращайте ошибку `laravel::queue::Refused`. Например, если в ответе провайдера есть поле `bounced`, метод `send` может проверить его, прежде чем вернуть идентификатор сообщения:

```rust
use laravel::queue::Refused;

if accepted.bounced {
    return Err(Refused::new("the recipient's address bounced").into());
}
```

Зарегистрируйте драйвер транспорта и добавьте для него mailer в `src/app.rs`. Фабрика драйвера вызывается только при первой отправке через mailer. Если вы поставляете транспорт для повторного использования в виде crate, вместо этого зарегистрируйте драйвер в [service provider](packages.md#service-providers):

```rust
// src/app.rs
use laravel::Application;
use laravel::config::mail::MailerConfig;

pub struct PostmarkConfig {
    pub token: String,
}

Application::configure()
    .with_config(|config, env| {
        config.set(PostmarkConfig {
            token: env.get("POSTMARK_TOKEN").unwrap_or_default(),
        });

        config
            .mail
            .add_mailer("postmark", MailerConfig::custom("postmark"));
    })
    .with_services(|app| {
        app.mail().extend("postmark", async |app, _mailer| {
            let token = app.config().section::<PostmarkConfig>().token.clone();

            Ok(PostmarkTransport { token })
        });
    })
```

Затем выберите mailer и укажите его token в `.env`:

```ini
MAIL_MAILER=postmark
POSTMARK_TOKEN=pm_123
```

Собственный транспорт также может определять опции конкретного провайдера, например шаблоны и темы подписки Resend. Для этого реализуйте `TransportOption`:

```rust
use laravel::mail::TransportOption;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub struct MessageStream(pub String);

impl TransportOption for MessageStream {
    const NAME: &'static str = "postmark.message_stream";
}
```

При сборке `Message` добавьте опцию через `with`, а затем прочитайте её в методе `send` своего транспорта с помощью `email.option`:

```rust
// When building the message...
Message::new()
    .subject("Product updates")
    .view(view("mail.updates", data! {}))
    .with(MessageStream("broadcast".into()));

// Inside PostmarkTransport::send...
let stream = email
    .option::<MessageStream>()?
    .map(|option| option.0)
    .unwrap_or_else(|| "outbound".into());
```

<a name="testing"></a>
## Тестирование

Когда вы тестируете код отправки почты, нужно узнать, какое письмо он отправил и кому, без обращения к провайдеру. Вызов `mail::fake()` записывает письма вместо отправки. Fake сохраняет каждый mailable вместе с письмом, отрендеренным из него, поэтому с помощью assertion можно проверять и поля mailable, и представления. Он также читает каждый файл, прикреплённый через `from_path` или `from_storage`. Поэтому ошибка в шаблоне или отсутствие вложения приведёт к падению теста даже для письма, которое вы ставите в queue:

```rust
use laravel::mail;
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn shipping_an_order_emails_the_customer(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    let order = create!(Order { user_id: user.id, total: 2500 }).await?;

    let mail = mail::fake();

    app.post(format!("/orders/{}/ship", order.id)).await.assert_redirect();

    mail.assert_queued_to::<OrderShipped>(&user);

    Ok(())
}
```

`assert_queued_to` проверяет получателей письма в поле `To`. В метод можно передать адрес электронной почты или пользователя, которого можно преобразовать в `Address`. Если приложение отправляет письмо сразу, используйте `assert_sent_to`:

```rust
mail.assert_sent_to::<OrderShipped>("taylor@laravel.com");
```

Если у покупателя несколько заказов, может понадобиться проверить, о каком заказе письмо. С помощью `assert_queued_where` проверьте получателя и заказ в одном и том же письме. Assertion проходит, если хотя бы одно письмо в queue удовлетворяет обоим условиям:

```rust
mail.assert_queued_where::<OrderShipped>(|queued| {
    queued.has_to(&user.email) && queued.mailable().order.id == order.id
});
```

При вызове `send` и `send_background` письмо считается отправленным, а при вызове `queue` — поставленным в queue:

| Метод | Что проверяет или возвращает |
| --- | --- |
| `assert_sent::<T>()`, `assert_queued::<T>()` | Mailable типа `T` отправлен или поставлен в queue хотя бы один раз |
| `assert_sent_to::<T>(recipient)`, `assert_queued_to::<T>(recipient)` | Получатель указан в поле `To` отправленного или поставленного в queue письма типа `T` |
| `assert_sent_where::<T>(predicate)`, `assert_queued_where::<T>(predicate)` | Отправленное или поставленное в queue письмо типа `T` удовлетворяет предикату |
| `assert_sent_times::<T>(count)`, `assert_queued_times::<T>(count)` | Mailable типа `T` отправлен или поставлен в queue ровно `count` раз |
| `assert_not_sent::<T>()` | Ни один mailable типа `T` не отправлен и не поставлен в queue |
| `assert_nothing_sent()` | Ни одно письмо не отправлено и не поставлено в queue |
| `sent::<T>()`, `queued::<T>()` | Все отправленные или поставленные в queue письма типа `T` по порядку, каждое со своим mailable |

Предикат, переданный в `assert_sent_where` или `assert_queued_where`, получает записанное письмо. Методы `subject()`, `html()`, `text()`, `has_to`, `has_cc`, `has_bcc` и `mailable()` позволяют проверить и отрендеренное сообщение, и поля исходного mailable:

```rust
mail.assert_sent_where::<OrderShipped>(|sent| {
    sent.has_to("taylor@laravel.com")
        && sent.has_cc("sales@example.com")
        && sent.subject() == "Your order has shipped"
        && sent.html().is_some_and(|html| html.contains("Track your order"))
        && sent.mailable().order.id == order.id
});
```

Для письма в queue предикат также может проверить, какое соединение для queue, какое имя queue и какая задержка заданы. Для этого служат методы `connection()`, `queue()` и `delay()`:

```rust
mail.assert_queued_where::<OrderShipped>(|queued| {
    queued.connection() == "redis"
        && queued.queue() == "mail"
        && queued.delay() == 10.minutes()
});
```

Чтобы протестировать mailable отдельно, без обращения к маршруту, отрендерьте его через `mail::render` и проверьте полученный `Email`:

```rust
let email = mail::render(OrderShipped::new(order)?)?;

assert_eq!(email.subject(), "Your order has shipped");
assert!(email.text().unwrap().contains("Order #42 is on its way."));
```
