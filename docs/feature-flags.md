# Feature Flags

- [Введение](#introduction)
- [Конфигурация](#storage)
    - [Таблица features](#the-features-table)
- [Определение feature flag](#defining-features)
    - [Имена в хранилище](#stored-names)
    - [Асинхронные feature flag, сервисы и конфигурация](#services-and-config)
- [Значения вариантов](#rich-values)
- [Проверка feature flag](#checking-features)
    - [Пользователи](#users)
    - [Команды и другие области действия](#teams-and-other-scopes)
    - [Гости](#guests)
    - [Feature flag для всего приложения](#application-wide-features)
    - [Middleware](#middleware)
    - [Передача feature flag на страницы](#sharing-features-with-pages)
    - [Жадная загрузка](#eager-loading)
- [Обновление значений](#updating-values)
    - [Во всех областях действия сразу](#every-scope-at-once)
    - [Стирание значений feature flag](#purging-features)
- [Поиск feature flag по имени](#flags-by-name)
- [Собственные хранилища](#custom-stores)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

С помощью feature flag можно постепенно открывать доступ к новым возможностям без повторного deploy на каждом этапе. Например, новый API можно сначала включить для сотрудников, затем открыть доступ одному клиенту из ста, а со временем включить его для всех. Можно также проводить A/B-эксперименты: показывать каждому пользователю кнопку в одном из трёх цветов, а затем оставить вариант с лучшей конверсией.

В Laravel feature flag — это функция Rust, которая определяет начальное значение для пользователя, команды или всего приложения. Laravel сохраняет вычисленное значение, чтобы при последующих запросах приложение вело себя для пользователя одинаково, пока вы явно не обновите или не сотрёте это значение.

<a name="storage"></a>
## Конфигурация

По умолчанию Laravel сохраняет значения feature flag в базе данных. Так состояние feature flag для каждого пользователя совпадает на всех серверах, а значения не теряются при deploy. Настройте хранилище feature flag с помощью следующих переменных окружения:

| Переменная | Значение по умолчанию | Назначение |
| --- | --- | --- |
| `FEATURE_STORE` | `database` | `database`, `memory` или имя [собственного хранилища](#custom-stores). |
| `DB_FEATURE_CONNECTION` | Соединение по умолчанию | Соединение с базой данных, которое использует хранилище `database`. |
| `DB_FEATURE_TABLE` | `features` | Имя таблицы, которую использует хранилище `database`. |

Хранилище `memory` хранит вычисленные значения в памяти каждого процесса. При перезапуске процесса эти значения теряются. Оно хорошо подходит для локальной разработки и тестов. Laravel автоматически использует его, если в приложении не настроена база данных.

<a name="the-features-table"></a>
### Таблица features

Хранилищу `database` нужна таблица `features`, которая по умолчанию не создаётся. Создайте её в [миграции](migrations.md#framework-tables) с помощью `laravel::feature::table!()`:

```rust
// database/migrations/2026_01_01_000000_create_features_table.rs
laravel::feature::table!();
```

Если хотите изменить таблицу (например, дать ей другое имя или добавить столбец), замените макрос кодом миграции, в который он разворачивается, и отредактируйте этот код:

```rust
// database/migrations/2026_01_01_000000_create_features_table.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("features", |table| {
            table.id();
            table.string("name");
            table.string("scope");
            table.text("value");
            table.timestamps();
            table.unique(["name", "scope"]);
        })
        .await
}
```

Сохраните уникальный индекс по столбцам `name` и `scope`, чтобы первые проверки для одного и того же пользователя получали одно и то же сохранённое значение, даже если они идут одновременно.

<a name="defining-features"></a>
## Определение feature flag

Чтобы определить feature flag, добавьте к функции атрибут `#[flag]`. Laravel автоматически находит все функции с атрибутом `#[flag]` без ручной регистрации. Их можно собрать в файле `src/features.rs`. Функция принимает область действия, для которой вычисляется значение (обычно `&User`), и возвращает, активен ли feature flag. Например, этот feature flag включает новый API для сотрудников и 1% остальных пользователей:

```rust
// src/features.rs
use laravel::feature::flag;
use laravel::lottery::Lottery;

use crate::models::User;

#[flag]
pub fn new_api(user: &User) -> bool {
    user.is_staff || Lottery::odds(1, 100).draw()
}
```

Функция выполняется один раз для каждого пользователя, при первой проверке, и Laravel сохраняет результат. При следующих проверках Laravel читает сохранённое значение и не вызывает функцию снова. Так для каждого пользователя [лотерея](lottery.md) проводится один раз, а её результат сохраняется.

Атрибут `#[flag]` создаёт структуру без полей с тем же именем, что у функции. При проверке feature flag передавайте экземпляр этой структуры. Ошибка в имени feature flag обнаружится на этапе компиляции.

> [!NOTE]
> Атрибут `#[flag]` определяет структуру без полей с именем функции. Поэтому запись `let new_api = user.features().active(new_api).await?` не скомпилируется: Rust воспринимает `new_api` в шаблоне `let` как эту структуру. Вместо этого импортируйте модуль и обращайтесь к `features::new_api`.

<a name="stored-names"></a>
### Имена в хранилище

Laravel сохраняет каждый feature flag под именем его функции, если вы не переопределили имя с помощью `name`. После переименования функции ранее сохранённые строки перестанут быть доступны по новому имени. Поэтому при рефакторинге сохраняйте исходное имя в хранилище:

```rust
use laravel::feature::flag;

use crate::models::User;

#[flag(name = "new_api")]
pub fn new_servers_api(user: &User) -> bool {
    user.is_staff
}
```

С помощью `name` можно также задать более удобный идентификатор feature flag для шаблонов или страниц администрирования (например, `purchase-button`).

<a name="services-and-config"></a>
### Асинхронные feature flag, сервисы и конфигурация

Функцию с атрибутом `#[flag]` можно объявить как `async` и возвращать из неё `laravel::Result`. Тогда она сможет обращаться к базе данных или внешним сервисам. Например, этот feature flag включает новый редактор для авторов, у которых опубликовано не меньше десяти постов:

```rust
use laravel::feature::flag;

use crate::models::{Post, User};

#[flag]
pub async fn new_editor(user: &User) -> laravel::Result<bool> {
    let published = Post::query()
        .filter(Post::user_id.eq(user.id))
        .filter(!Post::published_at.is_null())
        .count()
        .await?;

    Ok(published >= 10)
}
```

Если функция возвращает ошибку, проверка пробрасывает её и ничего не сохраняет. При следующей проверке функция вызывается снова.

После параметра области действия функция feature flag может принимать [сервисы](container.md#in-handlers) через `Inject<T>` и [секции конфигурации](configuration.md#your-own-config-sections) через `Section<T>` в любом порядке. Laravel подставляет их только при вызове функции во время первой проверки для этой области действия. Последующие изменения конфигурации не влияют на уже сохранённые значения.

<a name="rich-values"></a>
## Значения вариантов

Значение feature flag не обязательно булево. Если в эксперименте несколько вариантов (например, вы проверяете три цвета кнопки «Купить сейчас»), возвращайте `Option<T>`. Значение `Some(value)` означает, что feature flag активен и выбран указанный вариант, а `None` — что он неактивен. Тип значения должен реализовать trait `Serialize`, `Deserialize` и `Clone`:

```rust
use laravel::feature::flag;
use serde::{Deserialize, Serialize};

use crate::models::User;

#[derive(Clone, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum ButtonColor {
    BlueSapphire,
    SeafoamGreen,
    TartOrange,
}

#[flag(name = "purchase-button")]
pub fn purchase_button(user: &User) -> Option<ButtonColor> {
    Some(match user.id % 3 {
        0 => ButtonColor::BlueSapphire,
        1 => ButtonColor::SeafoamGreen,
        _ => ButtonColor::TartOrange,
    })
}
```

Laravel сохраняет значения вариантов в формате JSON (`"seafoam-green"`). Если сохранённое значение больше нельзя десериализовать в ожидаемый тип (например, после удаления варианта перечисления), Laravel снова вызывает функцию feature flag и сохраняет новый результат.

<a name="checking-features"></a>
## Проверка feature flag

Каждая проверка относится к конкретному feature flag и конкретной области действия, например к пользователю или команде. Вызовите `.features()` у объекта этой области (метод входит в trait `HasFeatures` из прелюдии), затем вызовите `active` или `value`.

<a name="users"></a>
### Пользователи

Метод `.features()` доступен в моделях пользователей автоматически. В обработчике получите пользователя через extractor `Authenticated<User>` и вызовите `active`:

```rust
use laravel::prelude::*;

use crate::features;
use crate::models::User;

pub async fn index(user: Authenticated<User>) -> laravel::Result<Response> {
    if user.features().active(features::new_api).await? {
        return servers::v2::index().await;
    }

    servers::v1::index().await
}
```

Вызовите `value`, чтобы получить типизированный результат функции feature flag (`bool` или [значение варианта](#rich-values)):

```rust
match user.features().value(features::purchase_button).await? {
    Some(color) => {
        // Show the button in this color...
    }
    None => {
        // Don't show the button...
    }
}
```

Laravel хранит каждое вычисленное значение в памяти до конца текущего запроса. Если в рамках одного запроса несколько раз проверить один и тот же feature flag для одного пользователя, Laravel обратится к хранилищу только один раз. При последующих запросах Laravel снова читает значение из хранилища.

<a name="teams-and-other-scopes"></a>
### Команды и другие области действия

Чтобы feature flag действовал на всю команду, реализуйте trait `HasFeatures` для модели `Team`. Так можно, например, одновременно показать всем участникам команды новую страницу оплаты. Метод `feature_key` возвращает постоянный идентификатор, по которому Laravel хранит значения для этой команды:

```rust
use laravel::feature::{HasFeatures, ScopeKey};

use crate::models::Team;

impl HasFeatures for Team {
    fn feature_key(&self) -> ScopeKey {
        ScopeKey::new("Team", self.id)
    }
}
```

Выберите для типа области действия короткое постоянное обозначение, например `"Team"`. Если изменить это обозначение, ранее сохранённые значения для этого типа станут недоступны.

Функция feature flag для команды принимает `&Team`. Например, этот feature flag включает новую страницу оплаты для команд с 50 и более местами, а также для 1% команд с меньшим числом мест:

```rust
use laravel::feature::flag;
use laravel::lottery::Lottery;

use crate::models::Team;

#[flag]
pub fn billing_v2(team: &Team) -> bool {
    team.seats >= 50 || Lottery::odds(1, 100).draw()
}
```

Проверяйте feature flag прямо на загруженном экземпляре `Team`:

```rust
if team.features().active(features::billing_v2).await? {
    return Ok(Redirect::to("/billing/v2").into_response());
}
```

Каждый feature flag привязан к типу своей области действия. Поэтому попытка проверить feature flag команды на экземпляре `User` приведёт к ошибке компиляции.

<a name="guests"></a>
### Гости

Для гостей feature flag, принимающие `&User`, считаются неактивными, и функция не вызывается. Чтобы вычислять значение feature flag и для гостей, принимайте `Option<&User>`. Для гостей Laravel передаёт `None`, и все гости используют одно сохранённое значение:

```rust
use laravel::feature::flag;

use crate::models::User;

#[flag]
pub fn holiday_banner(user: Option<&User>) -> bool {
    user.is_none_or(|user| !user.is_staff)
}
```

В обработчиках, доступных и вошедшим пользователям, и гостям, используйте extractor `Auth<User>` и вызывайте `.features()` прямо на `Option<User>`, который возвращает `auth.user()`. Если вернулось `None`, Laravel вычисляет значение feature flag для гостя:

```rust
use laravel::auth::Auth;
use laravel::prelude::*;

use crate::features;
use crate::models::User;

pub async fn home(auth: Auth<User>) -> laravel::Result<Response> {
    let user = auth.user().await?;

    if user.features().active(features::holiday_banner).await? {
        // Show the banner...
    }

    Ok(view("home", ()).into_response())
}
```

Чтобы проверить или обновить значение для гостей напрямую, без `Option<User>`, вызовите `feature::guest::<User>()`.

<a name="application-wide-features"></a>
### Feature flag для всего приложения

Если feature flag имеет одно значение для всех (например, он управляет баннером о плановых работах), определите функцию с атрибутом `#[flag]` без параметра области действия:

```rust
use laravel::feature::flag;

#[flag]
pub fn maintenance_banner() -> bool {
    false
}
```

Проверяйте и обновляйте feature flag для всего приложения с помощью функций верхнего уровня в модуле `laravel::feature`:

```rust
use laravel::feature;

if feature::active(features::maintenance_banner).await? {
    // ...
}
```

<a name="middleware"></a>
### Middleware

Чтобы маршрут был доступен только пользователям, для которых включён feature flag, подключите middleware `RequireFeature`. Если feature flag неактивен, Laravel вернёт ответ `400 Bad Request`:

```rust
use laravel::feature::RequireFeature;
use laravel::prelude::*;

use crate::features;

pub fn routes(route: &mut Router) {
    route
        .get("/api/servers", servers::index)
        .middleware(RequireFeature::new(features::new_api));
}
```

Чтобы потребовать включения нескольких feature flag, подключите по одному `RequireFeature` на каждый из них. Чтобы вернуть свой ответ при неактивном feature flag, добавьте в цепочку вызов `.otherwise(..)` и передайте ему обработчик:

```rust
route
    .get("/servers", servers::index)
    .middleware(
        RequireFeature::new(features::new_api)
            .otherwise(async || Redirect::to("/upgrade")),
    );
```

`RequireFeature` поддерживает feature flag для пользователей и для всего приложения. Для feature flag команд напишите собственный [middleware](middleware.md), который определяет команду и вызывает `team.features().active(..)`.

<a name="sharing-features-with-pages"></a>
### Передача feature flag на страницы

Страницам фронтенда часто нужны feature flag, чтобы показывать или скрывать элементы интерфейса. Метод `.all()` возвращает все feature flag, определённые для этого типа области действия, в виде объекта JSON. Ключи объекта — имена в хранилище. Для неактивных feature flag возвращается `false`, а значения вариантов сериализуются в JSON:

```json
{ "new_api": true, "purchase-button": "seafoam-green", "holiday_banner": false }
```

В приложении на [Inertia](inertia.md) передайте этот объект из метода [`share`](inertia.md#shared-data) вашего middleware, чтобы объект был доступен на каждой странице:

```rust
// src/http/middleware/handle_inertia_requests.rs
use laravel::inertia::{self, Props, props};
use laravel::prelude::*;

use crate::models::User;

impl inertia::Middleware for HandleInertiaRequests {
    async fn share(&self, request: &Request) -> laravel::Result<Props> {
        let user: Option<User> = request.user().await?;
        let features = user.features().all().await?;

        Ok(props! {
            features => features,
        })
    }
}
```

Для [шаблонов](templates.md), которые рендерятся на сервере, добавьте `ShareFeatures` в группу middleware `web` в файле `src/app.rs`:

```rust
use laravel::feature::ShareFeatures;

.with_middleware(|middleware, _| {
    middleware.web(|web| {
        web.append(ShareFeatures::<User>::new());
    });
})
```

После этого в шаблонах можно вызывать `feature(name)` с именем, под которым хранится feature flag. Если feature flag с таким именем не определён, рендеринг шаблона завершится ошибкой:

```jinja
{% if feature("new_api") %}
    <a href="/api/docs">Try the new API</a>
{% endif %}

{% if feature("purchase-button") == "tart-orange" %}
    <button class="bg-orange-500">Buy now</button>
{% endif %}
```

> [!WARNING]
> Скрытие ссылки или кнопки в интерфейсе само по себе не защищает соответствующий маршрут. Всегда проверяйте feature flag в обработчике маршрута или защищайте маршрут с помощью [`RequireFeature`](#middleware).

<a name="eager-loading"></a>
### Жадная загрузка

При рендеринге списка областей действия (например, таблицы команд) проверка feature flag отдельным запросом для каждой области приводит к N+1 запросам к хранилищу. Вызовите `feature::load` перед циклом, чтобы получить значения для всех областей действия одним запросом:

```rust
use laravel::feature;

feature::load(features::billing_v2, &teams).await?;

for team in &teams {
    let billing = team.features().active(features::billing_v2).await?;

    // ...
}
```

<a name="updating-values"></a>
## Обновление значений

Сохранённое значение для конкретной области действия можно обновить программно из обработчика, команды или job. Например, так можно предоставить клиенту ранний доступ к новой возможности:

```rust
use crate::features::{self, ButtonColor};

user.features().activate(features::new_api).await?;

user.features()
    .activate_with(features::purchase_button, ButtonColor::TartOrange)
    .await?;

user.features().deactivate(features::new_api).await?;
user.features().forget(features::purchase_button).await?;
```

Для булевых feature flag используйте `activate`, а для feature flag со значениями вариантов — `activate_with`. Вызов `forget` удаляет сохранённую строку, поэтому при следующей проверке Laravel снова вызовет функцию feature flag. Для feature flag всего приложения используйте соответствующие функции верхнего уровня, например `feature::deactivate(features::maintenance_banner).await?`.

<a name="every-scope-at-once"></a>
### Во всех областях действия сразу

Когда возможность готова к запуску для всех или в эксперименте определился лучший вариант, вызовите `feature::everyone()`, чтобы сразу обновить все сохранённые записи этого feature flag:

```rust
use laravel::feature;

use crate::features::{self, ButtonColor};

feature::everyone().activate(features::new_api).await?;

feature::everyone()
    .activate_with(features::purchase_button, ButtonColor::SeafoamGreen)
    .await?;
```

Методы `activate`, `activate_with` и `deactivate` изменяют только записи, которые уже есть в базе данных. Если feature flag для пользователя ещё ни разу не проверяли, первая проверка по-прежнему вернёт результат его функции. Поэтому, завершая поэтапный запуск, обновите и саму функцию. Вызов `forget` удаляет все сохранённые записи этого feature flag, и при следующей проверке для каждой области действия функция выполнится заново.

<a name="purging-features"></a>
### Стирание значений feature flag

Команда `feature:purge` удаляет из хранилища строки со значениями feature flag. Если feature flag по-прежнему определён в коде, при следующей проверке его значение будет заново вычислено функцией с атрибутом `#[flag]`. Если feature flag уже удалён из кода, команда просто удалит его старые строки:

```shell
laravel feature:purge new_api purchase-button
```

Если запустить `feature:purge` без указания имён, команда сотрёт все сохранённые значения, и значения всех определённых feature flag будут вычислены заново. Передайте `--except`, чтобы сохранить значения для указанных имён. Чтобы стереть значения только тех feature flag, которые больше не определены в приложении, передайте `--except-defined` (например, при deploy):

```shell
laravel feature:purge --except-defined
```

<a name="flags-by-name"></a>
## Поиск feature flag по имени

Дашборд администратора или API получает имена feature flag в виде строк, а не в виде типов, которые `#[flag]` создаёт на этапе компиляции. Вызовите `feature::find`, чтобы найти feature flag по имени, под которым он хранится, и получить его как `AnyFlag`. Если feature flag не определён, функция вернёт `None`. Все методы проверки и изменения принимают `AnyFlag`, а значения вариантов передаются в формате JSON.

Например, этот обработчик обновляет feature flag пользователя по адресу `PUT /admin/users/{user}/flags` (защитите маршрут, настроив [авторизацию](authorization.md) для администраторов):

```rust
use laravel::feature;
use laravel::http::NoContent;
use laravel::prelude::*;

use crate::models::User;

#[laravel::input]
#[validate(anyone)]
pub struct UpdateFlag {
    #[validate(required)]
    name: String,
    value: Option<serde_json::Value>,
}

pub async fn update(
    user: User,
    Valid(input): Valid<UpdateFlag>,
) -> laravel::Result<NoContent> {
    let flag = feature::find(&input.name).or_abort(404)?;

    match input.value {
        Some(value) => user.features().activate_with(flag, value).await?,
        None => user.features().deactivate(flag).await?,
    }

    Ok(NoContent)
}
```

Значение JSON должно десериализоваться в тип, который ожидает feature flag (`true` подходит для feature flag типа `bool`, а для значения `"seafoam-green"` результатом будет `ButtonColor::SeafoamGreen`). Если значение недопустимо, Laravel вернёт ответ с кодом `422` и именем feature flag, а хранилище останется без изменений. Чтобы получить список всех feature flag, определённых в приложении, вызовите `feature::defined()`.

<a name="custom-stores"></a>
## Собственные хранилища

Чтобы сохранять feature flag в другом бэкенде, например в Redis или во внешнем сервисе feature flag, реализуйте trait `laravel::feature::FeatureStore`. Значения передаются в виде строк JSON, а ключ состоит из имени feature flag и области действия:

```rust
use laravel::feature::{FeatureStore, ScopeKey, StoredValues};

pub struct RedisFeatureStore;

impl FeatureStore for RedisFeatureStore {
    async fn get_many(
        &self,
        features: &[&str],
        scopes: &[ScopeKey],
    ) -> laravel::Result<StoredValues> {
        // Read every pair's value in one round trip...
        todo!()
    }

    async fn add(
        &self,
        feature: &str,
        scope: &ScopeKey,
        value: &str,
    ) -> laravel::Result<Option<String>> {
        // Store the value unless the scope has one, returning any existing value...
        todo!()
    }

    async fn set(
        &self,
        feature: &str,
        scope: &ScopeKey,
        value: &str,
    ) -> laravel::Result<()> {
        // Store the value, replacing any earlier one...
        todo!()
    }

    async fn update_all(&self, feature: &str, value: &str) -> laravel::Result<()> {
        // Replace every stored value of the feature...
        todo!()
    }

    async fn forget(&self, feature: &str, scope: &ScopeKey) -> laravel::Result<()> {
        // Delete the scope's value...
        todo!()
    }

    async fn purge(&self, features: &[&str]) -> laravel::Result<()> {
        // Delete every value of these features...
        todo!()
    }

    async fn stored_names(&self) -> laravel::Result<Vec<String>> {
        // Return the name of every feature that has a stored value...
        todo!()
    }
}
```

В `add` проверка наличия значения и вставка должны быть одной атомарной операцией (например, вставкой с игнорированием конфликтов по уникальному ключу). Тогда одновременные первые проверки получат одно и то же значение. Хранилище, которое работает с удалённым сервисом feature flag, может также реализовать `defined_for`, чтобы сделать доступными feature flag, не объявленные в Rust. Найти их можно через `user.features().find(name)`.

Зарегистрируйте своё хранилище в файле `src/app.rs` внутри `with_services`, затем выберите его с помощью `FEATURE_STORE=redis`:

```rust
Application::configure()
    .with_services(|app| {
        app.features()
            .extend("redis", |_app| async { Ok(RedisFeatureStore) });
    })
```

Пакеты могут регистрировать собственные хранилища в методе `register` своего [service provider](packages.md#service-providers), вызвав `app.features().extend(..)`.

<a name="testing"></a>
## Тестирование

По умолчанию тесты используют хранилище `memory`. Каждый тест запускается в изолированном приложении с пустым хранилищем, поэтому таблица `features` не нужна.

Используйте `feature::fake`, чтобы зафиксировать значение feature flag для всех областей действия до конца теста:

```rust
use laravel::feature;
use laravel::testing::prelude::*;

use app::features::{self, ButtonColor};

#[laravel::test]
async fn the_new_api_lists_servers(app: Application) {
    feature::fake(features::new_api, true);
    feature::fake(features::purchase_button, Some(ButtonColor::TartOrange));

    app.get("/api/servers").await.assert_ok();
}
```

Чтобы возвращать разные значения для разных областей действия, передайте в `feature::fake_using` замыкание, которое принимает параметр области действия feature flag (в этом примере `&User`):

```rust
feature::fake_using(features::new_api, |user| user.id == 1);
```

Для feature flag с [лотереей](lottery.md#testing) можно вызвать `Lottery::always_win()` или `Lottery::always_lose()`. В HTTP-тестах, где важен конкретный feature flag, лучше использовать `feature::fake` вместо `Lottery::fix`: при очистке устаревших сессий и работе `ShareFeatures` заранее заданные результаты лотереи могут быть использованы ещё до вызова вашего обработчика.
