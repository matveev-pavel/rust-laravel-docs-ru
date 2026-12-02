# Установка

- [Знакомство с Laravel](#meet-laravel)
- [Создание приложения](#creating-an-application)
    - [Установка Laravel CLI](#installing-the-laravel-cli)
    - [Создание нового приложения](#creating-your-application)
    - [Базы данных и миграции](#databases-and-migrations)
    - [Запуск приложения](#running-the-application)
- [Запуск в production](#running-in-production)
    - [Health check](#health-checks)
- [Deploy в Laravel Cloud](#deploying-to-laravel-cloud)
- [Следующие шаги](#next-steps)

<a name="meet-laravel"></a>
## Знакомство с Laravel

> [!WARNING]
> Laravel for Rust сейчас в бета-версии. В релизах до версии 1.0 возможны несовместимые изменения API и конфигурации.

Laravel for Rust — full-stack фреймворк для веб-приложений. В нём уже есть всё, что нужно любому веб-приложению: маршрутизация, middleware, сессии, инструменты для работы с базами данных, queue и helper для тестирования. Вы можете сосредоточиться на том, что должно делать ваше приложение.

В основе Laravel лежат [Axum](https://docs.rs/axum) и [Tokio](https://tokio.rs). Они обеспечивают надёжную, полностью асинхронную работу: несколько потоков могут обслуживать тысячи одновременных запросов, а запрос, который ждёт ответа от базы данных или другого сервиса, никогда не задерживает остальные. На этой основе Laravel предлагает широкий набор возможностей для full-stack разработки сложных приложений: от аутентификации и валидации до queue, почты, уведомлений и broadcasting.

<a name="creating-an-application"></a>
## Создание приложения

Прежде чем создавать первое приложение Laravel, установите на свой компьютер Rust, Node.js и Git.

Для Laravel нужен Rust версии 1.99 или новее. Если Rust ещё не установлен, установите его с помощью [rustup](https://rustup.rs), официального установщика Rust:

```shell
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

В Windows скачайте установщик с сайта [rustup.rs](https://rustup.rs). Если Rust уже установлен, выполните `rustup update`, чтобы получить последний стабильный релиз.

Для сборки фронтенда приложения нужен Node.js. Скачайте LTS-релиз с [сайта Node.js](https://nodejs.org/en/download). Там есть графические установщики для macOS и Windows. На большинстве компьютеров Git уже установлен. Если у вас его нет, скачайте его с [сайта Git](https://git-scm.com/downloads).

<a name="installing-the-laravel-cli"></a>
### Установка Laravel CLI

Laravel CLI создаёт приложения и выполняет их команды. В macOS и Linux установите его следующей командой:

```shell
curl -fsSL https://laravel.com/install.sh | sh
```

В Windows выполните следующую команду в PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

Установщик помещает команду `laravel` в каталог `~/.laravel/bin` и добавляет этот каталог в `PATH`. Прежде чем пользоваться командой, откройте новый терминал. Когда выйдет новая версия CLI, команда `laravel new` сообщит об этом и предложит обновить CLI.

#### Устранение конфликтов в PATH

[Laravel Herd](https://herd.laravel.com) и старый установщик Laravel на базе Composer тоже предоставляют команду `laravel`. Если у вас установлен хотя бы один из них, откройте новый терминал и проверьте, какой исполняемый файл оболочка находит первым:

```shell
laravel --version
```

Вывод должен начинаться с `Laravel CLI`. Если команда выводит версию другого установщика, значит, другой каталог указан раньше `~/.laravel/bin` в `PATH`. Чтобы увидеть все исполняемые файлы `laravel` из каталогов в `PATH`, выполните `which -a laravel` в macOS или Linux либо `Get-Command laravel -All` в PowerShell в Windows.

Чтобы в macOS и Linux оболочка первым находила новый Laravel CLI, переместите строку с `PATH`, которую установщик добавил в профиль оболочки (например, `~/.zshrc` или `~/.bashrc`), ниже всех строк, которые настраивают `PATH` для Herd или Composer. Если вы установили старый установщик через Composer и он больше не нужен, его также можно удалить командой `composer global remove laravel/installer`. В Windows переместите `%USERPROFILE%\.laravel\bin` выше каталога Herd или Composer в пользовательской переменной окружения `Path`. Затем откройте новый терминал и снова выполните `laravel --version`, чтобы проверить результат.

<a name="creating-your-application"></a>
### Создание нового приложения

Теперь создайте приложение командой `laravel new`. Когда команда предложит выбрать язык, выберите Rust. Чтобы пропустить этот вопрос, например в скрипте, передайте опцию `--rust`:

```shell
laravel new example-app
cd example-app
```

CLI скачает новое приложение в каталог `example-app`, создаст файл `.env`, установит зависимости фронтенда и скомпилирует приложение. Поэтому первая команда приложения запустится сразу. В новом приложении уже настроены [Inertia](inertia.md), React, TypeScript, Tailwind и [Vite Plus](https://viteplus.dev/).

CLI также сгенерирует ключ шифрования приложения и запишет его в переменную `APP_KEY` в файле `.env`. Этот ключ шифрует cookie и сессии. Храните его в секрете. Чтобы сменить ключ позже, следуйте [руководству по ротации ключей](encryption.md#gracefully-rotating-encryption-keys).

В файле `.env` хранятся настройки, которые могут различаться на вашем компьютере и на серверах, например URL баз данных и ключи API. В файле есть секреты, поэтому не добавляйте его в commit. В [руководстве по конфигурации](configuration.md) описаны файл `.env` и файлы конфигурации в каталоге `src/config/`.

> [!NOTE]
> Библиотека приложения всегда называется `app`, как бы вы ни назвали проект, поэтому при импорте пути начинаются с `app::`. Чтобы переименовать проект, измените `name` в секции `[package]` файла `Cargo.toml`.

<a name="databases-and-migrations"></a>
### Базы данных и миграции

Приложение хранит сведения о пользователях, job в queue и другие данные в базе данных. Настройте её до запуска приложения. В новых приложениях по умолчанию используется PostgreSQL. Чтобы запросы, миграции и тесты работали одинаково, рекомендуем разрабатывать приложение с той же базой данных, которую вы планируете использовать в production. По умолчанию в файле `.env` настроено соединение с локальной базой данных PostgreSQL под названием `laravel`:

```ini
DB_CONNECTION=postgres
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

> [!NOTE]
> Если PostgreSQL ещё не установлен на вашем компьютере, [DBngin](https://dbngin.com/) (macOS и Windows) и [Postgres.app](https://postgresapp.com/) (macOS) позволяют запустить локальный сервер PostgreSQL в несколько кликов.

Значения по умолчанию можно заменить настройками для вашей базы данных. Подробнее об этих настройках читайте в [руководстве по базам данных](database.md#configuration). Затем выполните [миграции](migrations.md) из каталога приложения, чтобы создать таблицы `users`, `sessions` и таблицы queue:

```shell
laravel migrate
```

Если базы данных ещё нет, команда `migrate` предложит её создать.

Вместо PostgreSQL можно использовать SQLite или MySQL. В файле `Cargo.toml` замените feature `database-postgres` пакета `laravel-rust` на `database-sqlite` или `database-mysql`. Затем укажите в файле `.env`, к какой базе данных подключаться:

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

С опцией `?mode=rwc` SQLite создаёт файл при первом подключении приложения. [Миграции](migrations.md) приложения работают со всеми поддерживаемыми базами данных.

<a name="running-the-application"></a>
### Запуск приложения

Теперь запустите приложение командой `laravel dev`. Она одновременно запускает приложение, queue worker и Vite Plus:

```shell
laravel dev
```

Когда приложение запустится, откройте в браузере `http://127.0.0.1:8000`. Вы увидите приветственную страницу. Если изменить код на Rust или файл `.env`, приложение пересоберётся и перезапустится. Когда сервер снова заработает, страница в браузере обновится.

Пока работает Vite, изменения фронтенда появляются в браузере благодаря горячей перезагрузке. При изменении шаблона в `resources/views/` страница обновляется.

У приложения есть собственные консольные команды. Например, `route:list` [выводит список маршрутов](routing.md#listing-your-routes). Выполняйте такие команды через `laravel` из каталога приложения или любого его подкаталога. CLI сначала компилирует приложение и показывает вывод компилятора, только если сборка завершается ошибкой:

```shell
laravel route:list
```

Чтобы увидеть все команды приложения, выполните `laravel list`.

Чтобы проверить форматирование кода фронтенда, его соответствие правилам линтера и корректность типов, выполните `npm run check`. Чтобы применить исправления, которые можно внести автоматически, выполните `npm run check:fix`.

<a name="running-in-production"></a>
## Запуск в production

Чтобы проверить, как приложение будет работать в production, остановите Vite, соберите ассеты фронтенда и запустите приложение в режиме release:

```shell
npm run build
cargo run --release
```

Если вы используете [серверный рендеринг](https://inertiajs.com/docs/v3/advanced/server-side-rendering) Inertia, задайте `INERTIA_SSR=true` и вместо обычной сборки выполните `npm run build:ssr`. Затем запустите `node bootstrap/ssr/app.js` вместе с приложением.

Когда будете готовы перенести приложение на сервер, воспользуйтесь [руководством по deploy](deployment.md). В нём описано, как собрать, настроить и запустить приложение в production.

> [!WARNING]
> Перед deploy убедитесь, что для `APP_ENV` задано `production`, а для `APP_DEBUG` — `false`. Если режим отладки включён, при серверной ошибке любой пользователь увидит страницу с ошибкой, её причинами, маршрутом и запросом.

<a name="health-checks"></a>
### Health check

Балансировщикам нагрузки и системам мониторинга доступности часто нужно проверять, работает ли приложение. Для таких проверок в приложении есть маршрут `/up`. Как только приложение запустится, маршрут будет отвечать кодом `200`. Маршрут зарегистрирован в `src/app.rs`, там же можно изменить его путь:

```rust
.with_routing(|routing, _| {
    routing
        .web(routes::web::routes)
        .api(routes::api::routes)
        .health("/up");
})
```

Укажите этот URL в настройках балансировщика нагрузки или сервиса мониторинга. В [руководстве по маршрутизации](routing.md#the-health-route) описано, что именно проверяется по этому маршруту.

<a name="deploying-to-laravel-cloud"></a>
## Deploy в Laravel Cloud

Когда будете готовы сделать приложение Laravel Rust доступным реальным пользователям, лучше всего запустить его в [Laravel Cloud](https://laravel.com/cloud). Это полностью управляемая платформа для deploy от команды Laravel. Она выполняет deploy при каждом push в Git и предоставляет:

- [Автомасштабирование](https://laravel.com/cloud/docs/compute#autoscaling) в зависимости от трафика и [масштабирование до нуля](https://laravel.com/cloud/docs/compute#scale-to-zero), когда приложение простаивает, поэтому вы платите только за те ресурсы, которыми пользуетесь
- [Превью-окружения](https://laravel.com/cloud/docs/preview-environments) для каждого pull request
- Управляемые базы данных [MySQL](https://laravel.com/cloud/docs/resources/databases/laravel-mysql) и [Postgres](https://laravel.com/cloud/docs/resources/databases/postgres), а также управляемые cache [Valkey](https://laravel.com/cloud/docs/resources/caches/valkey)
- [Управляемые queue](https://laravel.com/cloud/docs/queues), где число worker меняется в зависимости от количества ожидающих job
- [Объектное хранилище](https://laravel.com/cloud/docs/resources/object-storage) для файлов приложения
- Управляемые [серверы WebSocket](https://laravel.com/cloud/docs/resources/websockets)

Чтобы выложить приложение, [начните работу с Laravel Cloud](https://laravel.com/cloud).

<a name="next-steps"></a>
## Следующие шаги

Теперь приложение работает, и можно решить, что изучать дальше. Начните с этих руководств, чтобы понять, как устроено приложение Laravel:

- [Разработка](development.md)
- [Конфигурация](configuration.md)
- [Структура каталогов](structure.md)
- [Жизненный цикл запроса](lifecycle.md)

Когда освоите основы, можно приступать к разработке. В этих руководствах описано, что нужно на первых этапах разработки большинства приложений, — от определения маршрутов и валидации входных данных до хранения данных и тестирования приложения:

- [Маршрутизация](routing.md)
- [Валидация](validation.md)
- [База данных](database.md)
- [Модели](models.md)
- [Inertia](inertia.md)
- [Тестирование](testing.md)
