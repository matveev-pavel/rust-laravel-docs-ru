# Лотерея

- [Введение](#introduction)
- [Розыгрыш](#drawing)
- [Тестирование](#testing)

<a name="introduction"></a>
## Введение

Иногда код нужно выполнять лишь для части запросов. Например, записывать в log дополнительные диагностические данные для 1 запроса из 100 или показывать опрос для обратной связи 1 посетителю из 20. `Lottery` решает, выполнять ли действие, по заданной вами вероятности выигрыша. Сам Laravel использует лотерею, чтобы при обработке запроса с вероятностью 2 из 100 удалять просроченные [сессии](session.md#the-database-session-table).

<a name="drawing"></a>
## Розыгрыш

Создайте лотерею с помощью `Lottery::odds(wins, out_of)` и вызовите `draw()`. При выигрыше метод вернёт `true`. Розыгрыш можно провести в любом месте приложения, например в обработчике или middleware. В этом примере обработчик дашборда показывает опрос с вероятностью 1 из 20 при каждом посещении:

```rust
use laravel::inertia::{self, Page, props};
use laravel::lottery::Lottery;

pub async fn show(user: User) -> Page {
    let survey = Lottery::odds(1, 20).draw();

    inertia::render("Dashboard", props! { user, survey })
}
```

Каждый вызов `draw` запускает новый розыгрыш, поэтому один и тот же пользователь может увидеть опрос при одном посещении и не увидеть при другом. Если для каждого пользователя нужно провести розыгрыш один раз и сохранить результат, например чтобы открыть доступ к новой возможности 1 пользователю из 10, проводите розыгрыш внутри [feature flag](feature-flags.md#defining-features). Laravel хранит значение этого feature flag для каждого пользователя.

<a name="testing"></a>
## Тестирование

Случайный результат делает тест нестабильным, поэтому в тесте можно явно задать результат каждого розыгрыша. В этом тесте каждый розыгрыш заканчивается выигрышем, поэтому дашборд всегда предлагает оставить отзыв:

```rust
use laravel::lottery::Lottery;
use laravel::model::create;
use laravel::testing::prelude::*;

#[laravel::test]
async fn the_dashboard_asks_for_feedback(app: Application) -> laravel::Result<()> {
    let user = create!(User {
        name: "Taylor",
        email: "taylor@laravel.com",
        password: "password",
    })
    .await?;

    Lottery::always_win();

    app.get("/dashboard")
        .acting_as(&user)
        .await
        .assert_inertia()
        .equals("survey", true);

    Ok(())
}
```

Эти функции задают результаты всех розыгрышей в приложении, с которым работает тест, включая розыгрыш для очистки сессий и розыгрыши в ваших feature flag:

```rust
// Every draw wins, whatever its odds...
Lottery::always_win();

// Every draw loses, whatever its odds...
Lottery::always_lose();

// The next draw wins, then one loses, then draws are random again...
Lottery::fix([true, false]);

// Draws are random again...
Lottery::determine_results_normally();
```

У каждого теста свой изолированный экземпляр приложения, поэтому вызов `always_win` в одном тесте никогда не влияет на розыгрыши в тестах, которые выполняются параллельно.

`Lottery::fix` подставляет заранее заданные результаты в том порядке, в котором проходят розыгрыши во всём приложении. В HTTP-тесте middleware сессии проводит розыгрыш для очистки сессий до вызова вашего обработчика. Другие middleware, например [`ShareFeatures`](feature-flags.md#sharing-features-with-pages), тоже могут проводить розыгрыши. Чтобы надёжно задать результат розыгрыша в обработчике, используйте `always_win` или `always_lose` либо зафиксируйте значение конкретного feature flag с помощью [`feature::fake`](feature-flags.md#testing).
