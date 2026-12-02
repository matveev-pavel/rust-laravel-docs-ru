# Broadcasting

- [Введение](#introduction)
- [Конфигурация](#configuration)
- [Отправка событий через broadcasting](#broadcasting-events)
    - [Каналы](#channels)
    - [Payload](#the-payload)
    - [Настраиваемый broadcasting](#custom-broadcasts)
- [Авторизация подписок](#authorizing-subscriptions)
- [Получение сообщений через broadcasting](#receiving-broadcasts)
    - [Установка Echo](#installing-echo)
    - [Прослушивание событий](#listening-for-events)
    - [Публичные каналы и каналы присутствия](#public-and-presence-channels)
    - [Клиентские события](#client-events)
    - [Статус соединения](#connection-status)
- [Опции отправки](#dispatch-options)
- [Разовые сообщения](#one-off-broadcasts)
- [Queue и транзакции](#delivery-and-transactions)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Во многих современных веб-приложениях интерфейс обновляется в реальном времени с помощью WebSockets. Когда склад отправляет заказ, завершается deploy или коллега заходит в комнату, приложение может отправлять свои [события](events.md) в браузер через broadcasting по соединению WebSocket. Тогда странице не нужно постоянно опрашивать сервер в поисках изменений.

Представьте, что покупатель оставил страницу заказа открытой, пока на складе упаковывают посылку. Когда заказ отправят, приложение отправит событие `OrderShipped`, а все его listener пришлют номер для отслеживания по электронной почте. Благодаря broadcasting то же событие поступит и в браузер покупателя, и номер появится на странице без её перезагрузки.

Laravel публикует события для broadcasting через сервер [Reverb](https://reverb.laravel.com), который поддерживает соединения WebSocket с браузерами пользователей. Каждое событие публикуется в одном или нескольких именованных каналах. Страница подписывается на нужные ей каналы через Laravel Echo или [props с автообновлением](inertia.md#live-props) в Inertia. На публичный канал может подписаться любой. Подписки на приватные каналы и каналы присутствия авторизует приложение. Каналы присутствия также сообщают подписчикам, кто ещё сейчас подписан.

<a name="configuration"></a>
## Конфигурация

Переменная окружения `BROADCAST_CONNECTION` определяет, как Laravel публикует сообщения через broadcasting.

| Соединение | Поведение |
| --- | --- |
| `reverb` | Публикует события через сервер Reverb. |
| `log` | Записывает в log имя события, каналы и payload каждого сообщения, не публикуя его. В новых приложениях используется для локальной разработки. |
| `discard` | Отбрасывает все сообщения без записи в log. Используется, если `BROADCAST_CONNECTION` не задана или пуста. |

Чтобы отправлять события через broadcasting в браузер на своём компьютере, нужен запущенный сервер Reverb. Для локальной разработки он доступен в Laravel через Cargo feature `reverb`. Добавьте `reverb` к уже включённым feature для `laravel-rust` в `Cargo.toml`.

```toml
[dependencies]
laravel-rust = { version = "0.1", features = ["database-postgres", "redis", "sqs", "reverb"] }
```

Затем установите для `BROADCAST_CONNECTION` значение `reverb` и задайте учётные данные в файле `.env`. Локальный сервер Reverb читает те же переменные `REVERB_APP_ID`, `REVERB_APP_KEY` и `REVERB_APP_SECRET`, что и соединение `reverb` для broadcasting, поэтому для локальной разработки без дополнительных настроек подойдут, например, такие значения:

```ini
BROADCAST_CONNECTION=reverb
REVERB_APP_ID=my-app
REVERB_APP_KEY=my-key
REVERB_APP_SECRET=my-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http
```

Храните `REVERB_APP_SECRET` на сервере. Браузеру нужен только ключ приложения.

Запустите локальный сервер Reverb командой `reverb:start`.

```shell
laravel reverb:start
```

Подробнее о настройке и запуске локального сервера читайте в [руководстве по WebSockets](websockets.md). В production используйте управляемый [сервер Reverb](https://laravel.com/cloud/docs/resources/websockets) в Laravel Cloud вместо запуска `reverb:start`.

Laravel доставляет сообщения через [queue](queues.md). Чтобы при локальной разработке события доходили до браузера, должны работать приложение, [queue worker](queues.md#running-the-worker) и `laravel reverb:start`. Команда `laravel dev` запускает приложение, queue worker и Vite, поэтому `laravel reverb:start` запустите в отдельном терминале одновременно с `laravel dev`. Переменные `BROADCAST_QUEUE_CONNECTION` и `BROADCAST_QUEUE` позволяют задать отдельное соединение queue или имя queue. Если они не заданы, используются соединение queue и queue приложения по умолчанию. Если сообщение должно дойти до браузеров без ожидания worker, его можно [опубликовать сразу](#delivery-and-transactions).

<a name="broadcasting-events"></a>
## Отправка событий через broadcasting

Чтобы отправить любое [событие](events.md#defining-events) через broadcasting, перечислите его каналы в атрибуте `#[event(broadcast(..))]`. Например, событие `OrderShipped` отправляется в приватный канал соответствующего заказа.

```rust
use laravel::event::Event;

#[derive(Event)]
#[event(broadcast(private = "orders.{order_id}"))]
pub struct OrderShipped {
    pub order_id: i64,
    pub tracking_number: String,
    pub(crate) internal_note: String,
}
```

Отправьте событие как обычно, например из обработчика, который отмечает заказ как отправленный.

```rust
use crate::events::OrderShipped;

OrderShipped {
    order_id: 42,
    tracking_number: "TRACK-123".into(),
    internal_note: "Packed by warehouse B".into(),
}
.dispatch()
.await?;
```

Событие `OrderShipped` будет опубликовано в канале `private-orders.42`. В его payload войдут `order_id` и `tracking_number`. Все зарегистрированные для события [listener](events.md#defining-listeners) сработают как обычно.

<a name="channels"></a>
### Каналы

Укажите `public`, `private` или `presence`, чтобы выбрать тип доступа к каждому каналу. Чтобы отправить событие в несколько каналов, укажите эти параметры несколько раз. Вместо каждого заполнителя вида `{field}` подставляется значение одноимённого поля события, в том числе приватного. Если поле содержит [модель](models.md), подставляется её ключ маршрута, по которому [callback авторизации канала](#authorizing-subscriptions) сможет снова привязать модель.

```rust
use laravel::event::Event;

use crate::models::Order;

#[derive(Event)]
#[event(broadcast(
    name = "order.shipped",
    private = "orders.{order}",
    private = "users.{user_id}",
    public = "shipping",
))]
pub struct OrderShipped {
    pub order: Order,
    pub user_id: i64,
}
```

Используйте приватные каналы для обновлений, которые касаются конкретного пользователя или заказа, поскольку на публичный канал может подписаться любой.

По умолчанию событие отправляется под именем своей структуры, например `OrderShipped`. Это имя можно переопределить опцией `name`. Если в заданном вами имени есть точки, при [прослушивании событий](#listening-for-events) в Echo добавьте точку в начало имени, например `'.order.shipped'`.

<a name="the-payload"></a>
### Payload

Laravel формирует payload для broadcasting из полей события с видимостью `pub`. Приватные поля и поля с видимостью `pub(crate)` в него не попадают. Тип каждого поля `pub`, которое входит в payload, должен реализовывать `Serialize`. Атрибуты позволяют переименовать или исключить отдельные поля `pub`.

```rust
use laravel::event::Event;

#[derive(Event)]
#[event(broadcast(private = "orders.{order_id}"))]
pub struct OrderShipped {
    pub order_id: i64,
    #[event(rename = "trackingNumber")]
    pub tracking_number: String,
    #[event(skip)]
    pub warehouse: String,
    pub(crate) internal_note: String,
}
```

В этом примере браузер получит `order_id` и `trackingNumber`. Поля `warehouse` и `internal_note` ему не передаются.

Все подписчики канала получают один и тот же payload. Включайте только то, что разрешено видеть каждому авторизованному подписчику.

<a name="custom-broadcasts"></a>
### Настраиваемый broadcasting

Если возможностей атрибута недостаточно, например нужна своя структура payload или событие следует отправлять через broadcasting только при определённых условиях, пометьте событие атрибутом `#[event(broadcast)]` и реализуйте trait `Broadcast`. Реализуйте `broadcast_on`, чтобы вернуть каналы. При необходимости реализуйте `broadcast_with` для payload, `broadcast_as` для имени события и `broadcast_when`, чтобы пропускать отправку по условию.

```rust
use laravel::broadcast::{Broadcast, Channel};
use laravel::event::Event;
use serde_json::{Value, json};

#[derive(Event)]
#[event(broadcast)]
pub struct OrderUpdated {
    pub order_id: i64,
    pub status: String,
    notify: bool,
}

impl Broadcast for OrderUpdated {
    fn broadcast_on(&self) -> laravel::Result<Vec<Channel>> {
        Ok(vec![Channel::private(format!("orders.{}", self.order_id))?])
    }

    fn broadcast_with(&self) -> laravel::Result<Value> {
        Ok(json!({ "id": self.order_id, "status": self.status }))
    }

    fn broadcast_when(&self) -> bool {
        self.notify
    }
}
```

Метод `broadcast_with` должен возвращать объект JSON. Если `broadcast_when` возвращает `false`, Laravel пропускает отправку в канал, но все listener события всё равно срабатывают. Чтобы передавать новые значения в props с автообновлением в Inertia, реализуйте `broadcast_props`, как описано в [руководстве по Inertia](inertia.md#broadcast-new-values).

<a name="authorizing-subscriptions"></a>
## Авторизация подписок

Прежде чем браузер подпишется на приватный канал или канал присутствия, Echo отправляет приложению запрос на авторизацию. Приложение проверяет, разрешено ли текущему пользователю прослушивать события в этом канале. В новых приложениях каналы регистрируются в `src/routes/channels.rs`. Файл `src/app.rs` передаёт его в `routing.channels`, чтобы приложение обрабатывало запросы Echo по адресу `POST /broadcasting/auth`. Каждому каналу соответствует шаблон и callback авторизации. Этот callback принимает те же аргументы, что и [обработчик](handlers.md), например `Authenticated<User>`, `Auth<User>`, `Inject<T>`, `Params` и модели.

Допустим, в приложении есть [модель](models.md) `Order`, а у каждого пользователя есть столбец `team_id`. Следующие определения каналов позволяют вошедшим пользователям подписываться на свои заказы и на канал присутствия своей команды.

```rust
use laravel::broadcast::{Channels, Member};
use laravel::prelude::*;
use serde_json::json;

use crate::models::{Order, User};

pub fn routes(channel: &mut Channels) {
    channel.private("orders.{order}", order);
    channel.presence("teams.{team}", team);
}

async fn order(order: Order, user: Authenticated<User>) -> bool {
    order.user_id == user.id
}

async fn team(Params(team): Params<i64>, user: Authenticated<User>) -> laravel::Result<Option<Member>> {
    if user.team_id != team {
        return Ok(None);
    }

    Ok(Some(Member::new(
        user.id.to_string(),
        json!({ "id": user.id, "name": user.name }),
    )?))
}
```

Extractor `Authenticated<User>` автоматически отклоняет запросы гостей и возвращает ответ с кодом `403`. Laravel при этом не вызывает callback и не перенаправляет гостя на страницу входа. Если каналу нужно проверить состояние аутентификации без обязательного входа, используйте extractor `Auth<User>`.

Callback приватного канала возвращает `true`, чтобы разрешить подписку, или `false`, чтобы отказать. Callback канала присутствия возвращает `Some(Member)` с данными участника, которые увидят другие подписчики канала, или `None`, чтобы отказать в подписке. Включайте только те поля участника, которые разрешено видеть каждому подписчику канала.

В шаблонах каналов префиксы `private-` и `presence-` опускаются, а каждый `{parameter}` соответствует одному сегменту имени канала. Сегменты разделяются точками. Браузер может подписаться только на зарегистрированные приватные каналы и каналы присутствия.

Все callback привязывают модели так же, как обработчики, сопоставляя каждый [параметр маршрута](models.md#route-model-binding) по имени. Например, для `order: Order` используется значение `{order}`. Как и во вложенных маршрутах, шаблон `teams.{team}.orders.{order}` ограничивает поиск заказа указанной командой. Если подходящей строки в базе данных нет или параметр не удалось разобрать, Laravel отклоняет подписку и возвращает ответ с кодом `403` без вызова callback.

```rust
use laravel::broadcast::Channels;
use laravel::prelude::*;

use crate::models::{Order, Team, User};

pub fn routes(channel: &mut Channels) {
    channel.private("teams.{team}.orders.{order}", team_order);
}

async fn team_order(team: Team, order: Order, user: Authenticated<User>) -> bool {
    user.team_id == team.id && order.user_id == user.id
}
```

В новых приложениях есть демонстрационный канал `example-channel` в файле `src/routes/channels.rs`. Его callback возвращает `true`. Замените этот канал своими.

> [!WARNING]
> Сама по себе регистрация канала не требует аутентификации. Если callback возвращает `true` без проверки пользователя, подписаться смогут и гости.

<a name="receiving-broadcasts"></a>
## Получение сообщений через broadcasting

В браузере [Laravel Echo](https://github.com/laravel/echo) подписывается на каналы и прослушивает события. Echo предоставляет несколько hook для React, которые легко встраиваются во фронтенд Laravel на React.

Если при получении события странице достаточно перезагрузить или обновить свои props Inertia, используйте [props с автообновлением](inertia.md#live-props) вместо того, чтобы писать listener для Echo вручную.

<a name="installing-echo"></a>
### Установка Echo

Reverb работает по протоколу Pusher, поэтому установите пакет Echo для React вместе с `laravel-echo` и `pusher-js`.

```shell
npm install @laravel/echo-react laravel-echo pusher-js
```

Echo берёт адрес сервера Reverb из переменных окружения Vite. Эти значения передаются в Vite из файла приложения `.env`, чтобы браузер мог подключиться к серверу. Из учётных данных браузеру передаётся только ключ приложения. Секретный ключ никогда не передаётся.

```ini
VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

Затем настройте Echo один раз в начале файла `resources/js/app.tsx`.

```js
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});
```

По умолчанию Echo добавляет к именам событий префикс `App.Events`. События Laravel Rust его не используют. Настройка `namespace: false` отключает этот префикс, и можно прослушивать события по точному имени, под которым они отправляются, например `'OrderShipped'`.

В конце пересоберите ассеты командой `npm run build`. При локальной разработке можно вместо этого запустить `laravel dev`.

<a name="listening-for-events"></a>
### Прослушивание событий

Вызовите `useEcho` в компоненте, передав имя канала, имя события и callback. Echo автоматически запрашивает авторизацию подписки на приватный канал и отписывается от него при размонтировании компонента.

```js
import { useEcho } from '@laravel/echo-react';

export function OrderStatus({ order }) {
    useEcho(`orders.${order.id}`, 'OrderShipped', (event) => {
        console.log(event.tracking_number);
    });

    // ...
}
```

Callback получает payload события. Чтобы прослушивать несколько событий в одном канале, передайте массив имён событий.

```js
useEcho(`orders.${order.id}`, ['OrderShipped', 'OrderCancelled'], (event) => {
    console.log(event.order_id);
});
```

В TypeScript передайте тип payload события в качестве параметра типа.

```ts
type OrderShippedPayload = {
    order_id: number;
    tracking_number: string;
};

useEcho<OrderShippedPayload>(`orders.${order.id}`, 'OrderShipped', (event) => {
    console.log(event.tracking_number);
});
```

`useEcho` также возвращает несколько helper, с помощью которых можно приостановить или возобновить прослушивание либо досрочно отписаться от канала.

```js
const { stopListening, listen, leaveChannel } = useEcho(
    `orders.${order.id}`,
    'OrderShipped',
    (event) => {
        console.log(event.tracking_number);
    },
);

// Stop listening without leaving the channel...
stopListening();

// Start listening again...
listen();

// Leave the channel...
leaveChannel();
```

> [!WARNING]
> Даже с настройкой `namespace: false` Echo заменяет точки внутри имени события обратными косыми чертами. Если в имени есть точки, добавьте в начало ещё одну точку, например `'.order.shipped'` или `'.export.progress'`. Тогда Echo использует имя в том виде, в каком оно задано.

<a name="public-and-presence-channels"></a>
### Публичные каналы и каналы присутствия

По умолчанию `useEcho` подписывается на приватные каналы. Для подписки на публичный канал используйте `useEchoPublic`.

```js
import { useEchoPublic } from '@laravel/echo-react';

useEchoPublic('deploys', 'DeployFinished', (event) => {
    console.log(event.environment);
});
```

Каналы присутствия также отслеживают, кто сейчас подписан. Подпишитесь через `useEchoPresence`, а затем добавьте к каналу callback `here`, `joining` и `leaving`. Callback `here` получает список участников, которые уже в канале, а `joining` и `leaving` получают по одному участнику при подписке и отписке соответственно. У каждого объекта участника такой же payload, как у `Member`, который возвращает callback авторизации канала.

```js
import { useEffect, useState } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function TeamMembers({ team }) {
    const [members, setMembers] = useState([]);
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()
            ?.here((members) => setMembers(members))
            .joining((member) => setMembers((members) => [...members, member]))
            .leaving((member) =>
                setMembers((members) =>
                    members.filter((other) => other.id !== member.id),
                ),
            );
    }, [channel]);

    return members.map((member) => <span key={member.id}>{member.name}</span>);
}
```

<a name="client-events"></a>
### Клиентские события

Иногда браузеру нужно отправить уведомление другим браузерам напрямую, минуя сервер приложения. Так можно, например, показать индикатор «печатает». Отправляйте клиентские события через Reverb с помощью `whisper`, а принимайте с помощью `listenForWhisper`. Клиентские события работают в приватных каналах и каналах присутствия.

```js
import { useEffect } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function MessageBox({ team, user }) {
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()?.listenForWhisper('typing', (event) => {
            console.log(`${event.name} is typing...`);
        });
    }, [channel]);

    const typing = () => channel()?.whisper('typing', { name: user.name });

    return <textarea onChange={typing} />;
}
```

<a name="connection-status"></a>
### Статус соединения

Чтобы показать, подключён ли браузер к Reverb, вызовите `useConnectionStatus`. Этот hook возвращает `connected`, `connecting`, `reconnecting`, `disconnected` или `failed`.

```js
import { useConnectionStatus } from '@laravel/echo-react';

export function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

<a name="dispatch-options"></a>
## Опции отправки

Часто изменение уже видно в браузере, из которого выполнено действие, поэтому ему не нужно получать сообщение. Чтобы исключить текущую вкладку пользователя из получателей, отправьте событие через `broadcast::event` и вызовите `to_others`.

```rust
use laravel::broadcast;

use crate::events::OrderShipped;

broadcast::event(OrderShipped {
    order_id: 42,
    tracking_number: "TRACK-123".into(),
    internal_note: "Packed by warehouse B".into(),
})
.to_others()
.await?;
```

`to_others` читает идентификатор сокета из заголовка запроса `X-Socket-ID` и исключает только эту вкладку из получателей сообщения. Остальные открытые вкладки пользователя сохраняют подписку. Если в запросе нет идентификатора сокета, `to_others` отправляет сообщение всем.

Чтобы автоматически отправлять заголовок `X-Socket-ID` с каждым запросом Inertia, в том числе со страниц без [props с автообновлением](inertia.md#live-props), зарегистрируйте функцию получения идентификатора сокета рядом с `configureEcho` в `resources/js/app.tsx`.

```js
import { socketId } from '@inertiajs/react';
import { configureEcho, echo } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

socketId.resolveUsing(() => echo().socketId());
```

В запросах через `fetch` получайте идентификатор сокета из hook `useSocketId` в Echo и передавайте его в заголовке `X-Socket-ID`. Вне запроса, например внутри job в queue, можно явно исключить конкретный сокет с помощью `except_socket("123.456")`.

`broadcast::event`, как и `dispatch`, отправляет событие и запускает все его listener. При этом доступны дополнительные опции.

| Метод | Действие |
| --- | --- |
| `to_others()` | Исключает из получателей вкладку браузера, которая отправила текущий запрос. |
| `except_socket(id)` | Исключает из получателей сокет с указанным идентификатором. |
| `via(name)` | Публикует через указанное соединение для broadcasting. |
| `on_connection(name)`, `on_queue(name)` | Доставляет сообщение через указанное соединение queue или через указанную queue. |

<a name="one-off-broadcasts"></a>
## Разовые сообщения

Для некоторых сообщений, например о ходе длительного экспорта, отдельная структура события не нужна. Такие сообщения можно публиковать прямо в канал, передав имя события и payload. Например, job по экспорту отчёта может отправлять данные о ходе работы через broadcasting, используя `export_id`.

```rust
use laravel::broadcast;
use serde_json::json;

broadcast::private(format!("exports.{export_id}"))
    .send("export.progress", json!({ "percent": 75 }))
    .await?;
```

`broadcast::public`, `broadcast::private` и `broadcast::presence` принимают имя канала без префикса. Метод `send` доставляет сообщение через queue, как и при отправке событий через broadcasting. Метод `send_now` публикует его сразу. Оба поддерживают все [опции отправки](#dispatch-options). В имени события из примера есть точки, поэтому для прослушивания в Echo добавьте точку в начало имени, как в `'.export.progress'`.

Разовое сообщение отправляется без события приложения, поэтому ни один listener не срабатывает.

<a name="delivery-and-transactions"></a>
## Queue и транзакции

При отправке события через broadcasting Laravel подготавливает список каналов и payload, а затем ставит job, который их публикует, в queue. Если Reverb временно недоступен, job автоматически выполняется повторно. Если Reverb отклоняет публикацию, например из-за неверного `REVERB_APP_SECRET`, job сразу завершается ошибкой с сообщением от Reverb. Если событие отправлено внутри [транзакции базы данных](events.md#database-transactions), Laravel откладывает публикацию до commit транзакции. При откате Laravel отбрасывает сообщение, поэтому браузеры никогда не получат обновления для откаченных данных.

Чтобы публиковать события без queue, добавьте `immediately` в атрибут `broadcast`. Тогда при отправке событие публикуется сразу, а любая ошибка Reverb возвращается напрямую. Внутри транзакции Laravel всё равно откладывает отправку до commit, а `db::transaction` возвращает любую ошибку публикации как `AfterCommitError`.

```rust
use laravel::event::Event;

#[derive(Event)]
#[event(broadcast(public = "orders", immediately))]
pub struct OrderShipped {
    pub order_id: i64,
}
```

В большинстве приложений лучше оставить broadcasting через queue, чтобы при сбое Reverb входящие запросы не завершались ошибкой. Используйте `immediately`, только когда обновление должно дойти до браузеров без ожидания queue worker.

<a name="testing"></a>
## Тестирование

Вызовите в тесте `broadcast::fake()`, чтобы записывать сообщения в память вместо публикации. Все listener события срабатывают как обычно.

```rust
use laravel::broadcast;
use laravel::testing::prelude::*;

use crate::events::OrderShipped;

#[laravel::test]
async fn shipping_an_order_broadcasts_it(_app: Application) -> laravel::Result<()> {
    let broadcasts = broadcast::fake();

    OrderShipped {
        order_id: 42,
        tracking_number: "TRACK-123".into(),
        internal_note: "Packed by warehouse B".into(),
    }
    .dispatch()
    .await?;

    broadcasts.assert_broadcasted_where::<OrderShipped>(|event| {
        event.channels == ["private-orders.42"]
            && event.payload["tracking_number"] == "TRACK-123"
            && event.payload.get("internal_note").is_none()
    });

    Ok(())
}
```

Fake для broadcasting также предоставляет методы `assert_broadcasted`, `assert_broadcasted_times`, `assert_not_broadcasted` и `assert_nothing_broadcasted`. Чтобы проверить разовое сообщение, найдите его по имени события.

```rust
use serde_json::json;

let records = broadcasts.broadcast_named("export.progress");

assert_eq!(records[0].channels, ["private-exports.42"]);
assert_eq!(records[0].payload, json!({ "percent": 75 }));
```

[Fake для событий](events.md#testing-events) записывает событие без отправки через broadcasting, поэтому в тестах broadcasting используйте только `broadcast::fake()`.
