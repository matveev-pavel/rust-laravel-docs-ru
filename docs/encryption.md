# Шифрование

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Ротация ключа шифрования](#gracefully-rotating-encryption-keys)
- [Работа с шифратором](#using-the-encrypter)
    - [Шифрование значения](#encrypting-a-value)
    - [Расшифровка значения](#decrypting-a-value)
    - [Шифрование значений других типов](#encrypting-other-types)
- [Шифрование столбцов модели](#encrypting-model-columns)
    - [Списки и структуры](#encrypted-lists-and-structs)
    - [Запросы к зашифрованным столбцам](#querying-encrypted-columns)
    - [Повторное шифрование столбцов новым ключом](#re-encrypting-columns)

<a name="introduction"></a>
## Введение

Иногда нужно сохранить секрет, чтобы прочитать его позже. Например, это может быть token пользователя для API другого сервиса. [Хеш](hashing.md) здесь не подойдёт: из него нельзя восстановить исходное значение. Модуль `laravel::crypt` шифрует значения с помощью AES-256 и подписывает каждое из них кодом аутентификации сообщения (MAC). Если кто-то изменит зашифрованное значение, расшифровать его не удастся.

Laravel также использует шифратор для [cookie](cookies.md), в том числе для cookie сессии. Поэтому приложение зависит от шифратора, даже если вы сами ни разу не вызываете функции модуля.

<a name="configuration"></a>
## Конфигурация

Шифратор берёт ключ из переменной `APP_KEY` в файле `.env`. Laravel CLI задаёт её при [создании приложения](installation.md#creating-your-application). Если файла `.env` ещё нет, например после клонирования приложения на другой компьютер, выполните команду `key:generate`. Она создаст `.env` на основе `.env.example` и запишет в него криптографически стойкий случайный ключ:

```shell
laravel key:generate
```

Храните ключ в секрете. Любой, у кого есть ключ, сможет прочитать зашифрованные значения, подделать cookie и создать [подписанные URL](urls.md#signed-urls), которым доверяет ваше приложение.

По умолчанию Laravel шифрует данные с помощью `AES-256-CBC`. В переменной `APP_CIPHER` можно выбрать `AES-128-CBC`, `AES-128-GCM` или `AES-256-GCM`. Выберите алгоритм шифрования до генерации `APP_KEY`, поскольку варианты AES-128 требуют более короткого ключа. Если позже сменить алгоритм, уже записанный шифротекст нельзя будет расшифровать, даже если указать старые ключи в `APP_PREVIOUS_KEYS`.

<a name="gracefully-rotating-encryption-keys"></a>
### Ротация ключа шифрования

Если сменить ключ приложения, расшифровать ранее зашифрованные cookie, в том числе cookie сессии, не удастся. Всем пользователям придётся войти в систему заново. Другие значения, зашифрованные старым ключом, тоже не удастся расшифровать.

Чтобы этого избежать, перечислите старые ключи в `APP_PREVIOUS_KEYS` через запятую, сохранив их в том виде, в каком они были заданы в `APP_KEY`:

```ini
APP_KEY="base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY="
APP_PREVIOUS_KEYS="base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w="
```

Laravel всегда шифрует текущим ключом. При расшифровке он сначала пробует текущий ключ, а затем по очереди проверяет предыдущие. Благодаря этому пользователи остаются в системе, а уже отправленные подписанные URL и ссылки для сброса пароля продолжают работать.

Для ротации скопируйте текущее значение `APP_KEY` в `APP_PREVIOUS_KEYS` и сгенерируйте новый ключ. Команда `key:generate` отказывается заменять уже заданный ключ, поэтому передайте опцию `--force`:

```shell
laravel key:generate --force
```

Значения в базе данных остаются зашифрованными старым ключом до перезаписи. Храните старые ключи в `APP_PREVIOUS_KEYS`, пока не завершите миграцию этих строк. Подробнее см. раздел [«Повторное шифрование столбцов новым ключом»](#re-encrypting-columns).

<a name="using-the-encrypter"></a>
## Работа с шифратором

В модуле `laravel::crypt` есть функции, которые напрямую шифруют и расшифровывают строки и сериализуемые значения. Как поручить Laravel автоматически шифровать и расшифровывать значения поля модели, описано в разделе [«Шифрование столбцов модели»](#encrypting-model-columns).

<a name="encrypting-a-value"></a>
### Шифрование значения

Чтобы зашифровать строку, вызовите `encrypt_string`. Допустим, в таблице `users` есть столбец `github_token`, который допускает NULL. Ему соответствует поле модели, в котором token хранится как `String`. На странице настроек пользователь может вставить token GitHub. Этот обработчик шифрует token перед сохранением:

```rust
use laravel::crypt;
use laravel::model::update;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct GitHubToken {
    #[validate(required)]
    token: String,
}

pub async fn store(
    Authenticated(mut user): Authenticated<User>,
    Valid(form): Valid<GitHubToken>,
) -> laravel::Result<Redirect> {
    let github_token = crypt::encrypt_string(&form.token)?;

    update!(user { github_token: Some(github_token) }).await?;

    Ok(Redirect::to("/settings"))
}
```

<a name="decrypting-a-value"></a>
### Расшифровка значения

Чтобы расшифровать значение, вызовите `decrypt_string`. Функция возвращает ошибку, если значение не удаётся расшифровать, например если кто-то его изменил или ключ, которым его зашифровали, больше недоступен. Этот обработчик расшифровывает сохранённый предыдущим обработчиком token, чтобы синхронизировать репозитории пользователя:

```rust
use laravel::crypt;
use laravel::prelude::*;

pub async fn sync(user: Authenticated<User>) -> laravel::Result<Redirect> {
    let Some(encrypted) = &user.github_token else {
        return Ok(Redirect::to("/settings"));
    };

    let Ok(token) = crypt::decrypt_string(encrypted) else {
        return Ok(
            Redirect::to("/settings")
                .with("status", "Please connect your GitHub account again."),
        );
    };

    // Call GitHub with the token...

    Ok(Redirect::to("/repositories"))
}
```

Если обрабатывать ошибку на месте не нужно, пробросьте её через `crypt::decrypt_string(encrypted)?`. Тогда в ответ на запрос вернётся ошибка сервера.

<a name="encrypting-other-types"></a>
### Шифрование значений других типов

Чтобы зашифровать значение другого типа, например структуру, вызовите `encrypt`. Функция сериализует в JSON и шифрует любое значение, тип которого реализует `Serialize`, а `decrypt` восстанавливает значение исходного типа. В этом примере callback для [входа через сторонний сервис](social-login.md) сохраняет token, выданные GitHub, в столбец `github_token`, который допускает NULL:

```rust
use laravel::auth::social::{self, Provider};
use laravel::crypt;
use laravel::model::update;
use laravel::prelude::*;

pub async fn github_callback(
    Authenticated(mut user): Authenticated<User>,
) -> laravel::Result<Redirect> {
    let token = social::user(Provider::GITHUB).await?.token;

    let github_token = crypt::encrypt(token)?;

    update!(user { github_token: Some(github_token) }).await?;

    Ok(Redirect::to("/repositories"))
}
```

При чтении значения из столбца укажите тип, который должна вернуть функция `decrypt`:

```rust
if let Some(encrypted) = &user.github_token {
    let token: social::Token = crypt::decrypt(encrypted)?;

    // Call GitHub with token.access...
}
```

<a name="encrypting-model-columns"></a>
## Шифрование столбцов модели

Если в модели нужно хранить конфиденциальное значение, например token для API стороннего сервиса, который пользователь ввёл на странице настроек, объявите поле с типом `Encrypted<String>`. Laravel автоматически шифрует значение при создании и обновлении записи и расшифровывает его при загрузке модели. Код приложения работает с незашифрованным значением, а в базе данных хранится только шифротекст.

Шифротекст длиннее исходного значения, а его длина может меняться. Поэтому в миграции задайте для столбца тип `text`, например `table.text("github_token").nullable()`. Затем объявите поле в модели:

```rust
// src/models/user.rs
use laravel::crypt::Encrypted;
use laravel::model::model;

#[model]
pub struct User {
    pub id: i64,
    pub name: String,
    #[serde(skip)]
    pub github_token: Option<Encrypted<String>>,
}
```

Как и [хеш пароля](hashing.md), зашифрованные значения по умолчанию не попадают в сериализованные ответы. В выводе `Debug` тип `Encrypted<T>` показывает только `Encrypted([redacted])`, скрывая само значение. Этот тип не реализует `Serialize`, поэтому модель не скомпилируется, если поле не помечено атрибутом `#[serde(skip)]`. Если в ответе нужно вернуть незашифрованное значение, передайте его явно.

При создании или обновлении записи передавайте незашифрованное значение. Например, этот обработчик сохраняет отправленный через форму настроек token для API:

```rust
use laravel::model::update;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct GitHubToken {
    #[validate(required)]
    token: String,
}

pub async fn store(
    Authenticated(mut user): Authenticated<User>,
    Valid(form): Valid<GitHubToken>,
) -> laravel::Result<Redirect> {
    update!(user { github_token: &form.token }).await?;

    Ok(Redirect::to("/settings"))
}
```

Загруженная модель содержит расшифрованное значение. `Encrypted<String>` разыменовывается до `String` (и `&str`) и реализует `AsRef<str>`, поэтому его можно напрямую передать функциям, которые принимают `&str` или `impl AsRef<str>`:

```rust
use laravel::http::client;
use laravel::prelude::*;

pub async fn sync(user: Authenticated<User>) -> laravel::Result<Redirect> {
    let Some(token) = &user.github_token else {
        return Ok(Redirect::to("/settings"));
    };

    let response = client::get("https://api.github.com/user/repos")
        .token(token)
        .await?;

    // ...

    Ok(Redirect::to("/repositories"))
}
```

При загрузке модели Laravel сначала пробует расшифровать значение текущим ключом, затем по очереди пробует ключи из `APP_PREVIOUS_KEYS`. Если ни один ключ не подошёл, например если нужного ключа больше нет, запрос к базе данных завершится ошибкой, в которой будет указано имя столбца.

<a name="encrypted-lists-and-structs"></a>
### Списки и структуры

Чтобы зашифровать список или словарь, объявите поле с типом `Encrypted<Vec<T>>`, `Encrypted<HashMap<K, V>>` или `Encrypted<serde_json::Value>`. Laravel зашифрует представление значения в JSON. В этом поле хранятся коды восстановления двухфакторной аутентификации пользователя:

```rust
use laravel::crypt::Encrypted;

#[serde(skip)]
pub recovery_codes: Option<Encrypted<Vec<String>>>,
```

При создании или обновлении записи передавайте незашифрованный список, как в `update!(user { recovery_codes: codes })`. После загрузки модели значение поля можно разыменовать до списка, поэтому `user.recovery_codes.as_ref().map(|codes| codes.len())` позволяет узнать число кодов.

Чтобы зашифровать собственную структуру, добавьте к ней derive [`db::Json`](database.md#json-collections-and-identifiers), как для столбца JSON. В этом примере проект хранит URL для webhook и секрет для подписи. Проект вызывает webhook после каждого deploy:

```rust
use laravel::crypt::Encrypted;
use laravel::db;
use laravel::model::{model, update};
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, Serialize, Deserialize, db::Json)]
pub struct DeployHook {
    pub url: String,
    pub secret: String,
}

#[model]
pub struct Project {
    pub id: i64,
    #[serde(skip)]
    pub deploy_hook: Option<Encrypted<DeployHook>>,
}

let hook = DeployHook { url, secret };

update!(project { deploy_hook: hook }).await?;
```

[Вход через сторонний сервис](social-login.md) использует тип `Token`. Его можно использовать и в `Encrypted<Token>` для хранения OAuth token. `Encrypted<String>` шифрует строку как есть, а значения других типов сначала сериализуются в JSON.

<a name="querying-encrypted-columns"></a>
### Запросы к зашифрованным столбцам

Если дважды зашифровать одно и то же значение, получатся разные шифротексты. Поэтому база данных не может фильтровать строки напрямую по зашифрованному значению. Из-за этого у типизированных столбцов вроде `User::github_token` нет методов сравнения значений (`User::github_token.eq(token)` не скомпилируется), но `is_null()` по-прежнему работает для столбцов типа `Option`. Если нужно найти запись по секрету, например по ключу API, храните его необратимый [хеш](hashing.md) в отдельном индексированном столбце и выполняйте поиск по этому столбцу.

<a name="re-encrypting-columns"></a>
### Повторное шифрование столбцов новым ключом

После [ротации ключа шифрования](#gracefully-rotating-encryption-keys) данные в существующих строках базы остаются зашифрованными старым ключом, пока вы их не перезапишете. Если при обновлении задать значение столбца, Laravel зашифрует его текущим ключом. Если оставить столбец без изменений, Laravel пропустит запись значения. Прежде чем удалить старый ключ из `APP_PREVIOUS_KEYS`, с помощью `uses_previous_key()` найдите строки, значения в которых ещё нужно зашифровать новым ключом:

```rust
use laravel::console::{Console, command};
use laravel::model::update;
use laravel::stream::TryStreamExt;

use crate::models::User;

/// Encrypt every user's GitHub token with the current key.
#[command("users:reencrypt-tokens")]
pub async fn reencrypt_tokens(console: &mut Console) -> laravel::Result<()> {
    let mut users = User::query().filter(!User::github_token.is_null()).lazy_by_id(100);

    while let Some(mut user) = users.try_next().await? {
        let Some(token) = user.github_token.clone() else {
            continue;
        };

        if token.uses_previous_key() {
            update!(user { github_token: token.into_inner() }).await?;
        }
    }

    console.success("Tokens re-encrypted.");

    Ok(())
}
```
