# База данных: фабрики моделей

- [Введение](#introduction)
- [Определение фабрик](#defining-factories)
    - [Где размещать фабрики](#where-factories-live)
    - [Родительские модели в определении фабрики](#parents-in-a-definition)
    - [Состояния фабрик](#factory-states)
- [Создание моделей с помощью фабрик](#creating-models-with-factories)
    - [Переопределение значений столбцов](#overriding-columns)
    - [Последовательности](#sequences)
- [Отношения в фабриках](#factory-relationships)
    - [«Один к одному» и «один ко многим»](#has-one-and-has-many)
    - [Обратное отношение](#belongs-to)
    - [«Многие ко многим»](#belongs-to-many)
    - [Повторное использование моделей](#recycling-models)
- [Callback после создания](#after-creating-callbacks)
- [Массовая вставка строк](#inserting-many-rows)
- [Вымышленные данные](#fake-data)
    - [Уникальные значения](#unique-values)
    - [Пароли](#passwords)
    - [Воспроизводимые значения](#repeatable-values)
- [Тестирование с фабриками](#testing-with-factories)

<a name="introduction"></a>
## Введение

При тестировании приложения или заполнении базы данных часто нужны правдоподобные записи. Например, для теста авторизации нужны пользователь и пост, а для локальной демонстрации — пятьдесят пользователей. Если в каждом тесте явно задавать все обязательные столбцы, код будет повторяться, а добавление нового обязательного столбца сломает даже тесты, которым он не нужен.

Фабрики моделей задают подходящие значения по умолчанию для каждой модели. В тестах и в seeder достаточно указать только те столбцы, которые важны в данном случае:

```rust
let user = User::factory().create().await?;

let posts = Post::factory()
    .count(3)
    .for_(Post::user, &user)
    .create()
    .await?;
```

В новых приложениях фабрика модели `User` находится сразу под её определением:

```rust
// src/models/user.rs
use laravel::auth::{Authenticatable, RememberToken};
use laravel::hash::PasswordHash;
use laravel::model::{Faker, IntoCreate, create, factory, model};
use laravel::time::Timestamp;

#[model]
#[derive(Authenticatable)]
pub struct User {
    pub id: i64,
    pub name: String,
    pub email: String,
    pub email_verified_at: Option<Timestamp>,
    #[serde(skip)]
    pub password: PasswordHash,
    #[serde(skip)]
    pub remember_token: Option<RememberToken>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

#[factory(User)]
pub struct UserFactory;

impl UserFactory {
    fn definition(fake: &mut Faker) -> impl IntoCreate<User> {
        create!(User {
            name: fake.name(),
            email: fake.unique().email(),
            email_verified_at: laravel::now(),
            password: "password",
        })
    }

    pub fn unverified(self) -> Self {
        self.state(|user, _| user.email_verified_at(None::<Timestamp>))
    }
}
```

Фабрика — это структура без полей с атрибутом `#[factory(User)]`. Атрибут добавляет к модели ассоциированную функцию `User::factory()`. Метод фабрики `definition` получает экземпляр `Faker` для генерации [вымышленных данных](#fake-data) и возвращает атрибуты по умолчанию в виде выражения [`create!`](models.md#creating-models). Дополнительные методы фабрики задают [состояния](#factory-states), которые можно использовать повторно.

Вызов `User::factory().create()` возвращает такой же построитель для создания модели, как и `create!(User { .. })`. Поэтому срабатывают hook модели, отправляются события, а [вложенные модели создаются](models.md#creating-related-models-together) автоматически. Каждый вызов `create()` выполняется в одной транзакции, поэтому родительские и дочерние записи либо вместе проходят commit, либо вместе откатываются.

<a name="defining-factories"></a>
## Определение фабрик

<a name="where-factories-live"></a>
### Где размещать фабрики

Размещайте фабрику сразу после структуры соответствующей модели, как в примере с `User`, и реэкспортируйте фабрику из `src/models/mod.rs`:

```rust
// src/models/mod.rs
mod post;
mod user;

pub use post::{Post, PostFactory};
pub use user::{User, UserFactory};
```

Если фабрика находится рядом с моделью, при добавлении обязательного столбца компилятор укажет на ошибку в фабрике в том же файле.

Чтобы вызвать `User::factory()`, достаточно импортировать `User`. Экспорт `UserFactory` позволяет обращаться напрямую к типу фабрики из helper и seeder.

<a name="parents-in-a-definition"></a>
### Родительские модели в определении фабрики

Как и в любом вызове `create!`, в определении фабрики нужно задать каждый обязательный столбец, у которого в базе данных нет значения по умолчанию. Так соответствие фабрики схеме проверяется на этапе компиляции. Для отношения `#[belongs_to]` можно указать другую фабрику, чтобы у каждого созданного поста автоматически появлялся свой автор:

```rust
// src/models/post.rs
use laravel::model::{Faker, IntoCreate, create, factory};

use crate::models::User;

#[factory(Post)]
pub struct PostFactory;

impl PostFactory {
    fn definition(fake: &mut Faker) -> impl IntoCreate<Post> {
        create!(Post {
            user: User::factory(),
            title: fake.sentence(),
            body: fake.paragraph(),
        })
    }
}
```

Пользователь, указанный как родительская модель, добавляется в базу в одной транзакции с постом. Если передать существующего пользователя через переопределение, [`for_`](#belongs-to) или [`has`](#has-one-and-has-many), Laravel вообще не вызовет `User::factory()` из определения.

В отношениях [`#[morph_to]`](model-relationships.md#polymorphic-relationships) тоже можно использовать фабрику. Например, в определении фабрики комментария можно задать `commentable: Post::factory()`, а переопределение вида `create!(Comment::factory() { commentable: &video })` привяжет комментарий к видео вместо поста.

<a name="factory-states"></a>
### Состояния фабрик

Состояния фабрики позволяют один раз описать, как менять заданные по умолчанию значения атрибутов модели, и применять эти изменения повторно. Например, с помощью состояний можно создавать опубликованные посты или заблокированных пользователей. Опишите каждое состояние методом, который возвращает `Self` и вызывает `self.state(...)`. Передайте в этот вызов замыкание, которое получает построитель для создания модели и `Faker`:

```rust
// src/models/post.rs
use laravel::time::ToSpan;

impl PostFactory {
    pub fn published(self) -> Self {
        self.state(|post, _| post.published_at(laravel::now()))
    }

    pub fn scheduled(self) -> Self {
        self.state(|post, fake| post.published_at(fake.future(1.week())))
    }
}
```

Состояния применяются после `definition` в том порядке, в котором вы вызываете их в цепочке. Если несколько состояний задают один и тот же столбец, действует последнее значение. Замыкание выполняется для каждой создаваемой строки, поэтому захватывайте параметры состояния по значению и передавайте их по ссылке в метод, который задаёт значение столбца:

```rust
impl PostFactory {
    pub fn titled(self, title: impl Into<String>) -> Self {
        let title = title.into();
        self.state(move |post, _| post.title(&title))
    }
}
```

Для разового изменения в тесте вызовите `state` прямо в цепочке:

```rust
let post = Post::factory()
    .state(|post, _| post.title("Draft"))
    .create()
    .await?;
```

<a name="creating-models-with-factories"></a>
## Создание моделей с помощью фабрик

Вызовите `create()` и дождитесь результата. Запись будет вставлена в базу данных, и вы получите модель. Чтобы вставить несколько записей, вызовите `count(n)` перед `create()`. Тогда вы получите `Vec`:

```rust
use app::models::User;

let user = User::factory().create().await?;

let users = User::factory()
    .unverified()
    .count(3)
    .create()
    .await?;
```

Всегда вызывайте собственные методы состояний фабрики перед `count`. После вызова `count` построитель становится `Many<User>`. У него есть методы `state`, `sequence` и helper для работы с отношениями. Собственные методы, определённые в `UserFactory`, здесь недоступны, поэтому `User::factory().count(3).unverified()` не скомпилируется.

Для каждой созданной записи срабатывают hook модели и отправляются события `Created`. Чтобы отключить события при создании моделей, добавьте в цепочку `quietly()`:

```rust
let users = User::factory().count(50).create().quietly().await?;
```

> [!NOTE]
> При вызове фабрик внутри [seeder базы данных](seeding.md#muting-model-events) можно отключить события моделей для всего seeder с помощью `#[seeder(without_events)]` вместо того, чтобы добавлять `quietly()` к каждому вызову.

<a name="overriding-columns"></a>
### Переопределение значений столбцов

Чтобы переопределить отдельные атрибуты при создании записи, передайте фабрику в `create!`. Имена столбцов и типы значений по-прежнему проверяются на этапе компиляции:

```rust
use laravel::model::create;

let taylor = create!(User::factory() {
    name: "Taylor",
    email: "taylor@laravel.com",
})
.await?;
```

Значения столбцов можно задать и цепочкой вызовов сразу после `create()`. Этот способ удобно сочетать с состояниями фабрики:

```rust
let abigail = User::factory()
    .unverified()
    .create()
    .name("Abigail")
    .await?;
```

При переопределении атрибутов можно также вызвать [`has`](#has-one-and-has-many), чтобы одновременно создать связанные модели:

```rust
let user = create!(User::factory() { name: "Taylor" })
    .has(User::posts, Post::factory().count(3))
    .await?;
```

Чтобы создать несколько записей и переопределить значения отдельно для каждой из них, передайте список в `create!`:

```rust
let users = create!([
    User::factory() { name: "Taylor" },
    User::factory() { name: "Abigail" },
])
.await?;
```

<a name="sequences"></a>
### Последовательности

Используйте `sequence`, если значение атрибута должно меняться от одной создаваемой записи к другой. Замыкание получает построитель для создания модели, `Faker` и индекс строки с отсчётом от нуля. В примере создаются десять пользователей, и у каждого второго адрес электронной почты подтверждён:

```rust
let users = User::factory()
    .count(10)
    .sequence(|user, _, index| {
        user.email_verified_at((index % 2 == 0).then(laravel::now))
    })
    .create()
    .await?;
```

<a name="factory-relationships"></a>
## Отношения в фабриках

<a name="has-one-and-has-many"></a>
### «Один к одному» и «один ко многим»

Используйте `has`, чтобы для каждой родительской записи создать связанные дочерние модели через отношение `#[has_one]` или `#[has_many]`:

```rust
let user = User::factory()
    .has(User::posts, Post::factory().published().count(3))
    .create()
    .await?;

assert_eq!(user.posts.len(), 3);
```

Laravel записывает ID новой родительской модели во внешний ключ каждой дочерней модели и автоматически заполняет поля отношений у возвращаемых моделей. Поэтому `user.posts` содержит три поста, а `user` каждого поста — нового пользователя. Дополнительных запросов для этого не нужно. У дочерних моделей, созданных через `#[morph_one]` или `#[morph_many]`, поле `#[morph_to]` тоже заполняется автоматически. Чтобы построить многоуровневое дерево моделей, можно вкладывать вызовы `has` друг в друга и сочетать их с `count`:

```rust
let users = User::factory()
    .count(5)
    .has(
        User::posts,
        Post::factory()
            .count(3)
            .has(Post::comments, Comment::factory().count(2)),
    )
    .create()
    .await?;
```

Этот код создаёт 5 пользователей, 15 постов и 30 комментариев в одной транзакции. Если передать фабрику модели неподходящего типа (например, `has(User::posts, Comment::factory())`), код не скомпилируется.

Отношение [`#[has_one]`](model-relationships.md#has-one-and-has-many) рассчитано на одну запись, как в случае с `profile: HasOne<Option<Profile>>`, поэтому передайте одну фабрику без `count`:

```rust
let user = User::factory()
    .has(User::profile, Profile::factory())
    .create()
    .await?;
```

<a name="belongs-to"></a>
### Обратное отношение

Используйте `for_`, чтобы связать создаваемые модели с общей родительской моделью через отношение `#[belongs_to]`. Метод принимает существующую модель или другую фабрику:

```rust
let user = User::factory().create().await?;

let posts = Post::factory()
    .count(3)
    .for_(Post::user, &user)
    .create()
    .await?;

let posts = Post::factory()
    .count(3)
    .for_(Post::user, User::factory().unverified())
    .create()
    .await?;
```

Первый вызов связывает все три поста с `user`. Второй создаёт одного пользователя с неподтверждённым адресом электронной почты и связывает с ним все три поста. В обоих случаях заданное в определении значение по умолчанию `user: User::factory()` не применяется, поэтому лишние пользователи не создаются.

Метод `for_` также поддерживает отношения [`#[morph_to]`](model-relationships.md#polymorphic-relationships). Ему можно передать любую целевую модель из полиморфного перечисления или её фабрику:

```rust
let comments = Comment::factory()
    .count(3)
    .for_(Comment::commentable, &video)
    .create()
    .await?;

let comments = Comment::factory()
    .count(3)
    .for_(Comment::commentable, Post::factory())
    .create()
    .await?;
```

Первым аргументом передайте дескриптор отношения `#[belongs_to]` или `#[morph_to]` у модели, например `Post::user`. Если вместо модели или фабрики передать выражение `create!`, код не скомпилируется. Если у модели несколько отношений с одним и тем же целевым типом (например, `parent` и `children` у категории), при выборе неверного направления (`Category::children`) произойдёт паника. Сообщение подскажет, как исправить ошибку.

<a name="belongs-to-many"></a>
### «Многие ко многим»

Для отношения `#[belongs_to_many]` метод `has` либо создаёт новые связанные модели и привязывает их через промежуточную таблицу, либо привязывает уже существующие модели:

```rust
let post = Post::factory()
    .has(Post::tags, Tag::factory().count(3))
    .create()
    .await?;

let tags = Tag::factory().count(3).create().await?;

let posts = Post::factory()
    .count(5)
    .has(Post::tags, &tags)
    .create()
    .await?;
```

Второй вызов привязывает одни и те же три тега к каждому из пяти постов и заполняет `post.tags` у каждого возвращённого поста. Как и [`attach`](model-relationships.md#attaching-and-syncing-join-rows), метод `has` принимает одну модель, массив, `Vec` или срез по значению или по ссылке. Чтобы заполнить дополнительные столбцы промежуточной таблицы, передайте кортеж со связанными моделями и [`db::values!`](queries.md#inserts):

```rust
use laravel::db;

let post = Post::factory()
    .has(Post::tags, (Tag::factory().count(2), db::values! { pinned: true }))
    .create()
    .await?;
```

Если значения столбцов промежуточной таблицы зависят от позиции каждой привязываемой модели, вместо готовых значений передайте замыкание, которое принимает индекс с отсчётом от нуля:

```rust
let post = Post::factory()
    .has(
        Post::tags,
        (&tags, |index: usize| db::values! { pinned: index == 0 }),
    )
    .create()
    .await?;
```

Если отношение задано с [типизированной строкой промежуточной таблицы](model-relationships.md#defining-join-row-models), как в `BelongsToMany<Role, Membership>`, передайте атрибуты строки через `joined!`:

```rust
use laravel::model::joined;

let user = User::factory()
    .has(
        User::roles,
        (Role::factory(), joined!(Membership { level: "owner" })),
    )
    .create()
    .await?;
```

После вставки типизированных строк промежуточной таблицы фабрика не запрашивает их повторно. Вызовите `load(User::roles)`, прежде чем читать поля этих строк.

Метод `has` также работает с отношениями [`#[morph_to_many]` и `#[morphed_by_many]`](model-relationships.md#many-to-many-polymorphic-relationships) и заполняет столбец типа в каждой строке промежуточной таблицы. Если в определении отношения указана модель строки промежуточной таблицы (например, в `MorphToMany<Tag, Tagging>`), созданные теги автоматически не загружаются. Чтобы прочитать их, сначала вызовите `load(Post::tags)`.

<a name="recycling-models"></a>
### Повторное использование моделей

Если комментарий ссылается и на пост, и на пользователя, а пост тоже ссылается на пользователя, то `Comment::factory().create()` обычно создаёт двух разных пользователей. Метод `recycle` подставляет существующую модель во всех фабриках дерева создаваемых моделей, в том числе для вложенных родительских и дочерних моделей. Она используется везде, где иначе была бы создана модель этого типа:

```rust
let user = User::factory().create().await?;

let comments = Comment::factory()
    .count(3)
    .recycle(&user)
    .create()
    .await?;
```

Теперь все комментарии и все посты связаны с `user`. Метод `recycle` действует и на фабрики, переданные в `for_`, поэтому `Comment::factory().for_(Comment::post, Post::factory()).recycle(&user)` создаст один пост для `user`. Можно также передать срез, например `&users`. Тогда фабрика будет каждый раз случайно выбирать родительскую модель из этого среза.

Метод `recycle` можно вызвать и при переопределении значений через `create!`:

```rust
let comment = create!(Comment::factory() { body: "Thanks!" })
    .recycle(&user)
    .await?;
```

<a name="after-creating-callbacks"></a>
## Callback после создания

Если для создания строки нужны действия помимо заполнения её столбцов и задания прямых отношений, используйте `after_creating`. Этот метод выполняет асинхронное замыкание для каждой созданной модели в транзакции фабрики. В следующем примере состояние `admin` находит или создаёт общую роль `"admin"` и привязывает её к каждому пользователю, созданному через `User::factory().admin()`:

```rust
// src/models/user.rs
use crate::models::Role;

impl UserFactory {
    pub fn admin(self) -> Self {
        self.after_creating(|user| async move {
            let role = Role::first_or_create(
                Role::name.eq("admin"),
                create!(Role { name: "admin" }),
            )
            .await?;

            user.roles().attach(&role).await?;

            Ok(())
        })
    }
}
```

Замыкание получает каждую модель с уже загруженными отношениями, созданными фабрикой. Если callback возвращает ошибку, вся транзакция откатывается, а ошибка передаётся вызывающему коду.

<a name="inserting-many-rows"></a>
## Массовая вставка строк

Если при заполнении базы данных нужно вставить тысячи строк и вам не нужно получать эти строки в виде моделей с заполненными полями, вызовите `insert()` вместо `create()`. Этот метод вставляет строки пакетами, по несколько строк за одну команду `INSERT`, и возвращает `()`:

```rust
let users = User::factory().count(10).create().await?;
let posts = Post::factory().count(50).recycle(&users).create().await?;

Comment::factory()
    .count(10_000)
    .recycle(&users)
    .recycle(&posts)
    .insert()
    .await?;
```

Метод `insert` автоматически проставляет метки времени, но пропускает hook модели, события и callback `after_creating`. Он не может создавать вложенные родительские записи, поэтому передайте существующие родительские модели через `recycle` или `for_` либо явно задайте внешние ключи в состоянии фабрики. Иначе метод вернёт ошибку до выполнения вставки.

<a name="fake-data"></a>
## Вымышленные данные

Определения фабрик, состояния и последовательности получают экземпляр `Faker`, который при каждом запуске генерирует правдоподобные случайные значения:

| Метод | Результат |
| --- | --- |
| `name()`, `first_name()`, `last_name()`, `user_name()` | Полное имя человека или его часть |
| `email()` | Адрес в домене `example.com`, `example.org` или `example.net`, который не может принимать почту |
| `word()`, `words(5)`, `slug()`, `sentence()`, `paragraph()`, `paragraphs(3)` | Текст Lorem ipsum и slug со словами через дефис |
| `number(1..=100)`, `decimal(1..=999, 2)`, `float(0.0..=5.0)` | Целое число, `Decimal` или `f64` из заданного диапазона |
| `boolean(25)` | `true` с вероятностью 25% |
| `pick(&["draft", "review", "live"])` | Один из элементов |
| `past(30.days())`, `future(1.week())`, `between(start, end)` | Метка времени `Timestamp` до или после заданного момента либо между двумя моментами |
| `past_date(30.days())`, `future_date(1.year())`, `date_between(start, end)` | Дата `Date` до или после заданной календарной даты либо между двумя датами |
| `company()`, `street_address()`, `city()`, `state()`, `postal_code()`, `country()`, `country_code()`, `phone_number()` | Данные для адресной книги |
| `url()`, `ipv4()`, `ipv6()` | Веб-адреса и сетевые адреса, зарезервированные для примеров и документации |
| `uuid()`, `ulid()`, `alphanumeric(10)` | Идентификаторы |

<a name="unique-values"></a>
### Уникальные значения

Если у столбца есть уникальный индекс, как у `email`, добавьте `unique()` в цепочку вызовов `Faker`. Сгенерированные значения не будут повторяться в пределах одного запуска приложения:

```rust
create!(User {
    name: fake.name(),
    email: fake.unique().email(),
    password: "password",
})
```

Если сгенерированное значение повторяется несколько раз подряд, `unique()` дописывает к нему число (например, получается `ayla.hirthe.2@example.net`). Благодаря этому запас значений не иссякает. Вызовы `unique().number(..)` и `unique().alphanumeric(..)` не могут добавить суффикс и вызывают панику, когда диапазон значений почти исчерпан. Учтите, что `unique()` отслеживает только значения, сгенерированные в памяти, и не проверяет существующие строки в таблице базы данных.

<a name="passwords"></a>
### Пароли

Если фабрика задаёт столбцу типа `PasswordHash` пароль открытым текстом, например `password: "password"`, Laravel сохраняет хеш bcrypt и повторно использует его в пределах одного экземпляра приложения. При создании 1000 тестовых пользователей хеш вычисляется один раз вместо тысячи. Вне фабрики каждый вызов `create!` вычисляет хеш заново.

<a name="repeatable-values"></a>
### Воспроизводимые значения

Если тест завершился ошибкой на вымышленном значении, важно, чтобы следующий запуск воспроизвёл ошибку на том же значении. Тесты с атрибутом `#[laravel::test]` инициализируют генератор вымышленных данных приложения на основе имени теста, поэтому при каждом запуске тест получает одни и те же вымышленные значения.

Если вам нужны воспроизводимые значения вне теста (например, в seeder для демонстрационной базы данных), вызовите `Faker::seed` и передайте своё начальное значение:

```rust
use laravel::model::Faker;

Faker::seed(42);
```

<a name="testing-with-factories"></a>
## Тестирование с фабриками

В тестах используйте фабрики, чтобы подготовить нужное состояние базы данных. Затем отправляйте запросы и проверяйте результат с помощью [`assert_model_exists`, `assert_model_missing` и других assertion для базы данных](testing.md#database-assertions):

```rust
// tests/posts.rs
use laravel::testing::prelude::*;

use app::models::{Post, User};

#[laravel::test]
async fn users_can_delete_their_posts(app: Application) -> laravel::Result<()> {
    let user = User::factory().create().await?;
    let post = Post::factory().for_(Post::user, &user).create().await?;

    app.delete(&format!("/posts/{}", post.id))
        .acting_as(&user)
        .await
        .assert_redirect();

    app.assert_model_missing(&post).await;

    Ok(())
}
```

Поскольку вымышленные значения меняются от запуска к запуску, при проверке используйте значения, которые тест задал явно или получил из моделей, возвращённых фабрикой, например `user.email`.
