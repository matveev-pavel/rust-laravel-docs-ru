# Представления

- [Введение](#introduction)
- [Создание и рендеринг представлений](#creating-and-rendering-views)
    - [Вложенные каталоги представлений](#nested-view-directories)
    - [Проверка существования представления](#determining-if-a-view-exists)
    - [Рендеринг представления в строку](#rendering-a-view-to-a-string)
- [Передача данных в представления](#passing-data-to-views)
    - [Общие данные для всех представлений](#sharing-data-with-all-views)
    - [Передача разметки](#passing-markup)
    - [Передача значений MiniJinja](#passing-minijinja-values)
- [Рендеринг фрагментов](#rendering-fragments)
- [Перезагрузка и deploy представлений](#reloading-views)
- [Представления из пакетов](#views-from-packages)
- [Другие шаблонизаторы](#other-template-engines)
- [Тестирование представлений](#testing-views)

<a name="introduction"></a>
## Введение

Возвращать из обработчиков маршрутов целые HTML-документы в виде строк неудобно. Представления позволяют вынести HTML в отдельные файлы в `resources/views`. Тогда обработчики занимаются только загрузкой данных, нужных странице.

Представления Laravel — это [шаблоны](templates.md) с синтаксисом [Jinja](https://jinja.palletsprojects.com). При выводе все значения автоматически экранируются по правилам HTML. Например, простое представление с приветствием в файле `resources/views/greeting.html` выглядит так:

```html
<!-- resources/views/greeting.html -->

<html>
    <body>
        <h1>Hello, {{ name }}</h1>
    </body>
</html>
```

В новых приложениях Laravel большую часть интерфейса строят на [Inertia](inertia.md) и React. Эта связка лучше всего подходит для интерактивных веб-приложений. Представления по-прежнему полезны для HTML-страниц с серверным рендерингом, в том числе с такими инструментами, как [HTMX](https://htmx.org). Они также пригодятся для [корневого представления](inertia.md#the-root-view) Inertia и для [писем](mail.md) в формате HTML.

> [!NOTE]
> Подробнее о синтаксисе шаблонов, включая циклы, макеты, фильтры и компоненты, читайте в [руководстве по шаблонам](templates.md).

<a name="creating-and-rendering-views"></a>
## Создание и рендеринг представлений

Чтобы создать представление, поместите файл с расширением `.html` в каталог `resources/views`. Затем верните представление из обработчика с помощью функции `view`.

```rust
use laravel::prelude::*;
use laravel::view::View;

pub async fn show() -> View {
    view("greeting", data! { name => "James" })
}
```

Первый аргумент — имя представления, то есть его путь внутри `resources/views` без расширения `.html`. Второй аргумент — данные для шаблона. Если представлению данные не нужны, передайте `()`, как в примере `view("about", ())`.

Если представление не существует или обращается к переменной, которую ему не передали, Laravel вернёт ошибку `500`. В [режиме отладки](errors.md#debug-mode) на странице ошибки будут указаны файл шаблона и номер строки.

Если статической странице не нужны логика в обработчике и собственные данные, зарегистрируйте её напрямую с помощью [`route.view("/about", "about")`](routing.md#view-and-inertia-routes).

<a name="nested-view-directories"></a>
### Вложенные каталоги представлений

Представления можно размещать в подкаталогах `resources/views`. Чтобы обратиться к вложенному представлению, используйте точечную нотацию. Например, представление `resources/views/admin/profile.html` рендерится по имени `admin.profile`.

```rust
view("admin.profile", data! { name => "Taylor" })
```

В шаблонах к другим вложенным представлениям обращаются в той же точечной нотации, например `{% extends "layouts.app" %}`.

<a name="determining-if-a-view-exists"></a>
### Проверка существования представления

Чтобы проверить, существует ли представление, перед рендерингом вызовите `laravel::view::exists`. Функция ищет и среди представлений приложения, и среди тех, что зарегистрированы [пакетами](#views-from-packages).

```rust
if laravel::view::exists("admin.profile") {
    // ...
}
```

<a name="rendering-a-view-to-a-string"></a>
### Рендеринг представления в строку

Иногда отрендеренный HTML представления нужен в виде строки, а не HTTP-ответа. Например, строка пригодится, чтобы сохранить сформированный отчёт в [файловое хранилище](filesystem.md). Вызовите `render()`, чтобы получить значение типа `Html`, затем преобразуйте его в `String` с помощью `into_string()`.

```rust
use laravel::prelude::*;
use laravel::storage;

pub async fn store() -> laravel::Result<Redirect> {
    let html = view("reports.summary", data! { month => "October", orders => 42 }).render()?;

    storage::put("reports/october.html", html.into_string()).await?;

    Ok(Redirect::to("/reports"))
}
```

<a name="passing-data-to-views"></a>
## Передача данных в представления

Чтобы передать переменные в представление, используйте макрос `data!`. Укажите локальную переменную, чтобы передать её под собственным именем, или задайте другой ключ с помощью `name => value`. Каждая запись становится переменной шаблона. Поэтому представление в примере может перебрать элементы `users` в цикле и вывести `{{ title }}`.

```rust
use laravel::prelude::*;
use laravel::view::View;

use crate::models::User;

pub async fn index() -> laravel::Result<View> {
    let users = User::all().await?;

    Ok(view("users.index", data! { users, title => "Users" }))
}
```

Можно также передать любую структуру с derive `Serialize`. Каждое поле структуры станет переменной шаблона. Структура особенно полезна, если одно и то же представление рендерят несколько обработчиков. Компилятор проверит, что каждый из них передаёт все обязательные поля.

```rust
#[derive(Serialize)]
struct UserList {
    title: &'static str,
    users: Vec<User>,
}

pub async fn index() -> laravel::Result<View> {
    let users = User::all().await?;

    Ok(view("users.index", UserList { title: "Users", users }))
}
```

<a name="sharing-data-with-all-views"></a>
### Общие данные для всех представлений

Если всем представлениям приложения нужно одно и то же значение, например адрес электронной почты службы поддержки, задайте его глобально в `with_views` в файле `src/app.rs`.

```rust
use laravel::foundation::ApplicationBuilder;
use laravel::prelude::*;

pub fn configure() -> ApplicationBuilder {
    Application::configure()
        // ...
        .with_views(|views, config| {
            views.share("support_email", config.mail.from.email());
        })
}
```

Пакет может передать общие данные всем представлениям, вызвав `app.views().share(...)` в методе `register` своего service provider.

Значения, которые зависят от запроса, например вошедшего пользователя, передавайте через `laravel::view::share` внутри [middleware](middleware.md). Переданное значение получат только представления, отрендеренные при обработке этого запроса.

```rust
use laravel::http::{Next, Request, Response, middleware};

use crate::models::User;

#[middleware]
pub async fn share_user(request: Request, next: Next) -> laravel::Result<Response> {
    let user: Option<User> = request.user().await?;

    laravel::view::share("user", user);

    Ok(next.run(request).await)
}
```

Если переменная с одним и тем же именем задана в нескольких местах, Laravel сначала берёт данные, переданные напрямую в `view(...)`, затем общие данные текущего запроса и в последнюю очередь общие данные всех представлений.

<a name="passing-markup"></a>
### Передача разметки

Шаблоны экранируют все значения при выводе, поэтому HTML, сформированный в обработчике, отобразится как обычный текст. Чтобы отрендерить доверенную HTML-разметку, оберните её с помощью `Html::raw` и передайте через `with_html`. Например, так можно вывести содержимое поста, преобразованное из Markdown с помощью crate [`markdown`](https://docs.rs/markdown).

```rust
use laravel::prelude::*;
use laravel::view::{Html, View};

use crate::models::Post;

pub async fn show(post: Post) -> View {
    let body = Html::raw(markdown::to_html(&post.body));

    view("posts.show", data! { post }).with_html("body", body)
}
```

`markdown::to_html` экранирует всю HTML-разметку, вставленную напрямую в исходный Markdown, поэтому этот пример безопасен даже для постов, написанных пользователями.

> [!WARNING]
> Никогда не передавайте недоверенные входные данные пользователя напрямую в `Html::raw` без предварительного экранирования или очистки. Неэкранированный HTML будет отрендерен как есть, что может привести к атакам с использованием межсайтового скриптинга (XSS).

<a name="passing-minijinja-values"></a>
### Передача значений MiniJinja

Обычно Laravel сериализует данные представления в JSON, и шаблоны получают обычные словари, списки и примитивные значения. Чтобы шаблон мог работать с динамическим [`Object`](https://docs.rs/minijinja/latest/minijinja/value/trait.Object.html) из MiniJinja (например, со структурой, которая по запросу вычисляет значения свойств или предоставляет методы), передайте [`minijinja::Value`](https://docs.rs/minijinja/latest/minijinja/value/struct.Value.html) напрямую через `with_value`:

```rust
use std::sync::Arc;

use laravel::prelude::*;
use laravel::view::View;
use laravel::view::minijinja::value::{Object, Value, from_args};
use laravel::view::minijinja::{Error, ErrorKind, State};

#[derive(Debug)]
struct Entry {
    slug: String,
}

impl Object for Entry {
    fn call_method(
        self: &Arc<Self>,
        _state: &State<'_, '_>,
        method: &str,
        args: &[Value],
    ) -> Result<Value, Error> {
        match method {
            "url" => {
                let (section,): (&str,) = from_args(args)?;

                Ok(Value::from(format!("/{section}/{}", self.slug)))
            }
            _ => Err(Error::from(ErrorKind::UnknownMethod)),
        }
    }
}

pub async fn show() -> View {
    let entry = Entry { slug: "hello".into() };

    view("entries.show", ()).with_value("entry", Value::from_object(entry))
}
```

Теперь метод можно вызвать напрямую из самого шаблона, его макета или подключаемых шаблонов:

```html
<!-- resources/views/entries/show.html -->

<a href="{{ entry.url('blog') }}">Read post</a>
```

Значения, переданные через `with_value`, имеют приоритет над обычными данными и разметкой с тем же именем. Эти значения специфичны для MiniJinja, поэтому они не попадают в сериализованные данные представления и недоступны для таких assertion, как `assert_view_has`.

<a name="rendering-fragments"></a>
## Рендеринг фрагментов

Иногда в ответ на запрос достаточно вернуть один фрагмент страницы, например при обновлении списка результатов поиска по мере ввода. Чтобы не дублировать разметку в отдельном шаблоне, отрендерите один именованный блок существующего представления. В примере ниже список помещён в блок `results`.

```html
<!-- resources/views/users/index.html -->

{% extends "layouts.app" %}

{% block content %}
    <form method="GET" action="/users">
        <input type="search" name="q">
        <button type="submit">Search</button>
    </form>

    <ul id="results">
        {% block results %}
            {% for user in users %}
                <li>{{ user.name }}</li>
            {% endfor %}
        {% endblock %}
    </ul>
{% endblock %}
```

Вызовите метод `fragment` у `View`, чтобы отрендерить только блок `results`.

```rust
use laravel::prelude::*;
use laravel::view::View;

use crate::models::User;

#[laravel::query]
pub struct Search {
    #[default]
    q: String,
    fragment: Option<String>,
}

pub async fn results(Query(search): Query<Search>) -> laravel::Result<View> {
    let users = User::query().filter(User::name.contains(&search.q)).get().await?;

    Ok(view("users.index", data! { users }).fragment("results"))
}
```

Если один обработчик отвечает и за загрузку всей страницы, и за частичное обновление, вызовите `fragment_if`. Если условие выполняется, метод отрендерит только указанный блок.

```rust
pub async fn index(Query(search): Query<Search>) -> laravel::Result<View> {
    let users = User::query().filter(User::name.contains(&search.q)).get().await?;

    let partial = search.fragment.as_deref() == Some("results");

    Ok(view("users.index", data! { users }).fragment_if(partial, "results"))
}
```

Теперь по `/users?q=Alice` будет отрендерена вся страница, а по `/users?q=Alice&fragment=results` — только блок `results`. Ваш код на JavaScript сможет подставить его в `#results`.

<a name="reloading-views"></a>
## Перезагрузка и deploy представлений

В [режиме отладки](configuration.md#debug-mode) Laravel при каждом рендеринге заново загружает шаблоны с диска. Изменения видны сразу после обновления страницы в браузере. Вне режима отладки Laravel компилирует каждое представление при первом рендеринге и хранит его до перезапуска приложения.

Приложение читает представления из `resources/views` во время выполнения, а не встраивает их в исполняемый файл. Поэтому при deploy на собственные серверы поместите `resources/views` рядом со скомпилированным исполняемым файлом по [базовому пути](configuration.md#the-base-path) приложения. При deploy в [Laravel Cloud](https://laravel.com/cloud) это происходит автоматически.

<a name="views-from-packages"></a>
## Представления из пакетов

[Пакет](packages.md), который предоставляет страницы или письма, встраивает свои шаблоны в исполняемый файл с помощью `laravel::embed!`. Затем его service provider регистрирует шаблоны в пространстве имён через `app.views()`.

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

pub struct BillingServiceProvider;

impl ServiceProvider for BillingServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.views().namespace("billing", laravel::embed!("resources/views"));
    }
}
```

Чтобы обратиться к представлению из пакета, укажите префикс `namespace::`. Например, `billing::invoice` указывает на файл `resources/views/invoice.html` в пакете. Чтобы переопределить представление пакета в своём приложении, поместите свой шаблон в `resources/views/vendor/billing/invoice.html`. Laravel сначала проверит этот файл и только при его отсутствии возьмёт встроенную копию из пакета.

`namespace` также принимает путь к каталогу, если часть представлений приложения нужно хранить вне `resources/views`. Например, можно указать `views.namespace("mail", "resources/mail")` внутри `with_views`.

<a name="other-template-engines"></a>
## Другие шаблонизаторы

Laravel рендерит шаблоны с расширением `.html` с помощью [MiniJinja](https://docs.rs/minijinja). Чтобы добавить поддержку файлов с другим расширением, например `.md`, реализуйте trait `laravel::view::Engine` и зарегистрируйте шаблонизатор в service provider.

```rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;
use laravel::view::{Engine, Html, Template};

pub struct Markdown;

impl Engine for Markdown {
    fn render(&self, template: &Template<'_>) -> laravel::Result<Html> {
        Ok(Html::raw(markdown::to_html(&template.source()?)))
    }
}

pub struct MarkdownServiceProvider;

impl ServiceProvider for MarkdownServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.views().engine("md", Markdown);
    }
}
```

Все представления с этим расширением теперь будет рендерить ваш шаблонизатор. Так, вызов `view("about", ())` отрендерит шаблон `resources/views/about.md`.

<a name="testing-views"></a>
## Тестирование представлений

В [HTTP-тестах](testing.md) можно проверить, какое представление Laravel отрендерил для ответа, и посмотреть переданные в него данные.

```rust
use laravel::model::create;
use laravel::testing::prelude::*;

use crate::models::User;

#[laravel::test]
async fn the_users_page_lists_users(app: Application) -> laravel::Result<()> {
    create!(User { name: "Taylor", email: "taylor@laravel.com", password: "password" }).await?;

    app.get("/users")
        .await
        .assert_view_is("users.index")
        .assert_view_has("users.0.name", "Taylor")
        .assert_view_where("users", |users: Vec<User>| users.len() == 1);

    Ok(())
}
```

Методы `assert_view_has`, `assert_view_missing`, `assert_view_present` и `assert_view_where` поддерживают точечную нотацию и проверяют данные, переданные напрямую в `view(...)`. [Общие данные](#sharing-data-with-all-views), доступные всем представлениям, эти методы не проверяют. Чтобы проверить содержимое самого HTML после рендеринга, используйте `assert_see`.
