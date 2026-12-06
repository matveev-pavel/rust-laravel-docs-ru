# Руководство по обновлению

В этом руководстве собраны несовместимые изменения API, изменения поведения по умолчанию и важные шаги при переходе между релизами Laravel для Rust (`laravel-rust`).

При переходе на несколько версий вперёд выполните инструкции для каждой версии по порядку, начиная со следующей после текущей и заканчивая целевой.

---

<a name="unreleased"></a>
## Ещё не выпущено

### Изменения поведения и необязательные правки

- **Fallback-маршруты обрабатывают только `GET` и `HEAD`.** Запрос к неизвестному URI с любым другим методом теперь получает `404`. Например, так будет при отправке формы на несуществующую страницу. Laravel пропускает fallback-маршрут и его middleware, поэтому запрос больше не получает `419` от `PreventRequestForgery`. Если fallback-маршрут должен принимать другие методы, например чтобы передавать запросы другому приложению, зарегистрируйте его вместо этого через `route.any("/{*path}", ..)`.
- **Для неизвестных URI API Laravel возвращает `404` в формате JSON.** Если в приложении зарегистрированы маршруты API, Laravel регистрирует fallback-маршрут под префиксом API. Например, запрос к `/api/missing` получает `{"message":"Not Found"}` без запуска сессии. Если в `src/routes/api.rs` задан свой fallback-маршрут, он по-прежнему используется вместо стандартного. Теперь `route:list` показывает `/api/{fallback}`.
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
- **Нулевые значения `Decimal` сохраняют число знаков после запятой при выводе и сериализации.** Если `Decimal` хранит ноль с положительным масштабом (например, в столбце `DECIMAL(10, 2)` хранится `0.00`), при форматировании и сериализации теперь получается `"0.00"` вместо `"0"`. При масштабе `0` нулевое значение по-прежнему форматируется как `"0"`. Проверьте тесты и снимки JSON, если они зависят от строкового представления нулевых десятичных значений.
- **Лимит на суммарный размер ключей JSON в байтах зависит от `LimitBody`.** В теле JSON-запроса каждый ключ учитывается вместе с префиксами родительских ключей. Суммарный размер ключей теперь ограничен десятикратным значением `LimitBody` для маршрута (20 МБ при лимите по умолчанию в 2 МБ, без ограничения при `LimitBody::none()`). Если этот лимит превышен, сервер возвращает `413 Content Too Large`. Для payload с ошибками валидации, помимо лимита в 1 000 полей, теперь действует ограничение в 256 КБ на суммарный размер ошибок (как минимум первая ошибка сохраняется всегда).
- **Индекс таблицы `jobs` для queue в базе данных теперь строится по `(queue, id)` (обновление необязательно).** `laravel::queue::tables!()` создаёт составной индекс по `("queue", "id")` вместо индекса по одному столбцу `"queue"`. Это ускоряет упорядоченную выборку при опросе queue в PostgreSQL. В существующих приложениях на PostgreSQL, которые используют драйвер queue с хранением в базе данных, можно добавить миграцию для создания индекса `jobs (queue, id)`.
