# Шаблоны

- [Введение](#introduction)
- [Вывод данных](#displaying-data)
    - [Экранирование](#escaping)
    - [Отсутствующие данные](#missing-data)
    - [Передача данных в скрипты](#passing-data-to-scripts)
    - [Блоки без обработки](#raw-blocks)
    - [Комментарии](#comments)
- [Выражения](#expressions)
    - [Значения, поля и элементы](#values-fields-and-items)
    - [Операторы](#operators)
- [Управляющие конструкции](#control-structures)
    - [Условные блоки](#if-statements)
    - [Проверка значений](#checking-values)
    - [Циклы](#loops)
    - [Переменная цикла](#the-loop-variable)
    - [Присваивание значений переменным](#setting-variables)
- [Макеты](#layouts)
    - [Подключение представлений](#including-views)
- [Компоненты на основе макросов](#components-with-macros)
    - [Атрибуты компонентов](#component-attributes)
- [Helper Laravel](#laravels-helpers)
    - [Подключение ассетов через Vite](#assets-with-vite)
    - [URL](#urls)
    - [Метаданные страницы](#head-metadata)
    - [Формы и CSRF](#forms-and-csrf)
    - [Ошибки валидации и ранее введённые данные](#validation-errors-and-old-input)
    - [Данные сессии](#session-data)
- [Фильтры](#filters)
    - [Доступные фильтры](#available-filters)
    - [Собственные фильтры и функции](#custom-filters-and-functions)
- [Функции](#functions)
- [Управление пробельными символами](#whitespace-control)
- [Отладка шаблонов](#debugging-templates)

<a name="introduction"></a>
## Введение

В [представлениях](views.md) Laravel используется синтаксис шаблонов [Jinja](https://jinja.palletsprojects.com), а за рендеринг отвечает [MiniJinja](https://docs.rs/minijinja). Выражения, условия, циклы, переиспользуемые макеты, фильтры и компоненты на основе макросов помогают писать чистый и выразительный HTML.

> [!NOTE]
> Где хранятся файлы представлений и как обработчики передают в них данные, описано в [руководстве по представлениям](views.md). Полный справочник по языку шаблонов есть в [документации по синтаксису MiniJinja](https://docs.rs/minijinja/latest/minijinja/syntax/index.html).

<a name="displaying-data"></a>
## Вывод данных

Чтобы вывести данные, переданные в представление, заключите имя переменной в двойные фигурные скобки. Например, обработчик возвращает `view("welcome", data! { name => "Samantha" })`, а шаблон выводит `name`.

```html
<h1>Hello, {{ name }}</h1>
```

В фигурных скобках можно использовать любое [выражение](#expressions), в том числе с [фильтром](#filters) для преобразования значения.

```html
Hello, {{ name|upper }}. You have {{ orders|length }} orders.
```

В каждом представлении также доступны `app_name` и `app_url`. Их значения берутся из `APP_NAME` и `APP_URL`. Обработчик может передать своё значение для `app_name` или `app_url`, и тогда оно заменит значение по умолчанию.

<a name="escaping"></a>
### Экранирование

Все значения, которые выводятся через `{{ ... }}`, автоматически экранируются для HTML. Если во введённых пользователем данных есть теги `<script>`, браузер покажет их как обычный текст и не выполнит скрипт. При значении `None` ничего не выводится, а логические значения выводятся как `true` или `false` (например, `aria-expanded="{{ open }}"`).

Чтобы вывести доверенный HTML без экранирования, примените фильтр `safe`.

```html
<article>{{ post.body_html|safe }}</article>
```

> [!WARNING]
> Применяйте `safe` только к HTML, которому доверяете. Через неэкранированные данные пользователь может внедрить скрипт на страницу. Если обработчик формирует доверенный HTML, лучше передать его через [`with_html`](views.md#passing-markup).

Списки и словари выводятся в отладочном виде (`["a", "b"]`). Чтобы получить из списка читаемую строку, объедините элементы фильтром `join`, как в примере `{{ tags|join(", ") }}`.

<a name="missing-data"></a>
### Отсутствующие данные

Если обратиться к переменной, которую не передали в представление, или попытаться перебрать её элементы в цикле, рендеринг завершится ошибкой. Пустая строка в таком случае не выводится. Чтобы узнать, передана ли переменная, используйте `is defined`.

```html
{% if user is defined %}
    Hello, {{ user.name }}
{% else %}
    Hello, guest
{% endif %}
```

Проверка `is defined` считает значение `None` определённым. Условие `{% if user is defined and user is not none %}` подходит для случаев, когда переменная может отсутствовать или иметь значение `None`. Подойдёт и простое условие `{% if user %}`. Учтите, что для пустой строки, нуля и пустого списка оно тоже даёт `false`.

Чтобы задать значение по умолчанию для отсутствующей переменной, используйте фильтр `default`.

```html
<title>{{ title|default(app_name) }}</title>
```

<a name="passing-data-to-scripts"></a>
### Передача данных в скрипты

Клиентскому JavaScript иногда нужны данные от обработчика, например точки для графика. Фильтр `js` безопасно сериализует значения внутри тегов `<script>` и в значениях HTML-атрибутов, заключённых в кавычки (например, `x-data` в Alpine). Всегда заключайте значение атрибута в кавычки.

```html
<div x-data="{ points: {{ points|js }} }"></div>

<script>
    const points = {{ points|js }};
</script>
```

> [!WARNING]
> Никогда не используйте `tojson` в значении HTML-атрибута, заключённом в двойные кавычки. Фильтр `tojson` не экранирует двойные кавычки, поэтому кавычка в данных пользователя может преждевременно закрыть значение атрибута. Используйте `js` или заключите значение с `tojson` в одинарные кавычки (`data-points='{{ points|tojson }}'`).

<a name="raw-blocks"></a>
### Блоки без обработки

Некоторые библиотеки для фронтенда тоже используют синтаксис `{{ ... }}`. Чтобы MiniJinja вывела такую разметку без изменений, оберните её в блок `raw`.

```html
{% raw %}
    <div>Hello, {{ name }}.</div>
{% endraw %}
```

<a name="comments"></a>
### Комментарии

Комментарии шаблона удаляются при рендеринге и никогда не попадают в итоговый HTML.

```html
{# This comment won't be in the page. #}
```

<a name="expressions"></a>
## Выражения

<a name="values-fields-and-items"></a>
### Значения, поля и элементы

Строки можно заключать в одинарные или двойные кавычки. Для списков и словарей используется синтаксис, похожий на JSON.

```html
{{ "Hello" }} {{ 'world' }} {{ 42 }} {{ 3.14 }} {{ true }} {{ none }}

{% set colors = ["red", "green"] %}
{% set sizes = {"small": 12, "large": 18} %}
```

Обращайтесь к полям через точку. Если ключ не подходит в качестве идентификатора, используйте квадратные скобки. К элементам списка обращайтесь по индексу (отрицательные индексы отсчитываются с конца), а для получения среза указывайте диапазон.

```html
{{ user.name }}
{{ user["first-name"] }}
{{ orders[0].number }}
{{ orders[-1].number }}
{{ items[1:3]|join(", ") }}
```

<a name="operators"></a>
### Операторы

| Операторы | Значение |
| --- | --- |
| `+` `-` `*` `/` `%` | Арифметические операции (`10 / 4` даёт `2.5`). |
| `//` `**` | Деление с округлением вниз и возведение в степень (`7 // 2` даёт `3`, а `2 ** 3` даёт `8`). |
| `==` `!=` `<` `<=` `>` `>=` | Сравнение. |
| `and` `or` `not` | Логические операции. |
| `in` | Проверка вхождения в список, строку или словарь (например, `"admin" in roles`). |
| `~` | Конкатенация строк (например, `"Order #" ~ order.id`). |
| `x if condition else y` | Условное выражение (например, `{{ "Active" if user.active else "Inactive" }}`). |
| `x is test` | [Проверка значения](#checking-values) (`count is odd`). |
| `x\|filter` | [Фильтр](#filters) (`name\|upper`). |

<a name="control-structures"></a>
## Управляющие конструкции

<a name="if-statements"></a>
### Условные блоки

Блоки `if`, `elif` и `else` позволяют выводить разметку по условию.

```html
{% if orders|length == 1 %}
    You have one order.
{% elif orders %}
    You have {{ orders|length }} orders.
{% else %}
    You haven't ordered anything yet.
{% endif %}
```

Используйте `not` для отрицания условия (`{% if not user.verified %}`).

<a name="checking-values"></a>
### Проверка значений

Чтобы проверить значение в условии (например, выяснить, нечётное ли число), после `is` (или `is not`) укажите название проверки.

```html
{% if user is defined %} ... {% endif %}
{% if loop.index is divisibleby(3) %}<hr>{% endif %}
{% if name is not none %} ... {% endif %}
```

Полный список есть в [справочнике по проверкам MiniJinja](https://docs.rs/minijinja/latest/minijinja/tests/index.html). Ниже приведены самые распространённые проверки.

| Проверка | Какое значение проходит проверку |
| --- | --- |
| `defined`, `undefined` | Переданное в представление или отсутствующее соответственно. |
| `none` | Значение `None`. |
| `true`, `false`, `boolean` | Значение `true`, значение `false` или любое логическое значение соответственно. |
| `odd`, `even`, `divisibleby(n)` | Нечётное, чётное или кратное `n` число соответственно. |
| `number`, `integer`, `float`, `string` | Значение соответствующего типа. |
| `sequence`, `mapping`, `iterable` | Список, словарь или любая коллекция, которую можно перебрать, соответственно. |
| `startingwith(text)`, `endingwith(text)` | Строка, которая начинается или заканчивается указанным текстом, соответственно. |
| `in(list)` | Элемент списка (то же, что оператор `in`). |
| `eq`, `ne`, `lt`, `le`, `gt`, `ge` | Сравнивается по тем же правилам, что и у операторов `==`, `!=`, `<`, `<=`, `>` и `>=` соответственно. Такие проверки удобно использовать внутри `selectattr`. |
| `safe` | Значение, уже помеченное как доверенный HTML. |

<a name="loops"></a>
### Циклы

Чтобы перебрать элементы списка, используйте `for`. Необязательная ветка `else` выводится, если список пуст.

```html
<ul>
    {% for user in users %}
        <li>{{ user.name }}</li>
    {% else %}
        <li>No users.</li>
    {% endfor %}
</ul>
```

Чтобы перебирать ключи и значения словаря попарно, примените фильтр `items`.

```html
{% for name, score in scores|items %}
    {{ name }}: {{ score }}
{% endfor %}
```

С помощью `if` можно отфильтровать элементы прямо в объявлении цикла. Чтобы пропустить итерацию, используйте `{% continue %}`, а чтобы досрочно выйти из цикла, используйте `{% break %}`.

```html
{% for user in users if user.active %}
    {% if loop.index > 10 %}{% break %}{% endif %}

    <li>{{ user.name }}</li>
{% endfor %}
```

<a name="the-loop-variable"></a>
### Переменная цикла

Внутри любого цикла `for` переменная `loop` даёт доступ к данным о текущей итерации.

| Свойство | Описание |
| --- | --- |
| `loop.index` | Номер текущей итерации, начиная с 1. |
| `loop.index0` | Текущий индекс, начиная с 0. |
| `loop.revindex`, `loop.revindex0` | Обратный отсчёт оставшихся итераций до 1 или 0 соответственно. |
| `loop.first`, `loop.last` | Признак первой или последней итерации соответственно. |
| `loop.length` | Общее число элементов в цикле. |
| `loop.previtem`, `loop.nextitem` | Предыдущий и следующий элементы (на границах цикла соответствующее значение не определено). |
| `loop.cycle(..)` | По очереди возвращает аргументы, а после последнего начинает с первого (`loop.cycle("odd", "even")`). |
| `loop.changed(..)` | Показывает, изменилось ли значение аргумента с предыдущей итерации. Это удобно для заголовков групп. |

<a name="setting-variables"></a>
### Присваивание значений переменным

Чтобы присвоить значение локальной переменной в шаблоне, используйте `set`.

```html
{% set total = orders|map(attribute="total")|sum %}
```

Блочная форма сохраняет результат рендеринга разметки в переменной.

```html
{% set greeting %}Welcome back, {{ user.name }}!{% endset %}
```

Чтобы ограничить область видимости переменных одним блоком, используйте `with`.

```html
{% with heading = "Users", count = users|length %}
    <h2>{{ heading }} ({{ count }})</h2>
{% endwith %}
```

Значения, присвоенные переменным внутри цикла, не сохраняются между итерациями. Чтобы накапливать значение от итерации к итерации, храните его в объекте `namespace`.

```html
{% set totals = namespace(paid=0) %}

{% for order in orders if order.paid %}
    {% set totals.paid = totals.paid + order.total %}
{% endfor %}

Paid: {{ totals.paid }}
```

<a name="layouts"></a>
## Макеты

У большинства страниц приложения одна и та же внешняя структура с общими элементами вроде шапки, панели навигации и подвала. Определите эту структуру один раз в шаблоне макета и обозначьте заменяемые секции тегами `block`.

```html
<!-- resources/views/layouts/app.html -->

<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>{% block title %}{% endblock %} - {{ app_name }}</title>
        {{ vite("resources/css/app.css") }}
    </head>
    <body>
        {% block sidebar %}
            <nav><a href="/users">Users</a></nav>
        {% endblock %}

        {% block content %}{% endblock %}
    </body>
</html>
```

Дочерние представления наследуют макет с помощью `extends` и переопределяют нужные блоки.

```html
<!-- resources/views/users/index.html -->

{% extends "layouts.app" %}

{% block title %}Users{% endblock %}

{% block content %}
    <ul>
        {% for user in users %}
            <li>{{ user.name }}</li>
        {% endfor %}
    </ul>
{% endblock %}
```

В блоках, которые дочернее представление не переопределяет, остаётся содержимое макета по умолчанию (`sidebar` в примере выше). Чтобы сохранить содержимое блока из макета и дополнить его, вызовите `{{ super() }}` внутри дочернего блока.

```html
{% block sidebar %}
    {{ super() }}

    <p>Filter users by role.</p>
{% endblock %}
```

Макеты могут наследовать другие макеты, а любой именованный блок можно отрендерить отдельно как [фрагмент](views.md#rendering-fragments).

<a name="including-views"></a>
### Подключение представлений

Чтобы вставить один шаблон в другой, используйте `include`. Подключённому шаблону доступны все переменные текущего шаблона.

```html
{% include "partials.nav" %}
```

Чтобы передать подключаемому представлению дополнительные локальные переменные, поместите его подключение в блок `with`.

```html
{% with heading = "Users" %}
    {% include "partials.header" %}
{% endwith %}
```

Пропустить подключение отсутствующего файла без ошибки можно с помощью `ignore missing` (`{% include "partials.promo" ignore missing %}`).

<a name="components-with-macros"></a>
## Компоненты на основе макросов

Если небольшие элементы интерфейса, например кнопки или карточки, используются на многих страницах, оформите их как макросы. Макросы работают как функции, которые возвращают разметку и принимают позиционные или именованные аргументы. Для аргументов можно задать значения по умолчанию, а сами макросы можно разместить в общем шаблоне.

```html
<!-- resources/views/components.html -->

{% macro button(label, type="button", variant="primary") %}
    <button type="{{ type }}" class="button button-{{ variant }}">{{ label }}</button>
{% endmacro %}

{% macro card(title) %}
    <section class="card">
        <h2>{{ title }}</h2>
        {{ caller() }}
    </section>
{% endmacro %}
```

Импортируйте макросы в каждый шаблон, где они нужны.

```html
{% import "components" as ui %}

{{ ui.button("Save", type="submit") }}

{% call ui.card("Orders") %}
    <p>{{ orders|length }} this week</p>
{% endcall %}
```

Блок `call` передаёт вложенную разметку макросу. Макрос выводит её в том месте, где указан вызов `{{ caller() }}`. Чтобы импортировать отдельные макросы по имени без пространства имён, используйте `{% from "components" import button, card %}`.

<a name="component-attributes"></a>
### Атрибуты компонентов

Переиспользуемым компонентам часто нужно принимать произвольные HTML-атрибуты, в том числе дополнительные классы или атрибуты `data-*`. Принимайте их в виде словаря `attrs={}` и выводите с помощью `attributes(..)`.

Вызов `merge` задаёт атрибуты компонента по умолчанию. Значения `class` и `style` объединяются со значениями, переданными при вызове компонента. Для остальных атрибутов переданное значение заменяет значение по умолчанию.

```html
<!-- resources/views/components/button.html -->

{% macro button(variant="primary", attrs={}) -%}
    <button {{ attributes(attrs).merge(
        type="button",
        class=[
            "btn",
            {"btn-primary": variant == "primary", "btn-ghost": variant == "ghost"}
        ]
    ) }}>
        {{ caller() }}
    </button>
{%- endmacro %}
```

```html
{% from "components.button" import button %}

{% call button(variant="ghost", attrs={
    "class": "mr-2",
    "type": "submit",
    "data-order": order.id,
    "disabled": not order.can_ship,
}) %}
    Ship order
{% endcall %}
```

```html
<button type="submit" class="btn btn-ghost mr-2" data-order="42" disabled>
    Ship order
</button>
```

Функция `attributes` автоматически экранирует строки и числа. При логическом значении `true` атрибут выводится без значения, например `disabled`. При `false`, `none` или отсутствии значения атрибут не выводится. В `class` можно передать список или словарь с условиями (`["btn", {"active": is_active}]`).

Если имя атрибута, для которого нужно задать значение по умолчанию, нельзя использовать как идентификатор (например, `aria-label`), передайте словарь первым аргументом в `merge`, как в `.merge({"aria-label": label}, class="icon")`. Для работы с атрибутами также доступны следующие методы.

| Метод | Описание |
| --- | --- |
| `only(..)`, `except(..)` | Оставляют только указанные атрибуты или исключают их соответственно. Например, `attributes(attrs).except("id")`. |
| `has(name)` | Возвращает признак наличия атрибута. |
| `get(name)` | Возвращает значение атрибута или `none`. |

Компонент-обёртка может объединить полученные атрибуты со своими значениями по умолчанию и передать их вложенному компоненту.

```html
{% macro icon_button(icon, attrs={}) -%}
    {% call button(attrs=attributes(attrs).merge({"aria-label": icon}, class="icon-button")) %}
        <i class="icon-{{ icon }}"></i>
    {% endcall %}
{%- endmacro %}
```

<a name="laravels-helpers"></a>
## Helper Laravel

В каждом шаблоне доступны встроенные helper Laravel. Они загружают ассеты, генерируют URL, выводят метаданные страницы, защищают формы и читают данные сессии.

<a name="assets-with-vite"></a>
### Подключение ассетов через Vite

Функция `vite` выводит теги скриптов и таблиц стилей для точек входа [Vite](https://vite.dev). Пока работает `npm run dev`, теги указывают на сервер разработки Vite для горячей перезагрузки. В остальных случаях они указывают на сборку для production, которую создаёт `npm run build`.

```html
<head>
    {{ vite("resources/css/app.css") }}
</head>
```

Каждая точка входа должна быть указана в `input` в файле `vite.config.ts`. В новых приложениях в список входит `resources/js/app.tsx`, который импортирует `resources/css/app.css` для страниц Inertia. Если вы загружаете `resources/css/app.css` напрямую в макете, который рендерится на сервере, добавьте его в `input`. Для точек входа React добавьте `{{ vite_react_refresh() }}` перед `{{ vite(...) }}`.

Когда сервер разработки Vite работает в режиме отладки, браузер также автоматически перезагружает страницу при перезапуске приложения Rust с новым кодом.

<a name="serving-assets-from-a-cdn"></a>
#### Раздача ассетов через CDN

Чтобы отдавать файлы сборки Vite через CDN, задайте `ASSET_URL` и в окружении, где запускаете `npm run build`, и в окружении, где работает приложение:

```ini
ASSET_URL=https://cdn.example.com
```

Затем загрузите `public/build` на CDN по пути `/build`. Копию манифеста оставьте на своём сервере. Страницы будут загружать каждый файл с CDN:

```text
https://cdn.example.com/build/assets/app-4f2a.js
```

CDN должна разрешать кросс-доменные запросы со страниц вашего приложения, иначе браузеры не выполнят ваши скрипты.

<a name="content-security-policy-nonces"></a>
#### Значения nonce в политике безопасности контента

Строгий заголовок `Content-Security-Policy` блокирует встроенные и внешние скрипты, у которых нет nonce для текущего запроса. Чтобы генерировать nonce для каждого запроса, напишите [middleware](middleware.md), который создаёт случайный token, регистрирует его через `view::use_csp_nonce` и разрешает тот же nonce в заголовке ответа `Content-Security-Policy`.

```rust
use laravel::http::{Next, Request, Response, middleware};
use laravel::view;

#[middleware]
pub async fn csp_headers(request: Request, next: Next) -> Response {
    let nonce = laravel::str::random(32);

    view::use_csp_nonce(&nonce);

    let response = next.run(request).await;

    response.with_header(
        "content-security-policy",
        format!("script-src 'nonce-{nonce}' 'strict-dynamic'; style-src 'nonce-{nonce}'"),
    )
}
```

После установки nonce все теги `<script>` и `<link>`, которые генерируют `vite(...)` и `vite_react_refresh()`, содержат `nonce="..."`. Laravel также добавляет этот nonce к встроенным стилям и скриптам на стандартных страницах ошибок, поэтому эти страницы отображаются при той же политике. Если в шаблоне есть встроенный скрипт, вызовите `csp_nonce()`. Это пригодится, например, чтобы применить тему оформления посетителя до того, как браузер отобразит страницу.

```html
<script nonce="{{ csp_nonce() }}">
    // Runs only when the nonce matches the response header...
</script>
```

В обработчике или middleware функция `view::csp_nonce()` возвращает тот же nonce как значение типа `Option<String>`.

<a name="subresource-integrity"></a>
#### Контроль целостности подресурсов

[Контроль целостности подресурсов](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) позволяет браузеру убедиться, что каждый скрипт и каждая таблица стилей в точности совпадают с файлом, полученным при сборке. По умолчанию манифест Vite не содержит хешей для проверки целостности. Чтобы добавить их, установите `vite-plugin-manifest-sri`.

```shell
npm install --save-dev vite-plugin-manifest-sri
```

Добавьте плагин в `vite.config.ts`.

```ts
import manifestSRI from 'vite-plugin-manifest-sri';

export default defineConfig({
    plugins: [
        // ...
        manifestSRI(),
    ],
});
```

После следующего запуска `npm run build` у каждого тега, который генерирует `vite(...)`, будет атрибут `integrity` соответствующего файла (например, `<script type="module" src="/build/assets/app-4f2a.js" integrity="sha384-..."></script>`). Пока работает сервер разработки Vite, Laravel не добавляет `integrity`, поскольку файлы меняются при сохранении.

<a name="urls"></a>
### URL

Функция `url` генерирует абсолютный URL для пути в вашем приложении.

```html
<a href="{{ url("/about") }}">About us</a>
```

Функция `route` генерирует URL маршрута по пути его обработчика, который показывает `route:list`. Достаточно указать последние сегменты пути (`posts::show` для `app::http::handlers::posts::show`).

```html
<a href="{{ route("posts::show", post) }}">{{ post.title }}</a>
```

Позиционные аргументы по порядку заполняют параметры маршрута `{placeholders}`, как в [`laravel::url::route`](urls.md#route-parameters). Если передать словарь или модель, в параметр маршрута подставится значение `id` или столбца, указанного в параметре (`slug` для `{post:slug}`). Именованные аргументы подставляются в параметры по имени или добавляются в строку запроса.

```html
{{ route("posts::index") }}                  {# http://localhost/posts #}
{{ route("posts::show", post) }}             {# http://localhost/posts/1 #}
{{ route("comments::show", post, comment) }} {# http://localhost/posts/1/comments/2 #}
{{ route("posts::index", page=2) }}          {# http://localhost/posts?page=2 #}
```

Если указанный путь совпадает с окончанием пути нескольких обработчиков, рендеринг завершится ошибкой со списком совпадений. По этому списку можно понять, какие сегменты пути модуля добавить.

Чтобы получить ссылку на ассет из [пакета](packages.md#assets), вызовите `vendor_asset`, например `{{ vendor_asset("inspire", "inspire.css") }}`.

> [!WARNING]
> Компилятор Rust не проверяет строки в шаблонах. Если переименовать обработчик или модуль, шаблоны, которые обращаются к нему по прежнему имени, перестанут работать. Пишите HTTP-тесты, которые рендерят представления, чтобы сразу обнаруживать ошибки в именах маршрутов.

<a name="head-metadata"></a>
### Метаданные страницы

Функция `head` выводит заголовок, описание, каноническую ссылку и другие [метаданные страницы](head.md).

```html
<head>
    <meta charset="utf-8">
    {{ head() }}
</head>
```

Обработчики меняют метаданные страницы с помощью `head::merge` перед тем, как вернуть представление.

<a name="forms-and-csrf"></a>
### Формы и CSRF

Формы, отправляющие POST-запросы на маршруты группы `web`, должны содержать [CSRF token](csrf.md) сессии. Вызовите `csrf_field()` внутри формы, чтобы вывести скрытое поле `_token`.

```html
<form method="POST" action="/profile">
    {{ csrf_field() }}

    <!-- ... -->
</form>
```

Вызовите `csrf_token()`, чтобы вывести строку с CSRF token в исходном виде для JavaScript-клиентов, которые отправляют заголовок `X-CSRF-TOKEN`. Подробнее об отправке CSRF token из JavaScript читайте в разделе [«JavaScript и Inertia»](csrf.md#javascript-and-inertia) руководства по защите от CSRF.

HTML-формы поддерживают только `GET` и `POST`. Чтобы отправить запрос другим методом, воспользуйтесь [подменой метода формы](routing.md#form-method-spoofing) и добавьте скрытое поле `_method` для маршрутов с методами `PUT`, `PATCH` и `DELETE`.

```html
<form method="POST" action="{{ route("posts::destroy", post) }}">
    {{ csrf_field() }}
    <input type="hidden" name="_method" value="DELETE">

    <button type="submit">Delete post</button>
</form>
```

<a name="validation-errors-and-old-input"></a>
### Ошибки валидации и ранее введённые данные

Если форма не проходит [валидацию](validation.md#validating-in-a-handler), Laravel перенаправляет пользователя обратно и передаёт представлению ошибки валидации и ранее введённые данные. Вызовите `error(..)`, чтобы показать первое сообщение об ошибке для поля. Если ошибок у поля нет, функция ничего не возвращает, поэтому её можно использовать и в условиях `if`. Чтобы восстановить данные, которые ввёл пользователь, вызовите `old(..)`. Если сохранённого значения нет, функция вернёт второй аргумент.

```html
<input
    name="email"
    value="{{ old("email", user.email) }}"
    class="{{ "invalid" if error("email") }}"
>

{% if error("email") %}
    <p class="error">{{ error("email") }}</p>
{% endif %}
```

К вложенным полям обращайтесь через точку (например, `error("address.city")` и `old("address.city")`). Функция `old` никогда не возвращает значения полей пароля.

Каждое представление также получает словарь `errors` со всеми сообщениями об ошибках по полям. Используйте его, чтобы вывести сводку по ошибкам (`{% if errors %}`) или перечислить все ошибки одного поля (`{% for message in errors.email %}`). На [странице с несколькими формами](validation.md#pages-with-several-forms) передайте имя формы, чтобы получить её ошибки, как в примере `error("email", form="login")`.

<a name="session-data"></a>
### Данные сессии

Функция `session` читает значение по ключу из [сессии](session.md). Например, так можно прочитать сохранённый на один запрос статус для баннера. Если ключа нет, функция возвращает `none`.

```html
{% if session("status") %}
    <div class="alert">{{ session("status") }}</div>
{% endif %}
```

Функции `csrf_token()`, `csrf_field()` и `session(..)` требуют наличия сессии и работают только в представлениях, которые рендерятся для маршрутов группы `web`.

<a name="filters"></a>
## Фильтры

Фильтры преобразуют значения с помощью оператора `|`. Им можно передавать необязательные аргументы. Если вы применяете несколько фильтров подряд, они срабатывают слева направо.

```html
{{ name|title }}
{{ tags|join(", ") }}
{{ users|selectattr("active")|map(attribute="email")|join(", ") }}
```

<a name="available-filters"></a>
### Доступные фильтры

Ниже перечислены самые распространённые фильтры. Полный список есть в [справочнике по фильтрам MiniJinja](https://docs.rs/minijinja/latest/minijinja/filters/index.html).

| Строки | Описание |
| --- | --- |
| `upper`, `lower` | Переводит текст в верхний или нижний регистр соответственно. |
| `title`, `capitalize` | Делает заглавной первую букву каждого слова или только первого слова соответственно. |
| `trim` | Удаляет пробельные символы с обоих концов строки. |
| `replace(from, to)` | Заменяет вхождения указанного текста. |
| `split(separator)`, `lines` | Разбивает строку на список по разделителю или по границам строк соответственно. |
| `format(..)` | Подставляет значения вместо `%s`, как в примере `"%s of %s"\|format(page, pages)`. |
| `urlencode` | Применяет процентное кодирование к тексту для строки запроса URL. |

| Списки | Описание |
| --- | --- |
| `length`, `count` | Возвращает число элементов (также работает со строками и словарями). |
| `join(separator)` | Объединяет элементы в одну строку. |
| `first`, `last` | Возвращает первый или последний элемент соответственно. |
| `min`, `max`, `sum` | Возвращает минимум, максимум или сумму соответственно. |
| `sort`, `reverse`, `unique` | Сортирует элементы, меняет их порядок на обратный или удаляет дубликаты соответственно (`sort(attribute="name")` сортирует по полю). |
| `map(attribute=..)` | Извлекает поле из каждого элемента (`users\|map(attribute="email")`) или применяет фильтр к каждому элементу (`map("upper")`). |
| `select(test)`, `reject(test)` | Оставляет или исключает элементы, которые проходят указанную проверку, как в примере `numbers\|select("odd")`. |
| `selectattr(field)`, `rejectattr(field)` | Оставляет или исключает элементы, поле которых считается истинным или проходит указанную проверку, как в примере `users\|selectattr("role", "eq", "admin")`. |
| `groupby(field)` | Группирует элементы по полю и возвращает группы в виде объектов с полями `grouper` и `list`. |
| `batch(size)`, `slice(count)` | Разбивает список на строки с заданным числом элементов или на заданное число столбцов соответственно. |

| Числа | Описание |
| --- | --- |
| `round(precision)` | Округляет до заданного числа знаков после запятой, как в примере `price\|round(2)`. |
| `abs` | Возвращает абсолютное значение числа. |
| `int`, `float` | Преобразует значение в целое число или число с плавающей точкой соответственно. |

| Даты | Описание |
| --- | --- |
| `date(format)` | Форматирует дату в UTC по [синтаксису strftime](https://docs.rs/jiff/latest/jiff/fmt/strtime/). Выражение `created_at\|date` выводит `October 5, 2026`, а `created_at\|date("%b %-d, %H:%M")` выводит `Oct 5, 14:30`. Чтобы использовать другой часовой пояс, передайте, например, `tz="America/Chicago"`. |
| `for_humans` | Форматирует относительное время, например `3 minutes ago` или `in 2 hours`. Время отсчитывается от [`laravel::now()`](time.md#the-current-time). |
| `compact_for_humans` | Сокращает обозначение единицы относительного времени. Например, `{{ post.created_at\|compact_for_humans }}` выводит `3m ago` вместо `3 minutes ago`. |

Эти фильтры принимают строки с датами и метками времени в формате ISO, которые сериализуют ваши модели (например, `2026-10-05T14:30:00Z` и `2026-10-05`).

| Словари | Описание |
| --- | --- |
| `items` | Возвращает пары «ключ — значение», которые можно перебрать в цикле. |
| `dictsort` | Возвращает пары «ключ — значение», отсортированные по ключу. |

| Остальные | Описание |
| --- | --- |
| `default(value)`, `d(value)` | Возвращает значение по умолчанию, если переменная не определена. |
| `safe` | Помечает значение как доверенный HTML, чтобы оно выводилось без экранирования. |
| `escape`, `e` | Сразу экранирует значение. |
| `js` | Безопасно кодирует значение для [скриптов и атрибутов в кавычках](#passing-data-to-scripts). |
| `tojson` | Сериализует значение в JSON. |
| `pprint` | Выводит значение в удобном для отладки виде. |

<a name="custom-filters-and-functions"></a>
### Собственные фильтры и функции

Если встроенных фильтров недостаточно, зарегистрируйте свои в `with_views` в файле `src/app.rs` с помощью `views.minijinja(...)`. Каждый фильтр или функция представляет собой обычную функцию или замыкание Rust.

```rust
use laravel::prelude::*;

Application::configure()
    .with_views(|views, _| {
        views.minijinja(|environment| {
            environment.add_filter("money", |cents: i64| {
                format!("${}.{:02}", cents / 100, cents % 100)
            });

            environment.add_function("year", || laravel::now().year());
        });
    })
```

```html
{{ order.total|money }} &copy; {{ year() }}
```

Пакет может зарегистрировать собственные фильтры и функции, вызвав `app.views().minijinja(...)` в методе `register` [своего service provider](packages.md#service-providers). Laravel реэкспортирует MiniJinja по пути `laravel::view::minijinja`, чтобы можно было обращаться к таким типам, как `Value`. Crate [`minijinja-contrib`](https://docs.rs/minijinja-contrib) предоставляет дополнительные фильтры, например `truncate` и `wordcount`.

<a name="functions"></a>
## Функции

Помимо [helper Laravel](#laravels-helpers) и функции `feature(..)` для [feature flag](feature-flags.md#sharing-features-with-pages), доступны следующие встроенные функции MiniJinja.

| Функция | Описание |
| --- | --- |
| `range(stop)`, `range(start, stop, step)` | Генерирует последовательность чисел, как в примере `{% for i in range(1, 6) %}`. |
| `dict(..)` | Создаёт словарь из именованных аргументов, как в примере `dict(size="large", color="red")`. |
| `namespace(..)` | Создаёт изменяемый объект для [обновления значений внутри циклов](#setting-variables). |
| `debug()` | Выводит все переменные из текущей области видимости для [отладки шаблонов](#debugging-templates). |

<a name="whitespace-control"></a>
## Управление пробельными символами

Если добавить `-` сразу после открывающего или перед закрывающим разделителем тега, со стороны этого разделителя удалятся пробельные символы, включая переводы строк.

```html
<ul>
    {%- for item in items %}
    <li>{{ item }}</li>
    {%- endfor %}
</ul>
```

<a name="debugging-templates"></a>
## Отладка шаблонов

Если при рендеринге шаблона возникает сбой (например, из-за опечатки в имени переменной), сервер возвращает ошибку. В [режиме отладки](errors.md#debug-mode) страница ошибки показывает файл шаблона, строку с ошибкой и соседние строки исходного кода.

Чтобы увидеть все переменные, доступные в текущем месте шаблона, выведите результат `debug()`.

```html
<pre>{{ debug() }}</pre>
```
