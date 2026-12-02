# SMS

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Telnyx](#telnyx)
    - [Добавление отправителей](#adding-senders)
- [Отправка сообщений](#sending-messages)
    - [Номера телефонов](#phone-numbers)
    - [Постановка сообщений в queue](#queueing-messages)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

SMS доходят до пользователей, даже если те не проверяют почту. Поэтому по SMS удобно отправлять коды для входа и срочные оповещения. В production модуль `laravel::sms` отправляет SMS через [Telnyx](https://telnyx.com), а при разработке записывает их в log.

Если нужно связаться с пользователями по нескольким каналам, отправьте не SMS, а [уведомление](notifications.md#sms-messages). Например, так можно сообщить об оплате одного и того же счёта по почте и по SMS. Для отправки SMS в уведомлениях используется конфигурация с этой страницы.

<a name="configuration"></a>
## Конфигурация

Laravel считывает конфигурацию SMS из следующих переменных окружения:

| Переменная | Что задаёт | Значение по умолчанию |
| --- | --- | --- |
| `SMS_SENDER` | Отправитель по умолчанию | `log` |
| `SMS_FROM` | Номер, короткий код или идентификатор отправителя, от которого приходят сообщения | Не задано |
| `SMS_QUEUE_CONNECTION`, `SMS_QUEUE` | Куда попадают [сообщения, поставленные в queue](#queueing-messages) | Queue и её соединение по умолчанию |

По умолчанию Laravel использует отправителя `log`, поэтому новое приложение не будет отправлять реальные SMS, пока вы не настроите Telnyx. Для каждого сообщения Laravel записывает в log получателя на уровне `info`, а текст — на уровне `debug`. Чтобы видеть текст сообщений локально, например коды для входа при разработке, повысьте детализацию log для SMS:

```ini
LOG_LEVEL=info,laravel::sms=debug
```

<a name="telnyx"></a>
### Telnyx

Создайте ключ API на портале Telnyx, затем выберите отправителя `telnyx`:

```ini
SMS_SENDER=telnyx
SMS_FROM=+15555550100
TELNYX_KEY=KEY0123
```

Telnyx должен знать, с какого номера отправляется сообщение, поэтому задайте `SMS_FROM`, `TELNYX_MESSAGING_PROFILE_ID` или обе переменные. Если задан только профиль обмена сообщениями, Telnyx выберет номер из пула этого профиля.

Вызов `send` завершается, как только Telnyx принимает сообщение, но оператор связи всё равно может отказать в доставке. Например, операторы в США блокируют сообщения с номеров, которые не зарегистрированы для 10DLC. Отказ в доставке отразится в статусе сообщения на портале Telnyx. Вызов `send` в таком случае ошибку не вернёт.

<a name="adding-senders"></a>
### Добавление отправителей

Если приложению нужен второй аккаунт Telnyx или второй профиль обмена сообщениями, например чтобы отделить оповещения для дежурных от сообщений клиентам, зарегистрируйте именованного отправителя в `src/app.rs`:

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

Номер `from`, заданный для отправителя, используется для его сообщений вместо `SMS_FROM`. Если номер у отправителя не задан, используется `SMS_FROM`. Номер, заданный [в самом сообщении](#sending-messages), имеет приоритет над обоими.

Чтобы отправить сообщение через отправителя `alerts`, укажите его имя методом `sender`. Он работает и с `send`, и с `queue`:

```rust
use laravel::sms;

sms::to("+15555550123").sender("alerts").send("The deploy finished.").await?;
```

<a name="sending-messages"></a>
## Отправка сообщений

Чтобы отправить SMS, передайте номер получателя в `sms::to`, а текст сообщения — в `send`. Допустим, в приложении есть [модель](models.md) `Order`, а столбец `phone` в таблице `users` допускает отсутствие значения:

```rust
use laravel::prelude::*;
use laravel::sms;

pub async fn ship(Params(id): Params<i64>) -> laravel::Result<Redirect> {
    let order = Order::find_or_fail(id).await?;
    let customer = User::find_or_fail(order.user_id).await?;

    // Ship the order...

    if let Some(phone) = &customer.phone {
        sms::to(phone).send(format!("Order #{} has shipped.", order.id)).await?;
    }

    Ok(Redirect::back())
}
```

`send` ждёт, пока провайдер примет сообщение. Чтобы отправить сообщение с номера, отличного от `SMS_FROM`, передайте `sms::Message`:

```rust
use laravel::sms::{self, Message};

sms::to("+15555550123")
    .send(Message::new("Your order shipped.").from("+15555550199"))
    .await?;
```

Laravel валидирует номер получателя и текст сообщения до обращения к Telnyx. Если номер недействителен или текст пуст, вызов `send` сразу завершится ошибкой. Сообщения не обрезаются автоматически. Telnyx разбивает длинные сообщения на сегменты и тарифицирует каждый сегмент отдельно (до 160 символов для текста в кодировке GSM или до 70 символов, если в тексте есть эмодзи или символы вне этой кодировки). Поэтому старайтесь, чтобы оповещения и коды подтверждения были короткими.

<a name="phone-numbers"></a>
### Номера телефонов

Номера получателей должны быть в формате E.164 и начинаться со знака `+` и кода страны, например `+15555550123`. Функция `sms::to` принимает `&str`, `String` или `PhoneNumber` и удаляет пробелы, дефисы, точки, скобки и другие символы форматирования (поэтому `+1 (555) 555-0123` — допустимый номер).

Номера без кода страны (например, `555-0123`) не проходят валидацию: один и тот же национальный номер может встречаться в разных странах. Сохраняйте номера пользователей в формате E.164 сразу при получении.

<a name="queueing-messages"></a>
### Постановка сообщений в queue

Синхронная отправка SMS при обработке запроса добавляет сетевую задержку из-за обращения к внешнему сервису. Успех запроса при этом зависит от доступности Telnyx. Вместо этого вызовите `queue`, чтобы сообщения отправлял [queue worker](queues.md#running-the-worker) с автоматическими повторами при сбоях. Прежде чем дождаться результата, можно отложить доставку или выбрать конкретную queue:

```rust
use laravel::sms;
use laravel::time::ToSpan;

sms::to("+15555550123")
    .queue("Your order shipped.")
    .delay(5.minutes())
    .on_queue("sms")
    .await?;
```

Job хранит сообщение, зашифрованное ключом приложения, поэтому коды для входа можно ставить в queue. Как и любой другой job, он ждёт commit текущей [транзакции базы данных](queues.md#database-transactions). При откате транзакции job отбрасывается. При повторе клиент не получит второе SMS, потому что при каждой попытке Telnyx получает один и тот же ключ идемпотентности.

<a name="testing"></a>
## Тестирование

Тесты не должны отправлять SMS на реальные номера. `sms::fake()` записывает сообщения вместо отправки и валидирует каждое так же, как при реальной отправке. Поэтому тест всё равно завершится ошибкой, если номер недействителен:

```rust
use laravel::model::create;
use laravel::sms;
use laravel::testing::prelude::*;

#[laravel::test]
async fn customers_hear_when_their_order_ships(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
        phone: "+15555550123",
    })
    .await?;
    let order = create!(Order { user_id: user.id, total: 2500 }).await?;
    let sms = sms::fake();

    app.post(format!("/orders/{}/ship", order.id)).await.assert_redirect();

    sms.assert_sent_where(|message| {
        message.to() == "+15555550123" && message.text().contains("has shipped")
    });

    Ok(())
}
```

Fake учитывает сообщения из `send` как отправленные, а из `queue` — как поставленные в queue. Для обеих групп есть свои assertion:

| Метод | Что проверяет или возвращает |
| --- | --- |
| `assert_sent_where(predicate)`, `assert_queued_where(predicate)` | Есть отправленное или поставленное в queue сообщение, которое удовлетворяет предикату |
| `assert_sent_times(count)`, `assert_queued_times(count)` | Отправлено или поставлено в queue ровно `count` сообщений |
| `assert_nothing_sent()` | Ни одно сообщение не отправлено и не поставлено в queue |
| `sent()`, `queued()` | Все отправленные или поставленные в queue сообщения по порядку |

Предикат получает сообщение с методами `to()`, `from()` и `text()`. У сообщения в queue также есть методы `connection()`, `queue()` и `delay()`, поэтому можно проверить, куда попадёт job для этого сообщения:

```rust
sms.assert_queued_where(|message| message.queue() == "sms" && message.delay() == 5.minutes());
```
