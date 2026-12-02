# Прелюдия

- [Введение](#introduction)
- [Что входит в прелюдию](#what-the-prelude-includes)
- [Как импортировать остальное](#importing-everything-else)
- [Прелюдия для тестирования](#the-testing-prelude)

<a name="introduction"></a>
## Введение

В большинстве файлов приложения используется один и тот же небольшой набор типов Laravel: запросы, ответы, перенаправления, маршрутизатор и представления. Чтобы не импортировать каждый по отдельности, можно импортировать прелюдию Laravel в начале файла:

```rust
use laravel::prelude::*;

#[laravel::input]
pub struct Rename {
    name: Option<String>,
}

pub async fn store(request: Request) -> laravel::Result<Redirect> {
    let name = request.parse::<Rename>()?.name.or_abort(422)?;

    // ...

    Ok(Redirect::back())
}
```

Большинство примеров в документации рассчитано на то, что прелюдия уже импортирована.

<a name="what-the-prelude-includes"></a>
## Что входит в прелюдию

В прелюдию входят типы, которые используются в большинстве обработчиков и файлов маршрутов:

- `Request`, `Response`, `Redirect`, `Json`, `Query` и `StatusCode`
- `Router` и `Params` для маршрутов
- `Session`, `Inject` и `Application`
- `Valid` для [валидированных входных данных](validation.md#validation-quickstart) и `Authenticated` для [вошедшего пользователя](authentication.md#retrieving-the-logged-in-user)
- Макросы `route!` и `redirect!` для [URL маршрутов](urls.md#urls-for-routes) и [перенаправлений](responses.md#redirecting-to-routes)
- Функция `view` и макрос `data!` для [представлений](views.md)
- Макросы derive `Enum` и `Newtype` для собственных перечислений и структур с одним полем, которые используются в [столбцах моделей](models.md#enum-columns) и [полях форм](validation.md#enum-and-id-fields)

Прелюдия также добавляет методы к типам, которыми вы уже пользуетесь:

- `context` и `with_context` у результатов для [добавления контекста к ошибкам](errors.md#adding-context)
- `or_abort` у необязательных значений
- `can` и `authorize` для [авторизации](authorization.md#checking-abilities)
- `features` для работы с [feature flag](feature-flags.md#checking-features)
- `Rule::unique` и `Rule::exists` для [правил валидации по базе данных](validation.md#database-records)
- [Helper для строк](strings.md), например `snake`, и [helper для дат](time.md), например `is_past`
- Промежутки времени, например `5.minutes()`
- `with_cookie` и `without_cookie` у ответов
- `load` у списка моделей и `with` у отношения для [жадной загрузки](model-relationships.md#eager-loading)

Эти методы определены в соответствующих trait, поэтому они доступны только в файлах, где импортирована прелюдия. Если компилятор сообщает, что метода вроде `or_abort` нет, проверьте импорты в файле.

<a name="importing-everything-else"></a>
## Как импортировать остальное

Всё остальное импортируйте из соответствующих модулей, например `laravel::foundation::ServiceProvider` или `laravel::view::View`. В первом примере каждого раздела документации приведены нужные импорты. В следующих примерах предполагается, что они уже есть.

Типы Laravel `Result` и `Error` оставлены за пределами прелюдии, чтобы эти имена по-прежнему обозначали типы Rust. Используйте полные имена `laravel::Result` и `laravel::Error`, как в примере с обработчиком выше.

<a name="the-testing-prelude"></a>
## Прелюдия для тестирования

В тестах вместо обычной прелюдии импортируйте прелюдию для тестирования. В неё входит всё из обычной прелюдии и средства для проверки работы приложения:

- `get`, `post` и другие методы для отправки запросов к приложению
- `command` для запуска консольных команд
- `assert_database_has` и другие assertion для проверки базы данных
- Макрос `json!` для тел запросов в формате JSON и для assertion

Одного импорта достаточно, чтобы отправить запрос из теста и проверить, какие данные сохранило приложение:

```rust
use laravel::testing::prelude::*;

#[laravel::test]
async fn messages_can_be_posted(app: Application) {
    app.post("/messages")
        .json(json!({ "body": "Hello!" }))
        .await
        .assert_redirect();

    app.assert_database_has("messages", json!({ "body": "Hello!" })).await;
}
```

Когда будете готовы писать свои тесты, обратитесь к [руководству по тестированию](testing.md). В нём разобраны все возможности тестового клиента. Вы узнаете, как действовать от имени вошедшего пользователя, проверять базу данных, включать fake для HTTP-запросов и переводить время.
