# Консоль

- [Введение](#introduction)
- [Создание команд](#writing-commands)
    - [Аргументы и опции](#arguments-and-options)
    - [Код завершения](#exit-status)
    - [Структуры команд](#command-structs)
    - [Изоляция команд](#isolatable-commands)
- [Регистрация команд](#registering-commands)
- [Вывод команд](#writing-output)
    - [Оформление текста](#styled-text)
    - [Тихий и подробный режимы](#quiet-and-verbose-output)
- [Запрос ввода](#prompting-for-input)
    - [Валидация ответов](#validating-answers)
    - [Меню](#menus)
    - [Поиск](#searching)
    - [Автодополнение и многострочные ответы](#autocomplete-and-multiline-answers)
    - [Запуск без участия пользователя](#running-unattended)
- [Отображение хода выполнения](#showing-progress)
    - [Обработка коллекций](#processing-collections)
    - [Выполнение задачи со спиннером](#running-work-with-a-spinner)
- [Обработка сигналов](#handling-signals)
    - [Долгоживущие команды](#long-running-commands)
- [Фоновые задачи](#background-work)
- [Тестирование команд](#testing-commands)

<a name="introduction"></a>
## Введение

Не каждая задача в приложении начинается с HTTP-запроса. Иногда нужно каждую ночь импортировать CSV-файл, удалять старые черновики или исправлять данные в production. Такие задачи можно выполнять консольными командами прямо из исполняемого файла приложения. У команд есть полный доступ к конфигурации, сервисам и моделям приложения.

Если запустить исполняемый файл приложения без указания команды, запустится HTTP-сервер. Если передать имя команды, выполнится эта команда. При разработке запускайте команды через [Laravel CLI](installation.md#installing-the-laravel-cli). Он компилирует приложение и затем выполняет указанную команду. Вывод компилятора виден только при ошибке сборки:

```shell
laravel serve                # serve the application
laravel route:list           # run a command
laravel list                 # list every command
laravel help route:list      # show a command's help
```

В production запускайте собранный исполняемый файл с теми же аргументами (`./app migrate --force`).

При запуске любой команды приложение загружается, а сама команда выполняется в [контексте приложения](context.md). Поэтому `config`, `resolve`, helper для работы с URL и [каналы log](logging.md) работают так же, как в HTTP-обработчиках. Поскольку входящего HTTP-запроса нет, helper для работы с сессией и запросом недоступны.

<a name="writing-commands"></a>
## Создание команд

Помимо встроенных команд можно создавать свои. В новых приложениях каждую команду размещают в отдельном файле в каталоге `src/console/`. Чтобы определить команду, добавьте к асинхронной функции атрибут `#[command]` с именем команды. Параметры функции определяют входные данные команды. Их разбирает [clap](https://docs.rs/clap/latest/clap/_derive/) и преобразует в значения нужных типов. Например, эта команда публикует черновик поста:

```rust
use laravel::console::{Console, command};
use laravel::model::update;

use crate::models::Post;

/// Publish a draft post.
#[command("posts:publish")]
pub async fn publish_post(
    /// The ID of the post to publish.
    id: i64,
    /// Publish the post again if it's already published.
    #[arg(long)]
    force: bool,
    console: &mut Console,
) -> laravel::Result<()> {
    let mut post = Post::find_or_fail(id).await?;

    if post.published_at.is_some() && !force {
        console.info(format!("Post `{id}` is already published."));

        return Ok(());
    }

    update!(post { published_at: laravel::now() }).await?;

    console.success(format!("Post `{id}` published."));

    Ok(())
}
```

Документирующий комментарий к функции становится описанием команды в `list` и `--help`, а такой же комментарий к аргументу — описанием аргумента. Laravel автоматически [находит функции команд](#registering-commands), поэтому команду можно запустить сразу:

```shell
laravel posts:publish 42 --force
laravel posts:publish --help
```

Помимо аргументов командной строки, команда может принимать `&mut Console` для вывода и запросов ввода, [сервисы](container.md) через `Inject<T>`, [секции конфигурации](configuration.md#your-own-config-sections) через `Section<T>` и `&Application`. Порядок этих параметров произвольный. Эти внедряемые параметры не участвуют в разборе командной строки. Например, встроенная команда `inspire` принимает `Inject<Inspiring>`, чтобы получать цитаты.

<a name="arguments-and-options"></a>
### Аргументы и опции

Обычный параметр, такой как `id` в примере выше, задаёт позиционный аргумент. В `#[arg(..)]` можно использовать любые [атрибуты аргументов](https://docs.rs/clap/latest/clap/_derive/#arg-attributes) библиотеки clap, в том числе `long` для именованных опций, `short` для однобуквенных флагов и `default_value_t` для значений по умолчанию. Эта версия `posts:publish` принимает несколько ID и опцию `--min-votes`:

```rust
use laravel::console::{Console, command};

/// Publish draft posts.
#[command("posts:publish")]
pub async fn publish_posts(
    /// The IDs of the posts to publish.
    #[arg(required = true)]
    ids: Vec<i64>,
    /// Publish posts that are already published again.
    #[arg(short, long)]
    force: bool,
    /// Publish only the posts with at least this many votes.
    #[arg(long, value_name = "VOTES", default_value_t = 0)]
    min_votes: i64,
    console: &mut Console,
) -> laravel::Result<()> {
    // ...

    Ok(())
}
```

Clap преобразует имена параметров в стиле snake-case в имена флагов в стиле kebab-case:

```shell
laravel posts:publish 3 7 12 -f --min-votes=10
```

Тип каждого параметра в Rust определяет, как clap его разбирает:

| Тип | Поведение в командной строке |
| --- | --- |
| `i64`, `String`, `PathBuf` и другие типы, значения которых можно разобрать | Обязательное значение. |
| `Option<T>` | Необязательное значение. |
| `bool` с `#[arg(long)]` | Булев флаг (`--force`). |
| `Vec<T>` | Можно указать несколько значений (`--tag rust --tag laravel`). |
| Перечисление с derive `clap::ValueEnum` и атрибутом `#[arg(value_enum)]` | Один из вариантов перечисления, указанных в `--help`. |
| Структура с derive `clap::Args` и атрибутом `#[command(flatten)]` | Общая группа опций, которую можно использовать в нескольких командах. |

После имени команды можно указать её атрибуты, например псевдонимы. Поддерживаются все [атрибуты команд](https://docs.rs/clap/latest/clap/_derive/#command-attributes) библиотеки clap:

```rust
#[command("posts:publish", visible_alias = "publish")]
```

Чтобы использовать derive для trait библиотеки clap, импортируйте `clap` из `laravel::console`. Добавлять отдельную зависимость `clap` в `Cargo.toml` не нужно.

<a name="exit-status"></a>
### Код завершения

Если команда возвращает `()` или `Ok(())`, она завершается с кодом `0`. Чтобы задать код завершения, верните значение типа `u8` или `laravel::Result<u8>`. Например, эта команда завершается с кодом `1`, если пост уже опубликован:

```rust
use laravel::console::{Console, command};
use laravel::model::update;

use crate::models::Post;

/// Publish a draft post.
#[command("posts:publish")]
pub async fn publish_post(id: i64, console: &mut Console) -> laravel::Result<u8> {
    let mut post = Post::find_or_fail(id).await?;

    if post.published_at.is_some() {
        console.error(format!("Post `{id}` is already published."));

        return Ok(1);
    }

    update!(post { published_at: laravel::now() }).await?;

    Ok(0)
}
```

Если команда возвращает `Err` или возникает паника, Laravel выводит ошибку в stderr, сообщает о ней через [обработчик ошибок](errors.md#reporting-errors) и завершает команду с кодом `1`. В примере выше `find_or_fail` возвращает ошибку, если поста нет. Достаточно пробросить её через `?`, чтобы обработать случай, когда запись отсутствует.

<a name="command-structs"></a>
### Структуры команд

Если вам удобнее хранить входные данные команды в структуре, добавьте к ней derive `clap::Parser`. Укажите атрибут `#[laravel::console::command]` на блоке `impl`, в котором находится метод `handle`. Поля структуры задают аргументы командной строки, а `handle` принимает те же внедряемые параметры, что и функция команды:

```rust
use laravel::console::{Console, clap};
use laravel::model::update;

use crate::models::Post;

/// Publish a draft post.
#[derive(clap::Parser)]
#[command(name = "posts:publish")]
pub struct PublishPost {
    /// The ID of the post to publish.
    id: i64,
}

#[laravel::console::command]
impl PublishPost {
    async fn handle(self, console: &mut Console) -> laravel::Result<()> {
        let mut post = Post::find_or_fail(self.id).await?;

        update!(post { published_at: laravel::now() }).await?;

        console.success(format!("Post `{}` published.", self.id));

        Ok(())
    }
}
```

В отличие от функций команд, структуры команд нужно [регистрировать явно](#registering-commands).

<a name="isolatable-commands"></a>
### Изоляция команд

Иногда нужно исключить одновременное выполнение нескольких экземпляров одной команды. Чтобы включить поддержку изоляции, добавьте `isolatable` в атрибут `#[command]` на функции команды или на блоке `impl` её структуры:

```rust
use laravel::console::command;

#[command("posts:publish", isolatable)]
async fn publish_posts() {
    // ...
}
```

> [!WARNING]
> Чтобы согласовать блокировки между процессами или серверами, настройте общее хранилище cache, например `database` или `redis`, как драйвер cache приложения по умолчанию. Хранилище `memory`, которое используется по умолчанию, позволяет согласовывать запуски только в пределах одного процесса.

Если указать `isolatable`, у команды автоматически появится опция `--isolated`. Объявлять её вручную не нужно. При запуске команды с `--isolated` Laravel пытается захватить [атомарную блокировку](cache.md#atomic-locks) в хранилище cache приложения по умолчанию:

```shell
laravel posts:publish --isolated
```

Если другой экземпляр команды уже выполняется, Laravel выводит сообщение `The [posts:publish] command is already running.` и пропускает вызов обработчика. Без флага `--isolated` команда выполняется как обычно, без проверки и захвата блокировки.

Если команда должна захватывать блокировку при каждом запуске без явной передачи `--isolated`, используйте `isolated` вместо `isolatable`:

```rust
use laravel::console::command;

#[command("posts:publish", isolated)]
async fn publish_posts() {
    // ...
}
```

<a name="customizing-the-exit-code"></a>
#### Настройка кода завершения

По умолчанию изолированная команда возвращает код завершения `0` (успех), даже если её выполнение пропущено из-за уже запущенного экземпляра. Если скрипту или задаче мониторинга нужно определить, был ли запуск пропущен, укажите свой код завершения (от `0` до `255`) в опции `--isolated`:

```shell
laravel posts:publish --isolated=12
```

<a name="lock-id"></a>
#### Идентификатор блокировки

По умолчанию Laravel использует имя команды как ключ блокировки. Поэтому одновременно может выполняться только один экземпляр команды независимо от её аргументов. Иногда нужно разрешить параллельные запуски с разными входными данными. Например, можно разрешить двум разным группам одновременно запустить `users:import` и при этом запретить одновременные импорты внутри одной группы.

Для структуры команды определите метод `isolatable_id`. Он должен возвращать значение, которое определяет область действия блокировки (подойдёт любой тип, реализующий `Display`):

```rust
use laravel::console::clap;

#[derive(clap::Parser)]
#[command(name = "users:import")]
struct ImportUsers {
    team: u64,
}

#[laravel::console::command(isolated)]
impl ImportUsers {
    fn isolatable_id(&self) -> u64 {
        self.team
    }

    async fn handle(self) {
        // ...
    }
}
```

<a name="lock-expiration"></a>
#### Срок действия блокировки

Laravel автоматически освобождает блокировку, как только команда завершается, даже если она вернула ошибку. Если процесс принудительно остановят или прервут, прежде чем он успеет освободить блокировку, срок её действия автоматически истечёт через час.

Для команды, которая запускается каждые несколько минут, час ожидания после сбоя — это долго. Чтобы изменить этот срок, добавьте `isolated_for` в атрибут `#[command]`. Задайте длительность больше ожидаемого времени выполнения команды, поскольку после истечения срока действия блокировки может запуститься другой экземпляр:

```rust
use laravel::console::command;

#[command("feeds:sync", isolated, isolated_for = 10.minutes())]
async fn sync_feeds() {
    // ...
}
```

Если срок действия блокировки зависит от аргументов команды, вместо этого определите метод `isolated_for` для [структуры команды](#command-structs). Например, для полного импорта можно выделить больше времени, чем для инкрементального:

```rust
use laravel::console::clap;
use laravel::time::{Span, ToSpan};

#[derive(clap::Parser)]
#[command(name = "users:import")]
struct ImportUsers {
    #[arg(long)]
    full: bool,
}

#[laravel::console::command(isolated)]
impl ImportUsers {
    fn isolated_for(&self) -> Span {
        if self.full { 2.hours() } else { 15.minutes() }
    }

    async fn handle(self) {
        // ...
    }
}
```

<a name="registering-commands"></a>
## Регистрация команд

Laravel автоматически находит и регистрирует все функции с атрибутом `#[command]` в crate приложения `app`. Функция может находиться в любом модуле, объявленном через `mod`.

Регистрируйте [структуры команд](#command-structs) в `src/app.rs` с помощью `commands.add`:

```rust
Application::configure()
    .with_commands(|commands, _config| {
        commands.add::<PublishPost>();
    })
```

Если зарегистрировать команду под тем же именем, она заменит прежнее определение. Так приложение может переопределять команды пакетов и фреймворка. Пакеты регистрируют команды через свой [service provider](packages.md#commands).

Чтобы регулярно запускать консольные команды по расписанию, настройте их в [планировщике задач](scheduling.md).

<a name="writing-output"></a>
## Вывод команд

Команды отправляют служебные сообщения и основной вывод в разные потоки. Так в конвейер попадает только основной вывод. Служебные сообщения выводятся в stderr с цветными метками:

```rust
console.info("Importing users...");
console.warn("Skipping a duplicate.");
console.error("Could not read users.csv.");
console.step("Installing dependencies...");
console.success("Imported.");
```

Основной вывод идёт в stdout. Чтобы вывести обычную строку, используйте `line`, а чтобы вывести пустую — `new_line`:

```rust
console.line("Import complete.");
console.new_line();
console.line("Next steps...");
```

Метод `table` тоже пишет в stdout и переносит текст в ячейках так, чтобы таблица помещалась по ширине терминала. Передайте массив заголовков и строки с таким же количеством элементов:

```rust
let users = User::all().await?;

console.table(
    ["Name", "Email"],
    users.iter().map(|user| [&user.name, &user.email]),
);
```

Чтобы вывести в stderr блок текста с заголовком (например, инструкции после установки), используйте `note`:

```rust
console.note("Next steps", "Review your configuration, then run the import.");
```

<a name="styled-text"></a>
### Оформление текста

Чтобы оформить отдельные части строки, используйте `markup`. В тегах можно указать `fg`, `bg` и `options`, разделив их точками с запятой. Тег закрывается с помощью `</>`:

```rust
use laravel::console::escape_markup;

console.markup(
    "<fg=black;bg=cyan> Notice </> <fg=emerald-400;options=bold>Ready</>",
);

let name = console.ask("What is your name?").await?;

console.markup(format!(
    "<fg=sky-400>Hello, {}.</>",
    escape_markup(&name),
));
```

Цвет можно указать именем ANSI (`red`), [именем цвета Tailwind CSS](https://tailwindcss.com/docs/colors) (`emerald-400`) или шестнадцатеричным кодом (`#ff8800`). Всегда обрабатывайте текст из недоверенных источников или текст, введённый пользователем, через `escape_markup`, чтобы символы `<` не воспринимались как начало тегов.

<a name="quiet-and-verbose-output"></a>
### Тихий и подробный режимы

Любая команда поддерживает глобальные флаги `--quiet` (`-q`) и `--verbose` (`-v`). Чтобы повысить детализацию вывода, укажите `-v` до трёх раз:

```shell
laravel users:import -v
laravel users:import -vvv
laravel users:import --quiet
```

Выводите сообщения для разных уровней детализации с помощью `verbose`, `very_verbose` и `debug`. Строка выводится, только если пользователь указал соответствующий или более высокий уровень:

```rust
console.info("Importing users...");
console.verbose("Reading users.csv");
console.very_verbose("Checking each user record");
console.debug("Using the CSV importer");
```

| Флаг | Что выводится |
| --- | --- |
| `-q`, `--quiet` | Только сообщения `console.error` и сообщения о сбоях команды. |
| Без флага | Обычные сообщения, основной вывод и индикаторы хода выполнения. |
| `-v` | Добавляет строки `verbose`. |
| `-vv` | Добавляет строки `very_verbose`. |
| `-vvv` | Добавляет строки `debug`. |

Если на подготовку диагностического вывода уходит много ресурсов, сначала проверьте уровень детализации:

```rust
if console.is_verbose() {
    let count = User::query().count().await?;

    console.verbose(format!("{count} users before the import"));
}
```

Для проверки других уровней используйте `is_very_verbose`, `is_debug` и `is_quiet`.

<a name="prompting-for-input"></a>
## Запрос ввода

Если команде нужны данные от пользователя, который её запустил, например имя и адрес электронной почты нового пользователя, используйте `ask` для ввода текста, `password` для скрытого ввода и `confirm` для вопросов с ответом «да» или «нет»:

```rust
use laravel::console::{Console, command};
use laravel::model::create;

use crate::models::User;

/// Create a user.
#[command("user:create")]
pub async fn create_user(console: &mut Console) -> laravel::Result<()> {
    let name = console.ask("What is the user's name?").required(true).await?;
    let email = console.ask("What is their email address?").required(true).await?;
    let password = console.password("Choose a password").required(true).await?;

    if !console.confirm("Create the user?").default(true).await? {
        return Ok(());
    }

    create!(User {
        name: &name,
        email: &email,
        password: &password,
    })
    .await?;

    console.success("User created.");

    Ok(())
}
```

`ask` и `password` возвращают `String`, а `confirm` возвращает `bool`. Можно задать значение по умолчанию через `default`. Чтобы принять его, достаточно нажать Enter:

```rust
let queue = console.ask("Which queue?").default("default").await?;
```

Если пользователь нажмёт Ctrl+C, пока команда ждёт ответа, Laravel вернёт `PromptError::Cancelled`. Если пробросить эту ошибку через `?`, команда завершится с кодом `130` без сообщения об ошибке.

Если команда выполняет разрушительные операции и в production должна сначала запросить подтверждение, вызовите `confirm_to_proceed` и передайте значение её флага `--force`. Если `APP_ENV` имеет значение `production`, а `force` — `false`, Laravel предупредит, что приложение работает в production, и запросит подтверждение. Ответ по умолчанию — «нет». Если пользователь откажется, метод вернёт `false` после вывода сообщения `"Command cancelled."`:

```rust
if !console.confirm_to_proceed(force).await? {
    return Ok(1);
}
```

<a name="validating-answers"></a>
### Валидация ответов

Чтобы отклонять пустые ответы, передайте `.required(true)`. Для своих правил валидации добавьте замыкание `validate`, которое вернёт сообщение об ошибке, если входные данные не пройдут валидацию:

```rust
let email = console
    .ask("What is their email address?")
    .placeholder("you@example.com")
    .required(true)
    .validate(|email: &String| {
        if email.contains('@') {
            Ok(())
        } else {
            Err("Enter an email address.")
        }
    })
    .await?;

let password = console
    .password("Choose a password")
    .required(true)
    .validate(|password: &String| {
        if password.len() >= 8 {
            Ok(())
        } else {
            Err("Use at least eight characters.")
        }
    })
    .await?;
```

В интерактивном терминале при ошибке валидации запрос повторяется, пока пользователь не даст допустимый ответ. Метод `validate` работает синхронно, поэтому загрузите все нужные ему данные (например, уже имеющиеся адреса электронной почты) до показа запроса. `placeholder` показывает приглушённую подсказку в пустом поле ввода и не задаёт значение по умолчанию.

<a name="menus"></a>
### Меню

Метод `choice` показывает меню, в котором можно выбрать один пункт клавишами со стрелками. Метод `multiselect` позволяет отмечать несколько пунктов и снимать с них отметки клавишей пробела. Если пункты заданы строками, `choice` возвращает `String`, а `multiselect` возвращает `Vec<String>`:

```rust
let queue = console
    .choice("Which queue?", ["default", "high"])
    .default("default")
    .await?;

let roles = console
    .multiselect("Which roles?", ["admin", "editor", "viewer"])
    .default(["editor"])
    .await?;
```

Пункт по умолчанию определяется по значению, а не по индексу. Добавьте вызов `.searchable()` к любому из двух меню, чтобы пользователь мог фильтровать пункты вводом текста. Вызов `.required(true)` у `multiselect` делает выбор хотя бы одного пункта обязательным. Чтобы выбрать пункт из большой таблицы без предварительной загрузки всех строк, используйте [запрос ввода с поиском](#searching).

Если подпись пункта в меню должна отличаться от возвращаемого значения, передайте элементы `Choice`. Каждый `Choice` сохраняет тип значения в Rust (например, тип перечисления) и может содержать подсказку:

```rust
use laravel::console::Choice;

#[derive(Clone, Debug, PartialEq, Eq)]
enum Environment {
    Production,
    Staging,
}

let environment = console
    .choice(
        "Which environment?",
        [
            Choice::new(Environment::Production, "Production")
                .hint("Live customer traffic"),
            Choice::new(Environment::Staging, "Staging")
                .hint("Testing environment"),
        ],
    )
    .default(Environment::Staging)
    .await?;
```

Значения по умолчанию, callback для валидации и заранее заданные ответы в тестах работают со значениями пунктов, а не с их подписями.

<a name="searching"></a>
### Поиск

Меню с `searchable` фильтрует пункты, которые вы уже загрузили в память. При выборе из большой таблицы это неудобно. В таком случае используйте `search`, чтобы запрашивать подходящие пункты по мере ввода. Laravel передаёт в ваше замыкание текущий текст поиска (при показе запроса это пустая строка) и отображает элементы `Choice`, которые возвращает замыкание:

```rust
use laravel::console::Choice;

let user_id = console
    .search("Which user?", |query: String| async move {
        let users = User::query()
            .filter(User::name.contains(&query))
            .limit(10)
            .get()
            .await?;

        Ok(users.into_iter().map(|user| Choice::new(user.id, user.name)))
    })
    .placeholder("Search by name")
    .await?;
```

Laravel дожидается завершения каждого поискового запроса, прежде чем обновить список. Следите, чтобы запрос выполнялся быстро, и ограничивайте число возвращаемых строк. Если замыкание вернёт ошибку, запрос ввода завершится ошибкой `PromptError::Search`.

Можно также добавить вызов `.validate(...)`, чтобы принимать выбранное значение только после проверки:

```rust
let user_id = console
    .search("Which user?", search_users)
    .validate(|&id| {
        if id == 1 {
            Err("That user is protected.")
        } else {
            Ok(())
        }
    })
    .await?;
```

Для запроса ввода с поиском нельзя задать значение по умолчанию, поэтому он завершается ошибкой `PromptError::NonInteractive` при [запуске команды без участия пользователя](#running-unattended). Принимайте это значение и как аргумент команды, а запрашивайте его только в том случае, если аргумент не передан.

<a name="autocomplete-and-multiline-answers"></a>
### Автодополнение и многострочные ответы

`ask` может предлагать варианты автодополнения по мере ввода. Варианты берутся из статического списка или из замыкания, которое получает уже введённый текст:

```rust
let language = console
    .ask("Which language?")
    .autocomplete(["Rust", "Go", "TypeScript"])
    .await?;

let emails = User::query().pluck(User::email).await?;

let email = console
    .ask("Which user?")
    .autocomplete(move |input: &str| {
        emails
            .iter()
            .filter(|email| email.starts_with(input))
            .cloned()
            .collect()
    })
    .await?;
```

Пользователь может ввести значение, которого нет среди подсказок автодополнения. Если нужно принимать только значения из известного набора, добавьте `.validate(..)`. Замыкания автодополнения должны выполняться быстро, поскольку они вызываются при каждом нажатии клавиши.

Для более длинных ответов добавьте вызов `.multiline()`. Enter вставляет перевод строки. Нажмите **Escape** для предварительного просмотра текста и **Enter** для отправки:

```rust
let description = console.ask("Describe your project").multiline().await?;
```

<a name="running-unattended"></a>
### Запуск без участия пользователя

Когда команду запускает скрипт для deploy или задание cron, отвечать на интерактивные запросы некому. Передайте `--no-interaction` (`-n`), чтобы автоматически отвечать на каждый запрос значением по умолчанию. Laravel также автоматически переходит в неинтерактивный режим, если stdin не подключён к терминалу. В этом режиме для каждого выполняемого запроса, включая подтверждения, нужно задать `.default(..)`, иначе команда завершится ошибкой `PromptError::NonInteractive`. У запросов `search` не может быть значения по умолчанию, поэтому пропускайте их, если значение передано в командной строке.

Флаг `--quiet` сам по себе не отключает запросы ввода. Чтобы команда отработала без участия пользователя, передайте оба флага:

```shell
laravel user:create --quiet --no-interaction
```

<a name="showing-progress"></a>
## Отображение хода выполнения

Когда команда обрабатывает тысячи записей, полоса прогресса показывает, сколько работы уже сделано. Используйте её, если известно общее число элементов. Если оно неизвестно, используйте спиннер. Например, эта команда удаляет неопубликованные черновики и по мере удаления обновляет полосу прогресса:

```rust
use laravel::console::{Console, command};

use crate::models::Post;

/// Delete every unpublished draft.
#[command("posts:prune")]
pub async fn prune_drafts(console: &mut Console) -> laravel::Result<()> {
    let drafts = Post::query()
        .filter(Post::published_at.is_null())
        .get()
        .await?;

    let mut progress = console.progress(drafts.len() as u64, "Deleting drafts...")?;

    for draft in drafts {
        draft.delete().await?;
        progress.advance(1);
    }

    progress.finish("Drafts deleted.")?;

    Ok(())
}
```

Со спиннером работают так же, только общее число элементов не указывают:

```rust
let spinner = console.spinner("Loading users...")?;

let users = User::all().await?;

spinner.finish("Users loaded.")?;
```

Вызовите `message`, чтобы изменить надпись на индикаторе, и `hint`, чтобы показать под ней приглушённый текст. Для завершения полосы прогресса или спиннера вызовите `finish`, `cancel` или `fail`. Эти методы меняют только отображение. Чтобы задать код завершения, верните из команды нужный код или ошибку.

Индикатор удерживает изменяемое заимствование `Console` до своего завершения, поэтому получите ответы на все интерактивные запросы до запуска индикатора.

<a name="processing-collections"></a>
### Обработка коллекций

`progress_each` перебирает коллекцию, выполняет асинхронное замыкание для каждого элемента и автоматически увеличивает значение на полосе прогресса. Собранные результаты возвращаются в порядке обхода. Вот как выглядит `posts:prune` с `progress_each`:

```rust
let drafts = Post::query()
    .filter(Post::published_at.is_null())
    .get()
    .await?;

console
    .progress_each("Deleting drafts", drafts, async |draft, mut progress| {
        progress.message(format!("Deleting {}", draft.title));

        draft.delete().await
    })
    .await?;
```

Длина коллекции должна быть известна (как у `Vec`, массива или диапазона). Если на какой-либо итерации возникает ошибка, `progress_each` сразу останавливается и возвращает её.

<a name="running-work-with-a-spinner"></a>
### Выполнение задачи со спиннером

Используйте `spin`, чтобы показывать спиннер во время выполнения асинхронного замыкания и получить его результат:

```rust
let users = console
    .spin("Loading users...", async || User::all().await)
    .await?;
```

Если замыкание возвращает ошибку, спиннер показывает, что выполнение завершилось ошибкой, а `spin` пробрасывает её.

Чтобы показать несколько полос прогресса и спиннеров под общим заголовком, используйте `progress_group`.

<a name="handling-signals"></a>
## Обработка сигналов

Операционная система посылает команде сигнал, когда кто-то нажимает Ctrl+C или когда диспетчер процессов отправляет `SIGTERM`. По умолчанию команда завершается сразу. Чтобы закончить текущую часть работы перед выходом, вызовите `console.trap_shutdown` и проверьте `is_requested` в момент, когда можно безопасно остановиться. Например, эта команда удаляет черновики постранично и останавливается после обработки текущей страницы:

```rust
use laravel::console::{Console, command};
use laravel::stream::TryStreamExt;

use crate::models::Post;

/// Delete every unpublished draft.
#[command("posts:prune")]
pub async fn prune_drafts(console: &mut Console) -> laravel::Result<u8> {
    let shutdown = console.trap_shutdown()?;

    let mut pages = Post::query()
        .filter(Post::published_at.is_null())
        .chunk_by_id(100);

    while let Some(drafts) = pages.try_next().await? {
        for draft in drafts {
            draft.delete().await?;
        }

        if shutdown.is_requested() {
            console.info("Stopped. Run the command again to delete the rest.");

            return Ok(130);
        }
    }

    Ok(0)
}
```

`trap_shutdown` перехватывает Ctrl+C (`Signal::Interrupt`) на всех платформах и `SIGTERM` (`Signal::Terminate`) на Unix. Сам по себе перехват сигнала не завершает команду и не меняет её код завершения. При прерывании верните `Ok(130)`. Это принятый в оболочках код для Ctrl+C, по которому вызвавшие команду скрипты узнают, что работа не завершилась.

Дескриптор `Shutdown`, который возвращает `trap_shutdown`, реализует `Clone` и предоставляет метод `wait`. С помощью `task::select!` можно дождаться того, что произойдёт раньше: завершения асинхронной операции или запроса на остановку:

```rust
use laravel::task;

task::select! {
    result = sync_feeds() => result?,
    _ = shutdown.wait() => {
        console.info("Shutting down...");
    }
}
```

Чтобы обрабатывать другие сигналы, например `Signal::Hangup` для перезагрузки конфигурации на Unix, зарегистрируйте callback через `console.trap`. Такие callback выполняются в задаче команды, пока та находится в ожидании, поэтому делайте их короткими, а очистку выполняйте в основном цикле:

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, Ordering};

use laravel::console::Signal;

let reload = Arc::new(AtomicBool::new(false));
let flag = Arc::clone(&reload);

console.trap(Signal::Hangup, move |_| {
    flag.store(true, Ordering::Relaxed);
})?;
```

`Signal::Interrupt` обрабатывает Ctrl+C на всех платформах. На Unix также можно перехватывать `Terminate`, `Hangup`, `Quit`, `User1` и `User2`.

<a name="long-running-commands"></a>
### Долгоживущие команды

Команды вроде `serve`, `queue:work` или собственной команды опроса лент работают, пока их не остановят. По умолчанию Laravel открывает [span](logging.md#command-context) `command` при запуске каждой команды и закрывает его при её завершении. Если команда сама не завершается, span остаётся открытым и вся её работа попадает в один незавершённый [trace](tracing.md). Добавьте `long_running` к атрибуту команды, чтобы она выполнялась без общего span:

```rust
use laravel::console::command;
use laravel::prelude::*;
use laravel::task;

use crate::feeds;

/// Fetch new posts from every feed until stopped.
#[command("feeds:watch", long_running)]
pub async fn watch_feeds() -> laravel::Result<()> {
    loop {
        feeds::refresh().await?;

        task::sleep(5.minutes()).await;
    }
}
```

Для [структуры команды](#command-structs) укажите `#[laravel::console::command(long_running)]` на блоке `impl`.

Если долгоживущая команда хранит состояние в памяти и должна периодически с ним работать, например записывать счётчики в базу данных, включите для неё [тики](tasks.md#ticks) приложения с помощью `with_ticks` (например, `#[command("feeds:watch", long_running, with_ticks)]`). Внутри этих тиков хост процесса — `Host::Command("feeds:watch")`. Каждый тик с отметкой `run_on_shutdown` выполняется в последний раз при завершении команды.

<a name="background-work"></a>
## Фоновые задачи

Консольные команды и [callback по расписанию](scheduling.md) могут запускать [фоновые задачи](tasks.md#managed-background-work) через `task::background` или `event::dispatch_background`, как и HTTP-обработчики. После возврата из функции команды Laravel дожидается завершения выполняющихся фоновых задач и затем выходит. Например, эта команда в фоне отправляет уведомление о посте на webhook:

```rust
use laravel::console::{Console, command};
use laravel::http::client;
use laravel::task;
use serde_json::json;

use crate::models::Post;

/// Announce a published post to the newsletter service.
#[command("posts:announce")]
pub async fn announce_post(id: i64, console: &mut Console) -> laravel::Result<()> {
    let post = Post::find_or_fail(id).await?;
    let title = post.title.clone();

    task::background(async move {
        client::post("https://example.com/webhooks/announcements")
            .json(json!({ "post_id": post.id, "title": post.title }))
            .ensure_successful()
            .await?;

        Ok(())
    })?;

    console.success(format!("Announcing `{title}`."));

    Ok(())
}
```

Laravel ждёт не дольше `SERVER_SHUTDOWN_TIMEOUT` (по умолчанию 20 секунд). Ctrl+C или `SIGTERM` прерывает ожидание. Об ошибках фоновых задач Laravel сообщает через [обработчик ошибок](errors.md#reporting-errors). Код завершения команды при этом не меняется.

<a name="testing-commands"></a>
## Тестирование команд

Чтобы протестировать команду, передайте строку команды (часть после `laravel`) в `app.command`:

```rust
use laravel::model::create;
use laravel::testing::prelude::*;

use app::models::{Post, User};

#[laravel::test]
async fn it_publishes_a_post(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    let post = create!(Post {
        title: "My first post",
        user: &user,
    })
    .await?;

    app.command(&format!("posts:publish {}", post.id))
        .await
        .assert_successful()
        .assert_error_output_contains("published.");

    Ok(())
}
```

Команда выполняется в процессе теста, а возвращаемый helper для assertion раздельно перехватывает stdout и stderr. Вывод `line` и `table` идёт в stdout (`assert_output_contains`), а служебные сообщения, примечания и индикаторы хода выполнения — в stderr (`assert_error_output_contains`). Используйте `assert_output_missing`, `assert_error_output_missing` и `assert_no_output`, чтобы проверить отсутствие вывода, а `assert_exit_code` или `assert_failed` — чтобы проверить код завершения.

`app.command` разбивает строку на аргументы по правилам кавычек командной оболочки, не запуская её. Чтобы передать строки аргументов напрямую, без разбора, используйте `app.command_args(["posts:publish", "42", "--force"])`.

Чтобы протестировать интерактивные запросы, задайте ответы в том порядке, в котором команда их запрашивает, прежде чем дожидаться её результата:

```rust
#[laravel::test]
async fn it_creates_a_user(app: Application) {
    app.command("user:create")
        .expects_question("What is the user's name?", "Taylor")
        .expects_question("What is their email address?", "taylor@laravel.com")
        .expects_password("Choose a password", "secret-password")
        .expects_confirmation("Create the user?", true)
        .await
        .assert_successful();
}
```

Для меню используйте `expects_choice` и `expects_multiselect`. Передавайте значения самих пунктов (например, `Environment::Staging`). Для запросов ввода с поиском вызовите `expects_search` и передайте текст запроса, строку поиска и выбранное значение (например, `.expects_search("Which user?", "tay", 1)`). Laravel передаст эту строку в замыкание поиска. Если выбранного значения нет среди результатов, тест завершится ошибкой.

Если вы задали хотя бы один ответ, задайте ответы на все запросы команды. Тест завершится ошибкой, если команда не запросит какой-либо из заданных ответов, выведет неожиданный запрос или ответ не пройдёт валидацию. Если ответы не заданы, для каждого запроса используется его значение по умолчанию.

Чтобы протестировать перехват сигналов, имитируйте отправку сигнала с помощью `sends_signal`:

```rust
use laravel::console::Signal;

app.command("posts:prune")
    .sends_signal(Signal::Interrupt)
    .await
    .assert_successful();
```

Тесты не дожидаются завершения [фоновых задач](#background-work) команды.

> [!WARNING]
> В тестах команды вызывают те же побочные эффекты, что и при обычном запуске. Например, запуск `key:generate` без `--show` изменяет файл `.env` в текущем рабочем каталоге. Команду `serve` нельзя запустить внутри теста. Проверяйте маршруты с помощью [HTTP-тестов](testing.md#making-requests).
