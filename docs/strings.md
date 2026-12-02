# Строки

- [Введение](#introduction)
- [Доступные методы](#available-methods)
    - [Регистр](#case)
    - [Множественное число](#plurals)
    - [Подстроки](#substrings)
    - [Замена](#replacing)
    - [Обрезка и перенос строк](#shortening-and-wrapping)
    - [Дополнение, маскирование и очистка](#padding-masking-and-cleaning)
    - [Сопоставление с шаблоном](#matching)
- [Случайные строки и идентификаторы](#random-strings-and-identifiers)

<a name="introduction"></a>
## Введение

В Laravel разные helper для работы со строками собраны в trait расширения `Str`. Его методы можно вызывать прямо на любом значении типа `&str` или `String`, например чтобы получить slug для URL, оформить подпись поля или сократить текст для предпросмотра. [Прелюдия](prelude.md) импортирует `Str`, поэтому эти методы доступны во всём приложении:

```rust
use laravel::prelude::*;

let slug = "My First Post".slug();                                       // my-first-post
let label = "first_name".headline();                                     // First Name
let table = "BlogPost".snake().plural();                                 // blog_posts
let preview = "Thanks for the detailed write-up on queues".limit(20);    // Thanks for the detai...
```

Если файл не импортирует прелюдию, подключите trait через объявление `use laravel::str::Str`.

Длину, позиции и ширину эти методы считают в символах Unicode, а не в байтах. Поэтому `"这是一段中文".take(2)` возвращает `"这是"`. Методы, которые берут часть исходной строки (например, `after` и `take`), возвращают заимствованный срез `&str`. Методы, которые преобразуют текст, возвращают новый `String`.

<a name="available-methods"></a>
## Доступные методы

В таблицах ниже методы из trait `Str` сгруппированы по назначению.

<a name="case"></a>
### Регистр

Эти методы позволяют преобразовывать идентификаторы и заголовки из одного стиля именования в другой:

| Метод | Результат |
| --- | --- |
| `"LaravelRustFramework".snake()` | `laravel_rust_framework` |
| `"LaravelRustFramework".kebab()` | `laravel-rust-framework` |
| `"laravel_rust_framework".studly()` | `LaravelRustFramework` |
| `"laravel_rust_framework".camel()` | `laravelRustFramework` |
| `"a nice title uses the correct case".title()` | `A Nice Title Uses The Correct Case` |
| `"EmailNotificationSent".headline()` | `Email Notification Sent` |
| `"taylor otwell".upper_first()` | `Taylor otwell` |
| `"Taylor".lower_first()` | `taylor` |
| `"laravelRust".split_upper()` | `["laravel", "Rust"]` |
| `"Hello World!".slug()` | `hello-world` |
| `"Hello World!".slug_with("_")` | `hello_world` |
| `"Ünïcödé".ascii()` | `Unicode` |

В slug сохраняются буквы с диакритическими знаками, поэтому `"Café".slug()` возвращает `café`. Чтобы убрать и диакритические знаки, сначала вызовите `ascii`.

<a name="plurals"></a>
### Множественное число

| Метод | Результат |
| --- | --- |
| `"photo".plural()` | `photos` |
| `"category".plural()` | `categories` |
| `"child".plural()` | `children` |
| `"BlogPost".plural()` | `BlogPosts` |
| `"blog_posts".singular()` | `blog_post` |
| `"people".singular()` | `person` |

`plural` и `singular` работают по правилам английского языка. В составном имени вроде `BlogPost` они меняют только последнее слово и сохраняют его регистр.

<a name="substrings"></a>
### Подстроки

Эти методы позволяют взять часть строки по искомой подстроке или заданному числу символов, а также убрать префикс или суффикс:

| Метод | Результат |
| --- | --- |
| `"app/Http/Kernel".after("/")` | `Http/Kernel` |
| `"app/Http/Kernel".after_last("/")` | `Kernel` |
| `"app/Http/Kernel".before("/")` | `app` |
| `"app/Http/Kernel".before_last("/")` | `app/Http` |
| `"[a] and [b]".between("[", "]")` | `a] and [b` |
| `"[a] and [b]".between_first("[", "]")` | `a` |
| `"https://laravel.com".chop_start("https://")` | `laravel.com` |
| `"Photograph.rs".chop_end(".rs")` | `Photograph` |
| `"Build something amazing!".take(5)` | `Build` |

Если искомой подстроки нет, эти методы возвращают строку целиком.

<a name="replacing"></a>
### Замена

| Метод | Результат |
| --- | --- |
| `"this/string".start("/")` | `/this/string` |
| `"this/string".finish("/")` | `this/string/` |
| `"the fox the dog".replace_last("the", "a")` | `the fox a dog` |
| `"Hello World".replace_start("Hello", "Laravel")` | `Laravel World` |
| `"Hello World".replace_end("World", "Laravel")` | `Hello Laravel` |
| `"Tacos are great!".swap(&[("Tacos", "Burritos"), ("great", "fantastic")])` | `Burritos are fantastic!` |

`start` и `finish` добавляют префикс или суффикс, только если его ещё нет. Поэтому `"/this/string".start("/")` по-прежнему возвращает `/this/string`. `replace_start` и `replace_end` меняют текст, только если строка начинается или заканчивается искомой подстрокой соответственно.

Чтобы заменить все вхождения, используйте `replace` из стандартной библиотеки. Чтобы заменить только первое вхождение, используйте `replacen(search, replace, 1)`.

<a name="shortening-and-wrapping"></a>
### Обрезка и перенос строк

Когда в списке нужно показать длинный пост или комментарий, выведите короткий фрагмент, который поместится. `limit` обрезает строку до заданного числа символов, а `words` — до заданного числа слов:

| Метод | Результат |
| --- | --- |
| `"The quick brown fox".limit(9)` | `The quick...` |
| `"The quick brown fox".limit_with(9, " →")` | `The quick →` |
| `"Perfectly balanced, as all things should be.".words(3)` | `Perfectly balanced, as...` |
| `"Perfectly balanced, as all things should be.".words_with(3, " >>>")` | `Perfectly balanced, as >>>` |
| `"This is my name".excerpt("my", 3)` | `Some("...is my na...")` |
| `"The quick brown fox".word_wrap(10)` | `The quick\nbrown fox` |
| `"Hello   world".word_count()` | `2` |

`limit` и `words` добавляют окончание, только если обрезают строку. В лимит окончание не входит. `excerpt` возвращает искомую фразу и до `radius` символов с каждой стороны. Если фразы нет, метод возвращает `None`.

<a name="padding-masking-and-cleaning"></a>
### Дополнение, маскирование и очистка

| Метод | Результат |
| --- | --- |
| `"42".pad_start(5, '0')` | `00042` |
| `"James".pad_end(10, '-')` | `James-----` |
| `"James".pad_both(10, '_')` | `__James___` |
| `"taylor@example.com".mask('*', 3..)` | `tay***************` |
| `"4242424242424242".mask('*', ..12)` | `************4242` |
| `"  laravel    framework  ".squish()` | `laravel framework` |
| `"/docs//strings///methods".deduplicate('/')` | `/docs/strings/methods` |
| `"(555) 123-4567".digits()` | `5551234567` |

`mask` принимает диапазон позиций символов, отсчитываемых от начала строки. Чтобы показать только последние четыре цифры 16-значного номера карты, замаскируйте диапазон `..12`. Если строка уже имеет заданную ширину, методы дополнения возвращают её без изменений.

<a name="matching"></a>
### Сопоставление с шаблоном

`resembles` проверяет, соответствует ли строка шаблону. Знак `*` в шаблоне обозначает любую последовательность символов, в том числе пустую. При проверке учитывается регистр, а шаблон должен охватывать всю строку. Так удобно проверять путь по списку шаблонов:

```rust
"posts/1/edit".resembles("posts/*");   // true
"posts/1/edit".resembles("*/edit");    // true
"posts".resembles("posts/*");          // false
```

Если нужно проверить наличие подстроки, префикса или суффикса, используйте `contains`, `starts_with` и `ends_with` из стандартной библиотеки. Для более сложных шаблонов используйте crate [`regex`](https://docs.rs/regex).

<a name="random-strings-and-identifiers"></a>
## Случайные строки и идентификаторы

Чтобы сгенерировать ссылки для приглашений, token для API или уникальные идентификаторы, используйте функции из `laravel::str`. Они используют криптографически стойкий генератор случайных чисел операционной системы:

```rust
use laravel::str::{self, Ulid, Uuid};

let token: String = str::random(40);         // 40 letters and digits
let password: String = str::password(16);    // letters, digits, and symbols
let id: Uuid = str::uuid();                  // a version 4 UUID
let ordered: Uuid = str::uuid7();            // a version 7 UUID, which sorts by time
let ulid: Ulid = str::ulid();                // a ULID, such as 01K7XRWX0E4CMFRGZ8F5T0XFJN
```

`uuid7` и `ulid` записывают метку времени создания в начало идентификатора. Такие значения сортируются по времени создания, а новые значения добавляются в конец индексов базы данных на основе B-дерева. Поэтому они подходят для первичных ключей лучше, чем случайные значения `uuid`.

`random` и `password` возвращают `String`, а `uuid`, `uuid7` и `ulid` возвращают значения типов `Uuid` и `Ulid` (если нужно строковое представление, вызовите `.to_string()`). Типы `Uuid` и `Ulid` можно использовать напрямую в моделях, запросах к базе данных и параметрах маршрутов. Если тип [первичного ключа](models.md#primary-keys) — `Uuid` или `Ulid`, модель генерирует идентификатор автоматически при создании. Поэтому вызывайте `uuid7` или `ulid` напрямую только для идентификаторов, которые не будут ключами моделей.
