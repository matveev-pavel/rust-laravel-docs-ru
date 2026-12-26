# Laravel Rust на русском

Неофициальный русский перевод документации [Laravel Rust](https://laravel.com/rust/docs/installation). Читать удобнее на сайте: <https://matveev.tech/laravel-rust/>.

Перевод сделан по ветке `0.x` репозитория [laravel/rust-framework](https://github.com/laravel/rust-framework), <!-- upstream -->commit [`cafce43`](https://github.com/laravel/rust-framework/commit/cafce43e5a350acff0b93445b77af5fcae6aae68) от 25 декабря 2026<!-- /upstream -->. Если перевод и оригинал расходятся, верен оригинал.

## Как предложить правку

Нашли ошибку, неточность или неудачную формулировку:

- откройте issue: укажите страницу, фрагмент и как, по-вашему, должно быть;
- или сразу отправьте pull request с правкой нужного файла в `docs/`, например `docs/queues.md`. Правьте только русский текст: код в примерах, якоря и адреса ссылок остаются как в оригинале.

Ошибка в самой документации, а не в переводе, исправляется в [оригинальном репозитории](https://github.com/laravel/rust-framework).

## Что остаётся латиницей

Код в примерах не переводится. Основные термины фреймворка (queue, job, worker, cache, log, deploy и другие) остаются английскими, как их называют сами разработчики. Список терминов: [`glossary.md`](glossary.md), правила перевода: [`style.md`](style.md).

## Что здесь лежит

- `docs/`: 68 переведённых страниц и картинки к ним;
- `glossary.md` и `style.md`: глоссарий и правила перевода.

## Лицензия

Оригинальная документация распространяется по лицензии MIT, Copyright (c) Laravel Holdings Inc. Перевод распространяется на тех же условиях, текст лицензии в [`LICENSE`](LICENSE). Проект не связан с Laravel и не одобрен правообладателем. Laravel — товарный знак Laravel Holdings Inc.
