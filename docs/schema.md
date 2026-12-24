# База данных: конструктор схемы

- [Введение](#introduction)
- [Таблицы](#tables)
    - [Создание таблиц](#creating-tables)
    - [Изменение таблиц](#changing-tables)
    - [Переименование и удаление таблиц](#renaming-and-dropping-tables)
    - [Параметры таблиц](#table-options)
- [Столбцы](#columns)
    - [Типы столбцов](#column-types)
    - [Модификаторы столбцов](#column-modifiers)
    - [Значения по умолчанию](#defaults)
    - [Вычисляемые столбцы](#generated-columns)
    - [Изменение столбцов](#changing-columns)
    - [Переименование и удаление столбцов](#renaming-and-dropping-columns)
- [Индексы](#indexes)
    - [Создание индексов](#creating-indexes)
    - [Переименование и удаление индексов](#renaming-and-dropping-indexes)
- [Внешние ключи](#foreign-keys)
    - [Отключение проверки внешних ключей](#turning-foreign-key-checks-off)
- [Ограничения CHECK](#check-constraints)
- [Векторные столбцы](#vector-columns)
- [Изменение больших таблиц](#changing-large-tables)
- [Просмотр схемы](#inspecting-the-schema)

<a name="introduction"></a>
## Введение

Синтаксис DDL для `CREATE TABLE` и `ALTER TABLE` немного различается от одной СУБД к другой. Поэтому SQL для определения схемы, написанный вручную для PostgreSQL, может не сработать в SQLite, которую вы используете в локальных тестах. Конструктор схемы Laravel позволяет один раз описать таблицы, столбцы и индексы на Rust и сгенерировать SQL для нужной СУБД (PostgreSQL, MySQL, MariaDB или SQLite).

Большинство изменений схемы описывают в [миграциях](migrations.md). Чтобы создать или изменить таблицу, вызовите `schema()` у транзакции миграции.

```rust
// database/migrations/2026_10_27_143000_create_posts_table.rs
use laravel::db::Transaction;

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("posts", |table| {
            table.id();
            table.foreign_id("user_id").constrained().cascade_on_delete();
            table.string("title");
            table.string("slug").unique();
            table.text("body").nullable();
            table.timestamp("published_at").nullable();
            table.timestamps();

            table.index(["user_id", "published_at"]);
        })
        .await
}
```

Каждая операция со схемой выполняется, когда вы дожидаетесь её завершения через `.await`, поэтому повторяйте вызов `tx.schema()` для каждого следующего оператора в функции миграции `migrate`.

```rust
tx.schema().drop_if_exists("drafts").await?;
tx.schema().rename("articles", "posts").await?;
```

Чтобы посмотреть SQL, который выполнит операция со схемой, не запуская саму операцию, вызовите `to_sql()` вместо того, чтобы дожидаться её выполнения.

<a name="tables"></a>
## Таблицы

<a name="creating-tables"></a>
### Создание таблиц

Чтобы создать таблицу в базе данных, передайте её имя и замыкание в `create`. Замыкание получает экземпляр `Blueprint`, в котором можно задать столбцы, индексы и ограничения таблицы.

```rust
tx.schema()
    .create("flights", |table| {
        table.id();
        table.string("name");
        table.string("airline");
        table.timestamps();
    })
    .await?;
```

<a name="changing-tables"></a>
### Изменение таблиц

Чтобы изменить существующую таблицу, вызовите `alter` с её именем и замыканием, которое принимает `Blueprint`. Если определить столбцы внутри `alter`, они добавятся в таблицу. Для изменения существующих столбцов служат методы вроде `rename_column` и `drop_column`.

```rust
tx.schema()
    .alter("users", |table| {
        table.integer("votes").default(0);
        table.rename_column("bio", "about");
        table.drop_column("legacy_flags");
    })
    .await?;
```

SQLite не может выполнить некоторые изменения без пересоздания таблицы, например изменить тип столбца или добавить внешний ключ. В таких случаях Laravel автоматически пересоздаёт таблицу, сохраняя её строки и индексы.

<a name="renaming-and-dropping-tables"></a>
### Переименование и удаление таблиц

Чтобы переименовать существующую таблицу, используйте `rename`. Чтобы удалить таблицу вместе с данными, используйте `drop` или `drop_if_exists`.

```rust
tx.schema().rename("posts", "articles").await?;
tx.schema().drop("articles").await?;
tx.schema().drop_if_exists("drafts").await?;
```

Если таблицы нет, `drop` возвращает ошибку, а `drop_if_exists` просто завершается успешно. При переименовании таблицы имена её индексов и внешних ключей (например, `posts_user_id_foreign`) сохраняются. Чтобы удалить их в одной из следующих миграций, указывайте исходные имена.

<a name="table-options"></a>
### Параметры таблиц

Эти параметры таблицы можно задать внутри `create`. MySQL и MariaDB учитывают их все. Остальные СУБД игнорируют параметры, которые не поддерживают.

| Метод | Действие |
| --- | --- |
| `table.temporary()` | Создаёт временную таблицу, доступную только в текущей сессии базы данных |
| `table.engine("InnoDB")` | Задаёт механизм хранения в MySQL и MariaDB |
| `table.charset("utf8mb4")` | Задаёт набор символов по умолчанию в MySQL и MariaDB |
| `table.collation("utf8mb4_unicode_ci")` | Задаёт правила сравнения и сортировки строк по умолчанию в MySQL и MariaDB |
| `table.comment("Blog posts")` | Добавляет комментарий в PostgreSQL, MySQL и MariaDB. Работает и в `alter` |

<a name="columns"></a>
## Столбцы

<a name="column-types"></a>
### Типы столбцов

Чтобы добавить столбец в описание таблицы, воспользуйтесь одним из методов конструктора схемы. Методы есть для всех распространённых типов столбцов. Каждый метод принимает имя столбца, кроме методов, отмеченных `()`.

| Метод | Столбец |
| --- | --- |
| `id()` | 64-битный целочисленный первичный ключ `id` с автоинкрементом |
| `increments`, `big_increments`, `medium_increments`, `small_increments`, `tiny_increments` | Целочисленный первичный ключ соответствующего размера с автоинкрементом |
| `integer`, `big_integer`, `medium_integer`, `small_integer`, `tiny_integer` | Целое число соответствующего размера |
| `float`, `double` | Число с плавающей точкой |
| `decimal(name, total, places)` | Точное десятичное число, в котором всего `total` цифр, из них `places` после десятичной точки |
| `boolean` | Логическое значение |
| `char`, `string` | Текст длиной до 255 символов. Другую длину можно задать через `.length(n)` |
| `tiny_text`, `text`, `medium_text`, `long_text` | Текст большей длины. Эти типы различаются по размеру только в MySQL и MariaDB |
| `enumeration(name, ["draft", "published"])` | Текстовое значение из заданного списка |
| `set(name, values)` | Тип `set` в MySQL и MariaDB |
| `json`, `jsonb` | Документ JSON. Только PostgreSQL выделяет `jsonb` в отдельный тип |
| `date`, `time`, `time_tz` | Календарная дата или время суток. Только PostgreSQL хранит часовой пояс для `time_tz`. При чтении Laravel переводит это время в UTC |
| `date_time` | Дата и время без привязки к часовому поясу. Например, встреча в 9:00 по местному времени там, где она проходит |
| `timestamp` | Момент времени, который Laravel записывает в UTC. В PostgreSQL используется `timestamp`, а в MySQL, MariaDB и SQLite — `datetime` |
| `timestamps()` | Метки времени `created_at` и `updated_at`, допускающие NULL |
| `soft_deletes()` | Метка времени `deleted_at`, допускающая NULL |
| `timestamp_tz`, `timestamps_tz()`, `soft_deletes_tz()` | Те же столбцы с часовым поясом. В PostgreSQL используется `timestamp with time zone`, а в остальных СУБД тип тот же, что и у `timestamp` |
| `year` | Год |
| `binary` | Двоичные данные |
| `uuid`, `ulid` | UUID или ULID |
| `foreign_id`, `foreign_uuid`, `foreign_ulid` | Ключ другой таблицы, для которого можно задать [внешний ключ](#foreign-keys) |
| `ip_address` | Адрес IPv4 или IPv6. В PostgreSQL хранится как `inet`, а в остальных СУБД — как текст |
| `mac_address` | MAC-адрес, который хранится как текст |
| `geometry`, `geography` | Пространственное значение. Для PostgreSQL требуется расширение PostGIS |
| `vector(name, dimensions)` | Эмбеддинг фиксированной длины для [векторных столбцов](#vector-columns) |
| `morphs`, `uuid_morphs`, `ulid_morphs` и их варианты с `nullable_` | Столбцы `{name}_type` и `{name}_id` с общим индексом |
| `remember_token()` | Столбец `remember_token` длиной 100 символов, допускающий NULL |
| `raw_column(name, "ltree")` | Любой другой тип, который поддерживает ваша СУБД. Укажите его в синтаксисе SQL. Чтобы прочитать значение из столбца, [определите для него тип Rust](database.md#custom-database-types) |

При чтении значения каждого столбца преобразуются в один и тот же тип Rust во всех поддерживаемых СУБД. Это верно и для сопоставления с [моделью](models.md), и для сопоставления со структурой [`db::FromRow`](database.md#mapping-rows-to-structs).

| Столбцы | Тип Rust |
| --- | --- |
| `id`, `foreign_id` и целочисленные типы | `i64` или целочисленный тип меньшей разрядности, например `i32` |
| `float`, `double` | `f64` |
| `decimal` | `laravel::numeric::Decimal` |
| `boolean` | `bool` |
| `char`, `string`, текстовые типы, `enumeration`, `set` и `mac_address` | `String` |
| `json`, `jsonb` | `serde_json::Value` или ваш собственный тип в `db::Json<T>` |
| `date` | `laravel::time::civil::Date` |
| `time`, `time_tz` | `laravel::time::civil::Time` |
| `timestamps()`, `soft_deletes()`, их варианты с `_tz` и остальные типы даты и времени | `laravel::time::Timestamp` или `civil::DateTime` для времени без привязки к часовому поясу |
| `year` | `i32` |
| `binary` | `Vec<u8>` |
| `uuid`, `foreign_uuid` | `laravel::str::Uuid` |
| `ulid`, `foreign_ulid` | `laravel::str::Ulid` |
| `ip_address` | `std::net::IpAddr` |
| `vector` | `laravel::db::Vector` |

Если столбец помечен `.nullable()`, оберните тип соответствующего поля Rust в `Option<T>`.

<a name="column-modifiers"></a>
### Модификаторы столбцов

По умолчанию у столбцов действует ограничение `NOT NULL`. Чтобы задать свойства столбца, вызывайте модификаторы цепочкой.

```rust
tx.schema()
    .alter("users", |table| {
        table.string("nickname").length(50).nullable().comment("Shown next to posts");
    })
    .await?;
```

| Модификатор | Действие |
| --- | --- |
| `.nullable()` | Допускает NULL |
| `.default(value)` | Задаёт [значение по умолчанию](#defaults), которое используется при вставке строки, если значение столбца не указано |
| `.use_current()` | Задаёт текущее время как значение по умолчанию для столбца даты или времени |
| `.use_current_on_update()` | В MySQL и MariaDB записывает текущее время в столбец с меткой времени при каждом изменении строки |
| `.stored_as(expr)`, `.virtual_as(expr)` | Определяет [вычисляемый столбец](#generated-columns) |
| `.unsigned()` | Делает целочисленный столбец беззнаковым в MySQL и MariaDB |
| `.auto_increment()` | Включает автоинкремент для целочисленного столбца и тем самым делает его первичным ключом |
| `.starting_value(1000)` | Задаёт начальное значение столбца с автоинкрементом в PostgreSQL, MySQL и MariaDB |
| `.length(n)` | Задаёт длину столбца `string`, `char` или `binary` |
| `.precision(n)` | Задаёт число знаков в дробной части секунд для столбца времени (переопределяет [точность времени](database.md#time-precision) соединения) или разрядность числа с плавающей точкой |
| `.comment(text)` | Добавляет комментарий в PostgreSQL, MySQL и MariaDB |
| `.charset(name)`, `.collation(name)` | В MySQL и MariaDB задают набор символов или правила сравнения и сортировки строк для текстового столбца |
| `.after(column)`, `.first()` | Задают позицию нового столбца в MySQL и MariaDB |
| `.invisible()` | Исключает столбец из результатов `select *` в MySQL и MariaDB |
| `.instant()`, `.lock(Lock::None)` | Позволяют менять [большие таблицы](#changing-large-tables) в MySQL и MariaDB без копирования строк и блокировки записи |
| `.primary()`, `.unique()`, `.index()`, `.full_text()`, `.spatial_index()` | Добавляют [индекс](#indexes) по столбцу |

Чтобы вставить несколько новых столбцов после указанного столбца в MySQL и MariaDB, добавьте их внутри вызова `table.after(column, |table| { .. })`. Каждый новый столбец встанет сразу после предыдущего.

```rust
table.after("password", |table| {
    table.string("address_line1");
    table.string("address_line2").nullable();
    table.string("city");
});
```

<a name="defaults"></a>
### Значения по умолчанию

Если при вставке строки значение столбца не указано, база данных подставляет значение по умолчанию. Метод `.default` принимает литерал или готовое выражение SQL. Литералы, например `0`, `false` или `"draft"`, экранируются по правилам текущей СУБД. Выражения `db::raw!` попадают в SQL без изменений.

```rust
use laravel::db;

tx.schema()
    .create("flights", |table| {
        table.id();
        table.string("status").default("scheduled");
        table.integer("seats").default(180);
        table.boolean("international").default(false);
        table.json("movies").default("[]");
        table.date("booked_on").default(db::raw!("current_date"));
    })
    .await?;
```

Если пометить поле модели атрибутом [`#[default]`](models.md#table-and-column-names), модель прочитает значение столбца по умолчанию из базы данных.

<a name="generated-columns"></a>
### Вычисляемые столбцы

Значения вычисляемого столбца автоматически рассчитываются по другим столбцам той же строки. Составьте выражение с помощью `col` и передайте его в `stored_as` или `virtual_as`.

```rust
use laravel::db::col;

tx.schema()
    .create("line_items", |table| {
        table.id();
        table.integer("price");
        table.integer("quantity");
        table.integer("total").stored_as(col("price") * col("quantity"));
    })
    .await?;
```

Метод `stored_as` вычисляет и сохраняет значение при каждой вставке или обновлении строки. Метод `virtual_as` вычисляет значение при чтении. В PostgreSQL он доступен начиная с версии 18.

<a name="changing-columns"></a>
### Изменение столбцов

Чтобы изменить тип или атрибуты существующего столбца, заново определите его внутри `alter` и добавьте в цепочку вызов `.change()`.

```rust
tx.schema()
    .alter("users", |table| {
        table.string("name").length(100).nullable().change();
    })
    .await?;
```

Метод `.change()` заменяет определение столбца целиком. Укажите все модификаторы, которые нужно сохранить. Любой пропущенный модификатор будет удалён. Например, если опустить `.nullable()` у столбца, допускающего NULL, он снова станет `NOT NULL`.

Если для изменения типа столбца в PostgreSQL требуется явное приведение типа, добавьте в цепочку вызов `.using(...)`, чтобы преобразовать существующие значения.

```rust
use laravel::db;

table.date("birthday").change().using(db::raw!("birthday::date"));
```

<a name="renaming-and-dropping-columns"></a>
### Переименование и удаление столбцов

Чтобы переименовать или удалить существующие столбцы таблицы, вызовите `rename_column` или `drop_column` внутри `alter`.

```rust
tx.schema()
    .alter("users", |table| {
        table.rename_column("bio", "about");
        table.drop_column(["legacy_flags", "legacy_notes"]);
    })
    .await?;
```

Метод `drop_column` принимает одно имя столбца или список имён. Если удалить столбец, входящий в составной индекс, MySQL и MariaDB могут сохранить индекс по оставшимся столбцам. Чтобы убрать индекс в любой СУБД, сначала удалите его, а затем столбец.

Чтобы удалить столбцы, созданные с помощью соответствующих helper, можно также вызвать `drop_timestamps`, `drop_soft_deletes`, `drop_remember_token` и `drop_morphs`.

<a name="indexes"></a>
## Индексы

<a name="creating-indexes"></a>
### Создание индексов

Индексы позволяют базе данных находить нужные строки без просмотра всей таблицы. Уникальные индексы также не допускают повторяющихся значений. Индекс по одному столбцу можно добавить модификатором столбца, а составной индекс по нескольким столбцам можно задать в описании таблицы.

```rust
tx.schema()
    .create("users", |table| {
        table.id();
        table.string("email").unique();
        table.foreign_id("team_id");
        table.timestamps();

        table.index(["team_id", "created_at"]);
    })
    .await?;
```

| Метод | Индекс |
| --- | --- |
| `primary(columns)` | Первичный ключ |
| `unique(columns)` | Уникальный индекс |
| `index(columns)` | Индекс |
| `full_text(columns)` | Полнотекстовый индекс для [`db::search`](queries.md#full-text-search) в PostgreSQL, MySQL и MariaDB |
| `spatial_index(columns)` | Пространственный индекс во всех СУБД, кроме SQLite |
| `vector_index(column)` | Индекс по косинусному расстоянию для [векторных столбцов](#vector-columns) |

Laravel формирует имена индексов по шаблону `{table}_{columns}_{kind}`, например `users_email_unique` или `users_team_id_created_at_index`. Чтобы задать своё имя, вызовите `.name(..)`.

```rust
table.unique(["team_id", "email"]).name("users_team_email_unique");
```

Чтобы выбрать алгоритм индекса, например `gin` для столбца `jsonb` в PostgreSQL, добавьте в цепочку вызов `.algorithm(..)`.

```rust
table.index("attributes").algorithm("gin");
```

В PostgreSQL полнотекстовые индексы по умолчанию используют конфигурацию текстового поиска `english`. Чтобы выбрать другую конфигурацию, добавьте к определению индекса вызов `.language("simple")` и передайте тот же язык в [`db::search`](queries.md#full-text-search). Тогда запросы смогут использовать индекс.

<a name="renaming-and-dropping-indexes"></a>
### Переименование и удаление индексов

Чтобы удалить индекс, передайте его имя напрямую или укажите список индексируемых столбцов, чтобы Laravel определил имя по шаблону.

```rust
tx.schema()
    .alter("users", |table| {
        table.drop_unique(["email"]);
        table.drop_index("users_team_id_created_at_index");
        table.rename_index("users_name_index", "users_display_name_index");
    })
    .await?;
```

В описании таблицы, помимо `drop_index` и `drop_unique`, доступны методы `drop_full_text`, `drop_spatial_index`, `drop_vector_index` и `drop_primary()`. Последний не принимает аргументов, потому что у таблицы только один первичный ключ.

<a name="foreign-keys"></a>
## Внешние ключи

Ограничения внешних ключей обеспечивают ссылочную целостность между таблицами. Метод `constrained` определяет таблицу, на которую нужно сослаться, по имени столбца. Так, `user_id` автоматически ссылается на `id` в таблице `users`.

```rust
tx.schema()
    .create("posts", |table| {
        table.id();
        table.foreign_id("user_id").constrained().cascade_on_delete();
    })
    .await?;
```

Метод `references` позволяет задать таблицу явно, а `.column(..)` — сослаться на столбец, отличный от `id`. Для составных ключей используйте `foreign`. Вызывайте модификаторы столбца, например `.nullable()`, до `constrained` или `references`. После этих методов цепочка вызовов настраивает ограничение внешнего ключа.

```rust
table.foreign_id("author_id").nullable().references("users").null_on_delete();
table.foreign_uuid("team_uuid").references("teams").column("uuid");
table.foreign(["order_number"]).references("orders", ["number"]).cascade_on_update();
```

Следующие методы задают действия при удалении и обновлении.

| Метод | Действие |
| --- | --- |
| `cascade_on_delete()`, `cascade_on_update()` | Удаляет строку или изменяет её ключ |
| `restrict_on_delete()`, `restrict_on_update()` | Запрещает изменение |
| `null_on_delete()`, `null_on_update()` | Присваивает ключу NULL |
| `no_action_on_delete()`, `no_action_on_update()` | Запрещает изменение. Проверка выполняется в конце оператора |

Laravel формирует имена внешних ключей по шаблону `{table}_{columns}_foreign` (например, `posts_user_id_foreign`). Чтобы задать своё имя, вызовите `.name(..)`. Внешний ключ можно удалить по имени или по его столбцам. Чтобы за один шаг удалить ограничение и его столбец, вызовите `drop_constrained_foreign_id`.

```rust
table.drop_foreign("posts_user_id_foreign");
table.drop_foreign(["user_id"]);
table.drop_constrained_foreign_id("author_id");
```

<a name="turning-foreign-key-checks-off"></a>
### Отключение проверки внешних ключей

При очистке или заполнении связанных таблиц ограничения внешних ключей могут вынудить выполнять операции в неудобном порядке. Метод `without_foreign_key_constraints` запускает callback внутри транзакции с отключённой проверкой внешних ключей и автоматически включает её снова по завершении транзакции, даже если callback возвращает ошибку. Вызовите его у конструктора схемы соединения, например в seeder или консольной команде.

```rust
use laravel::db;

db::default_connection()?
    .schema()
    .without_foreign_key_constraints(async |_| {
        db::table("posts").truncate().await?;
        db::table("users").truncate().await
    })
    .await?;
```

В PostgreSQL и SQLite до commit транзакции все ссылки по внешним ключам должны снова стать действительными. SQLite проверяет каждую ссылку при commit, а PostgreSQL откладывает только проверки внешних ключей, созданных с помощью `.deferrable()`.

<a name="check-constraints"></a>
## Ограничения CHECK

Ограничение CHECK задаёт условие, которому должна соответствовать каждая строка, записываемая в таблицу. Например, цена товара никогда не должна быть отрицательной. База данных отклоняет любую вставку или обновление, нарушающие ограничение. Составьте выражение с помощью [API условий конструктора запросов](queries.md#conditions).

```rust
use laravel::db::col;

tx.schema()
    .create("products", |table| {
        table.id();
        table.decimal("price", 8, 2);
        table.check("products_price_check", col("price").ge(0));
    })
    .await?;
```

Чтобы удалить существующее ограничение CHECK, вызовите `table.drop_check("products_price_check")`.

<a name="vector-columns"></a>
## Векторные столбцы

Векторные столбцы хранят эмбеддинги фиксированной длины для запросов [по векторному сходству](queries.md#vector-similarity). Такие столбцы поддерживаются в PostgreSQL (с расширением `pgvector`) и MariaDB начиная с версии 11.7. Для PostgreSQL установите `pgvector` на сервере, затем вызовите `ensure_vector_extension`, чтобы включить расширение для вашей базы данных. В MariaDB поддержка векторов встроена, поэтому этот вызов не нужен.

```rust
use laravel::db::Driver;

if tx.driver() == Driver::Postgres {
    tx.schema().ensure_vector_extension().await?;
}

tx.schema()
    .create("documents", |table| {
        table.id();
        table.string("title");
        table.vector("embedding", 3).index();
    })
    .await?;
```

Укажите размерность, которую возвращает ваша модель эмбеддингов. Здесь используется трёхмерный эмбеддинг из [примера поиска по векторному сходству](queries.md#vector-similarity).

Если вызвать `.index()` непосредственно у столбца `vector`, автоматически создастся векторный индекс по косинусному расстоянию (HNSW с `vector_cosine_ops` в PostgreSQL или `VECTOR INDEX ... DISTANCE=cosine` в MariaDB). Чтобы добавить векторный индекс к существующему столбцу внутри `alter`, вызовите `table.vector_index("embedding")` вместо `table.index("embedding")`. В MariaDB можно индексировать не более одного векторного столбца на таблицу, причём у этого столбца должно быть ограничение `NOT NULL`.

<a name="changing-large-tables"></a>
## Изменение больших таблиц

Изменение, которое выполняется мгновенно на новой таблице, может на несколько минут заблокировать активно используемую таблицу в production, если СУБД перезаписывает строки или блокирует запись. У каждой СУБД есть свои параметры, которые помогают сохранить доступ к таблицам во время изменений.

В PostgreSQL создание индекса обычно блокирует запись в таблицу, пока индекс строится. Добавьте в цепочку вызов `.online()`, чтобы Laravel сгенерировал `CREATE INDEX CONCURRENTLY` и запись могла продолжаться. PostgreSQL запрещает создавать индексы таким способом внутри транзакции, поэтому создавайте их в [миграции без транзакции](migrations.md#running-a-migration-without-a-transaction), которая принимает `&Connection`. Другие СУБД игнорируют `.online()`.

```rust
use laravel::db::Connection;

pub async fn migrate(db: &Connection) -> laravel::Result<()> {
    db.schema()
        .alter("users", |table| {
            table.index("last_seen_at").online();
        })
        .await
}
```

В MySQL и MariaDB вызов `.instant()` позволяет добавить, изменить или удалить столбец, обновив только метаданные таблицы и не копируя строки. Вызов `.lock(..)` при определении столбца, индекса или внешнего ключа ограничивает допустимый уровень блокировки для оператора. При `Lock::None` параллельно с операцией можно читать и записывать данные, а при `Lock::Shared` — читать. Если СУБД не может выполнить операцию с заданными ограничениями, оператор завершится ошибкой, а таблица не будет скопирована или заблокирована. Другие СУБД игнорируют оба параметра.

```rust
use laravel::db::schema::Lock;

tx.schema()
    .alter("orders", |table| {
        table.string("coupon").nullable().instant();
        table.index("coupon").lock(Lock::None);
    })
    .await?;
```

<a name="inspecting-the-schema"></a>
## Просмотр схемы

Сведения о существующих таблицах, столбцах и индексах базы данных можно получить в миграциях или консольных командах.

```rust
if !tx.schema().has_table("flights").await? {
    // ...
}

if tx.schema().has_column("users", "email").await? {
    // ...
}
```

| Метод | Что возвращает |
| --- | --- |
| `has_table(table)` | Существует ли таблица |
| `has_column(table, column)`, `has_columns(table, columns)` | Есть ли в таблице указанный столбец или все указанные столбцы |
| `has_index(table, index)`, `has_unique(table, index)` | Есть ли в таблице обычный или уникальный индекс с таким именем или по указанным столбцам |
| `has_view(view)` | Существует ли представление |
| `tables()`, `views()`, `types()` | Таблицы и представления базы данных, а также типы PostgreSQL |
| `columns(table)`, `indexes(table)`, `foreign_keys(table)` | Столбцы, индексы и внешние ключи таблицы |

Имена типов столбцов и выражения для значений по умолчанию возвращаются в формате, принятом в соответствующей СУБД, поэтому они различаются в PostgreSQL, MySQL, MariaDB и SQLite.
