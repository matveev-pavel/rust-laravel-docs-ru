# Процессы

- [Введение](#introduction)
- [Выполнение процессов](#running-processes)
    - [Процессы, завершившиеся ошибкой](#failed-processes)
    - [Команды оболочки](#shell-commands)
- [Параметры процесса](#process-options)
    - [Рабочий каталог](#working-directory)
    - [Тайм-ауты](#timeouts)
    - [Переменные окружения](#environment-variables)
    - [Входные данные](#input)
- [Чтение вывода во время выполнения процесса](#process-output)
- [Запуск процессов](#starting-processes)
    - [Чтение вывода по мере поступления](#reading-output-as-it-arrives)
    - [Ожидание вывода](#waiting-for-output)
    - [Сигналы и остановка](#signals-and-stopping)
- [Одновременное выполнение процессов](#concurrent-processes)
- [Тестирование](#testing)
    - [Настройка результатов через fake](#faking-results)
    - [Имитация сбоев через fake](#faking-failures)
    - [Запрет процессов без явного шаблона](#preventing-stray-processes)
    - [Доступные assertion](#available-assertions)

<a name="introduction"></a>
## Введение

Модуль `laravel::process` в Laravel предоставляет выразительный API для запуска внешних процессов (например, `ffmpeg` или `git`) из приложения. Модуль собирает стандартный вывод, стандартный поток ошибок и коды завершения, следит за соблюдением тайм-аутов, завершает дочерние процессы при отмене запроса, который их запустил, и позволяет использовать fake для внешних команд в тестах. Так набор тестов никогда не зависит от того, установлены ли исполняемые файлы этих команд.

<a name="running-processes"></a>
## Выполнение процессов

Чтобы выполнить команду и дождаться её завершения, вызовите `process::run`. Передайте аргументы массивом, чтобы каждый элемент попал в программу напрямую, без запуска оболочки:

```rust
use laravel::process;

pub async fn show() -> laravel::Result<String> {
    let result = process::run(["git", "log", "-1", "--format=%h %s"]).await?;

    Ok(result.output().into_owned())
}
```

Чтобы изучить результат `ProcessResult`, используйте эти методы:

```rust
result.command();       // "git log -1 '--format=%h %s'"
result.successful();    // exited with code 0
result.failed();        // exited with another code, or was killed
result.exit_code();     // Some(0), or None when killed
result.output();        // standard output, as text
result.error_output();  // standard error, as text
result.see_in_output("Merge");
result.see_in_error_output("warning");
```

Если программа выводит двоичные данные, например изображения, читайте байты напрямую с помощью `output_bytes()` и `error_output_bytes()`.

<a name="failed-processes"></a>
### Процессы, завершившиеся ошибкой

При ненулевом коде завершения возвращается `Ok(result)`, а не ошибка. Некоторые команды возвращают ненулевой код при штатной работе. Например, `grep` возвращает `1`, если не нашёл ни одной подходящей строки. Если ненулевой код нужно считать сбоем, добавьте в цепочку вызов `ensure_successful()`, чтобы получить ошибку `ProcessFailed`:

```rust
use laravel::process;

let result = process::run(["git", "pull"]).await?.ensure_successful()?;
```

Сообщение `ProcessFailed` содержит команду, код завершения и последнюю часть вывода, чтобы в log было видно, что пошло не так. Если вернуть эту ошибку из обработчика, клиент получит ответ с кодом `500`. Проверить тип ошибки можно напрямую с помощью `error.is::<ProcessFailed>()`.

Сам вызов `run` возвращает ошибку, если исполняемый файл не удаётся запустить (например, `io::Error` с `ErrorKind::NotFound`, если программа не установлена) или если процесс [превысил тайм-аут](#timeouts) (`ProcessTimedOut`). У возвращённой ошибки `laravel::Error` можно определить конкретный тип с помощью `downcast_ref` и обработать сбой:

```rust
use std::io;

use laravel::process::{self, ProcessTimedOut};

match process::run(["ffmpeg", "-i", "clip.mp4", "thumb.jpg"]).await {
    Ok(result) => {
        result.ensure_successful()?;
    }
    Err(error) => {
        if let Some(timed_out) = error.downcast_ref::<ProcessTimedOut>() {
            tracing::warn!(
                output = %timed_out.result().output(),
                "thumbnail generation timed out"
            );

            return Ok(());
        }

        if let Some(io) = error.downcast_ref::<io::Error>()
            && io.kind() == io::ErrorKind::NotFound
        {
            tracing::error!("ffmpeg is not installed");

            return Ok(());
        }

        return Err(error);
    }
}
```

<a name="shell-commands"></a>
### Команды оболочки

Если нужны возможности оболочки, например каналы, перенаправления или подстановка имён файлов по шаблону, используйте `Process::shell` (`sh -c` в Unix, `cmd /C` в Windows):

```rust
use laravel::process::Process;

let result = Process::shell("cat storage/logs/*.log | grep -c ERROR")
    .run()
    .await?;
```

> [!WARNING]
> Никогда не подставляйте недоверенные входные данные в строку команды оболочки. Вызов `Process::shell(format!("convert {name} thumbnail.png"))` допускает инъекцию команд. Вместо этого передавайте пользовательские данные отдельными аргументами в `Process::new`. В этом случае оболочка никогда их не интерпретирует.

<a name="process-options"></a>
## Параметры процесса

Создайте построитель `Process`, чтобы настроить рабочий каталог, тайм-ауты и переменные окружения или передать данные на стандартный ввод перед вызовом `run`:

```rust
use laravel::prelude::*;
use laravel::process::Process;

let result = Process::new(["bash", "import.sh"])
    .path("scripts")
    .timeout(2.minutes())
    .env("IMPORT_PATH", "storage/imports")
    .run()
    .await?;
```

<a name="working-directory"></a>
### Рабочий каталог

По умолчанию процессы выполняются в каталоге, заданном [базовым путём](configuration.md#the-base-path) приложения. Чтобы выбрать другой рабочий каталог, вызовите `path`. Например, если передать `"frontend"`, процесс запустится в подкаталоге `frontend` базового каталога приложения. Чтобы запустить процесс за пределами каталога приложения, можно передать абсолютный путь:

```rust
use laravel::process::Process;

let result = Process::new(["npm", "run", "build"])
    .path("frontend")
    .run()
    .await?;

let result = Process::new(["git", "status"])
    .path("/tmp/builds")
    .run()
    .await?;
```

<a name="timeouts"></a>
### Тайм-ауты

По умолчанию Laravel завершает процесс через 60 секунд и возвращает `ProcessTimedOut`. Измените этот предел с помощью `timeout` или отключите его с помощью `forever()`. Чтобы останавливать процесс, если он ничего не выводит в течение заданного времени, задайте `idle_timeout`:

```rust
use laravel::prelude::*;
use laravel::process::Process;

Process::new(["bash", "import.sh"])
    .timeout(10.minutes())
    .idle_timeout(30.seconds())
    .run()
    .await?;
```

При ошибке `ProcessTimedOut` метод `error.result()` даёт доступ к выводу, собранному до завершения процесса, а `error.is_idle()` показывает, сработал ли тайм-аут из-за отсутствия вывода.

<a name="environment-variables"></a>
### Переменные окружения

Процессы наследуют окружение приложения, включая переменные, загруженные из `.env`. Чтобы задать переменные, используйте `env` или `envs`. Чтобы убрать унаследованную переменную из окружения дочернего процесса, вызовите `remove_env`. Любая переменная, переданная через `env` или `envs`, перезаписывает существующую или унаследованную переменную с тем же именем:

```rust
use laravel::process::Process;

Process::new(["bash", "import.sh"])
    .env("IMPORT_PATH", "storage/imports")
    .envs([("BATCH_SIZE", "500"), ("DRY_RUN", "1")])
    .remove_env("AWS_SECRET_ACCESS_KEY")
    .run()
    .await?;
```

При запуске недоверенных программ защищайте секреты вроде `APP_KEY` от утечки. Вызовите `without_inheriting_env()` и передайте только те переменные, которые нужны программе (обычно в их числе `PATH`):

```rust
Process::new(["node", "render.js"])
    .without_inheriting_env()
    .env("NODE_ENV", "production")
    .env("PATH", "/usr/local/bin:/usr/bin:/bin")
    .run()
    .await?;
```

<a name="input"></a>
### Входные данные

Передайте процессу входные данные через `input`. Этот метод записывает байты в поток стандартного ввода и закрывает его. Без вызова `input` поток закрывается сразу, поэтому программа никогда не зависнет в ожидании входных данных:

```rust
use laravel::process::Process;

let result = Process::new(["wc", "-l"])
    .input("Taylor\nAbigail\n")
    .run()
    .await?;
```

<a name="process-output"></a>
## Чтение вывода во время выполнения процесса

Если сборка или импорт занимает много времени (например, внутри [консольной команды](console.md)), передайте callback в `on_output`, чтобы получать фрагменты стандартного вывода и стандартного потока ошибок по мере их поступления:

```rust
use laravel::process::{OutputKind, Process};

Process::new(["npm", "run", "build"])
    .on_output(|output| match output.kind() {
        OutputKind::Stdout => print!("{}", output.text()),
        OutputKind::Stderr => eprint!("{}", output.text()),
    })
    .run()
    .await?;
```

В каждом фрагменте столько байтов, сколько ОС передала за один раз. Фрагмент может содержать часть строки или несколько строк. Если нужна построчная обработка, накапливайте данные в буфере и разбивайте их по символам новой строки самостоятельно.

Если процесс выдаёт много данных и вы не хотите хранить их в памяти, добавьте в цепочку вызов `.quietly()`. Callback в `on_output` по-прежнему будет получать каждый фрагмент, а итоговый `ProcessResult` не будет содержать накопленного вывода:

```rust
use laravel::process::Process;

Process::new(["pg_dump", "production"])
    .quietly()
    .on_output(|output| print!("{}", output.text()))
    .run()
    .await?
    .ensure_successful()?;
```

<a name="starting-processes"></a>
## Запуск процессов

Чтобы запустить процесс асинхронно и заняться другой работой, вызовите `start()`. Этот метод вернёт дескриптор `RunningProcess`. Когда понадобится результат, дождитесь завершения процесса вызовом `wait()`, который вернёт `ProcessResult`:

```rust
use laravel::process::Process;

let import = Process::new(["bash", "import.sh"]).forever().start()?;

// Perform other work while the import runs...

let result = import.wait().await?.ensure_successful()?;
```

Метод `id()` возвращает идентификатор процесса в ОС, а `running()` показывает, работает ли процесс ещё.

<a name="reading-output-as-it-arrives"></a>
### Чтение вывода по мере поступления

Вызовите `chunks()` у `RunningProcess`, чтобы читать вывод как асинхронный поток. По мере поступления каждого фрагмента можно выполнять операции над ним и дожидаться их завершения через `await`:

```rust
use laravel::process::Process;
use laravel::stream::StreamExt;

let mut import = Process::new(["bash", "import.sh"]).forever().start()?;
let mut chunks = import.chunks();

while let Some(output) = chunks.next().await {
    // Handle output.text() or output.bytes()...
}

let result = import.wait().await?;
```

Метод `chunks()` можно вызвать только один раз для каждого процесса. Чтобы при чтении реагировать на отмену или другие события, опрашивайте поток внутри [`task::select!`](tasks.md#concurrent-operations).

<a name="waiting-for-output"></a>
### Ожидание вывода

Фоновые демоны и серверы продолжают работать после запуска. Для таких процессов используйте `wait_until`, чтобы читать фрагменты вывода, пока один из них не удовлетворит условию. Метод возвращает `true`, если условие выполнено, или `false`, если процесс успел завершиться раньше:

```rust
use laravel::process::Process;

let mut server = Process::new(["node", "bootstrap/ssr/app.js"])
    .forever()
    .start()?;

if !server
    .wait_until(|output| output.text().contains("Listening"))
    .await
{
    server.wait().await?.ensure_successful()?;
}
```

Выбирайте короткую строку для поиска. Длинная строка может оказаться разбита между двумя фрагментами вывода.

<a name="signals-and-stopping"></a>
### Сигналы и остановка

Чтобы штатно остановить работающий процесс, вызовите `stop(grace_period)`. В Unix Laravel отправляет `Signal::Terminate` и принудительно завершает процесс, если тот ещё работает по истечении отведённого времени. В Windows процесс завершается сразу. Как и `wait`, метод `stop` возвращает `ProcessResult`:

```rust
use laravel::prelude::*;
use laravel::process::Process;

let server = Process::new(["node", "bootstrap/ssr/app.js"])
    .forever()
    .start()?;

// ...

let result = server.stop(10.seconds()).await?;
```

В Unix можно отправить любой сигнал из [`Signal`](console.md#handling-signals) с помощью метода `signal`:

```rust
use laravel::console::Signal;

server.signal(Signal::User2)?;
```

Если уничтожить дескриптор `RunningProcess` или отменить выполняющуюся future, возвращённую `run`, `wait` или `stop` (например, когда HTTP-клиент отключается), дочерний процесс завершится автоматически. В Unix также завершится группа процессов, созданная при его запуске.

<a name="concurrent-processes"></a>
## Одновременное выполнение процессов

Чтобы выполнить несколько процессов параллельно, используйте [`task::try_join!`](tasks.md#concurrent-operations). Если какой-либо процесс не запустится или не уложится в тайм-аут, `try_join!` вернёт соответствующую ошибку и завершит остальные процессы:

```rust
use laravel::process;
use laravel::task;

let (users, posts) = task::try_join!(
    process::run(["bash", "import-users.sh"]),
    process::run(["bash", "import-posts.sh"]),
)?;

println!("{}", users.output());
```

<a name="testing"></a>
## Тестирование

В тестах вызывайте `process::fake()`, чтобы записывать внешние команды без их выполнения. По умолчанию каждый процесс с fake считается успешно завершившимся и возвращает пустой вывод:

```rust
use laravel::process;
use laravel::testing::prelude::*;

#[laravel::test]
async fn importing_runs_the_script(app: Application) {
    let processes = process::fake();

    app.post("/imports").await.assert_ok();

    processes.assert_ran("bash import.sh");
}
```

Сохраняйте возвращённый дескриптор fake, пока тестируете приложение. Как только дескриптор уничтожается, процессы снова запускаются по-настоящему.

<a name="faking-results"></a>
### Настройка результатов через fake

Используйте `.with(pattern, result)`, чтобы настроить fake для команд, которые соответствуют шаблонам с подстановочными знаками (`*` соответствует любому тексту). Шаблоны проверяются в порядке регистрации. Передайте строку, результат `process::result()`, последовательность `process::sequence` или замыкание, принимающее `&Invocation`:

```rust
use laravel::process::{self, Invocation};

let processes = process::fake()
    .with("git rev-parse *", "a1b2c3\n")
    .with(
        "bash import.sh",
        process::result()
            .output("Importing...\n")
            .error_output("No such file\n")
            .exit_code(1),
    )
    .with("ls *", process::sequence(["first\n", "second\n"]))
    .with("wc -l", |process: &Invocation| {
        let lines = process
            .input()
            .unwrap_or_default()
            .iter()
            .filter(|byte| **byte == b'\n')
            .count();

        process::result().output(format!("{lines}\n"))
    });
```

Когда в `process::sequence` заканчиваются результаты, любая следующая команда, которая подходит под тот же шаблон, возвращает ошибку. Если ваш код читает вывод как поток через `on_output` или `chunks`, Laravel передаёт вывод из fake по одной строке.

<a name="faking-failures"></a>
### Имитация сбоев через fake

Чтобы имитировать тайм-аут, используйте `timed_out()`. В этом случае процесс завершится с ошибкой `ProcessTimedOut`. Чтобы имитировать сбой при запуске, используйте `failed_to_start(kind)`. В этом случае запуск вернёт `io::Error`:

```rust
use std::io;

use laravel::process;

let processes = process::fake()
    .with("ffmpeg *", process::result().output("frame=120\n").timed_out())
    .with(
        "convert *",
        process::result().failed_to_start(io::ErrorKind::NotFound),
    )
    .with(
        "rsync *",
        process::sequence([process::result().timed_out(), process::result()]),
    );
```

Чтобы протестировать логику повторов, задайте в `process::sequence` сбой, а за ним успешный результат.

<a name="preventing-stray-processes"></a>
### Запрет процессов без явного шаблона

Вызовите `prevent_stray_processes`, чтобы любая команда, которая не соответствует ни одному явно заданному шаблону `.with(..)`, завершалась ошибкой:

```rust
use laravel::process;

let processes = process::fake()
    .with("git *", "")
    .prevent_stray_processes();
```

<a name="available-assertions"></a>
### Доступные assertion

Пока fake активен, Laravel записывает каждую команду, которую вызывает приложение. Так можно проверить, какие процессы запускались, сколько раз и в каком порядке. Вызывать assertion можно цепочкой прямо на дескрипторе, который вернул `process::fake()`. Передайте шаблон команды или замыкание для своих проверок:

```rust
use laravel::prelude::*;
use laravel::process;

let processes = process::fake();

// Exercise your application...

processes
    .assert_ran("git pull")
    .assert_ran_times("git pull", 1)
    .assert_not_ran("git push")
    .assert_ran_in_order(["git pull", "bash import.sh"])
    .assert_ran_where(|process| {
        process.command() == "bash import.sh"
            && process.timeout() == Some(5.minutes().into())
    });

processes.assert_nothing_ran();
```

`Invocation` предоставляет доступ к `command`, `program`, `arguments`, `path`, `timeout`, `env` и `input`. В строке команды аргументы с пробелами заключаются в кавычки, как в `convert 'my photo.png' thumbnail.png`. Поэтому для точной проверки списка аргументов сравнивайте напрямую значения, которые возвращают `program()` и `arguments()`:

```rust
processes.assert_ran_where(|process| {
    process.program() == "convert"
        && process.arguments() == ["my photo.png", "thumbnail.png"]
});
```
