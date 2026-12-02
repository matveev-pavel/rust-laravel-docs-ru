# Глоссарий перевода документации Laravel Rust

Вторая версия глоссария. Основание: решение Павла 2 декабря 2026 года «основные термины оставлять на английском» и в документации, и в статьях блога. Жаргон кириллицей («кэш», «лог», «коммит», «деплой») он отверг. Правила согласования латинских слов в русской фразе лежат в `style.md`.

Код в обратных апострофах по-прежнему не переводится и не меняется: `handle`, `queue:work`, `failed_jobs`, `Queueable` остаются как есть. Латинский термин из этого глоссария пишется в обычном тексте без апострофов и кавычек.

## Принцип

Термин остаётся латиницей, если выполнены оба условия:

1. Это понятие фреймворка или инфраструктуры: подсистема, её деталь или роль в коде (queue, job, worker, cache, log, listener, policy, hook, lease). Английское слово совпадает с именами типов, команд, атрибутов или ключей конфигурации Laravel Rust (`queue:work`, `#[job]`, `Seeder`, `#[callback]`, `PostPolicy`, `Lease`).
2. Своего русского слова для него в речи разработчиков нет. Русский вариант глоссария 1 был либо переводческой калькой, которой никто не говорит (наполнитель, фиксация, журнал, задание, пауза, слушатель, аренда, утверждение, подмена), либо транслитерацией английского слова (кеш, воркер, хелпер, колбэк, хук, крейт, трейт, продакшен). Транслитерацию Павел отверг, поэтому пишем оригинал.

Термин остаётся русским, если русское слово единственное живое: разработчики сами говорят и пишут им, оно склоняется, давно освоено языком и не спорит с кодом. Это маршрут, модель, запрос, ответ, миграция, валидация, тест, сессия, приложение, база данных, событие, обработчик, шаг, хранилище, блокировка, драйвер, канал. Сюда же общие слова отрасли, которые не являются понятием фреймворка: фронтенд, бэкенд, дашборд, ассеты, релиз, хост, сервис.

Сомневаешься: выбирай латиницу, если слово есть в именах классов, команд или ключей конфигурации Laravel Rust.

Одно исключение из второго условия: queue. Слово «очередь» живое, но Павел назвал queue прямо. Оно входит в одну подсистему с job и worker, и смешанная фраза «worker забирает job из очереди» читается хуже, чем «worker забирает job из queue». К тому же «очередь» в документации постоянно встречается в обычном значении («в свою очередь», «когда подходит его очередь»).

Латинский термин не склоняется и во множественном числе пишется без -s («эти job», «все worker»). Подробности, глаголы и заголовки: `style.md`.

## 1. Латиницей

Род нужен для согласования: «отложенный job», «отдельная queue». Слова из глоссария 1, которые и раньше были латиницей, отмечены в последнем столбце словом «как было».

### Очереди, cache, log, deploy

| Термин | Род | Пример 1 | Пример 2 | В глоссарии 1 |
| --- | --- | --- | --- | --- |
| queue | ж. р. | «отправьте job в queue `emails`» | «каждая queue хранится в своём соединении» | очередь |
| job | м. р. | «каждый job выполняется в новом контексте» | «отложенный job станет доступен через 10 минут» | задание |
| queued job | м. р. | «job в queue хранится в сериализованном виде» | «отправить job в queue» | задание в очереди |
| worker, queue worker | м. р. | «запустите queue worker командой `queue:work`» | «worker забирает job из queue» | воркер, воркер очереди |
| batch (job batch) | м. р. | «объедините job в batch и дождитесь результата» | «пока batch открыт, в него можно добавлять job» | пакет заданий |
| backoff | м. р. | «backoff можно задать списком» | «после ошибки job ждёт 10 секунд, это первый backoff» | задержка перед повтором |
| payload | м. р. | «Laravel записывает имя job в payload» | «job с большим payload» | данные |
| cache | м. р. | «сохраните значение в cache на час» | «хранилище cache по умолчанию» | кеш |
| log | м. р. | «worker записывает предупреждение в log» | «канал log `stack`» | журнал |
| logging | м. р. | «настройка logging» | заголовок страницы «Logging» | журналирование |
| commit (транзакции) | м. р. | «Laravel ставит job в queue только после commit транзакции» | «изменения уже прошли commit» | фиксация |
| commit (Git) | м. р. | «не добавляйте `.env` в commit» | «каждый commit в основную ветку» | закоммитить |
| push (Git) | м. р. | «Laravel Cloud выполняет deploy при каждом push в Git» | «после push в ветку `main`» | пуш |
| deploy | м. р. | «перезапускайте worker при каждом deploy» | «руководство по deploy» | развёртывание |
| production | м. р. | «в production запускайте worker под systemd» | «настройки для production» | продакшен |
| seeder | м. р. | «запустите seeder командой `db:seed`» | «этот seeder создаёт десять пользователей» | наполнитель |
| health check | м. р. | «приложение отвечает на health check по адресу `/up`» | «маршрут health check» | проверка работоспособности |

