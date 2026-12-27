# Руководство по обновлению

В этом руководстве собраны несовместимые изменения API, изменения поведения по умолчанию и важные шаги при переходе между релизами Laravel для Rust (`laravel-rust`).

При переходе на несколько версий вперёд выполните инструкции для каждой версии по порядку, начиная со следующей после текущей и заканчивая целевой.

---

<a name="v0-7-0"></a>
## v0.7.0

### Несовместимые изменения API

#### В `config::app::App` появилось новое поле

В `laravel::config::app::App` появилось поле `asset_url` типа `Option<String>`. Если вы явно перечисляете все поля в литерале этой структуры, добавьте `asset_url: None` или укажите `..App::from_env(env)`, чтобы заполнить поля, которые вы не задали.

**Что искать:** вхождения `App {` в каталогах `src/config/` и `tests/`.

---

### Изменения поведения и необязательные правки

- **URL ассетов.** Если задана переменная окружения `ASSET_URL`, страницы теперь загружают ассеты сборки Vite с этого URL. В прежних версиях фреймворк игнорировал эту переменную во время выполнения. Перед deploy загрузите `public/build` в [свою CDN](templates.md#serving-assets-from-a-cdn) или удалите переменную `ASSET_URL`.
- **Файлы в диалогах с ИИ.** Для сохранённого диалога Laravel теперь хранит ссылку на каждый файл, который вы прикрепили с диска хранилища или по локальному пути. При следующих обращениях в этом диалоге Laravel читает файл заново. Если ваше приложение удаляет такие файлы после первого ответа, храните их, пока [диалог](ai.md#conversations) можно продолжить. Загруженные файлы по-прежнему сохраняются вместе с сообщением.
- **Отправка файлов OpenAI-совместимым провайдерам.** Laravel теперь отправляет этим провайдерам PDF, аудио и другие файлы. В прежних версиях Laravel без предупреждения пропускал все файлы, кроме изображений. По URL можно прикреплять только изображения, поэтому для других файлов `Attachment::from_url` теперь возвращает ошибку. Вместо этого прикрепите содержимое файла.
- **Домены для веб-поиска.** OpenAI и xAI теперь учитывают списки доменов, которые вы разрешили или заблокировали в `web_search()`. Gemini не умеет фильтровать по доменам, поэтому теперь запрос с таким фильтром завершается ошибкой. Раньше в этом случае Gemini искал по всем сайтам. Уберите фильтр у агентов, которые используют Gemini.
- **Фильтры поиска по null.** Typesense не умеет фильтровать по `null`, поэтому такие поисковые запросы теперь завершаются ошибкой. Добавьте в индекс логическое поле, например `has_author`, и фильтруйте по нему. Meilisearch по-прежнему поддерживает `is_null` и `is_not_null`, но возвращает ошибку при сравнении диапазона или списка с `null`.
- **Восстановление workflow.** Команда `workflow:recover` теперь возвращает run в queue, только когда он просрочен как минимум на 15 минут. Так команда не дублирует job, которые ещё ждут выполнения в загруженной queue. Если вы запускаете команду вручную после очистки queue, запустите её ещё раз через 15 минут.
- **Регион SQS.** Если переменная окружения `SQS_REGION` уже задана, соединение `sqs` теперь использует её вместо `AWS_DEFAULT_REGION`.
- **Навыки агентов.** В новые приложения теперь входят обновлённые навыки агентов. Навык аутентификации охватывает двухфакторную аутентификацию, персональные token доступа и подтверждение пароля. Обновление фреймворка не меняет навыки в вашем репозитории. Поручите обновление своему агенту для работы с кодом:

    ```text
    Update the skills in .agents/skills to match https://github.com/laravel/rust/tree/v0.7.0/.agents/skills. Keep any changes and skills we added ourselves, and add any new skills to the Skills section of AGENTS.md.
    ```

---

<a name="v0-6-0"></a>
## v0.6.0

### Несовместимые изменения API

#### Изменились некоторые имена таблиц и параметров маршрутов

В Laravel изменились правила образования форм единственного и множественного числа в английском языке. Большинство имён осталось прежним, но некоторые модели теперь по умолчанию читают данные из другой таблицы, а у некоторых [ресурсных маршрутов](routing.md#resource-routes) изменилось имя параметра. Код по-прежнему компилируется, поэтому проверьте эти имена перед deploy:

| Модель | Прежняя таблица | Новая таблица |
| --- | --- | --- |
| `Feedback` | `feedbacks` | `feedback` |
| `Medium` | `mediums` | `media` |
| `Schema` | `schemata` | `schemas` |
| `CameraLens` | `camera_lens` | `camera_lenses` |
| `Travel` | `travels` | `travel` |
| `Energy` | `energy` | `energies` |

| Ресурс | Прежний параметр | Новый параметр |
| --- | --- | --- |
| `caches` | `{cach}` | `{cache}` |
| `media` | `{media}` | `{medium}` |
| `data` | `{datum}` | `{data}` |
| `lenses` | `{lense}` | `{lens}` |

Это лишь примеры. Проверьте и другие модели, в именах которых есть неисчисляемые существительные или слова, которые образуют формы числа не по общим правилам. Если имя таблицы изменилось, укажите в модели прежнее имя, чтобы она продолжила использовать существующую таблицу:

```rust
#[model(table = "feedbacks")]
pub struct Feedback {
    pub id: i64,
    pub message: String,
}
```

Метод `constrained` в миграциях следует тем же правилам. Если миграция вызывает `table.foreign_id("feedback_id").constrained()`, явно укажите таблицу через `table.foreign_id("feedback_id").references("feedbacks")`. Строковые helper `plural` и `singular` тоже возвращают новые формы.

**Что искать:** структуры с `#[model]` без опции `table`, а также вхождения `.constrained()`, `resource!`, `.plural()` и `.singular()` в каталогах `src/` и `database/`.

#### Метод `isolation_lock_expires_at` переименован в `isolated_for`

Если в структуре команды определён метод `isolation_lock_expires_at`, который задаёт срок действия [блокировки изолированной команды](console.md#isolatable-commands), переименуйте его в `isolated_for`. Тип возвращаемого значения остался прежним. Laravel игнорирует метод со старым именем, поэтому срок блокировки истечёт через час, как задано по умолчанию.

**Что искать:** вхождения `isolation_lock_expires_at` в каталоге `src/`.

#### Тип `RelationCount` заменён на `RelationAggregate<u64>`

Вызовы `User::posts.count()` и `count_where` теперь возвращают `laravel::model::RelationAggregate<u64>` вместо `laravel::model::RelationCount`. Вызовы вроде `User::posts.count().ge(3)` менять не нужно. Если вы явно указываете тип, например в сигнатуре функции, замените его.

**Что искать:** вхождения `RelationCount` в каталоге `src/`.

#### В структурах конфигурации появились новые поля

Литерал любой из этих структур с явным перечислением всех прежних полей больше не компилируется. Добавьте новые поля или заполните поля, которые вы не задали, через `from_env`, как в `..S3Disk::from_env(env)`:

| Тип | Новые поля |
| --- | --- |
| `laravel::config::filesystems::S3Disk` | `server_side_encryption`, `kms_key_id`, `bucket_key_enabled`, `storage_class` |
| `laravel::config::mail::Mail` | `tries`, `backoff` |
| `laravel::config::ai::Anthropic` | `headers` |
| `laravel::config::cloud::Cloud` | `error_monitoring`, `command_uuid` |

**Что искать:** вхождения `S3Disk {`, `Mail {`, `Anthropic {` и `Cloud {` в каталогах `src/` и `tests/`.

#### В типах SDK для ИИ появились новые поля

Если вы сами создаёте или деструктурируете значения этих типов, например в собственном провайдере ИИ, добавьте новое поле:

| Тип | Новое поле | Какое значение использовать |
| --- | --- | --- |
| `Step`, `StepResponse` | `raw_usage` | `serde_json::Value::Null` |
| `ProviderError` | `usage` | `None` |
| `Event::StreamStart` | `conversation_id` | `None` |

При сопоставлении с `Event::StreamStart` можно вместо этого добавить `..` в конец шаблона.

**Что искать:** вхождения `StepResponse {`, `Step {`, `ProviderError {` и `StreamStart {` в каталогах `src/` и `tests/`.

#### Макрос `#[derive(Authenticatable)]` использует ещё два имени

Этот derive теперь добавляет в тип пользователя метод `token_can` для проверки [scope для token](api-authentication.md#checking-scopes). Если вы уже определили метод с таким именем, переименуйте свой метод.

Кроме того, этот derive теперь использует поле `two_factor` как [учётные данные пользователя для двухфакторной аутентификации](two-factor-authentication.md#setting-up). Если вы используете поле с таким именем для другой цели, переименуйте его, а прежнее имя столбца сохраните с помощью `#[column("two_factor")]`.

**Что искать:** вхождения `fn token_can` и `two_factor:` в каталоге `src/models/`.

#### Правило `distinct` требует список

Атрибут `#[validate(distinct)]` у поля, которое хранит одно значение, например `String`, теперь вызывает ошибку компиляции. В прежних версиях такой код компилировался, но ни один запрос не проходил валидацию. Чтобы проверить уникальность одного поля среди элементов списка, укажите это поле в правиле для списка, как в примере с `#[validate(distinct(email))]` у `invitees: Vec<Invitee>`.

**Что искать:** вхождения `distinct` в атрибутах `#[validate]` в каталоге `src/`.

---

### Изменения поведения и необязательные правки

- **Ограничение частоты попыток входа.** Методы `attempt` и `validate` теперь допускают [пять попыток в минуту](authentication.md#throttling-login-attempts) для каждого сочетания логина и сети клиента, даже если вы не вызываете `throttle`. Если вы сами считаете попытки через `rate_limit::attempt`, удалите этот код. Чтобы изменить лимит, вызовите `throttle` для попытки входа. Когда срабатывает лимит, клиенты, ожидающие JSON, теперь получают ответ с кодом `429` вместо `422`.
- **Столбцы с IP-адресами.** В PostgreSQL вызов `table.ip_address(..)` теперь создаёт столбец типа `inet` вместо `varchar(45)`. Существующие столбцы остаются прежними, а поля типа `IpAddr` могут читать оба типа столбцов. Поле типа `String` не может прочитать столбец типа `inet`, поэтому чтение завершится ошибкой в любой базе данных, для которой вы выполнили миграции с нуля, например в тестовой. Измените тип поля на `std::net::IpAddr` или укажите в миграции `table.string("ip_address").length(45)`.
- **Вставка с обновлением в MySQL и MariaDB.** Если строка, переданная в [`upsert`](queries.md#upserts), конфликтует с существующей строкой по уникальному индексу, состав столбцов которого отличается от указанного вами, операция теперь завершается ошибкой нарушения уникальности. В прежних версиях обновлялась строка, с которой возник конфликт.
- **Традиционный китайский.** Посетители, у которых выбран `zh_TW` или `zh_HK`, больше не увидят переводов из `lang/zh.json`: `zh` соответствует упрощённому китайскому. Чтобы перевести для них приложение, добавьте `lang/zh_Hant.json`.

---

<a name="v0-5-0"></a>
## v0.5.0

### Несовместимые изменения API

#### Отправка job возвращает `Option`

Дождавшись результата отправки, вы узнаете, попал ли job в queue. Если Laravel пропустил [уникальный job](queues.md#unique-jobs), потому что блокировка уже захвачена при другой отправке, результатом будет `None`:

| Вызов | Было | Стало |
| --- | --- | --- |
| `queue::dispatch(job).await?` | `JobId` | `Option<JobId>` |
| `queue::bulk(jobs).await?` | `Vec<JobId>` | `Vec<Option<JobId>>` |
| `queue::chain(jobs).await?` | `ChainDispatched` | `Option<ChainDispatched>` |

Если результат вызова не используется, менять вызов не нужно. Если вы сохраняете или возвращаете ID, обработайте `None`. Для job без требования уникальности результатом всегда будет `Some`.

**Что искать:** вхождения `JobId` и `ChainDispatched`, а также привязки через `let` для результатов `queue::dispatch`, `queue::bulk` и `queue::chain` в каталогах `src/` и `tests/`.

#### Метод `retry_on_lost_connection` удалён

Laravel теперь по умолчанию повторяет запросы после разрыва соединения, поэтому метод `Query::retry_on_lost_connection` удалён. Удалите все его вызовы.

**Что искать:** вхождения `retry_on_lost_connection` в каталогах `src/`, `database/` и `tests/`.

#### В `config::app::App` появились поля `locale` и `fallback_locale`

В `laravel::config::app::App` появились поля `locale` и `fallback_locale`. Их значения берутся из переменных окружения `APP_LOCALE` и `APP_FALLBACK_LOCALE`. В обоих полях значение по умолчанию — `en`. Литерал структуры с явным перечислением всех прежних полей больше не компилируется. Добавьте оба поля или укажите `..App::from_env(env)`, чтобы заполнить поля, которые вы не задали.

**Что искать:** вхождения `App {` в каталогах `src/` и `tests/`.

---

### Изменения поведения и необязательные правки

- **Разрыв соединения с базой данных.** Если соединение разрывается во время выполнения запроса, Laravel подключается заново и повторяет запрос один раз. Это касается и запросов на запись. Из этого правила исключены курсоры и запросы внутри транзакции. Если запись успела пройти commit до разрыва соединения, повтор запроса может применить изменение второй раз. Защитите уникальным индексом операции записи, которые нельзя выполнять повторно, например создание заказа.
- **Ограничение частоты запросов для IPv6.** Лимиты для гостей и ограничение частоты попыток входа теперь общие для всех адресов в одной сети IPv6 с префиксом `/64`. Для IPv4 лимиты по-прежнему действуют отдельно для каждого адреса. Если вы формируете собственные ключи для ограничения частоты запросов на основе `request.ip()`, используйте `request.ip_network()`, чтобы получить такое же поведение.

---

<a name="v0-4-0"></a>
## v0.4.0

### Несовместимые изменения API

#### Правила валидации принимают массив значений

В атрибутах `#[validate]` заключайте значения для `one_of`, `not_one_of`, `contains` и `doesnt_contain` в квадратные скобки. Например, замените `one_of("draft", "published")` на `one_of(["draft", "published"])`, а `contains("editor")` на `contains(["editor"])`.

[Условные правила](validation.md#conditional-rules) теперь проверяют, совпадает ли значение хотя бы с одним элементом массива, вектора или среза Rust. Если вы использовали `required_if(ids, [1, 2])` для сравнения массива целиком, используйте `required_if(ids, json!([1, 2]))`.

#### У моделей появился метод `load_where`

Если в структуре с атрибутом `#[model]` есть поле или метод с именем `load_where`, переименуйте это поле или метод, чтобы имя не конфликтовало с новым [методом загрузки отношений](model-relationships.md#loading-into-models-you-already-have). Если поле соответствует столбцу базы данных с именем `load_where`, добавьте атрибут `#[column("load_where")]` к переименованному полю. Сам столбец переименовывать не нужно.

#### Отдельный тип `laravel::str::Ulid` использует нижний регистр

Под именем `laravel::str::Ulid` Laravel больше не реэкспортирует тип `Ulid` из crate `ulid`. Новый тип форматируется, сериализуется и хранится в нижнем регистре, как принято для ULID в Laravel, а при разборе принимает строки в обоих регистрах. Его единственный собственный метод — `timestamp_ms()`:

| Было | Стало |
| --- | --- |
| `Ulid::new()` | `laravel::str::ulid()` |
| `ulid.to_string()` или `ulid.to_str(&mut buf)`, в верхнем регистре | `ulid.to_string()`, в нижнем регистре |
| Любой другой метод crate `ulid`, например `ulid.increment()` или `Ulid::with_source(&mut rng)` | Преобразуйте значения с помощью `ulid::Ulid::from(id)` и `Ulid::from(value)`, используя `ulid` версии 3 |

**Что искать:** вхождения `Ulid::new(`, `.to_str(`, `.increment()`, `with_source` и `ulid::Ulid` в каталогах `src/`, `database/` и `tests/`, а также `ulid =` в `Cargo.toml`.

Только `laravel::str::Ulid` реализует `ModelKey` и поддерживает преобразование в значения базы данных и обратно. Если ключ модели имеет тип `ulid::Ulid`, замените его на `laravel::str::Ulid`.

Предыдущие версии сохраняли ключи в верхнем регистре. При привязке `Ulid` к параметру запроса Laravel теперь использует нижний регистр. В PostgreSQL и SQLite текст сравнивается с учётом регистра, поэтому `find`, привязка модели к маршруту и условия `where` по этим столбцам больше не находят строки со значениями в верхнем регистре. В миграции приведите к нижнему регистру и сами ключи, и значения в столбцах, которые на них ссылаются, например с помощью `UPDATE posts SET id = lower(id)` и `UPDATE comments SET post_id = lower(post_id)`. Если эти столбцы связаны ограничением внешнего ключа, удалите ограничение перед обновлением и восстановите его после. Правила сортировки MySQL по умолчанию не учитывают регистр, поэтому там эти строки по-прежнему находятся.

#### В `TypesenseEngine` появилось поле `embedding_api_key`

В `laravel::config::search::TypesenseEngine` появилось поле `embedding_api_key`. Его значение берётся из переменной окружения `TYPESENSE_EMBEDDING_API_KEY`. Литерал структуры с явным перечислением всех прежних полей больше не компилируется. Добавьте `embedding_api_key: None` или укажите `..TypesenseEngine::from_env(env)`, чтобы заполнить поля, которые вы не задали.

**Что искать:** вхождения `TypesenseEngine {` в каталогах `src/` и `tests/`.

#### Для привязки с учётом родительской модели требуется отношение

[Вложенная модель](models.md#nested-models) привязывается с учётом родительской, если для дочернего параметра указан собственный ключ привязки, как в `/users/{user}/blog/{post:slug}`, или если на маршруте или группе вызван `scope_bindings`. Если обработчик привязывает обе модели, а отношения между ними нет, прежние версии искали дочернюю модель без учёта родительской. Теперь Laravel возвращает ошибку `500` с указанием обеих моделей. Маршрут по-прежнему компилируется, поэтому ошибка возникает только при запросе к нему. В каналах broadcasting с таким ограничением привязки отсутствие отношения между моделями тоже приводит к ошибке `500`. При попытке привязать модель с собственной реализацией `RouteModel` как дочернюю с таким ограничением Laravel всегда возвращает `500`.

Если дочерняя модель принадлежит родительской, добавьте [отношение](model-relationships.md) между ними. Если модели не связаны, например если в `/groups/{group}/periods/{period:number}` несколько групп используют один и тот же период, вызовите `without_scoped_bindings` на маршруте или группе:

```rust
route
    .put("/groups/{group}/periods/{period:number}", groups::periods::update)
    .without_scoped_bindings();
```

**Что искать:** в каталоге `src/` найдите пути маршрутов, где параметр `{child:key}` вложен в другой параметр, а также вхождения `scope_bindings` и `impl RouteModel`.

#### `RequestGuard::user` принимает `&mut Request`

`laravel::auth::RequestGuard::user` теперь принимает `request: &mut Request` вместо `request: &Request`. Это позволяет guard добавлять проверенные учётные данные, например разрешения, заданные для token, через `request.extensions_mut()`. Обновите свои реализации `RequestGuard`, чтобы они принимали `&mut Request`.

**Что искать:** вхождения `impl RequestGuard for` в каталогах `src/` и `tests/`.

#### В `S3Disk` появились поля `prefix`, `connect_timeout` и `timeout`

В `laravel::config::filesystems::S3Disk` появились поля `prefix`, `connect_timeout` и `timeout`. Метод `S3Disk::from_env` читает значение `prefix` из переменной окружения `AWS_PREFIX`. Литерал структуры с явным перечислением всех прежних полей больше не компилируется. Добавьте `prefix: String::new()`, `connect_timeout: None` и `timeout: None` или укажите `..S3Disk::from_env(env)` или `..S3Disk::new(bucket, region)`, чтобы заполнить поля, которые вы не задали.

**Что искать:** вхождения `S3Disk {` в каталогах `src/` и `tests/`.

---

### Изменения поведения и необязательные правки

- **«Запомнить меня».** Laravel теперь проверяет срок действия, записанный в каждом cookie «Запомнить меня». В cookie из предыдущих версий срок действия не записан, поэтому пользователям, которые выбрали «Запомнить меня», придётся войти снова, когда истекут их сессии.

---

<a name="v0-3-0"></a>
## v0.3.0

### Несовместимые изменения API

#### При несовпадении CSRF token Laravel возвращает `403` с ошибкой `TokenMismatch`

Если CSRF token отсутствует или не совпадает с ожидаемым, `PreventRequestForgery` теперь возвращает `403 Forbidden` с ошибкой `laravel::http::middleware::TokenMismatch` и заголовком ответа `X-CSRF-Error: token-mismatch` вместо нестандартного кода состояния `419 Page Expired`. Встроенное переопределение текстового описания кода (`419 => "Page Expired"`) тоже удалено, поскольку проект стандарта IETF `draft-ietf-httpbis-pre-denied` присваивает коду `419` описание `Purpose Declined`.

**Что искать:** вхождения `419` и `Page Expired` в каталогах `src/` и `tests/`.

Если в `src/app.rs` вы обрабатываете формы Inertia с истёкшим сроком действия, проверяйте тип ошибки `TokenMismatch` в `errors.render` (или вызывайте `error.is::<TokenMismatch>()` в `errors.respond`) вместо проверки `response.status() == 419`. Тогда другие ответы с кодом `403`, например при отказе в авторизации, не приведут к перенаправлению.

```rust
use laravel::http::middleware::TokenMismatch;
use laravel::prelude::*;

Application::configure()
    .with_errors(|errors, _| {
        errors.render(|_: &TokenMismatch, request, _| {
            if request.header("X-Inertia").is_some() {
                return Some(
                    Redirect::back()
                        .status(303)
                        .with("status", "The page expired. Please try again."),
                );
            }

            None
        });
    })
```

Если код фронтенда проверял `status === 419` (например, в listener Inertia для события `httpException` или в обработчике `fetch`), теперь проверяйте заголовок ответа `X-CSRF-Error` (`headers["x-csrf-error"] === "token-mismatch"`).

#### Единый API базы данных и удаление `laravel::db::sqlx`

Laravel заменил `sqlx` собственным внутренним слоем драйверов на базе `tokio-postgres`, `mysql_async` и `rusqlite`. Вместо двух API с типами `Any*` и с обобщённым типом `Connection<DB>` теперь используется единый набор конкретных типов в `laravel::db`. Модуль `laravel::db::sqlx` и тип `laravel::db::Backend` удалены.

**Что искать:** вхождения `AnyConnection`, `AnyTransaction`, `AnyQuery`, `AnyRow`, `AnyQueryResult`, `AnyResultSet`, `connection_for`, `default_connection_for`, `db::sqlx`, `sqlx::`, `PgConnectOptions`, `MySqlConnectOptions`, `SqliteConnectOptions` и `Backend` в каталогах `src/`, `database/` и `tests/`.

| Было | Стало |
| --- | --- |
| `laravel::db::AnyConnection` | `laravel::db::Connection` |
| `laravel::db::AnyTransaction<'_>` | `laravel::db::Transaction<'_>` |
| `laravel::db::AnyQuery<'_>` | `laravel::db::Query<'_>` |
| `laravel::db::AnyRow` | `laravel::db::Row` |
| `laravel::db::AnyQueryResult` | `laravel::db::QueryResult` |
| `laravel::db::AnyResultSet` | `laravel::db::ResultSet` |
| `laravel::db::connection_for::<DB>(name)` | `laravel::db::connection(name)` |
| `laravel::db::default_connection_for::<DB>()` | `laravel::db::default_connection()` |
| `laravel::db::sqlx::AssertSqlSafe` | `laravel::db::AssertSqlSafe` |
| `laravel::db::sqlx::Error` | `laravel::db::DatabaseError` |
| `sqlx::postgres::PgConnectOptions` | `laravel::config::database::PostgresOptions` |
| `sqlx::mysql::MySqlConnectOptions` | `laravel::config::database::MySqlOptions` |
| `sqlx::sqlite::SqliteConnectOptions` | `laravel::config::database::SqliteOptions` |

Измените сигнатуры функций миграций в `database/migrations/`, чтобы они принимали `&mut Transaction<'_>` или `&Connection`:

```rust
// Before (database/migrations/0001_01_01_000000_create_users_table.rs)
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema().create("users", |table| {
        table.id();
        table.string("email").unique();
    }).await?;

    Ok(())
}
```

```rust
// After (database/migrations/0001_01_01_000000_create_users_table.rs)
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema().create("users", |table| {
        table.id();
        table.string("email").unique();
    }).await?;

    Ok(())
}
```

Замените `connection_for`, `default_connection_for`, `AnyConnection`, `AnyRow` и `sqlx::AssertSqlSafe` в коде приложения, репозиториях и собственных реализациях `FromRow` или `Decode`:

```rust
// Before
use laravel::db::{self, AnyRow, FromRow};
use laravel::db::sqlx::AssertSqlSafe;

let connection = db::default_connection_for::<db::sqlx::Postgres>()?;

let rows: Vec<AnyRow> = connection
    .query(AssertSqlSafe(format!("SELECT id FROM {table}")))
    .select()
    .await?;

impl FromRow for Summary {
    fn from_row(row: &AnyRow) -> laravel::Result<Self> {
        Ok(Self { id: row.try_get("id")? })
    }
}
```

```rust
// After
use laravel::db::{self, AssertSqlSafe, FromRow, Row};

let connection = db::default_connection()?;

let rows: Vec<Row> = connection
    .query(AssertSqlSafe(format!("SELECT id FROM {table}")))
    .select()
    .await?;

impl FromRow for Summary {
    fn from_row(row: &Row) -> laravel::Result<Self> {
        Ok(Self { id: row.try_get("id")? })
    }
}
```

При приведении ошибки к конкретному типу замените `sqlx::Error` на `laravel::db::DatabaseError` и вызывайте `as_server_error()` (или используйте helper `db::is_unique_violation`, `db::is_foreign_key_violation`, `db::is_check_violation` и `db::is_lost_connection`):

```rust
// Before
if let Some(error) = err.downcast_ref::<laravel::db::sqlx::Error>() {
    if let Some(db_error) = error.as_database_error() {
        let code = db_error.code();
    }
}
```

```rust
// After
if let Some(error) = err.downcast_ref::<laravel::db::DatabaseError>() {
    if let Some(server) = error.as_server_error() {
        let code = server.code.as_deref();
    }
}
```

Если приложение настраивает соединения в коде через `ConnectionConfig::postgres`, `ConnectionConfig::mysql`, `ConnectionConfig::mariadb` или `ConnectionConfig::sqlite`, замените типы параметров соединения из `sqlx` на типы Laravel из `laravel::config::database`:

```rust
// Before
use laravel::config::database::ConnectionConfig;
use laravel::db::sqlx::postgres::{PgConnectOptions, PgSslMode};

let config = ConnectionConfig::postgres(
    PgConnectOptions::new()
        .host("db.internal")
        .database("app")
        .ssl_mode(PgSslMode::VerifyFull),
);
```

```rust
// After
use laravel::config::database::{ConnectionConfig, PostgresOptions, SslMode};

let config = ConnectionConfig::postgres(
    PostgresOptions::new()
        .host("db.internal")
        .database("app")
        .ssl_mode(SslMode::VerifyFull),
);
```

Настройка через URL (`DATABASE_URL` и `ConnectionConfig::url(...)`) не изменилась. Если вы добавили `sqlx` в `Cargo.toml` только для обращения к типам, которые реэкспортирует Laravel, удалите эту зависимость.

---

### Изменения поведения и необязательные правки

- **Cache операторов с учётом типов, планы запросов и собственные перечисления PostgreSQL.** Соединения сохраняют значение `plan_cache_mode` по умолчанию (`auto`) и помещают подготовленные операторы в cache по тексту SQL и типам параметров. Если DDL делает сохранённый план недействительным (`0A000` или `26000`), соединение повторяет запрос один раз при условии, что он выполняется вне транзакции. Если из-за неравномерного распределения значений в столбцах или из-за частичных индексов приложению при каждом выполнении запроса нужен план с учётом значений параметров, задайте `.initialize("SET plan_cache_mode = 'force_custom_plan'")` при настройке соединения. Чтобы использовать неименованные операторы с пулерами соединений в режиме транзакций, например с PgBouncer, добавьте `statement_cache_capacity=0` в URL соединения (или вызовите `.statement_cache_capacity(0)` у `PostgresOptions`). Для столбцов типа `ENUM` в PostgreSQL можно передавать строки Rust и значения типов с `#[derive(Enum)]` как параметры запроса и использовать их при пагинации по курсору без ручного приведения типов. Для параметров, переданных как строки, `Ulid`, JSON или `Vector`, PostgreSQL определяет SQL-тип по контексту. Если выражение на чистом SQL не даёт определить тип этих параметров, как в `concat('%', $1, '%')` или `($1 IS NULL OR status = $2)`, явно приведите параметр к нужному типу, например `$1::text`.
- **Fallback-маршруты обрабатывают только `GET` и `HEAD`.** Запрос к неизвестному URI с любым другим методом теперь получает `404`. Например, так будет при отправке формы на несуществующую страницу. Laravel пропускает fallback-маршрут и его middleware, поэтому запрос больше не получает `403` от `PreventRequestForgery`. Если fallback-маршрут должен принимать другие методы, например чтобы передавать запросы другому приложению, зарегистрируйте его вместо этого через `route.any("/{*path}", ..)`.
- **Для неизвестных URI API Laravel возвращает `404` в формате JSON.** Если в приложении зарегистрированы маршруты API, Laravel регистрирует fallback-маршрут под префиксом API. Например, запрос к `/api/missing` получает `{"message":"Not Found"}` без запуска сессии. Если в `src/routes/api.rs` задан свой fallback-маршрут, он по-прежнему используется вместо стандартного. Теперь `route:list` показывает `/api/{fallback}`.
- **Сервер закрывает простаивающие соединения через 75 секунд.** Если по соединению 75 секунд не поступает ни одного запроса, сервер закрывает его. Соединения с активными запросами или потоками событий, а также соединения, переключённые на другой протокол, например WebSocket, остаются открытыми. Если перед `serve` стоит обратный прокси или балансировщик нагрузки, значение `SERVER_IDLE_TIMEOUT` должно быть больше его тайм-аута простоя соединений с сервером. Чтобы сервер не закрывал простаивающие соединения, задайте `0`.
- **При неподходящем HTTP-методе маршруты API возвращают `405` в формате JSON.** Например, запрос `POST /api/version` к маршруту `GET` теперь получает `{"message":"Method Not Allowed"}` вместо HTML-страницы.
- **Уберите обходные решения для fallback-маршрутов (необязательно).** Удалите `.without_middleware::<PreventRequestForgery>()` у fallback-маршрута в `src/routes/web.rs` и `route.fallback(async || laravel::abort(404))` из `src/routes/api.rs`:

```rust
// Before
route
    .fallback(async || laravel::abort(404))
    .without_middleware::<PreventRequestForgery>();

// After
route.fallback(async || laravel::abort(404));
```

---

<a name="v0-2-0"></a>
## v0.2.0

### Несовместимые изменения API

#### Объявляйте `laravel::db::migrations!` на уровне модуля

`laravel::db::migrations!` раньше использовался как выражение (`laravel::db::migrations!("database/migrations")`), а теперь объявляется на уровне модуля (`laravel::db::migrations!(fn migrations = "database/migrations");`) и определяет функцию, которая возвращает `Migrations`. Теперь сгенерированные модули миграций находятся вне тел функций, и `rust-analyzer` может индексировать файлы миграций без ошибок `E0583` в путях. Работают автодополнение, подсказки при наведении, переход к определению и диагностика прямо в коде.

**Что искать:** вхождения `migrations!(` во всём каталоге `src/`, прежде всего в `src/app.rs`, в реализациях `ServiceProvider::register` у service provider и в собственных helper для тестов.

```rust
// Before (src/app.rs)
pub fn configure() -> ApplicationBuilder {
    Application::configure()
        .with_migrations(laravel::db::migrations!("database/migrations"))
        .with_schema(laravel::db::schema!("database/schema"))
        // ...
}
```

```rust
// After (src/app.rs)
laravel::db::migrations!(fn migrations = "database/migrations");

pub fn configure() -> ApplicationBuilder {
    Application::configure()
        .with_migrations(migrations())
        .with_schema(laravel::db::schema!("database/schema"))
        // ...
}
```

Тем же способом обновите service provider, которые регистрируют миграции пакетов или модулей:

```rust
// Before (service provider)
impl ServiceProvider for BillingServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.migrations().add(laravel::db::migrations!("database/migrations"));
    }
}
```

```rust
// After (service provider)
laravel::db::migrations!(fn migrations = "database/migrations");

impl ServiceProvider for BillingServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.migrations().add(migrations());
    }
}
```

Если нужно вызвать сгенерированную функцию из другого модуля, можно добавить модификатор видимости (`pub fn migrations = "..."` или `pub(crate) fn migrations = "..."`). Вызов `laravel::db::schema!("database/schema")` остался прежним.

---

### Изменения поведения и необязательные правки

- **Закрепление чтения за соединением для записи по умолчанию включено (`true`).** Если при обработке запроса, выполнении консольной команды или job из queue происходит запись в базу данных с репликами для чтения, все дальнейшие операции чтения в рамках того же запроса, команды или job теперь автоматически идут через соединение для записи. Методы `first_or_create` и `update_or_create` также используют соединение для записи уже при первом поиске. Если приложение рассчитано на то, что после записи можно читать с реплик, задайте `DB_STICKY=false` (или вызовите `.sticky(false)` у `ConnectionConfig`).
- **Нулевые значения `Decimal` сохраняют число знаков после запятой при выводе и сериализации.** Если `Decimal` хранит ноль с числом знаков после запятой больше нуля (например, в столбце `DECIMAL(10, 2)` хранится `0.00`), при форматировании и сериализации теперь получается `"0.00"` вместо `"0"`. Если число знаков после запятой равно `0`, нулевое значение по-прежнему форматируется как `"0"`. Проверьте тесты и снимки JSON, если они зависят от строкового представления нулевых десятичных значений.
- **Лимит на суммарный размер ключей JSON в байтах зависит от `LimitBody`.** В теле JSON-запроса каждый ключ учитывается вместе с префиксами родительских ключей. Суммарный размер ключей теперь ограничен десятикратным значением `LimitBody` для маршрута (20 МБ при лимите по умолчанию в 2 МБ, без ограничения при `LimitBody::none()`). Если этот лимит превышен, сервер возвращает `413 Content Too Large`. Для payload с ошибками валидации, помимо лимита в 1 000 полей, теперь действует ограничение в 256 КБ на суммарный размер ошибок (как минимум первая ошибка сохраняется всегда).
- **Индекс таблицы `jobs` для queue в базе данных теперь строится по `(queue, id)` (обновление необязательно).** `laravel::queue::tables!()` создаёт составной индекс по `("queue", "id")` вместо индекса по одному столбцу `"queue"`. Это ускоряет упорядоченную выборку при опросе queue в PostgreSQL. В существующих приложениях на PostgreSQL, которые используют драйвер queue с хранением в базе данных, можно добавить миграцию для создания индекса `jobs (queue, id)`.
