# Локализация

- [Введение](#introduction)
- [Конфигурация](#configuration)
- [Подготовка переводов](#writing-translations)
- [Перевод текста](#translating-text)
    - [Подстановка значений](#replacing-placeholders)
    - [Формы множественного числа](#plurals)
    - [Перевод в шаблонах](#translating-in-templates)
- [Выбор языка запроса](#choosing-the-language-of-a-request)
- [Перевод сообщений Laravel](#translating-laravels-messages)
- [Сообщения валидации](#validation-messages)
    - [Перевод названий полей](#translating-field-labels)
- [Job в queue и письма](#queued-jobs-and-emails)
    - [Сообщения на языке получателя](#recipient-languages)
    - [Темы писем](#mail-subjects)
- [Переводы в пакетах](#package-translations)

<a name="introduction"></a>
## Введение

> [!NOTE]
> В новых приложениях Laravel по умолчанию нет каталога `lang`. Чтобы добавить язык или перевести встроенные сообщения Laravel, создайте этот каталог или выполните команду `laravel lang:publish`.

Средства локализации Laravel позволяют получать строки на разных языках. Это упрощает поддержку нескольких языков во всём приложении: от текста страниц и сообщений об ошибках валидации до уведомлений и писем.

Переводы хранятся в JSON-файлах в каталоге `lang` приложения. Каждому языку, который поддерживает приложение, соответствует свой JSON-файл:

```text
lang/
    es.json
    fr.json
```

В каждом файле английским строкам, которые показывает приложение, сопоставлены их переводы. Например, в `lang/es.json` хранятся переводы на испанский:

```json
{
    "Dashboard": "Tablero",
    "Welcome back, :name!": "¡Bienvenido de nuevo, :name!"
}
```

Чтобы получить переведённую строку, вызовите `lang::get!`. Ключом служит исходный английский текст. Если перевода нет, строка останется на английском:

```rust
use laravel::lang;

let title = lang::get!("Dashboard");
```

<a name="configuration"></a>
## Конфигурация

Язык приложения по умолчанию — `en`. В файле `.env` можно изменить и этот язык, и запасной язык, к которому Laravel обращается, если перевода нет:

```ini
APP_LOCALE=en
APP_FALLBACK_LOCALE=en
```

<a name="writing-translations"></a>
## Подготовка переводов

Имя файла должно соответствовать коду языка: например, `es.json`, `fr.json` или `pt_BR.json` для бразильского португальского. В качестве ключа укажите исходную английскую строку со всеми заполнителями и знаками препинания, а в качестве значения — её перевод:

```json
{
    "Dashboard": "Tablero",
    "Your order has shipped.": "Tu pedido ha sido enviado."
}
```

Если для текущего языка перевод строки отсутствует или пуст, Laravel сначала ищет перевод по коду языка без региона (для `pt_BR` это файл `pt.json`), а затем на языке, заданном в `APP_FALLBACK_LOCALE`. Если ни в одном файле перевода нет, Laravel использует исходный английский текст.

Laravel загружает файлы переводов при запуске приложения, поэтому после их изменения перезапустите сервер. Если файл некорректен, приложение не запустится и выведет сообщение об ошибке с именем этого файла.

Приложение читает эти файлы с диска, поскольку при компиляции они не попадают в исполняемый файл. При deploy на собственные серверы поместите каталог `lang` рядом с исполняемым файлом. Если каталога нет, приложение всё равно запустится, но покажет текст на английском. Подробнее читайте в разделе [«Что разместить на сервере»](deployment.md#what-goes-on-the-server) руководства по deploy.

<a name="translating-text"></a>
## Перевод текста

Передайте английский текст в `lang::get!`, чтобы получить его на текущем языке. После сохранения профиля этот обработчик записывает в сессию переведённое сообщение о статусе для следующего запроса:

```rust
use laravel::lang;
use laravel::prelude::*;

pub async fn update(session: Session) -> Redirect {
    // Save the profile...

    session.flash("status", lang::get!("Your profile has been saved."));

    Redirect::to("/profile")
}
```

<a name="replacing-placeholders"></a>
### Подстановка значений

Заполнители в строках перевода начинаются с `:`, например `:name`. Когда получаете перевод через `lang::get!`, передавайте значение каждого заполнителя именованным аргументом:

```rust
let greeting = lang::get!("Welcome back, :name!", name = user.name);
```

Если заполнитель начинается с заглавной буквы, как `:Name`, первая буква подставленного значения станет заглавной. Если заполнитель целиком написан заглавными, как `:NAME`, заглавными станут все буквы значения:

```rust
// "Welcome, Taylor!"
let greeting = lang::get!("Welcome, :Name!", name = "taylor");

// "Welcome, TAYLOR!"
let shout = lang::get!("Welcome, :NAME!", name = "taylor");
```

В переводе можно располагать заполнители в том порядке, которого требует язык:

```json
{
    ":count items in :folder": "En :folder hay :count elementos"
}
```

<a name="plurals"></a>
### Формы множественного числа

Правила выбора формы множественного числа зависят от языка. Чтобы перевести сообщение, текст которого зависит от числа, передайте в `lang::choice!` это число и английские формы единственного и множественного числа. Laravel автоматически подставит переданное число на место заполнителя `:count`:

```rust
// "1 comment" or "5 comments"...
let comments = lang::choice!(count, ":count comment", ":count comments");
```

Как и в `lang::get!`, можно передавать значения дополнительных заполнителей именованными аргументами после текста во множественном числе:

```rust
let summary = lang::choice!(
    count,
    ":name left :count comment",
    ":name left :count comments",
    name = user.name,
);
```

В JSON-файле нужного языка добавьте запись с английской строкой во множественном числе в качестве ключа. Значением должен быть объект со всеми формами, которые нужны этому языку. Например, в файле переводов на чешский (`lang/cs.json`) можно задать отдельные формы для нуля, единицы, чисел от двух до четырёх (`few`) и чисел начиная с пяти (`other`):

```json
{
    ":count comments": {
        "=0": "Žádné komentáře",
        "one": ":count komentář",
        "few": ":count komentáře",
        "other": ":count komentářů"
    }
}
```

Допустимые ключи соответствуют [категориям множественного числа Unicode](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html): `zero`, `one`, `two`, `few`, `many` и `other`. Достаточно указать категории, которые использует язык перевода, например `one` и `other` для испанского. Всегда добавляйте `other`: эта форма используется по умолчанию, если остальные не подошли.

Чтобы задать особый текст для конкретного числа, добавьте ключ, например `=0`. Это работает и для английских строк, если задать их в `lang/en.json`:

```json
{
    ":count comments": {
        "=0": "No comments yet",
        "one": ":count comment",
        "other": ":count comments"
    }
}
```

<a name="translating-in-templates"></a>
### Перевод в шаблонах

Внутри [шаблона](templates.md) можно получить переведённую строку через функцию `__`, передав значения заполнителей именованными аргументами:

```html
<h1>{{ __("Welcome back, :name!", name=user.name) }}</h1>
```

Для [выбора формы по числу](#plurals) в шаблоне используйте функцию `trans_choice`:

```html
<p>{{ trans_choice(count, ":count comment", ":count comments") }}</p>
```

Переведённый текст экранируется, как и другие значения в шаблоне. Поэтому имя пользователя не может добавить на страницу HTML-разметку.

<a name="choosing-the-language-of-a-request"></a>
## Выбор языка запроса

При получении запроса его язык берётся из настройки `APP_LOCALE`. Чтобы ответить посетителю на другом языке, вызовите `lang::set_locale` до запуска обработчика. Выбранный язык действует только в рамках текущего запроса, поэтому запросы, которые обрабатываются одновременно, не влияют на язык друг друга.

Обычно язык подбирают по заголовку `Accept-Language`, который присылает браузер. Для этого используют `request.preferred_locale()`. Метод сопоставляет значения заголовка с `APP_LOCALE` и файлами переводов в каталоге `lang`. Например, если браузер запрашивает `es-MX`, метод автоматически подберёт `lang/es.json`. Чтобы подбирать язык для каждого запроса, создайте middleware в `src/http/middleware/localize.rs`:

```rust
use laravel::http::{Next, Request, Response, middleware};
use laravel::lang;

#[middleware]
pub async fn localize(request: Request, next: Next) -> Response {
    lang::set_locale(request.preferred_locale());

    next.run(request).await
}
```

Затем добавьте его к глобальным middleware в `src/app.rs`, чтобы он выполнялся для каждого запроса:

```rust
.with_middleware(|middleware, _| {
    middleware.append(localize);
})
```

Если пользователи выбирают язык в настройках, используйте этот язык. Его можно взять, например, из столбца `locale` таблицы `users`. Чтобы узнать текущий язык, например для атрибута `lang` тега `<html>` на странице, вызовите `lang::locale()`:

```rust
let locale = lang::locale();
```

<a name="translating-laravels-messages"></a>
## Перевод сообщений Laravel

В Laravel есть встроенные сообщения, например для ошибок валидации, неудачных попыток входа, ссылок для пагинации и писем для сброса пароля. Чтобы записать эти строки в файл для перевода, выполните команду `lang:publish` с кодом языка:

```shell
laravel lang:publish es
```

Команда добавит в `lang/es.json` все сообщения, оставив значения для перевода пустыми. Если файла ещё нет, команда его создаст. Пока вы не перевели сообщение, оно будет отображаться на запасном языке или на английском.

После обновления Laravel выполните команду ещё раз, чтобы добавить новые сообщения. Команда сортирует записи в файле по алфавиту и сохраняет все написанные вами переводы.

<a name="validation-messages"></a>
## Сообщения валидации

Сообщения об ошибках [валидации](validation.md) переводятся в тех же JSON-файлах, что и остальные строки приложения. Команда `laravel lang:publish <locale>` добавит в файл нужного языка все встроенные шаблоны сообщений валидации. Вам останется заполнить переводы, не разыскивая и не переписывая шаблоны вручную:

```json
{
    "The :attribute field is required.": "El campo :attribute es obligatorio.",
    "The :attribute field must be accepted.": "El campo :attribute debe ser aceptado."
}
```

Для текстов, заданных на английском через `.message(...)` или через `field.reject(...)` в собственном правиле, ключом перевода тоже служит исходная английская строка. Поэтому [собственные сообщения и названия полей](validation.md#custom-messages-and-labels), которые вы задаёте на английском, работают на всех языках:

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

```json
{
    "Please enter your :attribute.": "Por favor, ingresa tu :attribute.",
    "email address": "correo electrónico"
}
```

<a name="translating-field-labels"></a>
### Перевод названий полей

Если поле не проходит проверку по правилу валидации, Laravel подставляет в сообщение об ошибке отображаемое имя поля вместо заполнителя `:attribute`. По умолчанию это имя состоит из слов идентификатора поля. Например, имя `"last name"` получается из `last_name`. Если вы задали имя через `label = "..."`, Laravel использует его, например `"email address"`.

Пока имя поля не переведено, в испанском сообщении об ошибке останется английское имя, например `"El campo email address es obligatorio."`. Чтобы перевести и имена полей, добавьте каждое английское имя в JSON-файл отдельным ключом:

```json
{
    "The :attribute field is required.": "El campo :attribute es obligatorio.",
    "email address": "correo electrónico",
    "last name": "apellido"
}
```

Laravel переводит шаблон сообщения и имя поля по отдельности, а затем подставляет переведённое имя вместо `:attribute`. Теперь, если поле с адресом электронной почты не заполнено, сообщение будет таким: `"El campo correo electrónico es obligatorio."`.

<a name="queued-jobs-and-emails"></a>
## Job в queue и письма

Письма и уведомления переводятся на язык запроса, при обработке которого их отправили. Каждый job выполняется на языке, который действовал в момент его отправки. Это относится и к письмам от самого Laravel, например со ссылками для [сброса пароля](passwords.md) или [подтверждения адреса электронной почты](verification.md).

<a name="recipient-languages"></a>
### Сообщения на языке получателя

Laravel позволяет отправлять письма и [уведомления](notifications.md) на языке, отличном от текущего языка запроса. При постановке сообщения в queue выбранный язык сохраняется. Вызовите метод `locale` в цепочке отправки. Laravel переключится на указанный язык на время подготовки mailable или уведомления, а затем вернётся к языку запроса:

```rust
use laravel::{mail, notification};

mail::to(&user)
    .locale("es")
    .queue(OrderShipped { order_id: order.id })
    .await?;

notification::to(&user)
    .locale("es")
    .queue(InvoicePaid { invoice })
    .await?;
```

Laravel переключается на язык получателя только на время формирования сообщения. Поэтому переводите текст в шаблоне mailable, в его методе `build` или в методах каналов уведомления (например, `to_mail` и `to_sms`), а не в обработчике, который ставит сообщение в queue:

```rust
use laravel::lang;
use laravel::mail::{Mailable, Message};

impl Mailable for OrderShipped {
    fn build(&self) -> laravel::Result<Message> {
        Ok(Message::new()
            .subject(lang::get!("Order #:id has shipped", id = self.order_id))
            .text(lang::get!("Your order is on the way.")))
    }
}
```

<a name="user-preferred-locales"></a>
#### Предпочтительный язык пользователя

Приложение может хранить предпочтительный язык в учётной записи пользователя. Укажите его при преобразовании объекта пользователя в почтовый адрес `Address`. Тогда Laravel будет автоматически использовать этот язык для всех писем пользователю:

```rust
use laravel::mail::Address;

impl From<&User> for Address {
    fn from(user: &User) -> Self {
        Address::new(&user.email)
            .with_name(&user.name)
            .with_locale(&user.locale)
    }
}
```

Если вы уже указали язык через `with_locale` в объекте `Address` пользователя, вызывать `locale` при каждой отправке больше не нужно:

```rust
mail::to(&user)
    .queue(OrderShipped { order_id: order.id })
    .await?;
```

Для уведомлений по электронной почте язык берётся из `Address`, который возвращает `mail_address`. Для других каналов, например SMS, реализуйте метод `preferred_locale` в trait получателя для этого канала:

```rust
use laravel::notification::ReceivesSms;
use laravel::sms::PhoneNumber;

impl ReceivesSms for User {
    fn sms_number(&self) -> Option<PhoneNumber> {
        self.phone.as_deref().map(PhoneNumber::new)
    }

    fn preferred_locale(&self) -> Option<String> {
        Some(self.locale.clone())
    }
}
```

Если у уведомления несколько получателей, каждый получит его на своём предпочтительном языке. При отправке одного письма нескольким получателям Laravel использует их предпочтительный язык только в том случае, если он у всех совпадает.

<a name="mail-subjects"></a>
### Темы писем

Темы писем, заданные в атрибуте `#[mail(subject = "...")]` у mailable, переводятся автоматически. Добавьте строку темы в свой JSON-файл без изменений, включая заполнители в фигурных скобках:

```json
{
    "Order #{order_id} has shipped": "El pedido #{order_id} ha sido enviado"
}
```

Тему письма можно также [сформировать в методе mailable](mail.md#writing-mailables). Метод выполняется на языке письма, поэтому в нём можно вызывать `lang::get!` и `lang::choice!`.

<a name="package-translations"></a>
## Переводы в пакетах

[Пакет](packages.md) может поставляться с собственными файлами переводов. Поместите JSON-файлы пакета в его каталог `lang` и зарегистрируйте их в service provider пакета с помощью `laravel::embed!`, чтобы они вошли в скомпилированный исполняемый файл:

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

pub struct InspireServiceProvider;

impl ServiceProvider for InspireServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.translations(laravel::embed!("lang"));
    }
}
```

Если в файлах приложения есть перевод той же строки, Laravel отдаёт ему приоритет. Так можно изменить формулировку из пакета без правок самого пакета.