### Laravel: события, авторизация, тесты, сервисы

| Термин | Род | Пример 1 | Пример 2 | В глоссарии 1 |
| --- | --- | --- | --- | --- |
| listener | м. р. | «listener выполняется в контексте job» | «зарегистрируйте listener для события `OrderShipped`» | слушатель |
| queued listener | м. р. | «listener в queue» | «поставить listener в queue» | слушатель в очереди |
| subscriber (event subscriber) | м. р. | «subscriber подписывается сразу на несколько событий» | «зарегистрируйте subscriber в `src/app.rs`» | подписчик |
| policy | ж. р. | «policy `PostPolicy` проверяет, может ли пользователь изменить пост» | «зарегистрированная policy» | политика |
| middleware | м. р. | «назначьте middleware группе» | «этот middleware удаляет job» | как было |
| guard | м. р. | «guard сессии хранит ID пользователя» | «выберите guard по умолчанию» | как было |
| token | м. р. | «CSRF token проверяется для каждой формы» | «передайте job token владельца блокировки» | токен |
| helper | м. р. | «helper `config` доступен и в job» | «вынесите набор middleware в helper» | хелпер |
| callback | м. р. | «зарегистрируйте callback через `catch`» | «callback для batch» | колбэк |
| hook | м. р. | «hook `failed` вызывается после последней попытки» | «передать модели в hook» | хук |
| fake | м. р. | «вызовите `queue::fake()` и проверьте результат через fake» | «fake действует, пока его дескриптор не уничтожен» | подмена |
| assertion | м. р. | «доступны также assertion `assert_not_pushed::<T>()`» | «проверьте исход через assertion» | утверждение |
| service provider | м. р. | «зарегистрируйте драйвер в методе `register` service provider» | «каждый пакет приносит свой service provider» | сервис-провайдер |
| singleton | м. р. | «зарегистрируйте клиент как singleton» | «один singleton на всё приложение» | синглтон |
| broadcasting | м. р. | «настройка broadcasting» | «событие уходит в канал через broadcasting» | трансляция |
| mailable | м. р. | «передать данные в mailable» | «каждый mailable описывает одно письмо» | как было |
| mailer | м. р. | «переключение на запасной mailer» | «mailer по умолчанию» | мейлер |
| tenant | м. р. | «активный tenant» | «значения контекста, например текущий tenant» | тенант |
| webhook | м. р. | «URL webhook» | «Stripe присылает webhook после оплаты» | вебхук |
| endpoint | м. р. | «endpoint SQS для выбранного региона» | «отдельный endpoint API» | эндпоинт, конечная точка |
| scope (query scope) | м. р. | «локальный scope `published`» | «примените scope к запросу» | область запроса |
| paginator | м. р. | «paginator возвращает страницу результатов» | «JSON из paginator» | пагинатор |
| feature flag | м. р. | «включите feature flag для части пользователей» | «значение feature flag хранится в базе данных» | фича-флаг |
| props | мн. ч. | «общие props доступны каждой странице» | «передайте props в компонент» | пропсы |
| cookie | ср. р. | «зашифрованные cookie» | «Laravel подписывает каждое cookie» | как было |
| slug | м. р. | «найти пост по slug» | «уникальный slug» | как было |
| fallback (fallback-маршрут) | м. р. | «fallback-маршрут срабатывает, когда другие не подошли» | «зарегистрируйте fallback-маршрут последним» | резервный маршрут |
| URL | м. р. | «подписанный URL» | «по этому URL» | как было |
| full-stack | не изм. | «full-stack фреймворк» | «full-stack разработка» | как было |

### Rust, асинхронность, трассировка

