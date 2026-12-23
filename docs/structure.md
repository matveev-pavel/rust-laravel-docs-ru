# Структура каталогов

- [Введение](#introduction)
- [Корневой каталог](#the-root-directory)
    - [Каталог `resources`](#the-resources-directory)
    - [Каталог `storage`](#the-storage-directory)
    - [Каталог `tests`](#the-tests-directory)
- [Каталог `src`](#the-src-directory)
    - [Настройка приложения](#configuring-your-application)
    - [Маршруты, обработчики и middleware](#routes-handlers-and-middleware)
    - [Модели](#models)
    - [Файлы конфигурации](#config-files)
    - [Консольные команды и расписание](#console-commands-and-the-schedule)
    - [События и listener](#events-and-listeners)
    - [Добавление своих модулей](#adding-your-own-modules)

<a name="introduction"></a>
## Введение

В новом приложении Laravel уже отведено место для маршрутов, обработчиков, моделей и компонентов страниц. Так вы, ваши коллеги и агенты, с которыми вы пишете код, знаете, где искать каждую часть приложения.

По мере работы появляется несколько файлов и каталогов, которые Git игнорирует. Это результат сборки Cargo в `target/`, каталог `node_modules/`, ассеты, которые Vite собирает в `public/build/`, сборка для SSR в `bootstrap/ssr/` и файл `.env`.

<a name="the-root-directory"></a>
## Корневой каталог

| Путь | Содержимое |
| --- | --- |
| `Cargo.toml` | Имя проекта, его зависимости и [Cargo feature](database.md#drivers), включая драйвер базы данных. |
| `build.rs` | Скрипт сборки Cargo, который запускает повторную сборку при добавлении новых миграций базы данных. |
| `.env` | [Конфигурация окружения](configuration.md#environment-configuration), например URL базы данных и ключ шифрования. |
| `package.json` | Зависимости фронтенда и скрипты npm, например `npm run dev`. |
| `vite.config.ts` | Конфигурация Vite с его плагинами, точкой входа фронтенда и правилами форматирования и линтера, которые применяет `npm run check`. |
| `database/migrations/` | [Миграции базы данных](migrations.md) приложения. |
| `database/seeders/` | [Seeder](seeding.md) для заполнения базы начальными или тестовыми данными. |
| `src/` | [Код приложения на Rust](#the-src-directory). |
| `resources/` | [Исходники фронтенда](#the-resources-directory), в том числе компоненты страниц, представления и стили. |
| `lang/` | [Переводы](localization.md). В новых приложениях этого каталога нет. Создайте его при добавлении языка. |
| `public/` | Общедоступные статические ассеты, в том числе `favicon.ico` и готовая сборка Vite в `public/build/`. |
| `storage/` | [Файлы, которые записывает приложение](#the-storage-directory), например загруженные файлы и файлы log. |
| `bootstrap/ssr/` | Сборка для [серверного рендеринга](inertia.md#server-side-rendering), которую создаёт команда `npm run build:ssr`. |
| `tests/` | [Тесты](#the-tests-directory). |

Вы можете переименовать проект в секции `[package]` файла `Cargo.toml`. Однако в секции `[lib]` оставьте имя `app`, потому что по этому имени Laravel и тесты импортируют код приложения, как в `use app::models::User`.

<a name="the-resources-directory"></a>
### Каталог `resources`

В каталоге `resources` лежат исходники фронтенда. Vite собирает их в `public/build/`:

| Путь | Содержимое |
| --- | --- |
| `resources/js/app.tsx` | Точка входа фронтенда, с которой запускается Inertia. |
| `resources/js/pages/` | Компоненты страниц [Inertia](inertia.md). Обработчик рендерит компонент по имени. Так, `inertia::render("Welcome", ...)` рендерит `Welcome.tsx`. Компонент `Error.tsx` рендерит [страницы ошибок](inertia.md#error-pages) приложения. |
| `resources/views/app.html` | [Корневое представление](inertia.md#the-root-view), то есть HTML-документ, внутри которого рендерится каждая страница. Остальные [представления](views.md) тоже лежат в `resources/views`. |
| `resources/css/app.css` | Стили приложения, которые импортируют Tailwind. |
| `resources/images/` | Изображения, которые импортируют страницы. Vite включает их в сборку вместе с остальными ассетами. |

<a name="the-storage-directory"></a>
### Каталог `storage`

В каталог `storage` приложение записывает файлы, а Git игнорирует его содержимое. В `storage/app/` хранятся файлы приложения, например загруженные файлы или база данных SQLite. [Диск](filesystem.md) `public` хранит файлы в `storage/app/public`. Laravel [отдаёт их](filesystem.md#the-public-disk) по пути `/storage`, поэтому пользователь может скачать аватар, сохранённый как `avatars/1.png`, по адресу `/storage/avatars/1.png`. Диск `local` хранит приватные файлы в `storage/app/private`.

В production загруженные файлы обычно сохраняют не здесь, а в объектном хранилище. Так все серверы видят одни и те же файлы, а повторный deploy их не затрагивает. [Laravel Cloud Object Storage](filesystem.md#laravel-cloud-object-storage) работает из коробки и не требует дополнительных Cargo feature. Можно также использовать любой [S3-совместимый диск](filesystem.md#s3-compatible-disks), включив feature `s3` для Laravel.

В `storage/logs/` хранятся файлы log, если вы используете `daily` как [канал log](logging.md#channels). По умолчанию log выводится в стандартный поток ошибок, поэтому каталог остаётся пустым, пока вы не измените эту настройку.

<a name="the-tests-directory"></a>
### Каталог `tests`

В каталоге `tests` лежат [тесты](testing.md). Cargo компилирует каждый файл в этом каталоге как отдельный crate, который зависит от приложения. Поэтому тест видит только те модули, которые в `src/lib.rs` объявлены как `pub`. В новом приложении уже есть два файла с тестами. Файл `welcome.rs` проверяет приветственную страницу, а `api.rs` — маршрут `/api/version`. Запустите их командой `cargo test`. Им нужна база данных PostgreSQL. Подробнее об этом в разделе «[Обновление базы данных](testing.md#refreshing-the-database)».

<a name="the-src-directory"></a>
## Каталог `src`

Большая часть кода лежит в `src`. Для каждого вида кода есть свой модуль, например `routes` для файлов маршрутов и `models` для моделей.

<a name="configuring-your-application"></a>
### Настройка приложения

Приложение настраивается в `src/app.rs`. Функция `configure` регистрирует миграции, [service provider](packages.md#service-providers) из пакетов, guard [аутентификации](authentication.md), файлы маршрутов и [middleware](middleware.md). Возвращайтесь к этому файлу, когда нужно зарегистрировать что-то новое.

В `src/main.rs` приложение запускается с этой конфигурацией. Если запустить его без аргументов, оно будет принимать запросы. Если указать имя команды, как в `laravel migrate`, выполнится соответствующая [консольная команда](console.md).

В `src/testing.rs` используется та же функция `configure`, поэтому в тестах запускается то же приложение, которое вы выпускаете. Вызов `for_testing` читает `.env.testing` или `.env`. Затем переопределяются настройки для тестового окружения и включается `refresh_database`, чтобы у каждого теста была своя база данных. Атрибут `#[laravel::test]` вызывает функцию `create` из этого файла. Переопределяйте настройки, которые нужны только в тестах, в этой функции. Подробнее об этом в разделе «[Настройка тестов](testing.md#configuring-your-tests)».

В `src/lib.rs` объявляются модули приложения. Подробнее об этом в разделе «[Добавление своих модулей](#adding-your-own-modules)».

<a name="routes-handlers-and-middleware"></a>
### Маршруты, обработчики и middleware

В каталоге `src/routes` лежат файлы маршрутов. Большинство маршрутов стоит определять в `web.rs`. Для этих маршрутов доступны сессии, зашифрованные cookie, [защита от CSRF](csrf.md) и Inertia. Маршруты из `api.rs` работают без сохранения состояния. Laravel добавляет к их URI префикс `/api`, поэтому маршрут `/version` в `api.rs` отвечает по адресу `/api/version`. В `channels.rs` задаются права подписки на приватные каналы и каналы присутствия для [broadcasting](broadcasting.md). Файлы маршрутов подробно описаны в руководстве по [маршрутизации](routing.md#the-default-route-files).

Маршруты указывают на [обработчики](handlers.md) — асинхронные функции в `src/http/handlers`, которые принимают запрос и формируют ответ. Выделяйте отдельный модуль для каждого ресурса. Например, `handlers::posts` подходит для маршрутов, которые показывают список постов, выводят отдельный пост и сохраняют новые посты. В `src/http/middleware` находятся [middleware](middleware.md) приложения. Среди них `HandleInertiaRequests`, который [передаёт общие данные](inertia.md#shared-data) каждой странице, и пример функции с атрибутом `#[middleware]`, которую можно заменить.

<a name="models"></a>
### Модели

В каталоге `src/models` лежат [модели](models.md). Модель — это структура, которая читает данные из одной таблицы базы данных и записывает их в неё. В новом приложении уже есть модель `User` для таблицы `users`. Эту модель использует механизм [аутентификации](authentication.md) для входа пользователей в приложение.

<a name="config-files"></a>
### Файлы конфигурации

В каталоге `src/config` лежат [файлы конфигурации](configuration.md#config-files). Большинство настроек берётся из файла `.env`, поэтому в новом приложении всего три файла конфигурации. Это `database.rs` для соединений с базой данных, `cors.rs` для [кросс-доменных запросов](routing.md#cors) и `services.rs` для [своих секций конфигурации](configuration.md#your-own-config-sections), например секции с DSN для Sentry. Если настройку нельзя задать переменными окружения, добавьте сюда файл. Это может понадобиться, например, чтобы добавить хранилище cache.

<a name="console-commands-and-the-schedule"></a>
### Консольные команды и расписание

В каталоге `src/console` лежат [консольные команды](console.md#writing-commands). В `src/console/mod.rs` объявлены файлы всех команд и задано [расписание](scheduling.md).

В новом приложении есть пример команды `inspire` в файле `inspire.rs`. При вызове `laravel inspire` она выводит вдохновляющую цитату. По расписанию команда выполняется каждый час. Этот пример показывает, как устроена команда, и его можно удалить, когда вы напишете свою. Удалите также строку с `mod` и запись для этой команды в расписании из `src/console/mod.rs`.

<a name="events-and-listeners"></a>
### События и listener

В каталоге `src/events` лежат [события](events.md) — структуры, которые описывают то, что сделало приложение, например `UserRegistered`. В каталоге `src/listeners` лежат функции с атрибутом `#[listener]`, которые реагируют на эти события. Например, listener `send_welcome_email` может отправлять письмо каждому новому пользователю. В новом приложении есть по одному примеру, `ExampleEvent` и `handle_example`, чтобы вы могли увидеть, как устроены событие и listener.

<a name="adding-your-own-modules"></a>
### Добавление своих модулей

По мере развития приложения появится код, для которого ещё нет модуля. Выделите для каждого вида кода свой модуль. Вот самые распространённые модули:

| Модуль | Содержимое |
| --- | --- |
| `src/jobs/` | [Job в queue](queues.md#creating-jobs). |
| `src/mail/` | [Mailable](mail.md#writing-mailables). |
| `src/notifications.rs` | [Уведомления](notifications.md#writing-notifications). |
| `src/policies/` | [Policy авторизации](authorization.md#writing-policies). |
| `src/services/` | [Сервисы](container.md), зарегистрированные с помощью [`#[singleton]` или `#[bind]`](container.md#service-functions). |
| `src/features.rs` | [Feature flag](feature-flags.md#defining-features). |

Объявляйте каждый новый модуль в `src/lib.rs`, а его файлы — в `mod.rs` этого модуля. В этом примере модуль `jobs` содержит job `SendWelcomeEmail` в файле `src/jobs/send_welcome_email.rs`:

```rust
// src/lib.rs
pub mod jobs;
```

```rust
// src/jobs/mod.rs
mod send_welcome_email;

pub use send_welcome_email::SendWelcomeEmail;
```

Объявляйте модуль как `pub`, если тестам нужны его элементы. Например, тесту может понадобиться проверить, что job отправили в queue. Модуль `console` в приложении остаётся приватным, потому что тесты запускают команды по имени.

Если какая-то возможность приложения требует много кода, его можно собрать в отдельном модуле, не распределяя по каталогам для разных видов кода. Например, `src/services/` подходит для отдельных API-клиентов, а в модуле `src/billing/` можно держать вместе клиент для работы с платежами, секцию конфигурации, middleware и job в queue.

Laravel находит команды, расписание, listener, job, сервисы, feature flag и секции конфигурации по их атрибутам в любом объявленном модуле. Поэтому их не нужно регистрировать в `src/app.rs`. Однако Rust компилирует только объявленные модули. Если вы забудете строку с `mod`, Rust без предупреждения пропустит файл, и код из него не выполнится.
