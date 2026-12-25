# Валидация

- [Введение](#introduction)
- [Быстрый старт](#validation-quickstart)
    - [Описание входных данных](#typed-input)
    - [Обработка запроса](#handling-the-request)
    - [Необязательные поля](#optional-fields)
    - [Поля, которые запрос может не передавать](#fields-a-request-may-leave-out)
    - [Поля с перечислениями и ID](#enum-and-id-fields)
    - [Преобразование входных полей](#transforming-input-fields)
    - [Остановка на первой ошибке поля](#bail)
    - [Ответы при ошибках валидации](#validation-responses)
- [Отображение ошибок и ранее введённых данных](#errors-and-old-input)
    - [Страницы с несколькими формами](#pages-with-several-forms)
- [Авторизация и правила на основе запроса](#request-hooks)
    - [Авторизация запроса](#authorizing-the-request)
    - [Добавление правил на основе запроса](#adding-rules-from-the-request)
- [Валидация на лету с Precognition](#precognition)
- [Валидация в обработчике](#validating-in-a-handler)
    - [Добавление ошибок после валидации](#adding-errors-after-validation)
- [Валидация вне запроса](#validating-outside-a-request)
- [Фильтры, игнорирующие недопустимые значения](#lenient-input)
- [Доступные правила](#rules)
    - [Текст и выбор значений](#text-and-choices)
    - [Числа](#numeric-bounds)
    - [Дата и время](#calendar-dates)
    - [Форматы](#formats)
    - [Наличие поля и подтверждение](#presence-and-acceptance)
    - [Записи в базе данных](#database-records)
    - [Пароли](#passwords)
    - [Текущий пароль](#current-password)
    - [Файлы](#files)
- [Условные правила](#conditional-rules)
- [Вложенные объекты](#nested-objects)
- [Валидация списков](#validating-lists)
    - [Наличие значений и отсутствие дубликатов](#contains-and-distinct)
- [Собственные сообщения и подписи полей](#custom-messages-and-labels)
- [Собственные правила](#custom-rules)
    - [Асинхронные проверки](#async-rules)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Валидация позволяет проверить входные данные, прежде чем приложение их использует. Например, в форме регистрации должен быть адрес электронной почты, а клиент API не должен иметь возможности заказать товар в количестве `-3`. В Laravel вы описываете ожидаемые входные данные структурой Rust и задаёте правила для её полей. Обработчик получает структуру, только когда данные проходят все проверки. При ошибках Laravel перенаправляет пользователя обратно к форме и показывает, что нужно исправить. Клиент API в этом случае получает ответ в формате JSON со списком ошибок.

В Laravel есть правила для текста, чисел, дат, форматов вроде адресов электронной почты, файлов и записей в базе данных. Можно писать и собственные правила. Чтобы увидеть, как всё это работает вместе, разберём полный пример валидации формы.

<a name="validation-quickstart"></a>
## Быстрый старт

Допустим, в приложении пользователи могут писать посты для блога. В `src/routes/web.rs` один маршрут показывает форму нового поста, а другой сохраняет пост, когда пользователь отправляет форму.

```rust
use laravel::prelude::*;

use crate::http::handlers::posts;

pub fn routes(route: &mut Router) {
    route.get("/posts/create", posts::create);
    route.post("/posts", posts::store);
}
```

<a name="typed-input"></a>
### Описание входных данных

В модуле с обработчиками постов опишите входные данные формы структурой. Добавьте к ней атрибут `#[laravel::input(fills = Post)]`. Он применяет derive `Deserialize` и `Validate` и позволяет сохранить данные в модель `Post`. Затем задайте правила каждого поля в атрибуте `#[validate(...)]`.

```rust
use laravel::prelude::*;

use crate::models::Post;

#[laravel::input(fills = Post)]
#[validate(anyone)]
pub struct StorePost {
    #[validate(required, max_length(255), unique(Post::title))]
    title: String,
    #[validate(required)]
    body: String,
}
```

Laravel проверяет правила каждого поля в том порядке, в котором вы их записали. Подробнее о правилах, которые можно использовать, читайте в разделе [«Доступные правила»](#rules).

Атрибут `#[validate(anyone)]` разрешает отправить форму всем, кому доступен маршрут. Для каждого типа, который валидируется на основе данных запроса, нужно указать, кто может отправлять данные этого типа. Обработчик, который валидирует тип без `anyone`, `authenticated` или [функции `authorize`](#authorizing-the-request), не скомпилируется. Чтобы сосредоточиться на правилах, в следующих примерах этот атрибут опущен. В своих типах его надо указывать.

Поле `String` принимает только текст. Поле числового типа, например `u32`, принимает только числа из диапазона этого типа. Отдельно проверять тип правилами не нужно.

<a name="handling-the-request"></a>
### Обработка запроса

Теперь добавьте аргумент `Valid<T>` в обработчик `store`. Этот аргумент читает тело запроса, поэтому должен стоять последним.

```rust
use laravel::model::create;
use laravel::prelude::*;

use crate::models::Post;

pub async fn store(Valid(form): Valid<StorePost>) -> laravel::Result<Redirect> {
    let post = create!(Post { ..form }).await?;

    Ok(redirect!(show, post.id))
}
```

Обработчик `store` запускается, только если входные данные соответствуют структуре и проходят все проверки. При ошибках Laravel возвращает пользователя к форме и показывает их. Обработчик в этом случае не запускается.

<a name="saving-the-input-to-a-model"></a>
Параметр `fills = Post` делает `StorePost` структурой заполнения модели `Post`. Каждое её поле заполняет одноимённый столбец `Post`, а `..form` в конце вызова `create!` копирует поля в новый пост. Структура заполнения также задаёт, в какие столбцы запросу разрешено записывать данные. Laravel игнорирует все переданные поля, которые не объявлены в структуре. Поэтому пользователь не сможет добавить в форму `is_admin=1` и изменить столбец, которого в форме не было. Подробнее читайте в разделе о [структурах заполнения](models.md#fill-structs) руководства по моделям.

<a name="reading-the-request-with-the-input"></a>
Оба аргумента, `Valid<T>` и `Request`, читают тело запроса, поэтому обработчик не может принять их одновременно. Если обработчику нужен и сам запрос, укажите `ValidRequest<T>` последним аргументом. Он валидирует `T` так же, как `Valid<T>`, а его метод `into_parts` возвращает входные данные и запрос. Например, если в таблице `posts` есть столбец `ip_address` для борьбы со спамом, следующий обработчик записывает адрес, с которого отправлен каждый пост.

```rust
use laravel::validation::ValidRequest;

pub async fn store(input: ValidRequest<StorePost>) -> laravel::Result<Redirect> {
    let (form, request) = input.into_parts();

    let post = create!(Post { ip_address: request.ip().to_string(), ..form }).await?;

    Ok(redirect!(show, post.id))
}
```

Если вам нужно только прочитать входные данные, `into_parts` не нужен. К полям можно обращаться прямо через `ValidRequest` (`input.title`), а сам запрос возвращает метод `request`.

<a name="optional-fields"></a>
### Необязательные поля

Объявите поле как `Option`, если пользователь может оставить его пустым (например, если дату публикации поста указывать необязательно). Стандартные [middleware](middleware.md) Laravel `TrimStrings` и `ConvertEmptyStringsToNull` перед валидацией преобразуют пустую строку в `null`. Поле типа `Option` получает `null` как `None`. Если пользователь всё же заполнит поле, остальные правила поля проверят введённое значение.

```rust
#[laravel::input]
pub struct StorePost {
    #[validate(required, max_length(255))]
    title: String,
    #[validate(date)]
    publish_on: Option<laravel::time::civil::Date>,
}
```

Обычные правила вроде `max_length` и `date` пропускают отсутствующие поля и пустые строки. Значение `null` они пропускают только в полях, которые его допускают (например, в полях типа `Option`). Чтобы пустое значение приводило к ошибке, добавьте `required`.

<a name="fields-a-request-may-leave-out"></a>
### Поля, которые запрос может не передавать

Поле `Option` не позволяет отличить отсутствующее поле от поля, переданного пустым. HTML-форма отправляет все поля, поэтому обычно это не мешает. Запрос `PATCH` с телом в формате JSON или форма Inertia, которая отправляет только изменения, пропускает поля, которых пользователь не касался. В таких случаях отсутствие поля обычно означает «сохранить текущее значение», а `null` — «очистить его».

Объявите такие поля как `Sometimes<T>`. Если запрос не передал поле, оно получает значение `Sometimes::Missing`, и валидация пропускает все его правила, включая `required`. Если запрос передал поле, оно получает значение `Sometimes::Present`, и правила выполняются как обычно.

```rust
use laravel::validation::Sometimes;

#[laravel::input]
#[validate(authenticated)]
pub struct EditProfile {
    #[validate(required, max_length(255))]
    pub name: Sometimes<String>,
    #[validate(max_length(1000))]
    pub bio: Sometimes<Option<String>>,
}
```

| Запрос | `name` | `bio` |
| --- | --- | --- |
| Не передаёт ни одного поля | `Missing` | `Missing` |
| Передаёт `name` со значением `"Taylor"` | `Present("Taylor")` | `Missing` |
| Передаёт `bio` со значением `null` или пустой строкой | `Missing` | `Present(None)` |
| Передаёт `name` со значением `null` или пустой строкой | Ошибка: «The name field is required.» | `Missing` |

Правило `required` для поля типа `Sometimes` означает «если поле передано, оно должно быть непустым». Если запрос передаёт поле `Sometimes<String>`, в нём должен быть текст, даже без правила `required`. Чтобы переданное поле могло быть пустым, объявите его как `Sometimes<Option<String>>`, как в случае `bio`.

В обработчике используйте сопоставление с образцом или доступные для поля helper. Метод `present()` возвращает переданное значение как `Option`, `is_missing()` показывает, пропустил ли запрос поле, а `is_null()` — передано ли поле `Sometimes<Option<T>>` пустым. При сохранении [структуры заполнения](#saving-the-input-to-a-model) в модель Laravel пропускает все поля со значением `Missing`, поэтому соответствующие столбцы сохраняют прежние значения. Подробнее читайте в разделе об [обновлении только тех полей, которые передал запрос](models.md#updating-only-the-fields-a-request-sends) руководства по моделям.

<a name="enum-and-id-fields"></a>
### Поля с перечислениями и ID

Новый пост можно сохранить как черновик или сразу опубликовать. В архив можно перенести только уже существующий пост. Добавьте к типу поля derive `Enum`, как для [столбца с перечислением](models.md#enum-columns). Затем передайте в `one_of` варианты, допустимые при создании поста.

```rust
use laravel::prelude::*;
use serde::{Deserialize, Serialize};

#[derive(Clone, Copy, Debug, Serialize, Deserialize, Enum)]
#[serde(rename_all = "snake_case")]
pub enum Visibility {
    Draft,
    Published,
    Archived,
}

#[laravel::input]
pub struct StorePost {
    #[validate(required, max_length(255))]
    title: String,
    #[validate(one_of([Visibility::Draft, Visibility::Published]))]
    visibility: Visibility,
}
```

Laravel сравнивает варианты по их именам в Serde. Поэтому значение `visibility=published` преобразуется в `Visibility::Published`, а `visibility=archived` не проходит валидацию. Варианты перечисления можно также передавать в `not_one_of`, `contains`, `doesnt_contain` и в [условные правила](#conditional-rules).

Некоторые приложения заворачивают ID в собственные типы, чтобы нельзя было передать `CategoryId` там, где ожидается `UserId`. Добавьте к типу-обёртке derive `Newtype`, и поле будет принимать и валидировать те же входные данные, что и тип внутри обёртки.

```rust
#[derive(Clone, Copy, Debug, Deserialize, Newtype)]
pub struct CategoryId(i64);

#[laravel::input]
pub struct StorePost {
    #[validate(required, max_length(255))]
    title: String,
    #[validate(min_value(1))]
    category_id: CategoryId,
}
```

<a name="transforming-input-fields"></a>
### Преобразование входных полей

Регистр значения иногда удобно привести к единому виду до валидации или сохранения. Например, адреса электронной почты можно переводить в нижний регистр, чтобы уникальный индекс в базе данных находил совпадения независимо от того, как пользователь ввёл адрес. Коды стран и купонов можно переводить в верхний регистр. Для этого добавьте `#[transform(lowercase)]` или `#[transform(uppercase)]` к любому строковому полю структуры входных данных или параметров строки запроса.

```rust
use laravel::prelude::*;

use crate::models::User;

#[laravel::input(fills = User)]
#[validate(anyone)]
pub struct RegisterUser {
    #[validate(required, max_length(255))]
    name: String,
    #[transform(lowercase)]
    #[validate(required, email, unique(User::email))]
    email: String,
    #[transform(uppercase)]
    #[validate(required, min_length(2), max_length(2))]
    country: String,
}
```

Laravel применяет `#[transform(..)]`, как только данные запроса попадают в структуру. Правила валидации, динамические hook `rules` и обработчик получают уже преобразованное значение. Если пользователь отправит `Taylor@Example.com`, правило `unique` будет искать в базе данных `taylor@example.com`, и обработчик получит `taylor@example.com`. Если форма в браузере не пройдёт валидацию, в ранее введённых данных сохранится то, что пользователь ввёл изначально.

Атрибут `#[transform(..)]` работает с полями `String`, обёртками `Newtype` над `String`, а также с полями `Option`, `Sometimes`, `Box`, `Vec`, множествами и ассоциативными массивами, которые содержат строки. Он применяется при использовании `Valid<T>`, `ValidRequest<T>`, `request.parse()`, `request.json()` и `Query<T>`. Чтобы преобразовывать поле во всех запросах независимо от структуры, в которую оно попадает, используйте middleware с методом [`transform_input`](requests.md#transforming-input).

<a name="bail"></a>
### Остановка на первой ошибке поля

Иногда проверку поля достаточно остановить на первой ошибке. Например, если заголовок уже оказался слишком длинным, запрос к базе данных можно пропустить. Добавьте `bail` к правилам поля. В примере ниже правило `unique` не обратится к базе данных, если заголовок длиннее 255 символов.

```rust
#[validate(bail, required, max_length(255), unique(Post::title))]
title: String,
```

Правило `bail` останавливает проверку только своего поля. Остальные поля по-прежнему проверяются, и пользователь видит всё, что нужно исправить. Если не выполняется [правило наличия поля](#presence-and-acceptance), например `required`, Laravel пропускает остальные правила этого поля даже без `bail`.

<a name="validation-responses"></a>
### Ответы при ошибках валидации

При ошибке валидации ответ Laravel зависит от типа запроса.

- При отправке формы из браузера на маршрут в группе `web` Laravel перенаправляет пользователя на предыдущую страницу. Ошибки и переданные данные сохраняются в сессии, чтобы форма могла [их показать](#errors-and-old-input).
- Для формы [Inertia](inertia.md#validation-errors) Laravel делает такое же перенаправление. Страница получает ошибки в составе props под именем `errors`.
- Если запрос ожидает JSON или направлен на маршрут в группе `api`, Laravel отвечает кодом `422 Unprocessable Content` и возвращает ошибки в формате JSON.
- Если запрос из браузера направлен на маршрут без сессии, перенести ошибки при перенаправлении не получится. Laravel возвращает страницу ошибки `422`.

В ответе JSON поле `message` содержит первую ошибку и количество остальных ошибок, а объект `errors` — сообщения для каждого поля. В ключах вложенных полей используются точки.

```json
{
    "message": "The title field is required. (and 1 more error)",
    "errors": {
        "title": ["The title field is required."],
        "author.name": ["The author.name field is required."]
    }
}
```

<a name="errors-and-old-input"></a>
## Отображение ошибок и ранее введённых данных

Если валидация на веб-маршруте не проходит, Laravel перенаправляет пользователя обратно и передаёт ошибки валидации. Страница может показать их рядом с полями или общим списком над формой.

#### Inertia

Если приложение использует [Inertia](inertia.md#validation-errors), Laravel автоматически заполняет `errors` в props страницы и сохраняет данные, которые ввёл пользователь. Компонент Inertia `<Form>` передаёт `errors` в функцию рендеринга, заданную через props. Это позволяет показать сообщение отдельного поля или перебрать все ошибки формы.

```tsx
import { Form } from "@inertiajs/react";

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="title">Title</label>
                    <input id="title" name="title" />
                    {errors.title && <p className="error">{errors.title}</p>}
                </>
            )}
        </Form>
    );
}
```

#### MiniJinja

При рендеринге шаблонов на сервере через MiniJinja Laravel сохраняет ошибки и переданные данные в сессии для следующего запроса. Используйте `error`, чтобы получить первую ошибку поля, и `old`, чтобы подставить в поле то, что ввёл пользователь. Для первого рендеринга передайте вторым аргументом значение по умолчанию.

```html
<!-- resources/views/posts/create.html -->

<label for="title">Title</label>
<input id="title" name="title" value="{{ old('title', '') }}">

{% if error('title') %}
    <p class="error">{{ error('title') }}</p>
{% endif %}
```

В представления передаются и все ошибки в виде ассоциативного массива `errors` с именами полей в качестве ключей. Так, `errors.title` содержит все сообщения об ошибках заголовка. Чтобы вывести все сообщения над формой, переберите этот массив.

```html
{% if errors %}
    <ul class="errors">
        {% for field, messages in errors|items %}
            {% for message in messages %}
                <li>{{ message }}</li>
            {% endfor %}
        {% endfor %}
    </ul>
{% endif %}
```

Полный пример формы, которая показывает ошибки, приведён в разделе об [ошибках валидации и ранее введённых данных](templates.md#validation-errors-and-old-input) руководства по шаблонам.

Если в обработчике нужны ранее введённые данные, [`request.old::<String>("title")`](requests.md#old-input) возвращает переданное значение в указанном типе. Метод поддерживает пути с точками (`author.name`) и возвращает `None`, если поле не передали или его значение не соответствует указанному типу.

Пароли и загруженные файлы никогда не попадают в ранее введённые данные, поэтому пользователю придётся ввести пароли и выбрать файлы заново. Laravel исключает из этих данных все поля типа [`Password`](hashing.md#password-fields) в валидируемом типе, а также любые поля с именами `password`, `password_confirmation` или `current_password`. Чтобы исключить из сессии другие поля, перечислите их с помощью [`dont_flash`](errors.md#keeping-input-out-of-old-input).

<a name="pages-with-several-forms"></a>
### Страницы с несколькими формами

Если на странице есть две формы с одинаковым полем, например формы входа и регистрации с полем `email`, задайте имя каждой формы в её типе входных данных. Так ошибки форм не смешаются.

```rust
use laravel::hash::Password;

#[laravel::input]
#[validate(anyone, form = "login")]
pub struct Login {
    #[validate(required, email)]
    email: String,
    #[validate(required)]
    password: Password,
}
```

#### Inertia

На страницах Inertia ошибки именованной формы доступны по её имени (например, `errors.login.email`). Передайте `errorBag` компоненту `<Form>`, чтобы функция рендеринга, переданная через props, автоматически получала в `errors` только ошибки этой формы.

```tsx
import { Form } from "@inertiajs/react";

export default function LoginForm() {
    return (
        <Form action="/login" method="post" errorBag="login">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="email">Email</label>
                    <input id="email" name="email" type="email" />
                    {errors.email && <p className="error">{errors.email}</p>}
                </>
            )}
        </Form>
    );
}
```

#### MiniJinja

В шаблоне MiniJinja передайте имя формы в `error`, чтобы получить сообщения этой формы. Ассоциативный массив `errors` содержит ошибки только тех форм, у которых нет имени.

```html
{% if error("email", form="login") %}
    <p class="error">{{ error("email", form="login") }}</p>
{% endif %}
```

Ошибки всех именованных форм также доступны в `form_errors`, где ключи — имена форм. Используйте `form_errors.login`, чтобы вывести все ошибки формы `login`, или `form_errors.login.email`, чтобы вывести сообщения одного поля.

```html
{% if form_errors.login %}
    <ul class="errors">
        {% for field, messages in form_errors.login|items %}
            {% for message in messages %}
                <li>{{ message }}</li>
            {% endfor %}
        {% endfor %}
    </ul>
{% endif %}
```

#### Привязка ошибок обработчика к форме

Ошибки, которые обработчик возвращает после валидации, в том числе через [`invalid!`](#adding-errors-after-validation), автоматически привязываются к той же именованной форме. Обработчик в примере принимает `Valid<Login>`, поэтому, если `auth.attempt` отклонит неверные учётные данные, ошибка будет доступна через `errors.login.email` на страницах Inertia и через `error("email", form="login")` в шаблонах MiniJinja.

```rust
use laravel::auth::Auth;
use laravel::prelude::*;

pub async fn login(
    auth: Auth<User>,
    Valid(form): Valid<Login>,
) -> laravel::Result<Redirect> {
    auth.attempt(&form.email, &form.password).await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

Если несколько форм на странице отправляют данные одного типа (например, под каждым комментарием есть форма ответа), задайте каждой форме имя скрытым полем `_form`. Пример такого поля — `<input type="hidden" name="_form" value="reply-7">`. Если запрос передаёт поле `_form` для типа с заданным именем формы, Laravel возьмёт имя из поля `_form`.

<a name="request-hooks"></a>
## Авторизация и правила на основе запроса

Иногда одних правил валидации недостаточно. Например, форма переименования команды должна проверять, что пользователь вправе её переименовать. Само правило тоже может зависеть от того, кто отправил запрос. Чтобы держать эту логику рядом с правилами формы и не повторять её в каждом обработчике, реализуйте `ValidatesRequest` для типа входных данных.

У `ValidatesRequest` две функции. `authorize` определяет, кто может отправить данные этого типа, а `rules` добавляет правила, которые зависят от запроса. `Valid<T>` запускает обе функции до вызова обработчика. Допустим, у каждого `User` есть флаг `is_admin` и тариф `is_premium`. Только администраторы могут переименовать свою команду, а у команд на премиум-тарифе название может быть длиннее.

```rust
use laravel::prelude::*;
use laravel::validation::{Rule, Rules, ValidatesRequest};

#[laravel::input]
pub struct UpdateTeam {
    #[validate(required, max_length(255))]
    name: String,
}

impl ValidatesRequest for UpdateTeam {
    async fn authorize(request: &Request) -> laravel::Result<bool> {
        let admin = request
            .user::<User>()
            .await?
            .is_some_and(|user| user.is_admin);

        Ok(admin)
    }

    async fn rules(&self, request: &Request, rules: Rules) -> laravel::Result<Rules> {
        let premium = request
            .user::<User>()
            .await?
            .is_some_and(|user| user.is_premium);

        Ok(rules.field("name", [Rule::max_length(if premium { 255 } else { 50 })]))
    }
}

pub async fn update(Valid(team): Valid<UpdateTeam>) -> laravel::Result<Redirect> {
    // Only admins get here, with a name that fits their plan...

    Ok(Redirect::back())
}
```

Функция `authorize` обязательна, а `rules` можно опустить. Без `rules` Laravel валидирует данные по правилам, объявленным в полях структуры. Если вы определили `rules`, её аргумент `rules` уже содержит правила структуры. Вызов `rules.field("name", ..)` добавляет новые правила к полю `name`, сохраняя прежние. В этом примере название команды должно пройти проверки `required` и `max_length(255)`, заданные в структуре, а затем уложиться в ограничение тарифа пользователя.

Trait `ValidatesRequest` нужен только структуре, которую валидирует обработчик. Для [вложенной структуры](#nested-objects) или [элемента списка](#validating-lists) всегда действуют правила, объявленные на их собственных полях. Например, если форма команды также принимает её платёжный адрес, только `UpdateTeam` реализует `ValidatesRequest`. Laravel проверяет `billing_address` по правилам полей `Address`.

```rust
#[laravel::input]
pub struct UpdateTeam {
    #[validate(required, max_length(255))]
    name: String,
    billing_address: Address,
}

#[laravel::input]
pub struct Address {
    #[validate(required, max_length(255))]
    street: String,
    #[validate(required)]
    city: String,
}
```

<a name="authorizing-the-request"></a>
### Авторизация запроса

Функция `authorize` выполняется до валидации. Если она возвращает `false`, Laravel отклоняет запрос с кодом `403` и сообщением «This action is unauthorized.» Входные данные при этом не валидируются.

Чтобы объяснить пользователю причину отказа, прервите обработку со своим сообщением вместо возврата `false`.

```rust
async fn authorize(request: &Request) -> laravel::Result<bool> {
    let admin = request
        .user::<User>()
        .await?
        .is_some_and(|user| user.is_admin);

    if !admin {
        laravel::abort!(403, "Only team admins can rename a team.");
    }

    Ok(true)
}
```

В двух самых распространённых случаях функцию `authorize` можно не писать.

- `#[validate(anyone)]` позволяет любому отправить форму (например, форму обратной связи или входа).
- `#[validate(authenticated)]` разрешает отправить форму любому вошедшему пользователю (например, в форме смены пароля). Гость получит тот же ответ, что и от middleware [`Authenticate`](authentication.md#redirecting-guests). Laravel перенаправит его на страницу входа или вернёт код `401`, если запрос ожидает JSON.

```rust
#[laravel::input]
#[validate(authenticated)]
pub struct UpdateProfile {
    #[validate(required, max_length(255))]
    name: String,
}
```

Если вы написали собственный метод `authorize` и он возвращает `false`, гость получит ответ с кодом `403` и не попадёт на страницу входа. Чтобы перенаправить гостей на страницу входа, назначьте маршруту формы middleware [`Authenticate`](authentication.md#protecting-routes).

<a name="authorizing-with-a-policy"></a>
#### Авторизация через policy

Если [policy](authorization.md) определяет, кто может отправить форму, укажите метод этой policy вместо того, чтобы писать `authorize`. Для каждой записи, которую принимает метод, передайте `route("...")` с именем параметра маршрута, указывающего на эту запись.

```rust
use crate::policies::PostPolicy;

#[laravel::input]
#[validate(authorize(PostPolicy::update, route("post")))]
pub struct UpdatePost {
    #[validate(required, max_length(255))]
    title: String,
}
```

На маршруте вроде `PUT /posts/{post}` Laravel находит пост и проверяет права текущего пользователя через `PostPolicy::update`. При отказе Laravel возвращает ответ policy, обычно `403` с её сообщением.

Имя параметра можно опустить, если оно совпадает с именем модели в snake_case. Метод `PostPolicy::update` ожидает `Post`, поэтому Laravel ищет `{post}`.

```rust
#[validate(authorize(PostPolicy::update, route))]
```

Если метод не принимает запись, опустите аргументы (`authorize(PostPolicy::create)`). О том, как передать несколько записей, читайте в разделе об [авторизации формы](authorization.md#authorizing-a-form) руководства по авторизации.

<a name="adding-rules-from-the-request"></a>
### Добавление правил на основе запроса

Иногда правилу нужна запись, указанная в URL. Допустим, покупатели заказывают товар по адресу `POST /products/{product}/orders`. Количество товара в заказе не должно превышать остаток на складе.

Чтобы добавить правила после того, как Laravel авторизует запрос, укажите `rules = Self::rules` вместе с `authenticated`, `anyone` или `authorize(...)`. Laravel передаст вашему методу запрос и правила, которые вы задали для полей. В примере `request.model("product")` находит товар, чтобы ограничить количество в заказе текущим остатком на складе.

```rust
use laravel::prelude::*;
use laravel::validation::{Rule, Rules};

use crate::models::Product;

#[laravel::input]
#[validate(authenticated, rules = Self::rules)]
pub struct StoreOrder {
    #[validate(required, min_value(1))]
    quantity: u32,
}

impl StoreOrder {
    async fn rules(&self, request: &Request, rules: Rules) -> laravel::Result<Rules> {
        let product: Product = request.model("product").await?;

        Ok(rules.field("quantity", [Rule::max_value(product.stock)]))
    }
}
```

Если товара с ID из URL нет, Laravel отвечает кодом `404`. Laravel ищет товар один раз на запрос, поэтому обработчик может принять аргумент `product: Product` без дополнительного запроса к базе данных.

Здесь также можно вызвать [`request.bound()`](routing.md#records-in-route-parameters). Laravel берёт имя модели в snake_case, поэтому для `Product` он ищет параметр `{product}`.

```rust
let product: Product = request.bound().await?;
```

Laravel десериализует входные данные в структуру до вызова `rules`, поэтому при выборе правил можно обращаться к полям `self`. Например, форма настройки webhook может требовать URL со схемой HTTPS для HTTP webhook и идентификатор для webhook с отправкой в queue.

```rust
use laravel::prelude::*;
use laravel::validation::{Rule, Rules};

#[laravel::input]
#[validate(authenticated, rules = Self::rules)]
pub struct StoreWebhook {
    #[validate(required, one_of(["http", "queue"]))]
    kind: String,
    #[validate(required)]
    target: String,
}

impl StoreWebhook {
    async fn rules(&self, _request: &Request, rules: Rules) -> laravel::Result<Rules> {
        if self.kind == "http" {
            Ok(rules.field("target", [Rule::url(["https"])]))
        } else {
            Ok(rules.field("target", [Rule::alpha_dash()]))
        }
    }
}
```

<a name="precognition"></a>
## Валидация на лету с Precognition

Если приложение использует [Inertia](inertia.md), Laravel Precognition позволяет валидировать поля прямо во время заполнения формы. Например, когда пользователь пишет пост, ему можно сообщить, что заголовок уже занят, ещё до того, как он допишет текст: проверка пройдёт по правилам `StorePost` без сохранения поста.

<a name="enabling-precognition-on-a-route"></a>
#### Включение Precognition для маршрута

В `src/routes/web.rs` вызовите `precognitive` для маршрута, который обрабатывает форму.

```rust
route.post("/posts", posts::store).precognitive();
```

Можно также вызвать `precognitive` для [группы маршрутов](routing.md#route-groups), чтобы включить валидацию на лету для всех маршрутов группы.

```rust
route.precognitive().group(|route| {
    route.post("/posts", posts::store);
    route.patch("/posts/{post}", posts::update);
});
```

Когда фронтенд отправляет запрос на валидацию с заголовком `Precognition: true`, Laravel находит подходящий маршрут и запускает все его middleware, как при обычной отправке формы. Затем Laravel подготавливает аргумент обработчика `Valid<T>`, выполняет проверки авторизации и применяет правила валидации к проверяемым полям.

После валидации Laravel завершает обработку запроса до вызова обработчика маршрута. Если поля прошли проверку, Laravel вернёт пустой ответ `204 No Content`. При ошибках он вернёт JSON-ответ с кодом `422` и сообщениями об ошибках, которые Inertia сможет показать рядом с полями формы. Laravel не запускает обработчик, поэтому тот не пишет в базу данных и не вызывает других побочных эффектов. Если вы вручную вызываете `request.validate()` внутри обработчика, эти вызовы при валидации на лету тоже не выполняются.

<a name="validating-form-fields"></a>
#### Валидация полей формы

В helper [`useForm`](https://laravel.com/inertia/docs/forms) из Inertia уже встроена поддержка Precognition, поэтому для валидации на лету отдельный пакет JavaScript не нужен. Передайте HTTP-метод и URL нужного endpoint в `useForm`. Когда нужно проверить поле по правилам бэкенда, вызовите `form.validate` с именем этого поля. Например, заголовок поста можно проверять, как только пользователь покинет поле ввода.

```tsx
import { useForm } from "@inertiajs/react";

export default function PostTitle() {
    const form = useForm("post", "/posts", { title: "", body: "" });

    return (
        <label>
            Title
            <input
                value={form.data.title}
                onChange={event => form.setData("title", event.target.value)}
                onBlur={() => form.validate("title")}
            />
            {form.errors.title && <span>{form.errors.title}</span>}
        </label>
    );
}
```

При вызове `form.validate("title")` Inertia отправляет текущие значения формы на `/posts` вместе с заголовком `Precognition-Validate-Only: title`. Остальные значения нужны, чтобы по-прежнему работали правила, которые зависят от других полей, например подтверждение пароля или условные правила. Заголовок указывает Laravel вернуть ошибки только для запрошенного поля.

Когда пользователь отправит форму, Laravel проверит все поля как обычно. Убедитесь, что маршрут использует `POST`, `PUT` или `PATCH`. Запросы `GET` и `DELETE` передают данные в строке запроса, а не в его теле.

При валидации на лету Laravel вызывает [функцию `rules`](#adding-rules-from-the-request), даже если пользователь пока заполнил только одно поле. Если другое поле ещё пустое или пользователь не закончил его заполнять, в `self` на момент вызова `rules` может оказаться значение по умолчанию для этого поля. Например, для пустого целочисленного поля это `0`.

<a name="handling-file-uploads"></a>
#### Обработка загрузки файлов

По умолчанию Inertia исключает поля загрузки файлов из запросов на валидацию на лету, чтобы не отправлять большие файлы при каждом переходе между полями. Если в форме нужен файл, например изображение обложки поста, объявите поле как `Option<UploadedFile>`. Проверяйте `request.is_precognitive()` в [функции `rules`](#adding-rules-from-the-request), чтобы требовать файл только при отправке формы.

```rust
use laravel::http::UploadedFile;
use laravel::prelude::*;
use laravel::validation::{Rule, Rules};

#[laravel::input]
#[validate(authenticated, rules = Self::rules)]
pub struct StorePost {
    #[validate(required, max_length(255))]
    pub title: String,
    #[validate(image, max_kilobytes(2048))]
    pub cover: Option<UploadedFile>,
}

impl StorePost {
    async fn rules(&self, request: &Request, rules: Rules) -> laravel::Result<Rules> {
        if request.is_precognitive() {
            return Ok(rules);
        }

        Ok(rules.field("cover", [Rule::required()]))
    }
}
```

Если нужно валидировать загружаемые файлы на лету, например проверить тип или размер изображения до отправки формы, вызовите `validateFiles` у формы Inertia.

```tsx
const form = useForm("post", "/posts", {
    title: "",
    cover: null as File | null,
});

form.validateFiles();
```

<a name="managing-middleware-side-effects"></a>
#### Управление побочными эффектами middleware

Precognition запускает middleware маршрута до завершения обработки запроса. Проверьте, нет ли у них побочных эффектов, которые не нужны при валидации на лету, например записи активности пользователя или увеличения счётчика аналитики. В middleware маршрута вызовите `request.is_precognitive()`, чтобы пропустить эти действия при такой валидации.

```rust
use laravel::http::{Next, Request, Response, middleware};

#[middleware]
pub async fn record_activity(request: Request, next: Next) -> Response {
    if !request.is_precognitive() {
        // Record the user's activity...
    }

    next.run(request).await
}
```

Глобальный middleware выполняется до того, как Laravel подберёт маршрут, поэтому по `request.is_precognitive()` ещё нельзя определить, обрабатывается ли запрос через Precognition. В глобальном middleware используйте `request.is_attempting_precognition()`, чтобы проверить, отправил ли клиент заголовок `Precognition: true`. Сам по себе заголовок не означает, что для подобранного маршрута включён Precognition.

<a name="testing-precognition"></a>
#### Тестирование Precognition

Чтобы проверить валидацию на лету в [HTTP-тестах](testing.md), добавьте вызов `.precognitive()` в цепочку методов тестового запроса. Вызов `.precognitive()` добавляет заголовки `Precognition: true` и `Accept: application/json`, которые Inertia отправляет из браузера.

Чтобы убедиться, что одно поле проходит валидацию, пока остальные поля формы ещё пусты, добавьте заголовок `Precognition-Validate-Only` и вызовите `assert_successful_precognition()`. Этот assertion проверяет, что Laravel вернул `204 No Content` с заголовками `Precognition: true` и `Precognition-Success: true`. Такой ответ означает, что поле прошло валидацию и обработчик маршрута не запускался.

```rust
app.post("/posts")
    .precognitive()
    .header("Precognition-Validate-Only", "title")
    .json(json!({ "title": "A day in Kyoto", "body": "" }))
    .await
    .assert_successful_precognition();
```

Если проверяемое поле не прошло валидацию, Laravel возвращает ответ с кодом `422` и ошибками только для полей, запрошенных для проверки. Ошибки остальных полей в ответ не попадают.

```rust
app.post("/posts")
    .precognitive()
    .header("Precognition-Validate-Only", "title")
    .json(json!({ "title": "", "body": "" }))
    .await
    .assert_status(422)
    .assert_invalid(&["title"])
    .assert_valid(&["body"]);
```

<a name="validating-in-a-handler"></a>
## Валидация в обработчике

Большинство обработчиков принимают `Valid<T>`. Если нужно самим определять, что произойдёт при ошибке валидации, принимайте `Request` и вызывайте `request.validate::<T>()`. Если применить `?` к результату вызова, Laravel вернёт пользователя браузера к форме с ошибками и введёнными данными. Клиент API получит JSON-ответ с кодом `422` и списком ошибок.

```rust
use laravel::prelude::*;

pub async fn store(request: Request) -> laravel::Result<Redirect> {
    let form: StorePost = request.validate().await?;

    // Store the post...

    Ok(Redirect::back())
}
```

Чтобы отправить собственный ответ, разберите варианты `ValidationError`. Например, если страница заменяет форму на месте без перезагрузки, обработчик ниже возвращает только фрагмент шаблона формы. Фрагмент показывает ошибки и благодаря `with_input` сохраняет то, что ввёл пользователь. Код состояния ответа — `422`.

```rust
use laravel::prelude::*;
use laravel::validation::ValidationError;

pub async fn store(request: Request) -> laravel::Result<Response> {
    let form = match request.validate::<StorePost>().await {
        Ok(form) => form,
        Err(ValidationError::Invalid(errors)) => {
            return Ok(view("posts.create", data! {})
                .with_errors(errors)
                .with_input(&request)
                .fragment("form")
                .with_status(StatusCode::UNPROCESSABLE_ENTITY)
                .into_response());
        }
        Err(ValidationError::Failed(error)) => return Err(error),
    };

    // Store the post...

    Ok(redirect!(index).into_response())
}
```

В `ValidationError::Invalid` хранятся ошибки полей. В `ValidationError::Failed` хранится ошибка, которая прервала валидацию, например недоступность базы данных при проверке [правила `unique`](#database-records). Пробросьте её через `?`, чтобы обработчик ошибок сообщил о ней.

<a name="adding-errors-after-validation"></a>
### Добавление ошибок после валидации

Правила проверяют поля по одному, поэтому с их помощью нельзя выразить всю бизнес-логику приложения. Например, чтобы узнать, свободен ли номер в гостинице, нужны обе даты, которые выбрал гость, и сведения о бронированиях в базе данных.

В таких случаях сначала проверьте всё, что можно выразить правилами, а остальное проверьте в обработчике. Если данные не проходят вашу проверку, верните ошибку поля через `invalid!`. Ответ будет таким же, как при ошибке валидации. Пользователь браузера вернётся к форме с ошибками и введёнными данными, а клиент API получит JSON-ответ с кодом `422`.

```rust
use laravel::prelude::*;
use laravel::time::civil::Date;
use laravel::validation::invalid;

use crate::models::{Booking, Room};

#[laravel::input]
#[validate(authenticated)]
pub struct StoreBooking {
    #[validate(required, exists(Room::id))]
    room_id: i64,
    #[validate(required, label = "arrival date")]
    starts_on: Date,
    #[validate(required, after(starts_on), label = "departure date")]
    ends_on: Date,
}

pub async fn store(Valid(form): Valid<StoreBooking>) -> laravel::Result<Redirect> {
    let taken = Booking::query()
        .filter(Booking::room_id.eq(form.room_id))
        .filter(Booking::starts_on.lt(form.ends_on))
        .filter(Booking::ends_on.gt(form.starts_on))
        .exists()
        .await?;

    if taken {
        invalid!(starts_on => "The room is already booked for some of those dates.");
    }

    // Store the booking...

    Ok(redirect!(bookings::index))
}
```

Чтобы добавить ошибку вложенному полю через `invalid!`, укажите путь к полю через точки. Путь можно передать строковым литералом в кавычках (`"items.0.quantity"`) или строковым выражением (`format!("items.{index}.quantity")`). Чтобы у поля было несколько сообщений, передайте их списком.

```rust
invalid!(
    password => ["The password is too common.", "The password appeared in a data breach."],
    "items.0.quantity" => "Only 3 are left in stock.",
    format!("members.{index}.user_id") => "This user is already a member.",
);
```

Если нужно собирать ошибки по мере проверки, создайте `InvalidInput` и для каждой найденной проблемы вызывайте `add` с именем поля и сообщением. Когда обработчик вернёт ошибки, Laravel перенаправит пользователя обратно к форме со всеми добавленными ошибками или отправит клиенту API JSON-ответ с кодом `422` и списком ошибок.

Например, этот обработчик для каждой позиции заказа проверяет, достаточно ли товара на складе.

```rust
use laravel::validation::InvalidInput;

use crate::models::Product;

pub async fn store(Valid(order): Valid<StoreOrder>) -> laravel::Result<Redirect> {
    let mut errors = InvalidInput::new();

    for (index, item) in order.items.iter().enumerate() {
        let product = Product::find_or_fail(item.product_id).await?;

        if i64::from(item.quantity) > product.stock {
            errors.add(
                format!("items.{index}.quantity"),
                format!("Only {} are left in stock.", product.stock),
            );
        }
    }

    if !errors.is_empty() {
        return Err(errors.into());
    }

    // Store the order...

    Ok(redirect!(orders::index))
}
```

Чтобы перенаправить пользователя с ошибками на другую страницу (например, в корзину), сами верните ответ с перенаправлением.

```rust
return Ok(redirect!(cart::show).with_errors(errors));
```

На странице с [несколькими формами](#pages-with-several-forms) добавленные вами ошибки автоматически привязываются к той же форме, что и ошибки валидации. Laravel использует имя из переданного поля `_form`, а если поля нет, берёт имя из атрибута типа `#[validate(form = "...")]`. Это работает и когда вы возвращаете ошибки напрямую, и когда добавляете их к перенаправлению или представлению. Чтобы привязать ошибки к другой форме, вызовите `errors.for_form("register")`.

<a name="validating-outside-a-request"></a>
## Валидация вне запроса

Иногда нужно проверить данные, полученные вне запроса, например каждую строку CSV-файла, который импортирует консольная команда. Добавьте к структуре derive `Validate`, задайте правила для полей строки, создайте экземпляр структуры и вызовите `validate`.

```rust
use laravel::validation::{Validate, ValidationError};

#[derive(Validate)]
struct ImportedPost {
    #[validate(required, max_length(255))]
    title: String,
    #[validate(required)]
    body: String,
}

pub async fn import_row(row: &[String]) -> laravel::Result<()> {
    let post = ImportedPost {
        title: row[0].clone(),
        body: row[1].clone(),
    };

    match post.validate().await {
        Ok(()) => {
            // Store the post...
        }
        Err(ValidationError::Invalid(errors)) => {
            for (field, messages) in errors.errors() {
                for message in messages {
                    println!("{field}: {message}");
                }
            }
        }
        Err(ValidationError::Failed(error)) => return Err(error),
    }

    Ok(())
}
```

Метод `validate` проверяет поля структуры так же, как у любой другой структуры с `Validate`. Если обработчик возвращает `laravel::Result`, результат `post.validate().await?` можно пробросить напрямую через `?`. Тогда Laravel преобразует `ValidationError::Invalid` в JSON-ответ с кодом `422` для запроса API или в перенаправление обратно с ошибками для запроса из браузера. Добавьте derive `Fill` вместе с `Validate` и укажите `#[fills(Post)]`, чтобы передавать проверенную структуру прямо в `create!` или `update!`.

```rust
use laravel::model::{Fill, create};
use laravel::prelude::*;
use laravel::validation::Validate;

use crate::models::{Post, User};

#[derive(Validate, Fill)]
#[fills(Post)]
struct ImportedPost {
    #[validate(required, max_length(255))]
    title: String,
    #[validate(required)]
    body: String,
}

pub async fn import(Authenticated(user): Authenticated<User>) -> laravel::Result<Redirect> {
    let input = ImportedPost {
        title: "Imported post".into(),
        body: "Post contents...".into(),
    };

    input.validate().await?;

    let post = create!(Post { user: &user, ..input }).await?;

    Ok(redirect!(posts::show, &post))
}
```

Подробнее о структурах с `Fill` читайте в разделе о [структурах заполнения](models.md#fill-structs) руководства по моделям.

<a name="lenient-input"></a>
## Фильтры, игнорирующие недопустимые значения

Страницы со списками часто берут фильтры из строки запроса, как в `/issues?priority=high&assignee=7`. Пользователи сохраняют такие URL в закладках и делятся ими, поэтому значение фильтра к моменту запроса может стать недопустимым. Если пользователь открыл закладку, перенаправлять его назад бесполезно. Предыдущей страницы с формой, где можно показать ошибку, нет. Лучше отбросить недопустимый фильтр и показать список.

Пометьте структуру фильтров атрибутом `#[laravel::query]` и извлекайте её через `Query<T>`. Поля с запасным значением (`Option<T>`, `#[default]` или `#[default = value]`) допускают некорректный ввод. Laravel подставит запасное значение для поля, если параметр пуст, не преобразуется в нужный тип (например, передано неизвестное значение перечисления или `assignee=abc` для поля `i64`) либо не проходит проверку по правилам `#[validate(..)]`. Остальные поля сохранят свои значения.

```rust
use laravel::inertia::{self, Page, props};
use laravel::prelude::*;
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize, Enum)]
#[serde(rename_all = "snake_case")]
pub enum Priority {
    Low,
    High,
}

#[laravel::query]
#[derive(Serialize)]
pub struct IssueFilters {
    priority: Option<Priority>,
    assignee: Option<i64>,
    #[default]
    #[validate(max_length(100))]
    q: String,
    #[default = 1]
    #[validate(min_value(1))]
    page: u32,
    #[default]
    labels: Vec<i64>,
}

pub async fn index(Query(filters): Query<IssueFilters>) -> Page {
    // Query the issues that match the filters...

    inertia::render("Issues/Index", props! { filters })
}
```

Обработчик получит запрос `/issues?priority=bogus&assignee=7&page=0` со следующими значениями полей. Поле `priority` будет иметь значение `None`, поле `assignee` — `Some(7)`, поле `page` — `1`. Поля без `Option` или `#[default]` остаются обязательными. Если такого поля нет или его значение недопустимо, Laravel отвечает кодом `400 Bad Request`. Подробнее читайте о [входных данных из строки запроса](requests.md#query-string-input).

Обработчик передаёт фильтры обратно странице, чтобы она могла показать, какие из них применены. Inertia отправляет props в браузер в формате JSON, поэтому у `IssueFilters` и `Priority` также есть derive `Serialize`.

<a name="rules"></a>
## Доступные правила

Ниже перечислены все правила Laravel. Они сгруппированы по типу проверяемого значения. В таблицах показано, как записывать правила в атрибуте поля `#[validate(...)]`, где их обычно и задают.

```rust
#[laravel::input]
pub struct StorePost {
    #[validate(required, max_length(100))]
    title: String,
    #[validate(required, one_of(["draft", "published"]))]
    status: String,
}
```

Если вы добавляете правила в коде (например, в [функции `rules`](#adding-rules-from-the-request)), для каждого правила есть одноимённый конструктор `Rule`. Если правило принимает несколько значений, как `one_of`, передайте их массивом.

```rust
rules
    .field("title", [Rule::required(), Rule::max_length(100)])
    .field("status", [Rule::required(), Rule::one_of(["draft", "published"])])
```

Большинство правил пропускает отсутствующие поля и пустые строки. Добавьте `required` к полю, у которого обязательно должно быть значение.

<a name="text-and-choices"></a>
### Текст и выбор значений

| Атрибут | Допустимое значение |
| --- | --- |
| `string` | Текст. Для полей `String` это правило уже действует |
| `min_length(3)` | Текст длиной не менее 3 символов |
| `max_length(255)` | Текст длиной не более 255 символов |
| `one_of(["draft", "published"])` | Одно из перечисленных значений |
| `not_one_of(["admin", "root"])` | Любое значение вне списка |
| `confirmed` | Совпадает со значением поля `<name>_confirmation` (например, `password_confirmation`) |
| `same(email)` | Совпадает со значением другого поля |
| `different(username)` | Отличается от значения другого поля |
| `alpha` | Состоит только из букв любого языка (например, `José`) |
| `alpha_num` | Буквы любого языка и цифры |
| `alpha_dash` | Буквы любого языка, цифры, дефисы и знаки подчёркивания |
| `ascii` | Содержит только символы ASCII. Добавьте его к `alpha_dash`, если нужны имена пользователей вроде `jane_doe` |
| `lowercase` | Текст уже в нижнем регистре |
| `uppercase` | Текст уже в верхнем регистре |
| `starts_with("+1", "+44")` | Начинается с одного из префиксов |
| `ends_with(".jpg", ".png")` | Заканчивается одним из суффиксов |
| `doesnt_start_with("_")` | Не начинается ни с одного из префиксов |
| `doesnt_end_with(".exe")` | Не заканчивается ни одним из суффиксов |
| `digits(4)` | Ровно 4 цифры |
| `digits_between(4, 6)` | От 4 до 6 цифр |
| `min_digits(4)` | Не менее 4 цифр |
| `max_digits(6)` | Не более 6 цифр |

Длину измеряют в символах, а не в байтах. Граничные значения включены.

<a name="numeric-bounds"></a>
### Числа

| Атрибут | Допустимое значение |
| --- | --- |
| `min_value(1)` | Не меньше 1 |
| `max_value(100)` | Не больше 100 |
| `between(0.0, 5.0)` | От 0 до 5 включительно |
| `gt(minimum)` | Больше значения другого поля |
| `gte(minimum)` | Больше значения другого поля или равно ему |
| `lt(price)` | Меньше значения другого поля |
| `lte(price)` | Меньше значения другого поля или равно ему |
| `decimal(2)` | Число ровно с 2 знаками после запятой |
| `decimal(2, 4)` | Число с 2–4 знаками после запятой |
| `multiple_of(12)` | Число, кратное 12 |

Эти правила сравнивают числовые значения, а не длину текста. Они принимают и числа, переданные текстом, например `"12.50"` из формы. В примере ниже можно заказать от 1 до 100 единиц товара и при желании указать оценку от 0 до 5.

```rust
#[laravel::input]
pub struct StoreOrder {
    #[validate(required, min_value(1), max_value(100))]
    quantity: u32,
    #[validate(between(0.0, 5.0))]
    rating: Option<f64>,
}
```

<a name="comparing-numeric-fields"></a>
В правилах `gt`, `gte`, `lt` и `lte` всегда указывают имя другого поля. Числовые литералы в них недопустимы. Чтобы задать фиксированную границу, используйте `min_value`, `max_value` или `between`. Если второго поля нет, сравнение не проходит. Добавьте к нему `required`, если клиенты обязаны его передавать.

```rust
#[laravel::input]
pub struct PriceRange {
    #[validate(required, min_value(0), label = "minimum price")]
    minimum: u64,
    #[validate(required, gte(minimum), label = "maximum price")]
    maximum: u64,
}
```

<a name="decimal-places-and-multiples"></a>
#### Знаки после запятой и кратность

Правило `decimal` считает знаки после десятичного разделителя в том виде, в каком число ввёл пользователь. Для `decimal(2)` значение `"12.50"` проходит проверку, а `"12"`, `"12.5"` и `"12.500"` — нет. Если цена не может быть отрицательной, добавьте `min_value(0)`.

```rust
use laravel::numeric::Decimal;

#[laravel::input]
pub struct StoreProduct {
    #[validate(required, decimal(2), min_value(0))]
    price: Decimal,
    #[validate(required, multiple_of(12))]
    quantity: u32,
}
```

Для денежных сумм и других величин, требующих точности, используйте `laravel::numeric::Decimal`. Тип `f64` для них не подходит. Extractor `Valid<T>` преобразует текст из формы и числа из JSON в `Decimal` без округления, а [базы данных](database.md#decimals) хранят значения точно. Поле `f64` получает приближённое значение.

<a name="calendar-dates"></a>
### Дата и время

| Атрибут | Допустимое значение |
| --- | --- |
| `date` | Существующая календарная дата (`2024-02-29`) |
| `datetime` | Метка времени со смещением относительно UTC (`2024-02-29T09:30:00Z`) |
| `date_format("%d/%m/%Y")` | Текст в одном из указанных форматов |
| `timezone` | Имя часового пояса (например, `America/Chicago`) |
| `after(starts_on)` | Позже даты или времени из другого поля |
| `after_or_equal(starts_on)` | Совпадает с датой или временем из другого поля либо идёт позже |
| `before(ends_on)` | Раньше даты или времени из другого поля |
| `before_or_equal(ends_on)` | Совпадает с датой или временем из другого поля либо идёт раньше |
| `date_equals(starts_on)` | Совпадает с датой или временем из другого поля |
| `after_today` | Дата позже сегодняшней |
| `today_or_after` | Сегодняшняя или более поздняя дата |
| `before_today` | Дата раньше сегодняшней |
| `today_or_before` | Сегодняшняя или более ранняя дата |

HTML-поле `<input type="date">` передаёт дату в формате `2024-02-29`. Если объявить поле с типом [`laravel::time::civil::Date`](time.md), Laravel проверит, что такая календарная дата существует, как и при проверке правилом `date`. Обработчик получит значение с типом даты.

```rust
use laravel::time::civil::Date;

#[laravel::input]
pub struct StoreBooking {
    #[validate(required, today_or_after, label = "arrival date")]
    starts_on: Date,
    #[validate(required, after_or_equal(starts_on), label = "departure date")]
    ends_on: Date,
}
```

В этом примере гость может забронировать проживание с сегодняшнего или более позднего дня. День выезда может совпадать с днём заезда или быть позже. Laravel сравнивает даты с сегодняшней датой по UTC, поскольку его часы используют этот часовой пояс. Для пользователя в другой части света уже может наступить следующий день.

Правило `timezone` принимает имя из базы часовых поясов IANA, например `America/Chicago` или `UTC`. Объявите поле как `String` и передайте его в `in_tz`, чтобы показать время в часовом поясе пользователя. Например, `laravel::now().in_tz(&form.timezone)?` возвращает текущее время в этом поясе в виде `ZonedDateTime`. Подробнее читайте в разделе о [часовых поясах](time.md#timezones) руководства по дате и времени.

<a name="date-times"></a>
#### Дата и время в одной метке

Правило `datetime` требует метку времени по RFC 3339 с секундами и смещением относительно UTC (`2024-02-29T09:30:00Z` или `2024-02-29T09:30:00-05:00`). Поле типа [`laravel::time::Timestamp`](time.md) само проверяет этот формат так же, как правило `datetime`. Обработчик получает указанный меткой момент времени. При сравнении двух меток правило вроде `after` учитывает смещения и сравнивает сами моменты времени. Например, `2024-02-29T09:30:00-05:00` позже, чем `2024-02-29T10:00:00Z`, потому что 9:30 в Нью-Йорке соответствует 14:30 по UTC.

```rust
use laravel::time::Timestamp;

#[laravel::input]
pub struct StoreAppointment {
    #[validate(required, label = "start time")]
    starts_at: Timestamp,
    #[validate(required, after(starts_at), label = "end time")]
    ends_at: Timestamp,
}
```

> [!NOTE]
> HTML-поле `<input type="datetime-local">` отправляет время без смещения, поэтому оно не проходит проверку `datetime`. Проверьте его правилом `date_format("%Y-%m-%dT%H:%M")`, а часовой пояс задайте в обработчике.

<a name="date-formats"></a>
#### Форматы дат

Правила `date` и `datetime` принимают только стандартные форматы, которые передают поля даты в браузере и большинство API (например, `2024-02-29`). Дата может прийти и в другом формате, например если пользователь ввёл дату рождения в обычное текстовое поле как `29/02/2024`. Для таких полей используйте `date_format` и задайте ожидаемый [формат strftime](https://docs.rs/jiff/latest/jiff/fmt/strtime/index.html), например `%d/%m/%Y`. Строка должна содержать существующую дату точно в этом формате, поэтому `%d/%m/%Y` отклонит и `29/02/2023`, и `1/02/2024`.

Поскольку текст записан в нестандартном формате, объявите поле как `String`, а после валидации преобразуйте строку в дату.

```rust
use laravel::time::civil::Date;
use laravel::validation::Valid;

#[laravel::input]
#[validate(authenticated)]
pub struct UpdateProfile {
    #[validate(required, date_format("%d/%m/%Y"))]
    birthday: String,
}

pub async fn update(Valid(form): Valid<UpdateProfile>) -> laravel::Result<Redirect> {
    let birthday = Date::strptime("%d/%m/%Y", &form.birthday)?;

    // Store the birthday...

    Ok(Redirect::back())
}
```

Правила сравнения дат (`after`, `today_or_after` и другие) учитывают `date_format` каждого поля, поэтому можно сравнивать и даты в нестандартных форматах:

```rust
#[laravel::input]
pub struct StoreBooking {
    #[validate(required, date_format("%d/%m/%Y"))]
    starts_on: String,
    #[validate(required, date_format("%d/%m/%Y"), after(starts_on))]
    ends_on: String,
}
```

<a name="formats"></a>
### Форматы

| Атрибут | Допустимое значение |
| --- | --- |
| `email` | Адрес электронной почты |
| `url` | URL со схемой `http` или `https` |
| `url("https", "wss")` | URL с одной из указанных схем |
| `uuid` | UUID с дефисами |
| `uuid(7)` | UUID версии 7 |
| `ulid` | ULID |
| `ip` | IPv4- или IPv6-адрес |
| `ipv4` | IPv4-адрес |
| `ipv6` | IPv6-адрес |
| `mac_address` | MAC-адрес |
| `hex_color` | Цвет в формате вроде `#1e90ff` |
| `json` | Текст в формате JSON |
| `base64` | Текст в Base64 с символами заполнения |
| `regex(r"\A[A-Z]{3}\z")` | Текст, соответствующий шаблону |
| `not_regex(r"(?i)admin")` | Текст, который не соответствует шаблону |

Например, эта форма проверяет адрес электронной почты контакта, необязательный адрес сайта и URL для callback. Для этого URL обязательна схема HTTPS.

```rust
#[laravel::input]
pub struct UpdateContact {
    #[validate(required, email)]
    email: String,
    #[validate(url)]
    website: Option<String>,
    #[validate(url("https").message("Please enter an HTTPS callback URL."))]
    callback: Option<String>,
}
```

Правила `ip`, `uuid` и `ulid` обычно не нужны. Объявите поле с типом, соответствующим его значению, например `std::net::IpAddr`, `Ipv4Addr` или `Ipv6Addr` для IP-адреса либо `laravel::str::Uuid` или `laravel::str::Ulid` для ID. Laravel проверяет формат значения так же, как соответствующее правило, и показывает сообщение этого правила, если формат неверный. Обработчик получает уже разобранное значение.

```rust
use std::net::IpAddr;

use laravel::str::Uuid;

#[laravel::input]
pub struct StoreDevice {
    device_id: Uuid,
    address: IpAddr,
}
```

Применяйте такие правила к полям `String` или когда нужна конкретная версия UUID (`uuid(7)`).

<a name="regular-expressions"></a>
#### Регулярные выражения

Шаблоны используют [синтаксис регулярных выражений Rust](https://docs.rs/regex/latest/regex/#syntax) без разделителей `/`. По умолчанию совпадение ищется в любой части текста. Чтобы шаблон охватывал всё значение, ограничьте его якорями `\A` и `\z`.

```rust
#[laravel::input]
pub struct StoreProduct {
    #[validate(required, regex(r"\A[A-Z]{3}-[0-9]{4}\z"))]
    sku: String,
}
```

Синтаксис регулярных выражений Rust не поддерживает ни опережающих и ретроспективных проверок, ни обратных ссылок.

<a name="presence-and-acceptance"></a>
### Наличие поля и подтверждение

| Атрибут | Условие прохождения проверки |
| --- | --- |
| `required` | Поле передано и не пусто. Значения `0` и `false` проходят проверку |
| `filled` | Если поле передано, оно не пустое |
| `present` | Поле передано, даже если оно пустое |
| `missing` | Поле отсутствует. Даже `null` не проходит проверку |
| `prohibited` | Поле отсутствует или пустое |
| `accepted` | Значение поля — `"yes"`, `"on"`, `"1"`, `1`, `true` или `"true"` |
| `declined` | Значение поля — `"no"`, `"off"`, `"0"`, `0`, `false` или `"false"` |

Пустым значением считается `null`, пустой текст или пустой список. В отличие от остальных правил, эти проверяют и отсутствующие или пустые поля. Если одно из них не выполняется, Laravel пропускает последующие правила поля. Исключение — `prohibited`. Если поле, которое пользователь не должен был отправлять, ещё и имеет неверный формат, пользователь увидит обе ошибки. Правила, которые действуют только при определённом значении другого поля, например `required_if`, описаны в разделе [«Условные правила»](#conditional-rules).

Используйте `accepted` для обязательного флажка, например для согласия с условиями использования. Браузер вообще не отправляет неотмеченный флажок, поэтому для необязательного флажка добавьте к полю `bool` атрибут `#[serde(default)]`. Ошибка «The newsletter field is required.» возникнет, если флажок не отмечен, а у поля нет этого атрибута.

```rust
use laravel::hash::Password;

#[laravel::input]
pub struct Register {
    #[validate(required, email)]
    email: String,
    #[validate(required, password, confirmed)]
    password: Password,
    #[validate(accepted)]
    terms: bool,
    #[serde(default)]
    newsletter: bool,
}
```

<a name="database-records"></a>
### Записи в базе данных

Правило `unique` проверяет, что переданное значение ещё не встречается в таблице (например, что адрес электронной почты ещё свободен). Правило `exists` проверяет, что значение есть хотя бы в одной строке таблицы (например, что в таблице есть ID выбранной пользователем категории). Передайте каждому правилу проверяемый столбец [модели](models.md).

```rust
use crate::models::{Category, Post, Tag};

#[laravel::input]
pub struct StorePost {
    #[validate(required, max_length(255), unique(Post::slug))]
    slug: String,
    #[validate(required, exists(Category::id))]
    category_id: i64,
    #[validate(bail, max_items(20), each(exists(Tag::id)))]
    tag_ids: Vec<i64>,
}
```

Правила запрашивают таблицу модели через её [соединение с базой данных](database.md). Тип поля должен совпадать с типом столбца. Например, поле `String` с правилом `exists(Category::id)` не скомпилируется.

Если у таблицы нет модели, передайте сначала имя таблицы, затем имя столбца (`exists("categories", "id")`). Если имя столбца опущено, правило берёт имя поля в Rust. Так, правило `unique("posts")` для поля `slug` проверяет `posts.slug`. Если указано имя таблицы, запрос всегда выполняется через соединение по умолчанию.

Каждое правило проверяет одно значение. Чтобы проверить каждый ID в списке, используйте `each(exists(..))`. Так на каждый элемент выполняется отдельный запрос к базе данных. Ограничьте длину списка с помощью `max_items` и добавьте `bail`, чтобы для слишком длинного списка запросы вообще не выполнялись.

Сравнение учитывает правила сопоставления столбца. В MySQL при сопоставлении без учёта регистра поиск по `Taylor@example.com` найдёт строку со значением `taylor@example.com`, а PostgreSQL и SQLite сравнивают текст в точности. Для таких полей, как адрес электронной почты, добавьте `#[transform(lowercase)]`, чтобы нормализовать значение перед валидацией и сохранением. Подробнее об этом в разделе [«Преобразование входных полей»](#transforming-input-fields).

<a name="ignoring-a-row"></a>
#### Исключение строки из проверки

Когда пользователь обновляет профиль, его текущий адрес электронной почты уже есть в таблице `users`, поэтому обычное правило `unique` посчитает адрес занятым. Добавьте `ignore = user`, чтобы пропустить строку вошедшего пользователя.

```rust
#[laravel::input]
pub struct UpdateProfile {
    #[validate(required, email, unique(User::email, ignore = user))]
    email: String,
}
```

Та же проблема возникает при редактировании другой записи. На маршруте `PUT /teams/{team}` собственная строка команды уже содержит её текущее название. Добавьте `ignore = route("team")`, чтобы исключить команду, указанную в URL.

```rust
use laravel::model::update;
use laravel::prelude::*;

use crate::models::Team;

#[laravel::input(fills = Team)]
#[validate(authenticated)]
pub struct UpdateTeam {
    #[validate(required, unique(Team::name, ignore = route("team")))]
    name: String,
}

// PUT /teams/{team}
pub async fn update(
    mut team: Team,
    Valid(input): Valid<UpdateTeam>,
) -> laravel::Result<Redirect> {
    update!(team { ..input }).await?;

    Ok(Redirect::back())
}
```

Правило находит команду так же, как аргумент обработчика `team: Team`, поэтому оно работает и на маршруте команды, который использует slug. Если опустить имя параметра, Laravel возьмёт имя модели в snake_case. По `Team::name` Laravel определяет, что нужно искать `{team}`.

```rust
#[validate(required, unique(Team::name, ignore = route))]
```

Параметр `ignore = user` получает пользователя из сессии, поэтому нужен маршрут с сессией или [guard запроса](authentication.md). Если ID берётся из другого источника, добавьте правило через `Rule::unique(..).ignore(id)` в [функции `rules`](#adding-rules-from-the-request) или проверьте запись в обработчике и верните ошибку через [`invalid!`](#adding-errors-after-validation).

<a name="filtering-rows"></a>
#### Фильтрация строк

Иногда нужно проверять только часть строк, например только категории вне архива. Параметр `filter` ограничивает проверку по правилу `unique` или `exists` строками, которые удовлетворяют [условию построителя запросов](queries.md#conditions). Правило в примере принимает только категории вне архива.

```rust
use crate::models::Category;

#[laravel::input]
pub struct StorePost {
    #[validate(required, exists(Category::id, filter = Category::archived_at.is_null()))]
    category_id: i64,
}
```

Для объединения условий используйте операторы `&`, `|` и `!`, например `filter = Category::active.eq(true) & !Category::hidden.eq(true)`. Когда таблица указана по имени, используйте в условии `laravel::db::col`, как в `exists("categories", "id", filter = col("archived_at").is_null())`.

Если настроена [привязка модели к маршруту](models.md#route-model-binding), как в `POST /projects/{project}/issues`, фильтру часто нужна привязанная модель. Здесь метки задачи должны принадлежать проекту из URL. Чтобы сравнить столбец с ключом этого проекта, укажите в условии `route::<Project>("project")`. Правило находит проект, указанный в `{project}`, и сравнивает столбец с его ключом.

```rust
use laravel::prelude::*;

use crate::models::{Label, Project};

#[laravel::input]
#[validate(authenticated)]
pub struct StoreIssue {
    #[validate(required, max_length(255))]
    title: String,
    #[serde(default)]
    #[validate(
        max_items(10),
        each(exists(
            Label::id,
            filter = Label::project_id.eq(route::<Project>("project")),
        )),
    )]
    label_ids: Vec<i64>,
}

// POST /projects/{project}/issues
pub async fn store(
    project: Project,
    Valid(input): Valid<StoreIssue>,
) -> laravel::Result<Redirect> {
    // Create the issue...

    Ok(Redirect::back())
}
```

Если метка относится к другому проекту, проверка завершится ошибкой «The selected label_ids.0 is invalid.»

Параметр `{project}` совпадает с именем `Project` в snake_case, поэтому `route::<Project>("project")` можно сократить до `route::<Project>()`.

```rust
#[validate(each(exists(
    Label::id,
    filter = Label::project_id.eq(route::<Project>()),
)))]
```

Если условию нужен параметр маршрута, которому не соответствует модель, добавьте правило в [функции `rules`](#adding-rules-from-the-request). Например, если адрес электронной почты в приглашении должен быть уникальным в пределах указанной в маршруте команды, прочитайте параметр маршрута и используйте его в фильтре `Rule::unique`.

```rust
use laravel::prelude::*;
use laravel::validation::{Rule, Rules};

use crate::models::Member;

#[laravel::input]
#[validate(authenticated, rules = Self::rules)]
pub struct StoreInvitation {
    #[validate(required, email)]
    email: String,
}

impl StoreInvitation {
    async fn rules(&self, request: &Request, rules: Rules) -> laravel::Result<Rules> {
        let team: i64 = request.route_as("team")?;

        Ok(rules.field(
            "email",
            [Rule::unique(Member::email).filter(Member::team_id.eq(team))],
        ))
    }
}
```

`Rule::unique` и `Rule::exists` возвращают построители правил, чтобы можно было последовательно задать параметры вроде `ignore` и `filter`. Тип построителя отличается от типа других правил, поэтому для их объединения вместо массива используйте кортеж.

```rust
rules.field(
    "email",
    (
        Rule::max_length(255),
        Rule::unique(Member::email).filter(Member::team_id.eq(team)),
    ),
)
```

<a name="passwords"></a>
### Пароли

Для новых паролей обычно действуют одинаковые требования к сложности во всех формах (например, при регистрации и сбросе пароля). Правило `password` проверяет поле по требованиям, заданным в приложении по умолчанию.

```rust
use laravel::hash::Password;

#[laravel::input]
pub struct ResetPassword {
    #[validate(required, email)]
    email: String,
    #[validate(required, password, confirmed)]
    password: Password,
}
```

По умолчанию правило `password` требует не менее 8 символов. Чтобы задать требования к паролям в одном месте, зарегистрируйте `PasswordRule` внутри `with_services` в `src/app.rs`.

```rust
use laravel::validation::PasswordRule;

Application::configure()
    .with_services(|app| {
        app.instance(PasswordRule::min(8).letters().mixed_case().numbers());
    })
```

| Метод | Требование |
| --- | --- |
| `PasswordRule::min(8)` | Не менее 8 символов |
| `max(64)` | Не более 64 символов |
| `letters()` | Хотя бы одна буква |
| `mixed_case()` | Хотя бы одна прописная и одна строчная буква |
| `numbers()` | Хотя бы одна цифра |
| `symbols()` | Хотя бы один специальный символ, например знак препинания или пробел |

Если для отдельной формы нужны особые требования (например, пароль администратора должен состоять как минимум из 12 знаков и содержать специальный символ), передайте эти параметры прямо в правило `password`.

```rust
#[validate(required, password(min = 12, symbols), confirmed)]
password: Password,
```

<a name="current-password"></a>
### Текущий пароль

Правило `current_password` проверяет, совпадает ли значение поля с паролем вошедшего пользователя. Используйте его в формах смены пароля или адреса электронной почты.

```rust
use laravel::hash::Password;

#[laravel::input]
pub struct UpdatePassword {
    #[validate(required, current_password)]
    current_password: Password,
    #[validate(required, password, confirmed)]
    password: Password,
}
```

При неверном пароле или при запросе от гостя правило возвращает ошибку «The password is incorrect.» Как и `ignore = user`, оно получает пользователя из сессии или через [guard запроса](authentication.md).

Объявляйте поля паролей с типом `laravel::hash::Password` вместо `String`, как в этой форме. Тип `Password` не даёт открытому тексту пароля попасть в log, а Laravel никогда не сохраняет его в сессии как ранее введённые данные. Подробнее читайте в разделе о [полях паролей](hashing.md#password-fields) руководства по хешированию.

<a name="files"></a>
### Файлы

Чтобы валидировать [загруженный файл](requests.md#files), объявите поле типа `UploadedFile` и задайте для него правила. Обработчик получит файл в проверенной структуре и сможет его сохранить.

```rust
use laravel::http::UploadedFile;
use laravel::prelude::*;

#[laravel::input]
#[validate(authenticated)]
pub struct UpdateProfile {
    #[validate(required, max_length(255))]
    name: String,
    #[validate(required, image, max_kilobytes(2048))]
    avatar: UploadedFile,
    #[validate(mimes("pdf"), max_kilobytes(10240))]
    resume: Option<UploadedFile>,
}

pub async fn update(Valid(form): Valid<UpdateProfile>) -> laravel::Result<Redirect> {
    let path = form.avatar.store("avatars").disk("public").await?;

    // Save the avatar's path...

    Ok(Redirect::back())
}
```

Для необязательного файла используйте `Option<UploadedFile>`. Для поля `<input type="file" multiple>` с именем `photos[]` используйте `Vec<UploadedFile>`. Правила проверят каждый файл. Правила `min_items` и `max_items` ограничивают количество файлов в списке.

| Атрибут | Допустимое значение поля |
| --- | --- |
| `file` | Загруженный файл |
| `image` | Изображение JPEG, PNG, GIF, BMP или WebP |
| `mimes("pdf", "video/*")` | Файл одного из указанных типов. Тип задаётся расширением (`pdf`) или MIME-типом (`video/*` для любого видео) |
| `extensions("csv")` | Файл с одним из указанных расширений в имени |
| `min_kilobytes(10)` | Файл размером не менее 10 килобайт |
| `max_kilobytes(2048)` | Файл размером не более 2 048 килобайт |

Правила `image` и `mimes` проверяют содержимое файла независимо от имени, которое ему дал пользователь. Поэтому переименованный текстовый файл не пройдёт проверку `image`. SVG тоже не пройдёт проверку `image`, потому что может содержать скрипты.

Содержимое файла в текстовом формате вроде CSV не позволяет определить его формат, поэтому `mimes("csv")` отклоняет все CSV-файлы. Проверяйте такие файлы через `extensions`. Это правило смотрит только на окончание имени файла (например, `.csv`), поэтому по нему нельзя узнать, действительно ли `contacts.csv` имеет формат CSV.

Middleware [`LimitUploads`](middleware.md#body-size) отклоняет слишком большую форму ещё до того, как валидация прочитает её. Задайте для него лимит выше максимального значения `max_kilobytes` в вашем приложении.

<a name="conditional-rules"></a>
## Условные правила

Некоторые поля важны только при определённом значении другого поля. Если покупатель выбирает доставку, нужен адрес доставки, а указания по самовывозу не нужны. Объявите такие поля как `Option`, чтобы их можно было не передавать, когда условие не выполняется.

```rust
#[laravel::input]
pub struct StoreShipment {
    #[validate(required, one_of(["ship", "pickup"]))]
    delivery: String,
    #[validate(required_if(delivery, "ship"))]
    address: Option<String>,
    #[validate(prohibited_if(delivery, "ship"))]
    pickup_notes: Option<String>,
}
```

| Атрибут | Когда поле обязательно или должно быть пустым |
| --- | --- |
| `required_if(delivery, "ship")` | Обязательно, если `delivery` равно `ship` |
| `required_unless(delivery, "pickup")` | Обязательно, если `delivery` отличается от `pickup` |
| `required_with(phone, email)` | Обязательно, если хотя бы одно из указанных полей непустое |
| `required_with_all(phone, email)` | Обязательно, если все указанные поля непустые |
| `required_without(phone, email)` | Обязательно, если хотя бы одно из указанных полей пусто |
| `required_without_all(phone, email)` | Обязательно, если все указанные поля пусты |
| `required_if_accepted(terms)` | Обязательно, если указанное поле [содержит подтверждение](#presence-and-acceptance) |
| `required_if_declined(terms)` | Обязательно, если указанное поле содержит отказ |
| `prohibited_if(delivery, "pickup")` | Должно быть пустым, если `delivery` равно `pickup` |
| `prohibited_unless(delivery, "ship")` | Должно быть пустым, если `delivery` отличается от `ship` |
| `prohibited_if_accepted(terms)` | Должно быть пустым, если указанное поле содержит подтверждение |
| `prohibited_if_declined(terms)` | Должно быть пустым, если указанное поле содержит отказ |
| `prohibits(phone, email)` | Остальные указанные поля должны быть пустыми, если это поле непустое |
| `accepted_if(delivery, "ship")` | Требует подтверждения, если `delivery` равно `ship` |
| `declined_if(delivery, "ship")` | Требует отказа, если `delivery` равно `ship` |

Чтобы проверить, было ли поле передано независимо от его значения, используйте `present_if`, `present_unless`, `present_with`, `present_with_all`, `missing_if`, `missing_unless`, `missing_with` или `missing_with_all`.

Условное правило ссылается на поле в той же структуре, в которой объявлено само. Если форма отправляет список адресов, для каждого адреса проверяется его собственная страна. В этом примере для адреса в США нужно указать штат, а для адреса в Канаде это не требуется.

```rust
#[laravel::input]
pub struct StoreShipments {
    #[validate(required)]
    addresses: Vec<Address>,
}

#[laravel::input]
pub struct Address {
    #[validate(required)]
    country: String,
    #[validate(required_if(country, "US"))]
    state: Option<String>,
}
```

Чтобы проверить поле внутри вложенной структуры, укажите путь к этому полю. Например, для заказа ниже нужен номер телефона, если адрес доставки находится в США.

```rust
#[laravel::input]
pub struct StoreOrder {
    shipping: Address,
    #[validate(required_if(shipping.country, "US"))]
    phone: Option<String>,
}
```

Условное правило ссылается на другое поле по его имени в Rust, даже если в запросе у поля другое имя. Например, клиент на JavaScript может отправить `shippingCountry` и `phoneNumber`, которые атрибут `#[serde(rename_all = "camelCase")]` сопоставляет с полями структуры `shipping_country` и `phone_number`. В правиле по-прежнему указывается `shipping_country`. Каждый сегмент пути к полю проверяется на этапе компиляции, поэтому опечатка в имени поля приведёт к ошибке компиляции.

```rust
#[laravel::input]
#[serde(rename_all = "camelCase")]
pub struct StoreOrder {
    shipping_country: String,
    #[validate(required_if(shipping_country, "US"))]
    phone_number: Option<String>,
}
```

Правила, добавленные из кода, например в [функции `rules`](#adding-rules-from-the-request), работают напрямую с входными данными запроса. Указывайте имена полей в том виде, в каком они приходят в запросе (например, `"phoneNumber"`).

Передайте массив в `prohibited_unless`, чтобы разрешить заполнение поля, когда значение другого поля совпадает с одним из элементов массива.

```rust
#[laravel::input]
pub struct UpdateOrder {
    status: String,
    #[validate(prohibited_unless(status, ["shipped", "delivered"]))]
    tracking_number: Option<String>,
}
```

Значение должно точно совпадать со значением в правиле. Так, правило `required_if(country, "US")` не применяется, если запрос передаёт `"us"`.

При сравнении логических и числовых значений правила допускают разные представления. HTML-формы отправляют все значения как текст, поэтому установленный флажок приходит как `"on"`, а не как `true`. Laravel это учитывает. Правило `required_if(enabled, true)` применяется и когда клиент отправляет в JSON значение `true`, и когда форма отправляет `"on"`. Точно так же правилу `required_if(count, 2)` соответствуют и `2`, и `"2"`.

<a name="nested-objects"></a>
## Вложенные объекты

Иногда запрос группирует связанные поля во вложенные объекты, например для адреса доставки и платёжного адреса при оформлении заказа. Клиент передаёт каждый адрес как объект JSON (`{"shipping": {"city": "Chicago"}}`), а HTML-форма задаёт имена полей адреса с помощью квадратных скобок (`<input name="shipping[city]">`). Laravel приводит оба варианта к одной структуре.

Чтобы валидировать вложенный объект, объявите для него отдельную структуру с атрибутом `#[laravel::input]`, например `Address`. Тогда для поля этого типа (`shipping: Address`) Laravel проверит вложенный объект по правилам структуры `Address`.

```rust
#[laravel::input]
pub struct StoreOrder {
    shipping: Address,
    billing: Option<Address>,
}

#[laravel::input]
pub struct Address {
    #[validate(required, max_length(255))]
    street: String,
    #[validate(required)]
    city: String,
    country: String,
    #[validate(required_if(country, "US"))]
    postal_code: Option<String>,
}
```

Если в адресе доставки не указан город, Laravel вернёт ошибку с ключом `shipping.city`, чтобы форма могла показать её рядом с нужным полем. У поля `billing` тип `Option`, так что покупатель может не указывать платёжный адрес (например, если счёт нужно выставить по адресу доставки). Если платёжный адрес всё же передан в запросе, Laravel проверит его по тем же правилам структуры `Address`.

Достаточно указать, кто может отправлять форму, в структуре `StoreOrder` (например, через `#[validate(anyone)]`). Laravel проверяет структуру `Address` только внутри заказа, поэтому указывать это в ней не нужно.

Если вложенный объект принимается как ассоциативный массив вместо структуры, можно ограничить его ключи правилами `allowed_keys` и `required_keys`. Например, можно разрешить только ключи контакта `name` и `email` и потребовать, чтобы ключ `email` присутствовал всегда, даже если его значение — `null`.

```rust
use std::collections::HashMap;

#[laravel::input]
#[validate(anyone)]
pub struct UpdateContact {
    #[validate(allowed_keys("name", "email"), required_keys("email"))]
    contact: HashMap<String, Option<String>>,
}
```

Значения ассоциативных массивов можно валидировать по отдельности, как элементы списков. Если значениями `HashMap` или `BTreeMap` служат структуры с атрибутом `#[laravel::input]`, каждый элемент проверяется по правилам этой структуры. Конструкция `each(...)` применяет правила к каждому значению в ассоциативном массиве строк, чисел или файлов. Например, если форма отправляет перевод заголовка для каждого языка (`titles[en]`, `titles[fr]`), можно ограничить длину каждого заголовка.

```rust
use std::collections::HashMap;

#[laravel::input]
#[validate(anyone)]
pub struct StorePost {
    #[validate(required, each(required, max_length(255)))]
    titles: HashMap<String, String>,
}
```

Laravel помещает ошибки под ключом значения (например, `titles.fr`).

<a name="validating-lists"></a>
## Валидация списков

Многие формы отправляют списки, например позиции заказа или теги поста. Для поля `Vec` с элементами-структурами, помеченными `#[laravel::input]`, каждый элемент проверяется по правилам структуры. Если список содержит строки или числа, поместите правила для каждого элемента в `each(...)`.

```rust
use crate::models::Product;

#[laravel::input]
pub struct StoreOrder {
    #[validate(required, max_items(50))]
    items: Vec<OrderItem>,
    #[validate(max_items(10), distinct, each(required, max_length(50)))]
    tags: Vec<String>,
}

#[laravel::input]
pub struct OrderItem {
    #[validate(required, exists(Product::id))]
    product_id: i64,
    #[validate(required, min_value(1))]
    quantity: u32,
}
```

Правила вне `each(...)` действуют на весь список, поэтому `required` отклоняет пустой список. Ошибки элемента Laravel возвращает по пути с точками, в котором указан индекс элемента. Например, `items.2.quantity` относится к количеству в третьей позиции, а `tags.3` — к четвёртому тегу. HTML-формы передают списки с помощью квадратных скобок (`tags[]=rust` или `items[0][quantity]=2`), а клиенты, работающие с JSON, передают массивы.

| Атрибут | Условие для списка |
| --- | --- |
| `min_items(1)` | Не менее 1 элемента |
| `max_items(10)` | Не более 10 элементов |
| `distinct` | Нет повторяющихся элементов |
| `distinct(email)` | Нет двух элементов с одинаковым значением `email` |
| `contains(["editor", "reviewer"])` | Содержит все перечисленные значения |
| `doesnt_contain(["admin", "owner"])` | Не содержит ни одного из перечисленных значений |
| `list` | Ключи идут по порядку — `0`, `1`, `2` и так далее |

Тип `Option<Vec<T>>` допускает отсутствие списка, а `Vec<Option<T>>` допускает элементы со значением `null`.

<a name="contains-and-distinct"></a>
### Наличие значений и отсутствие дубликатов

Правила `contains`, `doesnt_contain` и `distinct` сравнивают строки с учётом регистра, а нетипизированные значения JSON — строго. В коллекциях чисел или логических значений, например `Vec<u64>` или `Vec<bool>`, сравниваются числа или логические значения после преобразования к нужному типу. Поэтому `"1"` и `1` считаются одинаковыми.

```rust
#[laravel::input]
pub struct UpdateRoles {
    #[validate(required, contains(["member"]), doesnt_contain(["owner"]), distinct)]
    roles: Vec<String>,
}
```

Иногда нужно, чтобы у элементов списка не совпадали значения только одного поля. Например, если через форму приглашают в команду несколько человек, у двоих может быть одинаковое имя, но у каждого должен быть свой адрес электронной почты. Само по себе правило `distinct` сравнивает элементы целиком и пропустит двух приглашённых с одним адресом и разными именами. Чтобы сравнивать только значения нужного поля, укажите его имя в `distinct`:

```rust
#[laravel::input]
pub struct StoreInvites {
    #[validate(required, max_items(50), distinct(email))]
    invitees: Vec<Invitee>,
}

#[laravel::input]
pub struct Invitee {
    #[validate(required, max_length(255))]
    name: String,
    #[validate(required, email)]
    email: String,
}
```

Если у первого и третьего приглашённых один и тот же адрес, Laravel добавит ошибку к обоим полям (`invitees.0.email` и `invitees.2.email`), чтобы на странице можно было отметить каждое из них. Правило `distinct(email)` пропускает элементы, у которых поле оставлено пустым. Чтобы отдельно проверить уникальность второго поля, добавьте ещё одно правило, например `distinct(email), distinct(phone)`.

<a name="custom-messages-and-labels"></a>
## Собственные сообщения и подписи полей

У каждого встроенного правила есть сообщение на английском (например, «The email field is required.»), в которое подставляется имя поля. Чтобы в сообщении отображалось другое имя (например, «email address» вместо «email»), задайте полю `label`. Чтобы заменить сообщение, добавьте вызов `.message(...)` прямо к правилу.

```rust
#[laravel::input]
pub struct StoreUser {
    #[validate(
        required.message("Please enter your :attribute."),
        email,
        label = "email address",
    )]
    email: String,
}
```

Если адрес не указан, теперь появится сообщение «Please enter your email address.», а если указан неверный адрес — «The email address field must be a valid email address.» Подписи меняют только текст сообщения. Ключ поля в `errors` остаётся прежним. Чтобы показывать сообщения и подписи на языках пользователей, добавьте их переводы, как описано в [руководстве по локализации](localization.md#validation-messages).

Если в сообщении правила упоминается другое поле, для него тоже используется подпись. Например, если у `starts_on` подпись «arrival date», а у `ends_on` — «departure date», при ошибке правила `after(starts_on)` для поля `ends_on` появится сообщение «The departure date field must be a date after arrival date.»

Правила для всего списка (например, `distinct`) задавайте полю, а правила для отдельного элемента помещайте в `each(...)`. В обоих случаях можно задать своё сообщение. Чтобы дать элементам имя, добавьте вызов `.label(...)` к `each(...)`.

```rust
#[laravel::input]
pub struct StoreArticle {
    #[validate(
        max_items(10).message("Choose at most :max tags."),
        distinct.message("Choose a different name for each tag."),
        each(
            required.message("Tag #:position can't be blank."),
            max_length(50).message(":Attribute #:position must be at most :max characters."),
        )
        .label("tag"),
    )]
    tags: Vec<String>,
}
```

В сообщениях доступны следующие подстановки.

| Подстановка | Значение |
| --- | --- |
| `:attribute` | Подпись поля, а если её нет — имя поля словами. Например, `last_name` отображается как «last name» |
| `:Attribute`, `:ATTRIBUTE` | Подпись с прописной первой буквой или целиком прописными буквами |
| `:min`, `:max`, `:digits` | Границы, заданные правилом, или количество цифр |
| `:other`, `:date` | Подпись поля, с которым правило проводит сравнение |
| `:value`, `:values` | Значение или значения, с которыми правило проводит сравнение |
| `:format` | Форматы правила `date_format` |
| `:index`, `:position` | Индекс элемента списка с отсчётом от 0 или позиция с отсчётом от 1 |

Тип поля тоже задаёт проверку значения, даже если правил нет. Например, поле `u32` отклоняет `"two"`, а поле `Uuid` отклоняет текст, который не является UUID. Чтобы заменить сообщение этой проверки, задайте для поля `invalid`. Для элементов списка добавьте вызов `.invalid(...)` к `each(...)`.

```rust
use laravel::str::Uuid;

#[laravel::input]
pub struct StoreTickets {
    #[validate(invalid = "Enter a whole number of tickets.")]
    quantity: u32,
    #[validate(invalid = "That event ID isn't valid.")]
    event_id: Uuid,
}
```

Сообщение `invalid` заменяет только сообщение о том, что значение не подходит по типу поля. Если проверка по объявленному вами правилу (`required`, `max_length` и так далее) завершится ошибкой, правило по-прежнему вернёт своё сообщение.

<a name="custom-rules"></a>
## Собственные правила

Если среди встроенных правил нет нужной проверки, напишите свою. Реализуйте trait `ValidationRule` и укажите правило в `#[validate(...)]`. Регистрировать его нигде не нужно.

```rust
use laravel::validation::{Field, RuleError, ValidationRule};

pub struct Slug;

impl ValidationRule for Slug {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        match field.value.and_then(|value| value.as_str()) {
            Some(value) if value.chars().all(|c| c.is_ascii_lowercase() || c == '-') => Ok(()),
            _ => Err(field.reject("The :attribute field must be a slug.")),
        }
    }
}

#[laravel::input]
pub struct StoreArticle {
    #[validate(required, max_length(100), Slug)]
    slug: String,
}
```

Собственное правило можно записать любым выражением Rust, например `Slug`, `my_package::Slug` или `Slug::new().max_length(50)`. Если вы добавляете это правило в коде (например, в [функции `rules`](#adding-rules-from-the-request)), оберните его в `Rule::custom(Slug)`.

Тип `Field` предоставляет данные, нужные для проверки.

- `value` — переданное значение `InputValue` или `None`, если поле отсутствует. Значение может содержать текст, числа, логические значения, массивы, объекты или загруженные файлы. Собственное правило может получить файл через `value.as_file()` или прочитать текст через `value.as_str()`.
- `name` — путь к полю (например, `items.7.slug`).
- `get("other")` читает другое поле той же структуры. Если запрос не передал это поле, метод возвращает `None`. В списке или ассоциативном массиве адресов `get("country")` читает страну из того же адреса. Чтобы обратиться к вложенному объекту, разделите части пути точками (`get("shipping.country")`).
- `input` содержит все входные данные запроса. Через него можно прочитать поле за пределами текущего объекта, например обратиться из элемента списка к полю верхнего уровня.

И `get`, и `input` используют имена полей в том виде, в каком они пришли в запросе (например, `"shippingCountry"` для структуры с атрибутом `#[serde(rename_all = "camelCase")]`). Оба возвращают значения типа `InputValue`. Правило в примере читает страну из адреса, который проверяет.

```rust
impl ValidationRule for PostalCode {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        let country = field.get("country").and_then(|value| value.as_str());

        // Check the postal code's format for the country...

        Ok(())
    }
}
```

Чтобы принять значение, верните `Ok(())`, а чтобы отклонить — `Err(field.reject(message))`. Laravel заполняет в сообщении вашего правила следующие подстановки.

| Подстановка | Значение |
| --- | --- |
| `:attribute` | Подпись поля или имя поля словами. Например, `postal_code` отображается как «postal code» |
| `:Attribute`, `:ATTRIBUTE` | То же имя с прописной первой буквой или целиком прописными буквами |
| `:index`, `:position` | Индекс элемента списка с отсчётом от 0 или позиция с отсчётом от 1 |

Чтобы добавить собственные подстановки, создайте `Message` и задайте значение каждой подстановки методом `with`. Например, правило `PostalCode` может указать страну, формату которой не соответствует почтовый индекс.

```rust
use laravel::validation::Message;

return Err(field.reject(
    Message::new("The :attribute doesn't match the format for :country.")
        .with("country", country),
));
```

Чтобы заменить сообщение собственного правила для одного поля, добавьте вызов `.message(...)` к правилу так же, как для встроенного правила. В новом сообщении тоже можно использовать подстановки вашего правила.

```rust
#[validate(required, Slug.message("Choose a valid :attribute."))]
slug: String,
```

Как и большинство встроенных правил, собственное правило пропускает отсутствующие поля, пустые строки и `null` в полях, которые допускают это значение. Чтобы проверять и эти значения, возвращайте `true` из метода `implicit` вашего правила.

<a name="deserializing-field-values"></a>
#### Десериализация значений полей

Если правило сравнивает несколько значений в объекте, с помощью `deserialize` можно прочитать объект как структуру. Например, границы диапазона цен могут прийти в виде чисел в JSON или текста из формы. В обоих случаях Laravel прочитает минимум и максимум как целые числа.

```rust
#[derive(Deserialize)]
struct Range {
    min: u32,
    max: u32,
}

struct Ordered;

impl ValidationRule for Ordered {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        let Some(value) = field.value else {
            return Ok(());
        };

        let range = value.deserialize::<Range>()
            .map_err(|_| field.reject("Enter two whole numbers."))?;

        if range.min > range.max {
            return Err(field.reject("The minimum exceeds the maximum."));
        }

        Ok(())
    }
}
```

<a name="async-rules"></a>
### Асинхронные проверки

Правила асинхронны, поэтому могут обращаться к базе данных или отправлять HTTP-запросы и пробрасывать ошибки через `?`. Допустим, приложение хранит в модели `BlockedDomain` домены электронной почты, которые не принимает при регистрации. Правило `unique(BlockedDomain::domain)` сравнило бы со столбцом весь адрес, поэтому следующее правило ищет только часть после `@`.

```rust
use laravel::validation::{Field, RuleError, ValidationRule};

use crate::models::BlockedDomain;

pub struct AllowedEmailDomain;

impl ValidationRule for AllowedEmailDomain {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        let Some((_, domain)) = field
            .value
            .and_then(|value| value.as_str()?.rsplit_once('@'))
        else {
            return Ok(());
        };

        let blocked = BlockedDomain::query()
            .filter(BlockedDomain::domain.eq(domain.to_lowercase()))
            .exists()
            .await?;

        if blocked {
            return Err(field.reject("The :attribute uses a domain we don't accept."));
        }

        Ok(())
    }
}

#[laravel::input]
pub struct Register {
    #[validate(bail, required, email, AllowedEmailDomain)]
    email: String,
}
```

Ставьте менее затратные правила первыми и добавьте `bail`, чтобы не обращаться к базе данных, если ввод уже не прошёл проверку. Ошибка, проброшенная через `?` (например, из-за недоступности базы данных), прерывает валидацию и попадает в обработчик ошибок. К ошибкам полей она не добавляется.

<a name="testing"></a>
## Тестирование

[Тестовый клиент](testing.md) приложения поддерживает assertion для ошибок валидации. Эти assertion читают ошибки из ответа JSON или из сессии после перенаправления.

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn a_post_needs_a_title(app: Application) {
    app.post("/posts")
        .json(json!({ "title": "", "body": "Hello, world." }))
        .await
        .assert_status(422)
        .assert_invalid(&["title"])
        .assert_invalid_messages(&[("title", "required")])
        .assert_valid(&["body"]);
}
```

Метод `assert_invalid_messages` проверяет, что у каждого поля есть ошибка, содержащая заданный текст. Метод `assert_valid(&[])` проверяет полное отсутствие ошибок. На странице с [несколькими формами](#pages-with-several-forms) проверяйте ошибки именованной формы с помощью `assert_invalid_in("login", &["email"])`.

Если форма в браузере не проходит валидацию, пользователь возвращается на страницу, с которой её отправил. Чтобы протестировать форму, отправьте запрос с этой страницы через `from`, а затем проверьте перенаправление, ошибки и входные данные, которые Laravel сохранил в сессии.

```rust
app.post("/posts")
    .from("/posts/create")
    .form([("title", ""), ("body", "Hello, world.")])
    .await
    .assert_redirect_back_with_errors(&["title"])
    .assert_session_has_input("body", "Hello, world.");
```

Подробнее читайте в разделе о [перенаправлении на предыдущую страницу](testing.md#redirecting-back) руководства по тестированию.