| Термин | Род | Пример 1 | Пример 2 | В глоссарии 1 |
| --- | --- | --- | --- | --- |
| crate | м. р. | «сторонние crate» | «добавьте crate `serde` в зависимости» | крейт |
| trait | м. р. | «реализуйте trait `laravel::cache::Store`» | «тип `Batch` реализует trait `Serialize`» | трейт |
| feature (Cargo feature) | ж. р. | «замените feature `database-postgres` на `database-sqlite`» | «драйверу `sqs` нужна feature для работы с базой данных» | фича |
| extractor | м. р. | «extractor `Json<T>` читает тело запроса» | «свой extractor» | экстрактор |
| runtime (async runtime) | м. р. | «асинхронный runtime Tokio» | «runtime запускает задачу на другом потоке» | среда выполнения |
| future | ж. р. | «передайте future без `.await`» | «Laravel дожидается future» | как было |
| derive | не изм. | «структура с derive `Queueable`» | «derive-макрос» | как было |
| turbofish | м. р. | «ждать без turbofish» | «укажите тип через turbofish» | как было |
| span (tracing) | м. р. | «дочерний span» | «каждый job открывает свой span» | спан |
| trace | м. р. | «запрос и job попадают в один trace» | «отправьте trace в Sentry» | трейс |
| release (режим сборки Cargo) | не изм. | «запустите приложение в режиме release» | «сборка release» | как было |

### Workflows

| Термин | Род | Пример 1 | Пример 2 | В глоссарии 1 |
| --- | --- | --- | --- | --- |
| workflow | м. р. | «этот workflow ждёт подтверждения» | заголовок страницы «Workflows» | как было |
| run (экземпляр выполнения) | м. р. | «активный run» | «`RunId` хранит ID run» | запуск |
| sleep | м. р. | «run уходит в sleep на три дня» | «во время sleep worker свободен» | пауза |
| replay | м. р. | «при replay записанные шаги не выполняются заново» | «replay должен давать тот же порядок шагов» | воспроизведение |
| lease | м. р. | «lease для run продлевается каждые 30 секунд» | «срок lease истёк, и другой worker забрал job» | аренда |
| inbox | м. р. | «читать из одного inbox» | «сообщение попадает в inbox run» | как было |

### Аббревиатуры и имена собственные

Как в глоссарии 1: CORS, CSRF, CRUD, SSR, API, CLI, JSON, HTTP, UUID, SQL, OS остаются аббревиатурами («Laravel CLI», «API приложения»). Имена собственные не переводятся: Laravel CLI, Laravel Cloud, Laravel Herd, Composer, Node.js, npm, Git, PowerShell, Vite Plus, Tailwind, TypeScript, DBngin, Postgres.app, Valkey, SQS, DynamoDB и названия из `style.md`. Сюда же pull request (м. р., «для каждого pull request»).

## 2. По-русски

Всё, чего нет в разделе 1, переводится по глоссарию 1. Ниже полный список, сгруппированный так же, с пометками там, где слово стоит рядом с латинским термином.

### Термины Laravel

