# Хеширование

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Настройки bcrypt](#bcrypt-options)
    - [Настройки Argon2](#argon2-options)
- [Основы использования](#basic-usage)
    - [Хеширование паролей](#hashing-passwords)
    - [Хранение хешей](#storing-hashes)
    - [Проверка соответствия пароля хешу](#verifying-that-a-password-matches-a-hash)
    - [Как узнать, нужно ли хешировать пароль заново](#determining-if-a-password-needs-to-be-rehashed)

<a name="introduction"></a>
## Введение

Модуль `laravel::hash` хеширует пароли пользователей с помощью bcrypt, Argon2i или Argon2id. Эти алгоритмы хорошо подходят для паролей: время вычисления каждого хеша можно настроить и увеличивать по мере того, как оборудование становится быстрее. При хешировании паролей медленное вычисление идёт на пользу. Чем дольше проверяется каждый вариант, тем больше времени злоумышленнику понадобится, чтобы подобрать пароль по украденному хешу.

В большинстве приложений вызывать этот модуль напрямую не нужно. При [аутентификации](authentication.md) Laravel автоматически проверяет и обновляет хеши паролей, а [`create!` и `update!`](models.md#creating-models) хешируют пароли, переданные в открытом виде для записи в столбцы типа `PasswordHash`. Вызывайте `hash::make` напрямую, когда нужно получить хеш без записи модели.

<a name="configuration"></a>
## Конфигурация

По умолчанию Laravel хеширует пароли с помощью драйвера `bcrypt`. Он подходит для большинства приложений. Чтобы перейти на Argon2id или Argon2i, укажите нужный драйвер в переменной окружения `HASH_DRIVER`. Она принимает значения `bcrypt`, `argon2id` и `argon`:

```ini
HASH_DRIVER=argon2id
```

В тестах с [`for_testing`](testing.md#configuring-your-tests) параметры сложности bcrypt и Argon2 автоматически снижаются, чтобы хеширование паролей оставалось быстрым.

<a name="bcrypt-options"></a>
### Настройки bcrypt

При использовании драйвера `bcrypt` Laravel хеширует пароли с параметром сложности `12`. Чтобы изменить этот параметр, задайте `BCRYPT_ROUNDS` в диапазоне от `4` до `31`. При увеличении значения на единицу время хеширования удваивается:

```ini
BCRYPT_ROUNDS=12
```

<a name="argon2-options"></a>
### Настройки Argon2

При использовании драйвера `argon2id` или `argon` через переменные окружения можно задать объём памяти (в кибибайтах), число итераций и число потоков:

```ini
HASH_DRIVER=argon2id
ARGON_MEMORY=65536
ARGON_TIME=4
ARGON_THREADS=1
```

> [!NOTE]
> Для каждого одновременно вычисляемого хеша Argon2 на время работы выделяется `ARGON_MEMORY` кибибайт памяти. При значении по умолчанию `65536` (64 МиБ) для 16 одновременных входов потребуется около 1 ГиБ памяти. Уменьшите `ARGON_MEMORY`, если на сервере действует жёсткий лимит памяти.

<a name="basic-usage"></a>
## Основы использования

<a name="hashing-passwords"></a>
### Хеширование паролей

Чтобы хешировать пароль, вызовите `make`. Функция хеширует пароль с выбранным драйвером и заданными параметрами сложности и возвращает [`PasswordHash`](#storing-hashes) для записи в таблицу пользователей. В этом примере обработчик регистрации хеширует пароль из формы и создаёт пользователя:

```rust
use laravel::hash::{self, Password};
use laravel::model::create;
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
pub struct SignUp {
    #[validate(required, max_length(255))]
    name: String,
    #[transform(lowercase)]
    #[validate(required, email)]
    email: String,
    #[validate(required, password, confirmed)]
    password: Password,
}

pub async fn sign_up(Valid(form): Valid<SignUp>) -> laravel::Result<Redirect> {
    let password = hash::make(&form.password).await?;

    create!(User { name: &form.name, email: &form.email, password }).await?;

    Ok(Redirect::to("/login"))
}
```

Макросы `create!` и `update!` автоматически хешируют пароли в открытом виде при записи в столбец типа `PasswordHash`, поэтому в этом обработчике можно опустить вызов `hash::make` и сразу передать `password: &form.password`. Вызывайте `hash::make` самостоятельно, когда хеш нужен вне операции с моделью.

<a name="password-fields"></a>
#### Поля для паролей

Поля для паролей в формах объявляйте с типом `Password` вместо `String`. При отладочном выводе значение отображается как `Password([redacted])`, поэтому пароль в открытом виде не попадёт в log.

При использовании драйвера `bcrypt` тип `Password` также проверяет, укладывается ли пароль в ограничение bcrypt по длине. Bcrypt использует только первые 72 байта пароля, поэтому `make` отклоняет более длинные пароли с ошибкой `422`. А в поле типа `Password` такой пароль не проходит валидацию. К полю привязывается сообщение об ошибке, которое можно показать пользователю. Драйверы `argon` и `argon2id` принимают пароли любой длины.

<a name="storing-hashes"></a>
### Хранение хешей

Храните хеш в поле типа `PasswordHash`. В [запросах к базе данных](database.md) хеш передаётся как текстовый параметр и считывается как текст. При отладочном выводе он отображается как `PasswordHash([redacted])`:

```rust
use laravel::hash::PasswordHash;
use laravel::model::model;

#[model]
pub struct User {
    pub id: i64,
    pub name: String,
    pub email: String,
    #[serde(skip)]
    pub password: PasswordHash,
}
```

Тип `PasswordHash` не реализует trait `Serialize`, поэтому хеш не может случайно попасть в JSON-ответ. Структура с derive `Serialize` скомпилируется, только если пометить это поле атрибутом `#[serde(skip)]`.

<a name="verifying-that-a-password-matches-a-hash"></a>
### Проверка соответствия пароля хешу

Функция `hash::check` проверяет, соответствует ли переданный пароль в открытом виде сохранённому хешу. Она проверяет хеши bcrypt, Argon2i и Argon2id независимо от текущего значения `HASH_DRIVER` и возвращает `false`, если пароль не соответствует хешу или хеш имеет неверный формат:

```rust
use laravel::hash;

if hash::check(&form.password, &user.password).await {
    // The passwords match...
}
```

Для входа пользователя используйте вместо этого [`Auth::attempt`](authentication.md#attempting-a-login). Пароль проверяется автоматически. Неудачная попытка входа занимает одинаковое время независимо от того, существует ли учётная запись.

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### Как узнать, нужно ли хешировать пароль заново

Функция `needs_rehash` возвращает `true`, если драйвер или параметры сложности сохранённого хеша отличаются от указанных в текущей конфигурации. Хешируйте пароль заново сразу после успешной проверки через `check`, пока пароль ещё доступен в открытом виде:

```rust
use laravel::hash;

if hash::check(&form.password, &user.password).await {
    if hash::needs_rehash(&user.password) {
        let password = hash::make(&form.password).await?;
        // Store the new hash...
    }

    // Log the user in...
}
```

`Auth::attempt` делает это автоматически, поэтому после изменения `HASH_DRIVER` или увеличения значений параметров сложности хеш пароля каждого пользователя обновится при его следующем входе. При обновлении хеша также завершаются сессии пользователя на [других устройствах](authentication.md#changing-a-password), поэтому после изменения настроек хеширования это произойдёт один раз для каждого пользователя.
