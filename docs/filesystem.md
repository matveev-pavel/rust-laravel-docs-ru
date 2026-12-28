# Хранение файлов

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Публичный диск](#the-public-disk)
    - [Laravel Cloud Object Storage](#laravel-cloud-object-storage)
    - [Диски, совместимые с S3](#s3-compatible-disks)
    - [Диски с резервным чтением](#read-through-disks)
- [Получение экземпляров дисков](#obtaining-disk-instances)
    - [Диски по запросу](#on-demand-disks)
- [Получение файлов](#retrieving-files)
    - [Скачивание файлов](#downloading-files)
    - [URL файлов](#file-urls)
    - [Временные URL](#temporary-urls)
    - [Пути к файлам](#file-paths)
    - [Метаданные файлов](#file-metadata)
- [Сохранение файлов](#storing-files)
    - [Потоковая передача больших файлов](#streaming-large-files)
    - [Копирование и перемещение файлов](#copying-and-moving-files)
    - [Загрузка файлов](#file-uploads)
- [Удаление файлов](#deleting-files)
- [Каталоги](#directories)
- [Пользовательские драйверы](#custom-drivers)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Приложения хранят самые разные файлы: аватары пользователей, сформированные счета и ночные выгрузки отчётов. Модуль `laravel::storage` предоставляет единый API для локальных файловых систем, [Laravel Cloud Object Storage](#laravel-cloud-object-storage) и объектных хранилищ, совместимых с S3. Благодаря этому ваш код читает и записывает файлы одинаково, где бы они ни хранились: локально или в облаке.

<a name="configuration"></a>
## Конфигурация

Файлы хранятся на именованных дисках. Каждому диску соответствует локальный каталог или бакет, совместимый с S3. Переменная окружения `FILESYSTEM_DISK` задаёт диск по умолчанию для функций верхнего уровня в `laravel::storage`. В Laravel уже настроены три диска:

| Диск | Расположение | Доступ |
| --- | --- | --- |
| `local` | `storage/app/private` (диск по умолчанию). | Через ваши обработчики и по [временным URL](#temporary-urls). |
| `public` | `storage/app/public`. | Любой может скачать файлы по пути `/storage`. |
| `s3` | Бакет, настроенный через переменные `AWS_*`. | Определяется политикой бакета. |

Большинству приложений достаточно встроенных дисков. Чтобы добавить ещё один диск, создайте [файл конфигурации](configuration.md#config-files) `src/config/filesystems.rs` на основе `Filesystems::from_env` и зарегистрируйте диск. Пути к корневым каталогам локальных дисков отсчитываются от базового пути приложения:

```rust
// src/config/filesystems.rs
use laravel::config::filesystems::{Filesystems, LocalDisk};
use laravel::config::{self, Env};

#[config::section]
fn filesystems(env: &Env) -> Filesystems {
    let mut filesystems = Filesystems::from_env(env);

    filesystems.add_disk("documents", LocalDisk::new("storage/app/documents"));

    filesystems
}
```

Зарегистрируйте модуль в `src/config/mod.rs`:

```rust
mod filesystems;
```

<a name="the-public-disk"></a>
### Публичный диск

На диске `public` хранятся файлы, которые должны быть доступны всем, например аватары пользователей. Laravel отдаёт их напрямую по пути `/storage`, поэтому файл `avatars/1.png` доступен по адресу `https://example.com/storage/avatars/1.png`.

Чтобы файлы с добавленного вами локального диска были доступны по HTTP, задайте путь монтирования. Если задан только этот путь, файлы можно скачать лишь по [временным URL](#temporary-urls). Чтобы, кроме этого, открыть всем прямой доступ к файлам для скачивания, добавьте в цепочку вызов `.public()`:

```rust
filesystems.add_disk(
    "images",
    LocalDisk::new("storage/app/images").mount("/images").public(),
);

filesystems.add_disk(
    "documents",
    LocalDisk::new("storage/app/documents").mount("/documents"),
);
```

При такой конфигурации файл `banners/hero.png` на диске `images` доступен всем по адресу `https://example.com/images/banners/hero.png`. Файлы на диске `documents` доступны только по подписанным [временным URL](#temporary-urls) с префиксом пути `/documents`.

Если путь маршрута приложения совпадает с путём монтирования диска, приоритет у маршрута.

<a name="laravel-cloud-object-storage"></a>
### Laravel Cloud Object Storage

При deploy в [Laravel Cloud](https://laravel.com/cloud) храните загруженные и созданные приложением файлы в бакетах [Laravel Cloud Object Storage](https://laravel.com/cloud/docs/resources/object-storage), а не в локальной файловой системе: диски контейнеров сбрасываются при каждом deploy, и у каждого экземпляра приложения они свои. Laravel Cloud Object Storage работает сразу и не требует ни дополнительных Cargo feature, ни зависимости от AWS SDK.

Когда вы подключаете бакет к окружению в дашборде Laravel Cloud, Laravel автоматически регистрирует его под выбранным вами именем диска. Бакет заменяет встроенный диск с таким же именем (например, `local` или `public`). Так приложение может использовать локальные диски при разработке и переключаться на бакеты Laravel Cloud в production без изменений в коде. Если указать бакет в дашборде как диск по умолчанию для окружения, функции верхнего уровня в `laravel::storage` будут автоматически обращаться к этому бакету.

Настройка видимости бакета действует на все его файлы. У файлов публичного бакета есть [публичные URL](#file-urls) на публичном домене этого бакета. Файлы приватного бакета доступны только по подписанным [временным URL](#temporary-urls), действующим до семи дней. Если приложение хранит и публичные, и приватные файлы, подключите приватный бакет как диск по умолчанию и публичный бакет с именем `public`.

Чтобы подключиться к бакету Laravel Cloud извне (например, при локальной разработке), зарегистрируйте `LaravelCloudDisk` в `src/config/filesystems.rs`. Возьмите из дашборда имя бакета, endpoint и ключи доступа (для приватного бакета пропустите вызов `.public_url(..)`):

```rust
// src/config/filesystems.rs
use laravel::config::filesystems::LaravelCloudDisk;

filesystems.add_disk(
    "avatars",
    LaravelCloudDisk::new(
        "avatars",
        env.get::<String>("CLOUD_BUCKET_ENDPOINT").unwrap_or_default(),
        env.get::<String>("CLOUD_BUCKET_KEY").unwrap_or_default(),
        env.get::<String>("CLOUD_BUCKET_SECRET").unwrap_or_default(),
    )
    .public_url("https://avatars.laravel.cloud"),
);
```

<a name="s3-compatible-disks"></a>
### Диски, совместимые с S3

Чтобы хранить файлы в Amazon S3 или любом объектном хранилище, совместимом с S3, включите Cargo feature `s3` для Laravel в `Cargo.toml`:

```toml
[dependencies]
laravel-rust = { version = "0.1", features = ["s3"] }
```

Затем задайте переменные `AWS_*` в файле `.env`. Если не задать ключ доступа и секрет, диск воспользуется стандартной цепочкой поиска учётных данных AWS SDK и сможет, например, использовать роль IAM для EC2 или ECS:

```ini
FILESYSTEM_DISK=s3

AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=your-bucket
```

Диск `s3` работает с любым сервисом, совместимым с S3, в том числе с Cloudflare R2, DigitalOcean Spaces и MinIO. В `AWS_ENDPOINT` укажите endpoint вашего провайдера. Если провайдер требует указывать имя бакета в пути URL, как MinIO, включите `AWS_USE_PATH_STYLE_ENDPOINT`:

```ini
AWS_ENDPOINT=https://objects.example.com
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_URL=https://cdn.example.com
```

`AWS_URL` задаёт базовый URL для [публичных URL файлов](#file-urls). Например, можно указать домен CDN. Публичный доступ к файлам на чтение определяется политикой бакета. Laravel никогда не меняет ACL объектов, поэтому генерация публичного URL для файла в приватном бакете не открывает к нему доступ.

Задайте `AWS_PREFIX`, чтобы хранить файлы с общим префиксом. При `AWS_PREFIX=team` запись файла `reports/may.pdf` создаёт объект `team/reports/may.pdf`. Публичные и временные URL содержат `team/`, а при получении списка файлов возвращается путь `reports/may.pdf`.

Чтобы настроить ещё один диск, добавьте `S3Disk` в `src/config/filesystems.rs`:

```rust
use laravel::config::filesystems::S3Disk;

filesystems.add_disk(
    "documents",
    S3Disk::new("acme-documents", "eu-west-1")
        .prefix("team")
        .credentials(
            env.get::<String>("DOCS_AWS_ACCESS_KEY_ID").unwrap_or_default(),
            env.get::<String>("DOCS_AWS_SECRET_ACCESS_KEY").unwrap_or_default(),
        )
        .endpoint("https://objects.example.com")
        .path_style()
        .public_url("https://documents.example.com"),
);
```

<a name="s3-timeouts"></a>
#### Тайм-ауты

По умолчанию диск S3 отводит на установление соединения до 3,1 секунды. После подключения для запросов тайм-аут не задан. Чтобы ограничить время ожидания операций S3, добавьте `connect_timeout` и `timeout` в цепочку вызовов при настройке `S3Disk`:

```rust
use laravel::config::filesystems::S3Disk;
use laravel::time::ToSpan;

filesystems.add_disk(
    "documents",
    S3Disk::new("acme-documents", "eu-west-1")
        .connect_timeout(5.seconds())
        .timeout(30.seconds()),
);
```

Лимит `timeout` применяется отдельно к каждой попытке выполнить запрос (по истечении тайм-аута AWS SDK автоматически повторяет запрос). В этот лимит входит время загрузки содержимого файла, поэтому задайте значение, которого хватит для загрузки самых больших файлов.

<a name="s3-encryption-and-storage-class"></a>
#### Шифрование и класс хранения

Если политика бакета запрещает загрузку без указания шифрования на стороне сервера, любая запись через диск S3 с настройками по умолчанию завершится ошибкой `AccessDenied`. Чтобы запрашивать шифрование каждого файла при записи на диск, добавьте `server_side_encryption` в цепочку вызовов при настройке `S3Disk`. Можно также выбрать ключ KMS для шифрования и более дешёвый класс хранения для файлов, которые вы редко читаете:

```rust
use laravel::config::filesystems::S3Disk;

filesystems.add_disk(
    "uploads",
    S3Disk::new("acme-uploads", "eu-west-1")
        .server_side_encryption("aws:kms")
        .kms_key_id("alias/uploads")
        .bucket_key_enabled()
        .storage_class("STANDARD_IA"),
);
```

Если вы хотите использовать ключи под управлением S3, передайте `AES256` в `server_side_encryption` и пропустите вызовы `kms_key_id` и `bucket_key_enabled`. Метод `bucket_key_enabled` включает S3 Bucket Key. Это сокращает число запросов к KMS и снижает расходы на него.

Диск применяет эти настройки при записи и копировании файлов, а также при создании [временных URL для загрузки](#temporary-urls). Для таких URL параметры входят в `upload.headers`, поэтому S3 отклонит загрузку без этих заголовков.

<a name="s3-client"></a>
#### Работа с клиентом S3

В S3 есть операции, для которых у диска нет методов. Например, можно изменить заголовок `Cache-Control` у уже загруженного файла. Для таких запросов вызовите `s3_bucket`. Метод вернёт клиент AWS SDK, которым пользуется диск, и имя бакета. Метод `key` преобразует путь на диске в ключ объекта, добавляя префикс диска. Импортируйте типы SDK из `laravel::storage::aws_sdk_s3`, чтобы ваш код всегда соответствовал версии SDK, которую использует Laravel:

```rust
use laravel::storage;
use laravel::storage::aws_sdk_s3::types::{
    MetadataDirective, ServerSideEncryption, StorageClass,
};

let uploads = storage::disk("uploads")?.s3_bucket().await?;

let key = uploads.key("photos/hero.jpg")?;

uploads
    .client
    .copy_object()
    .bucket(&uploads.bucket)
    .key(&key)
    .copy_source(format!("{}/{key}", uploads.bucket))
    .metadata_directive(MetadataDirective::Replace)
    .cache_control("max-age=31536000")
    .content_type("image/jpeg")
    .server_side_encryption(ServerSideEncryption::AwsKms)
    .ssekms_key_id("alias/uploads")
    .storage_class(StorageClass::StandardIa)
    .send()
    .await?;
```

Клиент отправляет запрос ровно в том виде, в каком вы его составили, без настроек шифрования и класса хранения диска. В примере эти параметры задаются заново вместе с типом содержимого, потому что S3 не сохраняет их при замене метаданных файла. S3 также требует URL-кодирования значения `copy_source`, поэтому закодируйте ключ, если в путях есть пробелы или другие специальные символы.

Метод `s3_bucket` возвращает ошибку для дисков, которые не используют S3, в том числе для диска, созданного через [fake](#testing) в тестах.

<a name="read-through-disks"></a>
### Диски с резервным чтением

При переносе файлов с одного диска на другой, например с локального хранилища в S3, диск с резервным чтением позволяет приложению продолжать работу. При чтении Laravel сначала ищет файл на основном диске, а если там его нет, обращается к резервному. Запись всегда идёт на основной диск:

```rust
use laravel::config::filesystems::ReadThroughDisk;

filesystems.add_disk("uploads", ReadThroughDisk::new("s3", "local"));
```

По умолчанию, когда Laravel читает файл с резервного диска, он копирует его на основной, чтобы в следующий раз прочитать его оттуда. Если скопировать файл не удастся, чтение всё равно завершится успешно. Вызов `.throw_on_promotion_failure()` в цепочке меняет это поведение: при сбое копирования чтение завершится ошибкой. Чтобы полностью отключить автоматическое копирование, добавьте вызов `.without_promotion()`.

При удалении файл исчезает с обоих дисков, поэтому его старая копия больше не появится при чтении с резервного диска.

<a name="obtaining-disk-instances"></a>
## Получение экземпляров дисков

Функции верхнего уровня в `laravel::storage` работают с диском по умолчанию. Например, этот обработчик записывает на него отчёт в формате CSV:

```rust
use laravel::prelude::*;
use laravel::storage;

pub async fn store() -> laravel::Result<Redirect> {
    storage::put("reports/monthly.csv", "name,total\nTaylor,42\n").await?;

    Ok(Redirect::back())
}
```

Чтобы обратиться к конкретному диску, передайте его имя в `storage::disk`. Функция вернёт дескриптор диска с теми же методами:

```rust
storage::disk("s3")?
    .put("reports/monthly.csv", "name,total\nTaylor,42\n")
    .await?;
```

Функции хранилища можно вызывать в любом месте приложения, в том числе в обработчиках, консольных командах и внутри job в queue. Пути отсчитываются от корневого каталога диска, поэтому `reports/monthly.csv` на диске `local` соответствует `storage/app/private/reports/monthly.csv`. Пути, которые начинаются с `/` или содержат сегменты `..`, отклоняются с ошибкой `storage::InvalidPath`.

<a name="on-demand-disks"></a>
### Диски по запросу

Если нужного диска нет в конфигурации, создайте его на лету с помощью `storage::build`. Это пригодится, например, если каталог передаётся в консольную команду:

```rust
use laravel::config::filesystems::LocalDisk;
use laravel::storage;

let imports = storage::build(LocalDisk::new("/var/imports"))?;

let orders = imports.get("orders.csv").await?;
```

Локальные диски, созданные по запросу, не монтируются для доступа по HTTP и не могут генерировать URL. Тем не менее с них можно [отдавать файлы на скачивание](#downloading-files). Созданные по запросу диски S3 и диски с пользовательским драйвером могут генерировать публичные и временные URL, если драйвер поддерживает эту возможность.

<a name="retrieving-files"></a>
## Получение файлов

Чтобы прочитать байты файла, используйте `storage::get`. Функция `storage::json` десериализует JSON-файл в любой тип, реализующий `Deserialize`:

```rust
use laravel::storage;
use serde::Deserialize;

#[derive(Deserialize)]
struct Settings {
    theme: String,
    notifications: bool,
}

let contents = storage::get("reports/monthly.csv").await?;

let settings: Settings = storage::json("settings.json").await?;
```

Функции `get` и `json` загружают файл в память целиком, поэтому для файлов больше 8 МиБ они возвращают ошибку `storage::TooLarge`. Для больших файлов повысьте лимит с помощью `get_with_limit` или читайте файл по частям с помощью `read_stream`:

```rust
use laravel::storage;
use laravel::stream::TryStreamExt;

let contents = storage::get_with_limit("exports/orders.csv", 32 * 1024 * 1024)
    .await?;

let mut file = storage::read_stream("exports/orders.csv").await?;

while let Some(chunk) = file.stream.try_next().await? {
    // Process each chunk of bytes...
}
```

Чтобы проверить, существует ли файл, используйте `storage::exists` или `storage::missing`:

```rust
if storage::exists("reports/monthly.csv").await? {
    // ...
}
```

При попытке прочитать отсутствующий файл возвращается ошибка `storage::NotFound`. Если вернуть её напрямую из обработчика, Laravel отправит ответ с кодом `500`, поскольку отсутствие внутреннего файла обычно указывает на ошибку в приложении. Если имя файла указано в запросе, преобразуйте `NotFound` в ответ с кодом `404`:

```rust
use laravel::prelude::*;
use laravel::storage::{self, Bytes, NotFound};

pub async fn show(Params(name): Params<String>) -> laravel::Result<Bytes> {
    match storage::get(&format!("reports/{name}")).await {
        Err(error) if error.is::<NotFound>() => Err(laravel::abort(404)),
        contents => contents,
    }
}
```

<a name="downloading-files"></a>
### Скачивание файлов

Чтобы браузер предложил сохранить файл, верните из обработчика результат `storage::download`. По умолчанию браузер берёт имя файла из пути. Чтобы задать другое имя, добавьте в цепочку вызов `.name(..)`. Чтобы показать файл прямо в браузере, например PDF или изображение, используйте `storage::response`. В обоих случаях, если файла нет, возвращается ответ с кодом `404`:

```rust
use laravel::prelude::*;
use laravel::storage::{self, FileResponse};

use crate::models::User;

pub async fn invoice(
    user: Authenticated<User>,
    Params(id): Params<u64>,
) -> laravel::Result<FileResponse> {
    // Verify that the user is authorized to view this invoice...

    Ok(storage::download(&format!("invoices/{id}.pdf"))?.name("Invoice.pdf"))
}
```

Скачивание идёт через ваш обработчик, поэтому вы можете проверять права доступа при каждом запросе. Для приватных файлов, например счетов, используйте `download`, чтобы обойтись без публичного URL.

<a name="file-urls"></a>
### URL файлов

Вызовите `url`, чтобы получить публичный URL файла на диске `public`, на добавленном вами локальном диске с вызовом `.public()`, в публичном бакете Laravel Cloud или на диске S3:

```rust
use laravel::storage;

let url = storage::disk("public")?.url("avatars/1.png").await?;
```

Для диска `public` этот вызов вернёт `https://example.com/storage/avatars/1.png`. Для публичного бакета Laravel Cloud он вернёт URL на публичном домене бакета. Для диска S3 используется `AWS_URL`, если эта переменная задана, или URL самого бакета.

<a name="temporary-urls"></a>
### Временные URL

Чтобы дать доступ к приватному файлу на ограниченное время, сгенерируйте подписанный временный URL:

```rust
use laravel::prelude::*;
use laravel::storage;

let url = storage::temporary_url("invoices/1.pdf", 5.minutes()).await?;
```

Для локального диска Laravel подписывает URL ключом `APP_KEY` и отдаёт файл по [пути монтирования](#the-public-disk) диска. В S3 и Laravel Cloud заранее подписанный URL направляет браузер прямо в бакет.

Чтобы сгенерировать временный URL для скачивания файла без отображения в браузере, вызовите `temporary_url` у ответа, который возвращает `storage::download`. Методом `name` можно предложить браузеру имя файла, а методом `content_type` — задать MIME-тип файла:

```rust
let url = storage::download("invoices/1.pdf")?
    .name("Invoice.pdf")
    .content_type("application/pdf")
    .temporary_url(5.minutes())
    .await?;
```

Для предпросмотра файла прямо в браузере используйте `storage::response("invoices/1.pdf")?`.

С помощью `temporary_upload_url` браузер может загружать файлы прямо на диск. В случае S3 или Laravel Cloud большие файлы, например видео, при этом идут в обход сервера приложения. Функция возвращает подписанный URL, HTTP-метод и обязательные заголовки:

```rust
let upload = storage::temporary_upload_url("incoming/video.mp4", 5.minutes()).await?;

// Send upload.url, upload.method, and upload.headers to the browser...
```

Чтобы сделать обязательным заголовок `Content-Type` с заданным значением, используйте `temporary_upload_url_with_type`:

```rust
let upload = storage::temporary_upload_url_with_type(
    "incoming/video.mp4", 5.minutes(), "video/mp4",
).await?;
```

Для этого URL обязателен заголовок `Content-Type: video/mp4`, но клиент может отправить его даже при загрузке текстового файла. Если ваше приложение принимает только видео в формате MP4, проверьте загруженный файл перед обработкой.

<a name="file-paths"></a>
### Пути к файлам

Некоторым инструментам, например библиотекам для работы с изображениями и программам командной строки, нужен реальный файл на диске. Для локального диска метод `path` возвращает путь к файлу в файловой системе. Если передать пустой путь, метод вернёт путь к корневому каталогу диска. Для нелокальных дисков, например дисков S3, Laravel Cloud или дисков с пользовательским драйвером, метод возвращает `None` (в таком случае вместо пути нужно читать байты файла):

```rust
use laravel::storage;

if let Some(path) = storage::disk("local")?.path("imports/orders.csv")? {
    // Hand `path` to a program that reads files...
}
```

Функция `storage::path` делает то же самое для диска по умолчанию.

Для [диска с резервным чтением](#read-through-disks) метод возвращает путь на основном диске, даже если файл пока есть только на резервном. Для диска, созданного через [fake](#testing), метод возвращает путь внутри временного каталога этого диска. Путь можно получить ещё до создания файла и его родительских каталогов. Перед тем как передать путь программе, которая будет по нему писать, убедитесь, что каталог существует (например, создайте его с помощью `make_directory`). Сам Laravel отклоняет операции чтения и записи через символическую ссылку, ведущую за пределы корневого каталога диска, но программа, которой вы передадите путь, последует по такой ссылке.

<a name="file-metadata"></a>
### Метаданные файлов

Используйте `size`, `last_modified` и `mime_type`, чтобы получить отдельные атрибуты, или `metadata`, чтобы получить все три за один вызов:

```rust
use laravel::storage;

let bytes = storage::size("reports/monthly.csv").await?;
let modified = storage::last_modified("reports/monthly.csv").await?;
let mime_type = storage::mime_type("reports/monthly.csv").await?;

let metadata = storage::metadata("reports/monthly.csv").await?;

let size = metadata.size;
let content_type = metadata.content_type;
let last_modified = metadata.last_modified;
```

Тип MIME определяется по имени файла или берётся из бэкенда хранилища без анализа байтов файла. Поэтому не полагайтесь на `mime_type`, если от результата валидации зависит безопасность.

<a name="storing-files"></a>
## Сохранение файлов

Чтобы записать файл, используйте `storage::put`. Если по этому пути уже есть файл, функция перезапишет его. Она принимает строки и срезы байтов как с передачей владения, так и с заимствованием. В этом примере сохраняются строка в формате CSV и аватар, полученный через [HTTP-клиент](http-client.md):

```rust
use laravel::http::client;
use laravel::storage;

storage::put("reports/monthly.csv", "name,total\nTaylor,42\n").await?;

let avatar = client::get("https://example.com/avatars/taylor.png")
    .ensure_successful()
    .await?;

storage::put("avatars/1.png", avatar.bytes()).await?;
```

<a name="streaming-large-files"></a>
### Потоковая передача больших файлов

Функция `put` держит весь файл в памяти. Для больших файлов, таких как видео или выгрузки из базы данных, используйте `write_stream`, чтобы записывать данные по частям прямо в хранилище по мере поступления:

```rust
use laravel::http::client;
use laravel::storage;

let export = client::get("https://partner.example.com/exports/orders.csv")
    .stream()
    .await?;

storage::disk("s3")?
    .write_stream("exports/orders.csv", export.chunks())
    .await?;
```

Чтобы читать файл из хранилища по частям, вызовите `read_stream`. Поле `stream` результата выдаёт байты файла, которые можно напрямую передать в `write_stream` на другом диске.

<a name="copying-and-moving-files"></a>
### Копирование и перемещение файлов

Чтобы скопировать или переместить файл в пределах одного диска, используйте `copy` и `move_to`. Для переноса между дисками используйте `copy_to_disk` и `move_to_disk` (методы `copy_to_disk_as` и `move_to_disk_as` сохраняют файл на целевом диске по другому пути):

```rust
use laravel::storage;

storage::copy("reports/annual.pdf", "archive/annual.pdf").await?;

let local = storage::disk("local")?;
let s3 = storage::disk("s3")?;

local.copy_to_disk(&s3, "reports/annual.pdf").await?;

local.move_to_disk_as(&s3, "reports/annual.pdf", "archive/annual.pdf").await?;
```

При перемещении между дисками Laravel сначала копирует файл и удаляет оригинал только после успешного копирования.

<a name="file-uploads"></a>
### Загрузка файлов

Загруженные пользователем файлы (аватары, документы и т. д.) доступны в полях типа `UploadedFile` в [форме, прошедшей валидацию](validation.md#files). Вызовите `.store(directory)`, чтобы сохранить файл под случайно сгенерированным именем. Расширение определяется по содержимому файла. Метод `store` возвращает путь к сохранённому файлу. Этот путь можно сохранить в базе данных:

```rust
use laravel::http::UploadedFile;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct UpdateAvatar {
    #[validate(required, image, max_kilobytes(2048))]
    avatar: UploadedFile,
}

pub async fn update(Valid(form): Valid<UpdateAvatar>) -> laravel::Result<Redirect> {
    let path = form.avatar.store("avatars").disk("public").await?;

    // Save the path on the user...

    Ok(Redirect::back())
}
```

Если пропустить вызов `.disk(..)`, файл будет записан на диск по умолчанию. Чтобы задать имя файла самостоятельно, используйте `store_as`. В этом примере обработчик берёт ID пользователя за основу имени файла аватара:

```rust
use laravel::prelude::*;

use crate::models::User;

pub async fn update(
    user: Authenticated<User>,
    Valid(form): Valid<UpdateAvatar>,
) -> laravel::Result<Redirect> {
    let extension = form.avatar.extension().unwrap_or("png");

    form.avatar
        .store_as("avatars", format!("{}.{extension}", user.id))
        .disk("public")
        .await?;

    Ok(Redirect::back())
}
```

Метод `extension()` определяет расширение по содержимому файла. Имя файла, которое передал клиент, при этом не учитывается. Поэтому, если файл прошёл валидацию по правилу `image`, метод гарантированно вернёт корректное расширение изображения, например `png` или `jpg`.

Никогда не передавайте `client_name` в `store_as`: пользователи могут задать это значение сами и перезаписать чужой файл. Подробнее о том, как получать сведения о загруженных файлах, читайте в разделе [«Загрузка файлов»](requests.md#files) руководства по запросам.

<a name="deleting-files"></a>
## Удаление файлов

Чтобы удалить файл, используйте `storage::delete`. Если указанный путь не существует, операция завершится без ошибки:

```rust
use laravel::storage;

storage::delete("avatars/1.png").await?;
```

Чтобы удалить несколько файлов сразу, передайте их пути в `delete_many`. На дисках S3 и Laravel Cloud каждый запрос удаляет до 1 000 файлов:

```rust
storage::delete_many([
    "reports/january.csv", 
    "reports/february.csv"
]).await?;
```

Если часть файлов удалить не удаётся, Laravel всё равно удаляет остальные и возвращает ошибку `storage::DeleteFailed`. В ней для каждого оставшегося файла указаны путь и причина ошибки:

```rust
use laravel::storage::{self, DeleteFailed};

if let Err(error) = storage::delete_many(&paths).await {
    let Some(failed) = error.downcast_ref::<DeleteFailed>() else {
        return Err(error);
    };

    for (path, reason) in failed.failures() {
        tracing::warn!("{path} is still on the disk: {reason:#}");
    }
}
```

<a name="directories"></a>
## Каталоги

Метод `files` перечисляет файлы в каталоге, а `all_files` включает в список и файлы во вложенных подкаталогах. Аналогично `directories` перечисляет ближайшие подкаталоги, а `all_directories` включает и вложенные. Каждый из этих методов возвращает поток путей, которые можно собрать с помощью `try_collect`:

```rust
use laravel::storage;
use laravel::stream::TryStreamExt;

let reports: Vec<String> = storage::files("reports")?.try_collect().await?;
```

Метод `make_directory` создаёт каталог и все недостающие родительские каталоги. Если каталог уже существует, операция завершится без ошибки. Чтобы удалить каталог со всем его содержимым, используйте `delete_directory`:

```rust
storage::make_directory("reports/2026").await?;

storage::delete_directory("reports/2025").await?;
```

<a name="custom-drivers"></a>
## Пользовательские драйверы

Чтобы хранить файлы в бэкенде без встроенного драйвера, например в Google Cloud Storage, Azure Blob Storage или на сервере SFTP, реализуйте trait `laravel::storage::Driver`. Laravel сам валидирует пути, ограничивает объём чтения, отдаёт файлы на скачивание и управляет работой [дисков с резервным чтением](#read-through-disks). Вам достаточно реализовать в драйвере шесть основных операций:

```rust
use laravel::storage::{
    ByteStream, Driver, EntryKind, EntryStream, Metadata, NotFound, ReadFile,
};

pub struct GcsDriver {
    pub bucket: String,
}

impl Driver for GcsDriver {
    async fn read(&self, path: &str) -> laravel::Result<ReadFile> {
        // Open the object for streaming, or return `Err(NotFound::new(path).into())`...
        todo!()
    }

    async fn write(&self, path: &str, contents: ByteStream) -> laravel::Result<()> {
        // Stream `contents` to `path`, replacing any existing object...
        todo!()
    }

    async fn metadata(&self, path: &str) -> laravel::Result<Metadata> {
        // Return `Metadata::new(size)` with optional `content_type` and `last_modified`...
        todo!()
    }

    async fn delete(&self, path: &str) -> laravel::Result<()> {
        // Delete `path`, succeeding when the file is already missing...
        todo!()
    }

    async fn list(
        &self,
        directory: &str,
        kind: EntryKind,
        recursive: bool,
    ) -> laravel::Result<EntryStream> {
        // Yield paths relative to the disk root, or an empty stream when missing...
        todo!()
    }

    async fn delete_directory(&self, path: &str) -> laravel::Result<()> {
        // Delete `path` and every file inside it, succeeding when missing...
        todo!()
    }
}
```

Чтобы создать возвращаемые значения и ошибки драйвера, используйте `Metadata::new(size)`, `ReadFile::new(metadata, stream)`, `NotFound::new(path)` и `DeleteFailed::new(failures)`. Laravel реэкспортирует `laravel::stream` (`empty`, `once`, `iter`, `try_stream` и `TryStreamExt`), `laravel::storage::Bytes` и `laravel::http::{HeaderMap, Method}`, поэтому пакету с драйвером не нужны прямые зависимости от `futures-util`, `bytes` или `http`.

Для необязательных операций в `Driver` есть реализации по умолчанию. Переопределяйте только те операции, которые ваш бэкенд поддерживает напрямую. Переопределите `copy`, `rename`, `delete_many`, `read_range`, `make_directory` или `directory_exists`, если сервис предоставляет собственные операции, которые можно использовать вместо потоковых или последовательных реализаций Laravel. Переопределите `url`, `temporary_url` и `temporary_upload_url`, чтобы генерировать публичные и подписанные URL. Переопределите `location`, чтобы задать для каждого объекта канонический идентификатор (например, `gs://bucket/path`), который не даст удалить файл при перемещении между двумя конфигурациями дисков, указывающими на один и тот же бакет:

```rust
use std::time::SystemTime;

use laravel::storage::{SignedRequest, TemporaryUrlOptions};

async fn url(&self, path: &str) -> laravel::Result<Option<String>> {
    Ok(Some(format!("https://storage.googleapis.com/{}/{path}", self.bucket)))
}

async fn temporary_url(
    &self,
    path: &str,
    expires: SystemTime,
    options: TemporaryUrlOptions<'_>,
) -> laravel::Result<Option<String>> {
    // Sign a download URL that expires at `expires`...
    todo!()
}

async fn temporary_upload_url(
    &self,
    path: &str,
    expires: SystemTime,
    content_type: Option<&str>,
) -> laravel::Result<Option<SignedRequest>> {
    // Return `SignedRequest::new(url, method, headers)` for a direct upload...
    todo!()
}

fn location(&self, path: &str) -> Option<String> {
    Some(format!("gs://{}/{path}", self.bucket))
}
```

Зарегистрируйте драйвер под выбранным именем в `src/app.rs`. Laravel вызовет фабрику только при первой операции с диском и передаст ей [контейнер](container.md) и конфигурацию диска:

```rust
use laravel::Application;

#[derive(Debug)]
pub struct GcsSettings {
    pub bucket: String,
}

Application::configure()
    .with_services(|app| {
        app.storage().extend("gcs", async |_app, definition| {
            let settings = definition.settings::<GcsSettings>()?;

            Ok(GcsDriver {
                bucket: settings.bucket.clone(),
            })
        });
    });
```

Пакет может зарегистрировать свой драйвер в [service provider](packages.md#service-providers), в методе `register`. Затем определите диск в `src/config/filesystems.rs`, указав имя драйвера через `DiskConfig::custom`. Если один драйвер используют несколько дисков, задайте настройки для каждого диска отдельно:

```rust
// src/config/filesystems.rs
use laravel::config::filesystems::{DiskConfig, Filesystems};
use laravel::config::{self, Env};

use crate::storage::GcsSettings;

#[config::section]
fn filesystems(env: &Env) -> Filesystems {
    let mut filesystems = Filesystems::from_env(env);

    filesystems.add_disk(
        "gcs",
        DiskConfig::custom("gcs").settings(GcsSettings {
            bucket: env.get::<String>("GCS_BUCKET").unwrap_or_default(),
        }),
    );

    filesystems
}
```

Укажите диск в `.env`, чтобы использовать его по умолчанию, или обращайтесь к нему по имени через `storage::disk("gcs")?`:

```ini
FILESYSTEM_DISK=gcs
```

После регистрации драйвера можно также создавать безымянные диски по запросу с помощью `storage::build(DiskConfig::custom("gcs").settings(..))`.

<a name="testing"></a>
## Тестирование

В начале теста вызовите `storage::fake`, чтобы на время теста заменить любой диск (включая `s3`) изолированным пустым временным каталогом:

```rust
use laravel::http::client::Attachment;
use laravel::model::create;
use laravel::storage;
use laravel::testing::prelude::*;

use app::models::User;

#[laravel::test]
async fn users_can_upload_an_avatar(app: Application) -> laravel::Result<()> {
    let disk = storage::fake("public")?;

    let user = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    app.post("/avatar")
        .acting_as(&user)
        .attach("avatar", Attachment::from_path("tests/fixtures/avatar.png"))
        .await
        .assert_redirect();

    disk.assert_exists(&format!("avatars/{}.png", user.id)).await;

    Ok(())
}
```

Возвращённый fake также предоставляет методы `assert_missing` и `assert_contents`, которые позволяют убедиться, что файла нет или что его содержимое побайтово совпадает с ожидаемым. Для каждого теста fake изолирован в отдельном экземпляре приложения, поэтому одновременные тесты никогда не используют одни и те же файлы. Подробнее о том, как составлять тестовые запросы, читайте в [руководстве по тестированию](testing.md#making-requests).