Очевидные пары без таблицы: application, приложение; framework, фреймворк; request, запрос; response, ответ; route, маршрут; routing, маршрутизация; router, маршрутизатор; route file, файл маршрутов; route group, группа маршрутов; route parameter, параметр маршрута; optional parameter, необязательный параметр; segment, сегмент; constraint, ограничение; prefix, префикс; redirect, перенаправление (глагол «перенаправить»); permanent redirect, постоянное перенаправление; resource, ресурс; resource routes, ресурсные маршруты; nested resource, вложенный ресурс; action (resource), действие; shallow nesting, упрощённое вложение; single resource, одиночный ресурс; subdomain, поддомен; host, хост; domain routing, маршрутизация по домену; trusted hosts, доверенные хосты; form method spoofing, подмена метода формы; current route, текущий маршрут; request lifecycle, жизненный цикл запроса; global middleware, глобальный middleware; route middleware, middleware маршрута; middleware group, группа middleware; page component, компонент страницы; console command, консольная команда; load balancer, балансировщик нагрузки; uptime monitor, мониторинг доступности; session, сессия; configuration, конфигурация; config file, файл конфигурации; config section, секция конфигурации; settings, настройки; environment, окружение; environment variable, переменная окружения; debug mode, режим отладки; encryption, шифрование; encryption key, ключ шифрования; key rotation, ротация ключей; hashing, хеширование; model, модель; route key, ключ маршрута; primary key, первичный ключ; route model binding, привязка модели к маршруту; database, база данных; table, таблица; column, столбец; row, строка; index, индекс; migration, миграция; factory, фабрика; transaction, транзакция; rollback, откат; connection, соединение; query, запрос (рядом с HTTP-запросом «запрос к базе данных»); query string, строка запроса; relationship, отношение; eager loading, жадная загрузка (глагол «жадно загрузить»); pagination, пагинация; cursor, курсор; event, событие; dispatch, отправить; form, форма; field, поле; input, входные данные; validation, валидация (глагол «валидировать»); authentication, аутентификация; authorization, авторизация; signature, подпись; signed URL, подписанный URL; header, заголовок; status code, код состояния; test, тест; testing, тестирование; stub, заглушка; mail, почта; notification, уведомление; channel, канал; presence channel, канал присутствия; error page, страница ошибки; error handler, обработчик ошибок; report (error), сообщить об ошибке; path, путь; welcome page, приветственная страница; regular expression, регулярное выражение; payment gateway, платёжный шлюз; shell, оболочка; shell profile, профиль оболочки; terminal, терминал; installer, установщик; autoscaling, автомасштабирование; scale-to-zero, масштабирование до нуля; object storage, объектное хранилище; preview environment, превью-окружение; stable release, стабильный релиз; release (version), релиз; beta, бета-версия; breaking changes, несовместимые изменения; command, команда; option (CLI), опция; documentation, документация; guide, руководство; directory, каталог; package, пакет; source control, система контроля версий; multi-tenant application, мультитенантное приложение; verified email address, подтверждённый адрес электронной почты; HTTP verb, HTTP-метод; single-page app, одностраничное приложение; URL generation, генерация URL; frontend, фронтенд; backend, бэкенд; frontend assets, ассеты фронтенда; hot reloading, горячая перезагрузка; lint rules, правила линтера; server-side rendering, серверный рендеринг; dashboard, дашборд; probe, проверочный запрос; context values, значения контекста; service, сервис; dependency injection, внедрение зависимостей; boot, загрузка; rate limiting, ограничение частоты; limit, лимит; retry, повтор; attempt, попытка; tries, число попыток; timeout, тайм-аут; delay, задержка (delayed job, отложенный job); chain, цепочка (job chain, цепочка job); failed job, job, завершившийся ошибкой.

| Английский | Русский | Примечание |
| --- | --- | --- |
| handler | обработчик | функция, на которую указывает маршрут; живое русское слово, совпадает с «обработчиком событий» и «обработчиком ошибок» |
| route handler | обработчик маршрута | |
| view | представление | отличается от template |
| template | шаблон | |
| head metadata | метаданные страницы | |
| store (cache store, session store, workflow store) | хранилище | «хранилище cache по умолчанию», «хранилище `database`»; латинское store спорило бы с действием `store` ресурсных маршрутов |
| lock | блокировка | «атомарная блокировка в cache» |
| driver | драйвер | «драйвер queue `database`» |
| service container | контейнер сервисов | короче «контейнер» |
| scheduler, scheduling | планировщик, планирование задач | «задача по расписанию» |
| disk | диск | хранилище файлов |
| tag | тег | |
| CORS | CORS | расшифровку оставляем английской в скобках |
| cross-origin request | кросс-доменный запрос | |
| origin | источник | |
| preflight (request) | предварительный запрос | |
| CSRF protection | защита от CSRF | |
| stateless | без сохранения состояния | |
| logged-in user | вошедший пользователь | |
| wildcard parameter | подстановочный параметр | `{*path}` |
| wildcard | подстановочный знак | символ `*` |
| hash | хеш | |

### Термины Rust и асинхронности

Очевидные пары без таблицы: struct, структура; variant, вариант; function, функция; async function, асинхронная функция; async block, асинхронный блок; method, метод; argument, аргумент; module, модуль; type, тип; error, ошибка; library, библиотека; compiler, компилятор; thread pool, пул потоков; duration, длительность; timestamp, метка времени; deterministic, детерминированный; idempotent, идемпотентный; side effect, побочный эффект; atomic, атомарный; implement, реализовать; at runtime, во время выполнения; dependency, зависимость; binary, исполняемый файл; compile, компилировать; build, сборка; compile time, этап компиляции; enum, перечисление; tuple, кортеж; macro, макрос; attribute, атрибут; impl block, блок impl; associated function, ассоциированная функция; closure, замыкание; import, импортировать; generic, обобщённый; serialize, сериализовать; deserialize, десериализовать; panic, паника; propagate, пробросить; borrow, заимствование; lifetime, время жизни (и в Rust, и у записи в cache); drop, уничтожить; handle (n.), дескриптор; thread, поток; worker thread, рабочий поток; task, задача; spawn, запустить; blocking, блокирующий; concurrent, одновременный; concurrently, параллельно; concurrency, конкурентность; tick, тик; tracing, трассировка; span (duration, `jiff::Span`), промежуток времени.

| Английский | Русский | Примечание |
| --- | --- | --- |
| prelude | прелюдия | ж. р.; так в русской книге по Rust |
| await | дождаться | without awaiting, «не дожидаясь» |
| variable scope (Rust) | область видимости | не путать с query scope |

### Workflows

Очевидные пары без таблицы: active run, активный run; recorded step, записанный шаг; message, сообщение; driver, драйвер; expire, истечь; parallel steps, параллельные шаги; uniqueness key, ключ уникальности; status, статус; cancel, отменить; operator, оператор; progress page, страница прогресса; onboarding, онбординг; control flow, поток управления; branch on, ветвиться по; completion token, token завершения; metadata, метаданные; phase, этап; backend, бэкенд; orchestration, оркестрация; link scanner, сканер ссылок; confirmation page, страница подтверждения; 1-based, с нумерацией от единицы.

| Английский | Русский | Примечание |
| --- | --- | --- |
| step | шаг | «шаг выполняется один раз»; живое слово, `run.step` в коде рядом |
| run (v., step) | выполняться | |
| in flight / in-flight run | незавершённый run | |
| advance | продвижение | «run продвигается» |
| record | записать | |
| persist | сохранить | |
| suspend, resume | приостановить, возобновить | resume (n.), возобновление |
| wake up | пробудиться; пробуждение | wake-up job, job пробуждения |
| wait, wait for | ожидание, ждать | wait token, token ожидания |
| typed token | типизированный token | |
| claim (token) | закрепить | «закрепить token за run» |
| owner / ownership | владелец, владение | |
| store (workflow store) | хранилище | |
| failure, fail | сбой, завершиться ошибкой | permanent failure, окончательный сбой |
| fatal (error) | неисправимая ошибка | |
| compensating transaction | компенсирующая транзакция | |
| fan out | распределить | «распределить работу по worker» |
| unique start | уникальный запуск | здесь «запуск» это действие, а не run |
| idempotency key | ключ идемпотентности | |
| attributes (run) | атрибуты | |
| output | результат | |
| purge, prune | стереть, удалить старые | |
| retention | срок хранения | |
| recover | восстановить | |
| requeue | вернуть в queue | |
| stranded | зависший | «зависшие run» |
| orphan (v.) | оставить без реализации | |
| resume URL | URL возобновления | |
| callback URL | URL для callback | |
| travel (time in tests) | перевести время | |

## 3. Решил сам, можно пересмотреть

1. **event по-русски, listener и subscriber латиницей.** «Событие» живое и встречается в обычном значении (события трассировки, события Stripe), а «слушатель» и «подписчик» это кальки. Получается «listener события `OrderShipped`». Если пара должна быть однородной, второй вариант: event и listener оба латиницей.
2. **handler остаётся «обработчиком».** Слово живое и общее для веба и Rust. Против: страница называется Handlers, а в коде `handle`.
3. **step остаётся «шагом», run становится латиницей.** «Шаг» не спорит ни с чем, а «запуск» путался с запуском команды, приложения и задачи.
4. **token латиницей.** «Токен» живое и склоняется, но это транслитерация, а `Token` и `token` стоят в коде рядом (CSRF, токены API, token ожидания у workflow). Самое спорное решение: «CSRF-токен» привычнее, чем «CSRF token».
5. **store остаётся «хранилищем», lock «блокировкой».** Оба слова живые, а латинское store путалось бы с действием `store` у ресурсных маршрутов.
6. **factory остаётся «фабрикой», scheduler «планировщиком».** Разработчики так и говорят, пара «seeder и фабрика» читается нормально.
7. **Множественное число без -s.** «Все job», а не «все jobs»: так уже писались middleware и cookie, и английское -s путается с именами в коде (`jobs`, `failed_jobs`).
8. **Заголовок страницы, равный латинскому термину, как в оригинале:** «Queues», «Cache», «Logging», «Deployment», «Broadcasting». По образцу «Workflows» из глоссария 1. Внутри текста форма единственного числа.
9. **Глаголы не образуем:** вместо «кешировать» пишем «сохранить в cache», вместо «развернуть» пишем «выложить» или «при deploy». Глагол из глоссария 1 («фиксировать», «воспроизводить», «транслировать») тоже не берём, он возвращает отвергнутый термин.
10. **Род: queue, policy и Cargo feature женского рода, остальные мужского.** Queue и policy по русским «очередь» и «политика», feature по привычной «фиче». Если читаются хуже, перевести все три в мужской род.
