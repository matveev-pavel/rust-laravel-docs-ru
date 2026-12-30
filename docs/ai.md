# SDK для ИИ

- [Введение](#introduction)
- [Конфигурация](#configuration)
    - [Laravel Cloud](#laravel-cloud)
    - [Anthropic](#anthropic)
    - [OpenAI](#openai)
    - [Gemini](#gemini)
    - [ElevenLabs](#elevenlabs)
    - [xAI](#xai)
    - [TypeSafe](#typesafe)
    - [Ollama](#ollama)
    - [Модели по умолчанию](#default-models)
    - [Провайдеры и переключение при сбое](#providers-and-failover)
    - [Провайдеры, заданные при вызове, и пользовательские ключи](#runtime-providers-and-user-keys)
    - [Собственные провайдеры](#custom-providers)
- [Запросы](#prompts)
    - [Параметры запроса](#prompt-options)
    - [Вложения](#attachments)
- [Агенты](#agents)
    - [Определение агентов](#defining-agents)
    - [Вызов агентов](#invoking-agents)
    - [Cache для запросов](#prompt-caching)
- [Потоковая передача](#streaming)
    - [Потоки HTTP](#http-streams)
    - [Чтение потоков в Rust](#consuming-streams-in-rust)
    - [Потоки через broadcasting](#broadcasting-streams)
- [Хранение диалогов](#conversations)
- [Структурированный вывод](#structured-output)
- [Инструменты](#tools)
    - [Определение инструментов](#defining-tools)
    - [Одновременное выполнение и ошибки](#concurrency-and-errors)
    - [Вложенные агенты](#sub-agents)
    - [Динамические инструменты и инструменты провайдера](#dynamic-and-provider-tools)
    - [Выбор инструмента и исправление вызовов](#tool-choice-and-repair)
- [Управление циклом шагов](#controlling-the-step-loop)
    - [Подготовка шагов и условия остановки](#preparing-steps-and-stop-conditions)
    - [Сокращение истории сообщений](#pruning-messages)
    - [Middleware шага](#step-middleware)
- [Подтверждение вызовов инструментов](#tool-approvals)
    - [Когда требуется подтверждение](#requiring-approval)
    - [Просмотр запросов на подтверждение и возобновление работы](#resuming-after-approval)
    - [Полный цикл подтверждения](#complete-approval-flow)
    - [Подтверждения в workflow](#combining-approvals-with-workflows)
- [Изображения](#images)
    - [Генерация и редактирование изображений](#generating-and-editing-images)
    - [Хранение изображений](#storing-images)
- [Аудио](#audio)
    - [Синтез речи](#generating-speech)
    - [Хранение аудио](#storing-audio)
- [Расшифровка аудио](#transcriptions)
    - [Преобразование речи в текст](#transcribing-audio)
    - [Разделение речи по говорящим](#speaker-diarization)
- [Векторные представления](#embeddings)
    - [Генерация векторных представлений](#generating-embeddings)
    - [Мультимодальные векторные представления](#multimodal-embeddings)
    - [Запросы к векторным представлениям](#querying-embeddings)
    - [Инструмент поиска по сходству](#similarity-search-tool)
    - [Cache для векторных представлений](#caching-embeddings)
    - [Пакетная и потоковая обработка](#batching-and-streaming)
- [Классификация](#classification)
    - [Решения «да» или «нет»](#yes-no-decisions)
    - [Выбор варианта](#choosing-an-option)
    - [Оценка по шкале](#rating-on-a-scale)
    - [Несколько вопросов в одном запросе](#asking-multiple-questions)
    - [Типизированные структуры классификации](#typed-classification-structs)
    - [Мультимодальные и структурированные входные данные](#multimodal-and-structured-inputs)
    - [Провайдеры классификации и переключение при сбое](#classification-providers-and-failover)
- [События и трассировка](#events-and-tracing)
- [Тестирование](#testing)
    - [Тестирование агентов](#testing-agents)
    - [Тестирование изображений](#testing-images)
    - [Тестирование аудио](#testing-audio)
    - [Тестирование расшифровки аудио](#testing-transcriptions)
    - [Тестирование векторных представлений](#testing-embeddings)
    - [Тестирование классификации](#testing-classification)

<a name="introduction"></a>
## Введение

SDK для ИИ в Laravel Rust предоставляет единый выразительный API для работы с провайдерами ИИ, такими как OpenAI, Anthropic, Google Gemini, ElevenLabs, xAI и Laravel Cloud. Через этот интерфейс можно создавать многошаговых агентов с инструментами и структурированным выводом, передавать ответы в браузер потоком, генерировать изображения, синтезировать и расшифровывать аудио, создавать векторные представления и классифицировать содержимое.

Например, в приложении поддержки клиентов можно определить агента с инструкциями и инструментами и отправлять ему запросы из любой части приложения:

```rust
use laravel::ai;

#[ai::agent(
    model = "claude-sonnet-5-5",
    instructions = "You are a concise customer support assistant.",
    tools = [lookup_order],
)]
pub struct SupportAgent;

#[ai::tool]
async fn lookup_order(order_id: u64) -> laravel::Result<String> {
    // Load the order from your database...
    Ok(format!("Order #{order_id} is out for delivery."))
}
```

Отправьте агенту запрос и посмотрите в полученном `Response<T>` результат, расход token и историю шагов:

```rust
use laravel::ai::Agent;

use crate::ai::agents::SupportAgent;

let response = SupportAgent.prompt("Where is order #42?").await?;

// response.output               -> "Order #42 is out for delivery."
// response.usage.total_tokens() -> total tokens used across all steps
// response.steps.len()          -> number of model steps taken
```

Можно также вернуть `Response<T>` прямо из обработчика маршрута или вызвать `.stream()`, чтобы передать в браузер поток событий от сервера.

Когда модель вызывает `lookup_order`, Laravel валидирует аргументы, запускает функцию, передаёт результат инструмента обратно модели и продолжает работу, пока модель не закончит отвечать. Агенты можно хранить в `src/ai/agents/`, а общие инструменты — в `src/ai/tools/`. Инструмент также можно разместить рядом с агентом, который его использует.

<a name="configuration"></a>
## Конфигурация

Чтобы использовать SDK для ИИ, включите Cargo feature `ai` у Laravel:

```shell
cargo add laravel-rust --features ai
```

Laravel читает настройки провайдеров из файла `.env`. Задайте `AI_PROVIDER`, чтобы выбрать провайдера по умолчанию для текста (`laravel-cloud`, `anthropic`, `openai`, `gemini`, `xai`, `ollama` или собственное имя, которое вы зарегистрировали в конфигурации). Можно также выбрать отдельных провайдеров по умолчанию для векторных представлений (`AI_EMBEDDINGS_PROVIDER`), классификации (`AI_CLASSIFICATION_PROVIDER`), генерации изображений (`AI_IMAGES_PROVIDER`), генерации аудио (`AI_AUDIO_PROVIDER`) и расшифровки аудио (`AI_TRANSCRIPTION_PROVIDER`):

```ini
AI_PROVIDER=laravel-cloud
AI_EMBEDDINGS_PROVIDER=laravel-cloud
AI_CLASSIFICATION_PROVIDER=laravel-cloud
AI_IMAGES_PROVIDER=gemini
AI_AUDIO_PROVIDER=openai
AI_TRANSCRIPTION_PROVIDER=openai
```

<a name="laravel-cloud"></a>
### Laravel Cloud

[Laravel Cloud Model Gateway](https://laravel.com/cloud/docs/model-gateway) позволяет приложению обращаться к моделям разных провайдеров через единый управляемый шлюз в [Laravel Cloud](https://laravel.com/cloud):

- **Один ключ API для всех провайдеров:** пользуйтесь моделями Anthropic, OpenAI, Google и других провайдеров без отдельных аккаунтов, ключей и платёжных циклов.
- **Общий баланс и лимиты расходов:** расходуйте средства с общего баланса и задавайте месячный лимит для каждого ключа, чтобы держать под контролем расходы на ИИ и агентов.
- **Автоматическая настройка окружения:** при подключении ресурса Model Gateway к окружению в Laravel Cloud переменная `LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY` добавляется автоматически, а расход отображается в дашборде Cloud.

Поскольку `laravel-cloud` — провайдер по умолчанию для текста, векторных представлений и классификации, для локальной разработки нужен только ключ шлюза. Создайте его в дашборде Cloud или через Cloud CLI и добавьте в `.env`:

```ini
LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY=your-gateway-key
```

Идентификаторы моделей имеют формат `provider/model`, например `anthropic/claude-sonnet-5-5` или `openai/gpt-6.2-sol`. Laravel автоматически направляет запросы к моделям Claude через endpoint шлюза для Anthropic Messages, а к остальным моделям — через Open Responses без сохранения состояния.

По умолчанию запросы идут на `https://gateway.laravel.cloud` (`LARAVEL_CLOUD_MODEL_GATEWAY_URL`). Модели по умолчанию и модели разных уровней можно переопределить через `LARAVEL_CLOUD_MODEL`, `LARAVEL_CLOUD_CHEAPEST_MODEL`, `LARAVEL_CLOUD_SMARTEST_MODEL`, `LARAVEL_CLOUD_EMBEDDING_MODEL` (по умолчанию `amazon/nova-2-multimodal-embeddings`) и `LARAVEL_CLOUD_CLASSIFICATION_MODEL` (по умолчанию `cloudflare/clef-2`).

<a name="anthropic"></a>
### Anthropic

Чтобы использовать Messages API от Anthropic, задайте `ANTHROPIC_API_KEY` и укажите `anthropic` в `AI_PROVIDER` в файле `.env`. Через переменные окружения также можно настроить модель по умолчанию или модели отдельных уровней (`Model::Cheapest` и `Model::Smartest`):

```ini
AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=your-api-key
ANTHROPIC_MODEL=claude-sonnet-5-5
```

Переопределите модели отдельных уровней через `ANTHROPIC_CHEAPEST_MODEL` и `ANTHROPIC_SMARTEST_MODEL` или укажите свой endpoint через `ANTHROPIC_BASE_URL`.

<a name="anthropic-beta-headers"></a>
#### Заголовки для бета-функций

Anthropic сначала выпускает некоторые функции в бета-версии. Они включаются через HTTP-заголовок `anthropic-beta`. Чтобы отправлять заголовок для бета-функций или любой другой пользовательский заголовок в запросах к Anthropic, настройте провайдера `anthropic` в `src/app.rs`:

```rust
use laravel::config::ai::{Ai, Anthropic};

.with_config(|config, env| {
    let mut ai = Ai::from_env(env);

    ai.add_provider(
        "anthropic",
        Anthropic::from_env(env)
            .header("anthropic-beta", "server-side-fallback-2026-07-01"),
    );

    config.set(ai);
})
```

Чтобы включить несколько бета-функций сразу, перечислите их имена в одном заголовке через запятую. Если заголовок нужен только для отдельных запросов, зарегистрируйте конфигурацию под отдельным именем провайдера и выбирайте её через `.provider(...)`.

Если для бета-функции также нужно передать отдельное поле в теле запроса, задайте его для `anthropic` через `provider_options`:

```rust
use laravel::ai::{self, ProviderOptions};
use serde_json::json;

let options = ProviderOptions::new()
    .set("anthropic", "fallbacks", json!("default"));

let response = ai::prompt("What drives the vacancy loss in this deal?")
    .provider("anthropic")
    .provider_options(options)
    .await?;
```

<a name="openai"></a>
### OpenAI

Чтобы использовать Responses API от OpenAI, задайте `OPENAI_API_KEY` и укажите `openai` в `AI_PROVIDER`:

```ini
AI_PROVIDER=openai
OPENAI_API_KEY=your-api-key
OPENAI_MODEL=gpt-6.2-sol
```

Переопределите модели отдельных уровней через `OPENAI_CHEAPEST_MODEL` и `OPENAI_SMARTEST_MODEL`. Для векторных представлений задайте модель по умолчанию через `OPENAI_EMBEDDING_MODEL` (по умолчанию `text-embedding-3-small`), а размерность — через `OPENAI_EMBEDDING_DIMENSIONS`. Модели для медиа по умолчанию можно переопределить через `OPENAI_IMAGE_MODEL`, `OPENAI_AUDIO_MODEL` и `OPENAI_TRANSCRIPTION_MODEL`.

<a name="gemini"></a>
### Gemini

Чтобы использовать Gemini Interactions API от Google, задайте `GEMINI_API_KEY` и укажите `gemini` в `AI_PROVIDER`:

```ini
AI_PROVIDER=gemini
GEMINI_API_KEY=your-api-key
GEMINI_MODEL=gemini-4-neon
```

Переопределите модели отдельных уровней через `GEMINI_CHEAPEST_MODEL` и `GEMINI_SMARTEST_MODEL`, модель для векторных представлений — через `GEMINI_EMBEDDING_MODEL` (по умолчанию `gemini-embedding-2`), а модель для классификации — через `GEMINI_CLASSIFICATION_MODEL` (по умолчанию `gemini-decision-2`). Модели для медиа можно переопределить через `GEMINI_IMAGE_MODEL`, `GEMINI_AUDIO_MODEL` и `GEMINI_TRANSCRIPTION_MODEL`, а свой базовый URL задать через `GEMINI_URL`.

<a name="elevenlabs"></a>
### ElevenLabs

Чтобы настроить ElevenLabs для синтеза речи или расшифровки аудио, задайте `ELEVENLABS_API_KEY` и укажите `eleven` в `AI_AUDIO_PROVIDER` или `AI_TRANSCRIPTION_PROVIDER`:

```ini
AI_AUDIO_PROVIDER=eleven
AI_TRANSCRIPTION_PROVIDER=eleven
ELEVENLABS_API_KEY=your-api-key
```

Для голосов ElevenLabs, которые Laravel использует по умолчанию, нужен платный тариф. Если у вас бесплатный тариф, передайте в `.voice(...)` идентификатор голоса, доступного вашему аккаунту.

Модели по умолчанию можно переопределить через `ELEVENLABS_AUDIO_MODEL` (по умолчанию `eleven_multilingual_v2`) и `ELEVENLABS_TRANSCRIPTION_MODEL` (по умолчанию `scribe_v2`), а свой базовый URL задать через `ELEVENLABS_URL`. ElevenLabs поддерживает только генерацию и расшифровку аудио.

<a name="xai"></a>
### xAI

Чтобы генерировать текст или изображения моделями Grok от xAI, задайте `XAI_API_KEY` и укажите `xai` в `AI_PROVIDER` или `AI_IMAGES_PROVIDER`:

```ini
AI_PROVIDER=xai
AI_IMAGES_PROVIDER=xai
XAI_API_KEY=your-api-key
```

Модель по умолчанию и модели отдельных уровней для текста можно переопределить через `XAI_MODEL`, `XAI_CHEAPEST_MODEL` и `XAI_SMARTEST_MODEL`, модель для изображений — через `XAI_IMAGE_MODEL` (по умолчанию `grok-imagine-image-2.0`). Свой базовый URL можно задать через `XAI_URL`.

<a name="typesafe"></a>
### TypeSafe

Чтобы напрямую обращаться к моделям классификации Jev от TypeSafe, задайте `TYPESAFE_API_KEY` и укажите `typesafe` в `AI_CLASSIFICATION_PROVIDER`:

```ini
AI_CLASSIFICATION_PROVIDER=typesafe
TYPESAFE_API_KEY=your-api-key
TYPESAFE_CLASSIFICATION_MODEL=jev-1.14.0
```

Через `TYPESAFE_URL` можно задать свой базовый URL. TypeSafe поддерживает только классификацию, без генерации текста и векторных представлений.

<a name="ollama"></a>
### Ollama

Чтобы запускать локальные модели в Ollama через совместимый с OpenAI Chat Completions API, задайте `AI_PROVIDER=ollama` и выберите нужную модель. По умолчанию Laravel подключается к `http://localhost:11434/v1`:

```ini
AI_PROVIDER=ollama
OLLAMA_URL=http://localhost:11434/v1
OLLAMA_MODEL=llama3.2
OLLAMA_EMBEDDING_MODEL=nomic-embed-text
```

<a name="default-models"></a>
### Модели по умолчанию

У каждого встроенного провайдера есть текстовые модели по умолчанию для уровней `Model::Cheapest`, `Model::Balanced` (используется, если модель не указана) и `Model::Smartest`:

<div style="overflow-x: auto;
    white-space: nowrap;">

| Провайдер | Самая дешёвая | Сбалансированная | Самая умная |
| --- | --- | --- | --- |
| Laravel Cloud | `anthropic/claude-haiku-5-5` | `anthropic/claude-sonnet-5-5` | `anthropic/claude-fable-5-2` |
| Anthropic | `claude-haiku-5-5` | `claude-sonnet-5-5` | `claude-fable-5-2` |
| OpenAI | `gpt-6-luna` | `gpt-6.2-sol` | `gpt-6.3-astra` |
| Gemini | `gemini-3.5-flash-lite` | `gemini-4-hydrogen` | `gemini-4-carbon` |
| xAI | `grok-4.20-non-reasoning` | `grok-4.7` | `grok-4.7` |
| Ollama | `llama3.2` | `llama3.2` | `llama3.2` |

</div>

У провайдеров, которые поддерживают [изображения](#images), [аудио](#audio) или [расшифровку аудио](#transcriptions), есть модели для медиа по умолчанию:

<div style="overflow-x: auto;
    white-space: nowrap;">

| Провайдер | Изображения | Аудио | Расшифровка аудио |
| --- | --- | --- | --- |
| OpenAI | `gpt-image-2.6-flare` | `gpt-4o-mini-tts` | `gpt-transcribe` |
| Gemini | `gemini-nano-banana-3` | `gemini-3.8-flash-lite-tts` | `gemini-3.5-transcribe` |
| ElevenLabs | - | `eleven_multilingual_v2` | `scribe_v2` |
| xAI | `grok-imagine-image-2.0` | - | - |

</div>

У провайдеров, которые поддерживают [векторные представления](#embeddings), также есть модель по умолчанию для их генерации:

<div style="overflow-x: auto;
    white-space: nowrap;">

| Провайдер | Модель |
| --- | --- |
| Laravel Cloud | `amazon/nova-2-multimodal-embeddings` |
| OpenAI | `text-embedding-3-small` |
| Gemini | `gemini-embedding-2` |
| Ollama | `nomic-embed-text` |

</div>

У провайдеров, которые поддерживают [классификацию](#classification), есть модель по умолчанию для принятия решений:

<div style="overflow-x: auto;
    white-space: nowrap;">

| Провайдер | Модель |
| --- | --- |
| Laravel Cloud | `cloudflare/clef-2` |
| TypeSafe | `jev-1.14.0` |
| Gemini | `gemini-decision-2` |

</div>

<a name="providers-and-failover"></a>
### Провайдеры и переключение при сбое

Если переменных окружения недостаточно, например чтобы зарегистрировать шлюз, совместимый с OpenAI, или настроить автоматическое переключение между провайдерами, измените `laravel::config::ai::Ai` в `src/app.rs`. Возьмите за основу `Ai::from_env(env)` и добавьте только нужных провайдеров:

```rust
use laravel::config::ai::{Ai, OpenAiCompatible, ProviderConfig};

.with_config(|config, env| {
    let mut ai = Ai::from_env(env);

    ai.add_provider(
        "groq",
        OpenAiCompatible::new("https://api.groq.com/openai/v1")
            .api_key(env.get("GROQ_API_KEY").unwrap_or_default())
            .default_model("llama-3.3-70b-versatile"),
    );

    ai.add_provider(
        "resilient",
        ProviderConfig::failover(["anthropic", "openai", "groq"]),
    );

    ai.default = "resilient".into();

    config.set(ai);
})
```

При временном сбое Laravel пробует провайдеров из списка по порядку. К таким сбоям относятся превышение лимита запросов (`429`), перегрузка (`529`), ошибка сервера (`5xx`) или сбой соединения. При ошибке валидации на стороне клиента (`400`) запрос не повторяется. Если поток уже отправил вызывающей стороне хотя бы один token, переключения не будет.

Если агент может переключаться между провайдерами, передайте ему уровень модели, например `Model::Cheapest`, `Model::Balanced` или `Model::Smartest`, вместо конкретного идентификатора модели:

```rust
use laravel::ai::{self, Model};

let response = ai::prompt("Classify this ticket.")
    .provider("resilient")
    .model(Model::Cheapest)
    .await?;
```

Каждый провайдер из списка выбирает свою настроенную модель для уровней `Model::Cheapest`, `Model::Balanced` (модель этого провайдера по умолчанию) и `Model::Smartest`.

<a name="runtime-providers-and-user-keys"></a>
### Провайдеры, заданные при вызове, и пользовательские ключи

В некоторых мультитенантных приложениях рабочие пространства или пользователи могут предоставлять собственные ключи API вместо общего ключа из окружения. Чтобы обойтись без глобальной регистрации провайдера в `src/app.rs`, передайте конфигурацию встроенного провайдера прямо в `provider` при любом запросе или вызове агента:

```rust
use laravel::ai;
use laravel::config::ai::Gemini;

pub async fn summarize(api_key: &str, text: &str) -> laravel::Result<String> {
    let response = ai::prompt(format!("Summarize this document:\n\n{text}"))
        .provider(Gemini::with_api_key(api_key))
        .await?;

    Ok(response.output)
}
```

У каждой структуры встроенного провайдера есть конструктор `with_api_key` (`Anthropic::with_api_key`, `OpenAi::with_api_key`, `Gemini::with_api_key` и `LaravelCloud::with_api_key`) и методы настройки, которые можно вызывать цепочкой, например `base_url` и `default_model`. Если endpoint совместим с OpenAI, передайте `OpenAiCompatible::new("https://api.groq.com/openai/v1").api_key(key)` напрямую.

Laravel создаёт таких провайдеров заново для каждого такого вызова и не сохраняет их в реестре приложения, поэтому учётные данные одного tenant не попадут в другой запрос.

Чтобы переключаться между провайдерами, заданными при вызове или в конфигурации, без согласования типов элементов массива, вызовите `fallback` после `provider`:

```rust
use laravel::ai::{self, Model};
use laravel::config::ai::{Anthropic, Gemini};

pub async fn answer(anthropic_key: &str, gemini_key: &str, question: &str) -> laravel::Result<String> {
    let response = ai::prompt(question)
        .provider(Anthropic::with_api_key(anthropic_key))
        .fallback(Gemini::with_api_key(gemini_key))
        .fallback("openai")
        .model(Model::Balanced)
        .await?;

    Ok(response.output)
}
```

Когда переиспользуемый агент работает для конкретного tenant, храните ключ этого tenant в структуре агента и передавайте его в конфигурацию провайдера, которую возвращает `Agent::options`. Laravel использует этого провайдера на каждом шаге цикла вызова инструментов агента:

```rust
use laravel::ai::{Agent, AgentOptions};
use laravel::config::ai::Anthropic;

pub struct WorkspaceAssistant {
    pub api_key: String,
}

impl Agent for WorkspaceAssistant {
    type Output = String;

    fn instructions(&self) -> String {
        "You answer questions about this workspace.".into()
    }

    fn options(&self) -> AgentOptions {
        AgentOptions::default()
            .provider(Anthropic::with_api_key(&self.api_key))
    }
}
```

Если у вас есть собственный экземпляр `TextProvider`, созданный во время выполнения, его можно передать прямо в `provider` через `ai::custom_provider(instance)` или `ProviderTarget::custom_named("name", instance)`. В тестах `ai::fake()` перехватывает и вызовы с провайдером, заданным во время выполнения, поэтому тесты не отправляют реальные HTTP-запросы.

<a name="custom-providers"></a>
### Собственные провайдеры

Чтобы подключить внутренний шлюз или другого поставщика моделей, реализуйте `TextProvider` и зарегистрируйте драйвер через `app.ai()` в `src/app.rs` или в [service provider](packages.md#service-providers). `TextProvider` обрабатывает один шаг модели за раз, а цикл Laravel поверх него выполняет инструменты, повторяет запросы структурированного вывода, применяет middleware, обрабатывает подтверждения и передаёт результаты потоком:

```rust
use laravel::ai::{StepEvent, StepRequest, StepResponse, StepStream, TextProvider};
use laravel::http::client;
use serde::Deserialize;
use serde_json::json;

struct InternalGateway {
    endpoint: String,
}

#[derive(Deserialize)]
struct GatewayReply {
    text: String,
}

impl TextProvider for InternalGateway {
    async fn stream_step(
        &self,
        request: &StepRequest,
    ) -> laravel::Result<StepStream> {
        let reply: GatewayReply = client::post(&self.endpoint)
            .json(json!({
                "model": request.model,
                "messages": request.messages,
            }))
            .await?
            .json()?;

        let response = StepResponse::text(
            &reply.text,
            &request.provider,
            &request.model,
        );

        let stream = futures_util::stream::iter([
            Ok(StepEvent::TextDelta {
                id: "0".into(),
                delta: reply.text,
            }),
            Ok(StepEvent::Finish(response)),
        ]);

        Ok(Box::pin(stream))
    }
}
```

Метод `stream_step` возвращает поток элементов `StepEvent`, например `StepEvent::TextDelta` для очередного фрагмента текста. Поток завершается событием `StepEvent::Finish(StepResponse)` с текстом завершённого шага, именем провайдера и идентификатором модели. Достаточно реализовать `stream_step`. Метод `TextProvider::generate_step` собирает поток автоматически, но его можно переопределить, если у провайдера есть более быстрый endpoint без потоковой передачи.

Зарегистрируйте драйвер через `extend` в `src/app.rs` и укажите его у именованного провайдера в `Ai`:

```rust
// src/app.rs
use laravel::config::ai::{Ai, ProviderConfig};

Application::configure()
    .with_config(|config, env| {
        let mut ai = Ai::from_env(env);

        ai.add_provider(
            "gateway",
            ProviderConfig::custom("internal-gateway")
                .default_model("internal-v1"),
        );

        config.set(ai);
    })
    .with_services(|app| {
        app.ai().extend("internal-gateway", async |_app, _definition| {
            Ok(InternalGateway {
                endpoint: "https://llm.internal".into(),
            })
        });
    })
```

Laravel вызывает фабрику при первом обращении и передаёт ей [контейнер](container.md) и `definition` провайдера. Так можно получить общие singleton или прочитать из определения собственные настройки.

Если вы поставляете собственного провайдера в составе пакета, вызовите `app.ai().extend(...)` в методе `register` вашего [service provider](packages.md#service-providers), чтобы приложения могли ссылаться на драйвер по имени в своей конфигурации `Ai`.

<a name="prompts"></a>
## Запросы

Если нужно быстро сгенерировать ответ без отдельной структуры агента, вызовите `ai::prompt` для простого текста или `ai::agent` для системных инструкций, инструментов или структурированного вывода. Обе функции возвращают `PendingPrompt`, результат которого можно дождаться через `.await` или получить потоком через `.stream()`:

```rust
use laravel::ai;

let summary = ai::prompt("Summarize this changelog in two bullets.")
    .await?
    .output;
```

Если запросу нужны системные инструкции, используйте `ai::agent`:

```rust
use laravel::ai;

let response = ai::agent("You are a terse technical editor.")
    .prompt("Tighten this paragraph: ...")
    .await?;
```

<a name="prompt-options"></a>
### Параметры запроса

И разовые запросы, и именованные агенты возвращают `PendingPrompt`. Параметры генерации можно настроить, прежде чем дожидаться результата. Выберите провайдера и идентификатор модели, настройте выборку через `temperature` или `top_p`, ограничьте длину вывода через `max_tokens` и число шагов цикла вызова инструментов через `max_steps`, а также задайте тайм-аут запроса через `timeout`:

```rust
use laravel::ai;
use laravel::time::ToSpan;

let response = ai::prompt("Summarize this changelog in two bullets.")
    .provider("anthropic")
    .model("claude-sonnet-5-5")
    .max_tokens(300)
    .timeout(30.seconds())
    .await?;
```

Вместо идентификатора модели конкретного провайдера можно передать уровень (`Model::Cheapest`, `Model::Balanced` или `Model::Smartest`) и цепочкой указать через `fallback` провайдеров, к которым Laravel обратится при сбое основного:

```rust
use laravel::ai::{self, Model};

let response = ai::prompt("Classify this support ticket.")
    .provider("anthropic")
    .fallback("openai")
    .model(Model::Cheapest)
    .await?;
```

Для моделей с поддержкой рассуждений можно также задать объём вычислений на рассуждение через `reasoning` (`ReasoningEffort::Low`, `Medium` или `High`):

```rust
use laravel::ai::{self, Model, ReasoningEffort};

let response = ai::prompt("Debug why this SQL query produces duplicate rows.")
    .model(Model::Smartest)
    .reasoning(ReasoningEffort::High)
    .await?;
```

<a name="attachments"></a>
### Вложения

Чтобы отправить изображение, PDF или другой документ вместе с запросом, передайте `ai::Attachment` в `.attach(...)` у любого `PendingPrompt`.

Если содержимое файла уже в памяти, используйте `Attachment::from_bytes`. Чтобы передать удалённое изображение или документ по URL, используйте `Attachment::from_url`:

```rust
use laravel::ai::{self, Attachment};

let response = ai::prompt("Extract the invoice total from this PDF.")
    .attach(Attachment::from_bytes(pdf_bytes, "application/pdf"))
    .await?;

let description = ai::prompt("Describe what is shown in this screenshot.")
    .attach(Attachment::from_url("https://example.com/screen.png", "image/png"))
    .await?;
```

Чтобы приложить файл с [диска хранилища](filesystem.md) по умолчанию, с именованного диска или по локальному пути относительно корня приложения, используйте `Attachment::from_storage`, `Attachment::from_storage_disk` или `Attachment::from_path` соответственно. Каждый из этих методов определяет MIME-тип и имя файла по пути и читает файл при выполнении запроса:

```rust
use laravel::ai::{self, Attachment};

let response = ai::prompt("Summarize the line items on this invoice.")
    .attach(Attachment::from_storage("invoices/2026-04.pdf"))
    .await?;

let report = Attachment::from_storage_disk("s3", "reports/q1.pdf");
let terms = Attachment::from_path("resources/terms.pdf");
```

Чтобы приложить [загруженный файл](requests.md#files) из multipart-формы, передайте `&input.receipt` прямо в `.attach(...)`. Laravel читает файл только при выполнении запроса. Это также работает с `ai::embed`, `ai::classify`, `ai::image` и `ai::transcribe`:

```rust
use laravel::ai;

let response = ai::prompt("Extract the merchant name and total from this receipt.")
    .attach(&input.receipt)
    .await?;
```

Чтобы задать отображаемое имя файла или переопределить автоматически определённый MIME-тип у любого вложения (в том числе `Attachment::from_upload(&input.receipt)`), вызовите цепочкой `.name(...)` и `.content_type(...)`:

```rust
use laravel::ai::Attachment;

let invoice = Attachment::from_storage("exports/42.bin")
    .name("invoice-42.pdf")
    .content_type("application/pdf");
```

<a name="agents"></a>
## Агенты

Разовые запросы подходят для быстрой генерации, но большинству функций на базе ИИ одного разового запроса мало. Чтобы использовать одни и те же инструкции, инструменты, настройки модели или структурированный вывод в обработчиках маршрутов, job в queue и тестах, определите отдельную структуру агента. Агент — это ассистент для конкретной задачи, например для подготовки сводок по обращениям, работы с платежами или работы с документацией. Настройте его один раз и отправляйте ему запросы там, где он нужен приложению.

<a name="defining-agents"></a>
### Определение агентов

По соглашению агенты размещают в `src/ai/agents/`, а общие инструменты — в `src/ai/tools/`. Инструмент можно также разместить рядом с агентом, который его использует.

Если у агента постоянные инструкции и нет состояния для отдельных вызовов, добавьте `#[ai::agent]` прямо к структуре без полей. В атрибуте можно указать `instructions`, `output`, `tools`, `middleware` и параметры модели:

```rust
// src/ai/agents/ticket_summarizer.rs
use laravel::ai::{self, Agent};

#[ai::agent(
    provider = "anthropic",
    model = "claude-sonnet-5-5",
    instructions = "Summarize incoming support tickets in two concise sentences.",
    max_steps = 4,
)]
pub struct TicketSummarizer;
```

Если агенту нужно состояние для отдельного вызова, динамические инструкции или собственные hook для цикла, реализуйте для структуры trait `Agent` и поместите `#[ai::agent]` на блок `impl`:

```rust
use laravel::ai::{self, Agent};
use laravel::prelude::*;

use crate::models::User;

pub struct BillingAgent {
    pub user: User,
}

#[ai::agent(
    provider = "anthropic",
    model = "claude-sonnet-5-5",
    max_steps = 10,
    timeout = 60.seconds(),
)]
impl Agent for BillingAgent {
    fn instructions(&self) -> String {
        format!("You help {} with invoices and refunds.", self.user.name)
    }
}
```

<a name="invoking-agents"></a>
### Вызов агентов

Определив агента, вызовите `.prompt(...)` на его экземпляре и дождитесь результата в любой части приложения, например в обработчике маршрута, job в queue или консольной команде:

```rust
use laravel::ai::Agent;

use crate::ai::agents::TicketSummarizer;

let response = TicketSummarizer
    .prompt(&ticket.body)
    .await?;

let summary = &response.output;
```

Любой параметр из `#[ai::agent(...)]` можно переопределить для одного вызова через построитель `PendingPrompt`, прежде чем дожидаться результата:

```rust
use laravel::ai::Agent;

use crate::ai::agents::BillingAgent;

let response = BillingAgent { user }
    .prompt("Why was my invoice higher this month?")
    .model("claude-opus-5-5")
    .max_steps(5)
    .await?;
```

К запросу агента можно также добавить [вложения](#attachments), вызвав `.attach(...)` в цепочке:

```rust
use laravel::ai::{Agent, Attachment};

use crate::ai::agents::BillingAgent;

let response = BillingAgent { user }
    .prompt("Review the line items on this invoice.")
    .attach(Attachment::from_storage("invoices/2026-04.pdf"))
    .await?;
```

#### Содержимое ответа

В `Response<T>` хранятся разобранный `output` (`String` для агентов, возвращающих простой текст, или ваш тип [структурированного вывода](#structured-output)), исходный `text` последнего шага, рассуждения модели `reasoning`, ссылки на источники `citations`, собранные инструментами поиска в интернете, а также `provider` и `model`, которые дали ответ:

```rust
let response = BillingAgent { user }
    .prompt("Why was my invoice higher this month?")
    .await?;

// Plain-text responses implement Display and AsRef<str>...
let reply = &response.output;

if !response.reasoning.is_empty() {
    tracing::debug!(reasoning = %response.reasoning, "Model reasoning");
}

for citation in &response.citations {
    tracing::info!(url = %citation.url, "Cited source");
}
```

#### Расход token и шаги

В каждом ответе `response.usage` суммирует расход token по всем шагам. Поле `input_tokens` хранит общее число token запроса, отправленных модели, включая token из cache. Поле `output_tokens` хранит общее число сгенерированных token ответа, включая token рассуждений. Метод `total_tokens()` возвращает их сумму:

```rust
tracing::info!(
    provider = %response.provider,
    model = %response.model,
    input_tokens = response.usage.input_tokens,
    output_tokens = response.usage.output_tokens,
    total_tokens = response.usage.total_tokens(),
    steps = response.steps.len(),
    stopped_by = ?response.stopped_by,
    "Agent run completed",
);
```

Если провайдер сообщает сведения о [cache для запросов](#prompt-caching) или расходе token на рассуждения, соответствующие необязательные счётчики доступны в `cache_read_input_tokens`, `cache_write_input_tokens` и `reasoning_tokens`. Вызовите `uncached_input_tokens()`, чтобы узнать число входных token, которые не читались из cache и не записывались в него:

```rust
let cached = response.usage.cache_read_input_tokens.unwrap_or(0);
let uncached = response.usage.uncached_input_tokens();
```

Некоторые провайдеры также сообщают сведения, которые влияют на стоимость запроса и не сводятся к подсчёту token. Например, Anthropic сообщает `speed` и число обращений к веб-поиску. В `raw_usage` каждого шага хранится объект `usage` провайдера в виде `serde_json::Value`, поэтому можно прочитать любое переданное провайдером поле:

```rust
for step in &response.steps {
    let speed = step.raw_usage["speed"].as_str();
    let searches = step.raw_usage["server_tool_use"]["web_search_requests"].as_u64();

    tracing::info!(step = step.number, speed, searches, "Step finished");
}
```

Набор ключей в `raw_usage` зависит от провайдера. Если провайдер не передал ключ, обращение к нему даёт `null`, поэтому `as_str` и `as_u64` возвращают `None`.

В `response.steps` хранятся по порядку все завершённые шаги модели. Поле `response.stopped_by` показывает, почему завершился цикл, например `StoppedBy::Model`, `StoppedBy::MaxSteps` или `StoppedBy::Approval`.

#### Возврат ответа из обработчика

Тип `Response<T>` реализует `IntoResponse`, поэтому можно дождаться результата запроса и вернуть его прямо из обработчика маршрута:

```rust
use laravel::ai::{self, Agent};
use laravel::prelude::*;

use crate::ai::agents::TicketSummarizer;

#[laravel::input]
pub struct SummarizeTicket {
    #[validate(required)]
    pub ticket: String,
}

pub async fn summarize(
    Valid(input): Valid<SummarizeTicket>,
) -> laravel::Result<ai::Response<String>> {
    TicketSummarizer.prompt(&input.ticket).await
}
```

Вызов `.prompt(...).await` дожидается окончания генерации и отправляет результат одним HTTP-ответом без потоковой передачи. Тип `Response<String>` возвращает простой текст с кодом `200 OK`, а `Response<T>` с типом структурированного вывода — JSON с кодом `200 OK`. Если работа приостановлена для подтверждения вызова инструмента, возвращается JSON с полем `pending_approvals` и кодом `202 Accepted`.

Чтобы передавать token в браузер по мере их поступления, вызовите `.stream()`, как показано в разделе [Потоки HTTP](#http-streams).

<a name="prompt-caching"></a>
### Cache для запросов

Если на каждом шаге агент отправляет длинные инструкции или много определений инструментов, включите cache для запросов в `#[ai::agent(...)]` или при вызове, чтобы отметить эти блоки для сохранения в cache на стороне провайдера:

```rust
#[ai::agent(
    model = "claude-sonnet-5-5",
    cache_instructions,
    cache_tool_definitions,
)]
impl Agent for DocsAgent {
    fn instructions(&self) -> String {
        include_str!("../../docs/reference.md").into()
    }
}
```

Anthropic преобразует эти флаги во временные точки сохранения через `cache_control`. В `response.usage` попадают счётчики `cache_write_input_tokens` и `cache_read_input_tokens`, когда провайдер их возвращает.

<a name="streaming"></a>
## Потоковая передача

<a name="http-streams"></a>
### Потоки HTTP

Метод `PendingPrompt::stream()` возвращает `Stream<T>`, который реализует `IntoResponse`. Его можно вернуть прямо из любого обработчика маршрута как поток событий от сервера:

```rust
use laravel::ai::{self, Stream};
use laravel::prelude::*;

pub async fn chat(message: String) -> Stream<String> {
    ai::agent("You are a helpful assistant.")
        .prompt(message)
        .stream()
}
```

По умолчанию Laravel отправляет именованные события SSE (`stream_start`, `text_delta`, `tool_call`, `tool_result`, `step_finish`, `stream_end`) с payload в формате JSON:

```text
event: stream_start
data: {"type":"stream_start","invocation_id":"...","provider":"anthropic","model":"claude-sonnet-5-5"}

event: text_delta
data: {"type":"text_delta","id":"text-0","delta":"Hello"}

event: text_delta
data: {"type":"text_delta","id":"text-0","delta":", world!"}

event: stream_end
data: {"type":"stream_end","output":"Hello, world!","usage":{"input_tokens":18,"output_tokens":4}}
```

Чтобы подключить готовую библиотеку чата для фронтенда без собственного парсера SSE, переключите формат передачи на [потоковый протокол Vercel AI SDK](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol) через `.vercel()` (совместим с `useChat`) или на [протокол Agent User Interaction (AG-UI)](https://docs.ag-ui.com) через `.ag_ui()` (совместим с клиентами AG-UI, такими как CopilotKit):

```rust
// Vercel AI SDK stream protocol (sets `x-vercel-ai-ui-message-stream: v1`)...
pub async fn vercel_chat(message: String) -> Stream<String> {
    ai::agent("You are a helpful assistant.")
        .prompt(message)
        .stream()
        .vercel()
}

// Agent User Interaction (AG-UI) protocol...
pub async fn ag_ui_chat(message: String) -> Stream<String> {
    ai::agent("You are a helpful assistant.")
        .prompt(message)
        .stream()
        .ag_ui()
}
```

Некоторые клиенты AG-UI, например [TanStack AI](https://tanstack.com/ai), сами выбирают значения `threadId` и `runId`, отправляют их с каждым запросом и ожидают получить те же значения в ответе. По умолчанию Laravel передаёт идентификатор [диалога](#conversations) в `threadId` и создаёт новый `runId` для каждого запроса на генерацию. Чтобы Laravel вернул идентификаторы клиента, передайте их в `thread_id` и `run_id`:

```rust
#[laravel::input]
#[serde(rename_all = "camelCase")]
#[validate(authenticated)]
pub struct ChatInput {
    pub message: String,
    pub thread_id: String,
    pub run_id: String,
}

pub async fn chat(Valid(input): Valid<ChatInput>) -> Stream<String> {
    ai::agent("You are a helpful assistant.")
        .prompt(input.message)
        .stream()
        .ag_ui()
        .thread_id(input.thread_id)
        .run_id(input.run_id)
}
```

Если браузер отключается посреди передачи, Laravel уничтожает приёмник потока и сразу отменяет запрос к провайдеру, чтобы вы не платили за неиспользованные token.

Чтобы записать, чем завершилась передача ответа, добавьте callback `on_finish`, который получает итоговый `Response<T>`, и `on_error`, который получает ошибку при сбое потока, например при перегрузке провайдера во время передачи. Если браузер отключается до завершения потока, Laravel вместо них вызывает `on_abort`:

```rust
use laravel::ai::{self, Stream};

pub async fn chat(message: String) -> Stream {
    ai::prompt(message)
        .stream()
        .on_finish(async |response| record_usage(response.usage).await)
        .on_error(async |error| record_failure(&error).await)
        .on_abort(|| tracing::info!("client disconnected mid-stream"))
}
```

<a name="consuming-streams-in-rust"></a>
### Чтение потоков в Rust

Тип `Stream<T>` реализует `futures_util::Stream<Item = laravel::Result<Event<T>>>`. В Rust можно перебрать события, добавить callback `on_finish`, `on_error` или `on_abort` либо вызвать `.finish().await`, чтобы получить итоговый `Response<T>`:

```rust
use futures_util::StreamExt;
use laravel::ai::{self, Event};

let mut stream = ai::prompt("Write a haiku about Rust.")
    .stream()
    .on_finish(|response| async move {
        tracing::info!(tokens = response.usage.total_tokens(), "stream finished");
        Ok(())
    });

while let Some(event) = stream.next().await {
    if let Event::TextDelta { delta, .. } = event? {
        print!("{delta}");
    }
}
```

Поток выдаёт следующие варианты `Event<T>`:

- **Жизненный цикл** — `StreamStart`, `StepStart`, `StepFinish(Step)`, `Finished(Response<T>)`
- **Текст** — `TextStart`, `TextDelta { id, delta }`, `TextEnd`
- **Рассуждения** — `ReasoningStart`, `ReasoningDelta { id, delta }`, `ReasoningEnd`
- **Инструменты** — `ToolInputStart`, `ToolInputDelta`, `ToolInputError`, `ToolCall(ToolCall)`, `ToolResult { result, preliminary }`, `ToolApprovalRequest { pending_approvals }`
- **Метаданные провайдера** — `ProviderTool`, `Citation(Citation)`

<a name="broadcasting-streams"></a>
### Потоки через broadcasting

Чтобы передавать вывод агента потоком из [job в queue](queues.md) в подключённые браузеры по WebSocket, вызовите `broadcast` с [каналом broadcasting](broadcasting.md):

```rust
use laravel::ai;
use laravel::broadcast::Channel;

let response = ai::prompt("Generate the quarterly summary.")
    .broadcast(Channel::private("reports.42")?)
    .await?;
```

Каждое событие потока сразу публикуется в канале под своим именем, например `text_delta` или `stream_end`. Когда генерация завершится, `broadcast` вернёт итоговый `Response<T>`.

<a name="conversations"></a>
## Хранение диалогов

По умолчанию вызовы агентов не сохраняют состояние и ничего не записывают в базу данных. Чтобы автоматически сохранять историю диалога из нескольких обменов сообщениями, достаточно создать таблицы диалогов и вызвать `.for_user(...)` при обращении к агенту. Дополнительный trait или атрибут агенту не нужен.

Сначала создайте таблицы `agent_conversations` и `agent_conversation_messages`, добавив `laravel::ai::tables!()` в файл [миграции](migrations.md):

```rust
// database/migrations/0001_01_01_000004_create_agent_conversations_tables.rs
laravel::ai::tables!();
```

Затем привяжите агента к владельцу. Для этого передайте в `for_user` ссылку на [модель](models.md), например `&user`, или кортеж `(type, id)`, например `("users", user_id)`. При первом обмене Laravel создаёт строку диалога, формирует `title` из первого запроса и возвращает сгенерированный UUIDv7 в `response.conversation_id`. При следующих обращениях передавайте этот идентификатор в `resume`, чтобы Laravel загрузил предыдущие сообщения и добавил новый обмен:

```rust
use laravel::ai::Agent;

use crate::ai::agents::SupportAgent;
use crate::models::User;

pub async fn chat(user: &User) -> laravel::Result<String> {
    // Start a new conversation for this user...
    let first = SupportAgent
        .for_user(user)
        .prompt("Hi, my name is Taylor.")
        .await?;

    let conversation_id = first.conversation_id.expect("conversation created");

    // Continue the same conversation later...
    let second = SupportAgent
        .for_user(user)
        .resume(&conversation_id)
        .prompt("What is my name?")
        .await?;

    Ok(second.output)
}
```

Если endpoint принимает необязательный идентификатор диалога (при `None` начинает новый, при `Some` продолжает прежний), передайте его прямо в `.conversation(...)`:

```rust
let reply = SupportAgent
    .for_user(&user)
    .conversation(input.conversation_id)
    .prompt(&input.message)
    .await?;
```

Для разового запроса `.conversation(input.conversation_id, &user)` делает то же самое за один вызов.

Прежде чем загрузить сообщения, Laravel проверяет, совпадает ли пара `(participant_type, participant_id)` сохранённого диалога с данными вызывающего пользователя. Если другой пользователь попытается продолжить чужой диалог по его идентификатору, Laravel вернёт `404 Not Found`.

Laravel сохраняет каждое сообщение сразу после его шага, не дожидаясь завершения всего обмена. Если многошаговый вызов завершится ошибкой или клиент отключится, запрос пользователя и все завершённые вызовы инструментов останутся в базе данных.

Если к сообщению добавили [вложения](#attachments) с диска хранилища или по локальному пути, Laravel сохраняет ссылку на каждый файл и при следующих обменах читает его заново. Поэтому храните эти файлы, пока диалог может продолжаться. Если файл удалён, Laravel сообщает модели, что вложение больше недоступно, и продолжает диалог. Загруженные файлы сохраняются в базе данных вместе с сообщением. Если файл большой, сначала [сохраните его в хранилище](filesystem.md), а затем прикрепите через `Attachment::from_storage`.

<a name="limiting-loaded-messages"></a>
#### Ограничение числа загружаемых сообщений

При возобновлении диалога Laravel по умолчанию загружает 100 последних сообщений. Если граница выборки разделяет вызов инструмента и его результат, Laravel убирает из начала списка результат без вызова. Чтобы изменить размер выборки, задайте `max_conversation_messages` в `#[ai::agent(...)]` или добавьте `.max_conversation_messages(...)` к цепочке вызова:

```rust
#[ai::agent(
    model = "claude-sonnet-5-5",
    max_conversation_messages = 50,
)]
impl Agent for SupportAgent {
    // ...
}

// Or override it for a single turn...
let reply = SupportAgent
    .for_user(user)
    .resume(&conversation_id)
    .max_conversation_messages(25)
    .prompt("What did we decide?")
    .await?;
```

<a name="pruning-old-conversations"></a>
#### Удаление старых диалогов

Чтобы удалить из базы данных неактивные диалоги вместе с их сообщениями, вызовите `ai::prune_conversations` и укажите срок хранения, например внутри [задачи по расписанию](scheduling.md). Функция возвращает число удалённых диалогов:

```rust
use laravel::ai;
use laravel::time::ToSpan;

let deleted = ai::prune_conversations(30.days()).await?;
```

<a name="attaching-metadata"></a>
#### Добавление метаданных

Чтобы сохранить метаданные приложения, например `ticket_id` или `source`, в диалоге и его сообщениях, вызовите `.meta(...)` в цепочке с `for_user` или с запросом агента. Laravel добавит ваши ключи в `agent_conversations.meta` и `agent_conversation_messages.meta` рядом с полями фреймворка `provider`, `model`, `invocation_id` и `citations`:

```rust
use serde_json::json;

let reply = SupportAgent
    .for_user(user)
    .meta(json!({ "ticket_id": ticket.id, "source": "web" }))
    .prompt("Where is my order?")
    .await?;
```

<a name="conversation-tables"></a>
#### Таблицы базы данных

Миграция `laravel::ai::tables!()` создаёт две таблицы. К ним можно обращаться напрямую, например чтобы вывести список диалогов пользователя на боковой панели, посмотреть расход token или найти обмены, ожидающие подтверждения.

**`agent_conversations`** (индексы по `(participant_type, participant_id, updated_at)` и `(updated_at)`):

| Столбец | Описание |
| --- | --- |
| `id` | Строковый первичный ключ UUIDv7 |
| `participant_type` | Полиморфное имя модели-владельца или строка с собственным типом |
| `participant_id` | Первичный ключ модели-владельца или строка с собственным идентификатором |
| `title` | Заголовок на основе первого запроса |
| `meta` | JSON-объект с метаданными диалога, допускает NULL |
| `created_at`, `updated_at` | Метки времени |

**`agent_conversation_messages`** (индексы по `(conversation_id, id)` и `(conversation_id, status, created_at)`):

| Столбец | Описание |
| --- | --- |
| `id` | Автоинкрементный первичный ключ |
| `conversation_id` | Ссылка на `agent_conversations.id` |
| `agent` | Имя агента, обработавшего этот обмен |
| `role` | `"system"`, `"user"`, `"assistant"` или `"tool"` |
| `status` | `"completed"`, `"awaiting_approval"` или `"failed"` |
| `content` | Простой текст для отображения или поиска |
| `payload` | Полный сериализованный `Message` в JSON для replay (вызовы инструментов, результаты, рассуждения, вложения) |
| `usage` | Расход token в сообщениях ассистента в формате JSON, допускает NULL |
| `meta` | JSON с полями `provider`, `model`, `invocation_id`, `citations` и полями из `.meta(...)`, допускает NULL |
| `created_at` | Метка времени |

<a name="structured-output"></a>
## Структурированный вывод

Свободный текст подходит для ответов в чате, но во многих сценариях нужны структурированные данные, по которым приложение может ветвиться или которые может сохранить в базе данных. Например, сводка нового обращения в поддержку может содержать оценку уверенности и необязательного исполнителя. Извлекать такие значения из текста ненадёжно, поэтому Laravel позволяет запросить у модели типизированную структуру Rust.

Добавьте derive `ai::Schema` к структуре, которая реализует `Serialize` и `Deserialize`, и передайте её в `output` атрибута `#[ai::agent]`. Laravel построит JSON Schema по структуре, отправит схему модели и преобразует ответ в ваш тип:

```rust
use laravel::ai::{self, Schema};
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize, Schema)]
pub struct TicketTriage {
    pub summary: String,
    pub confidence: u8,
    pub assignee: Option<String>,
}

#[ai::agent(
    model = "claude-sonnet-5-5",
    instructions = "Classify incoming customer support tickets.",
    output = TicketTriage,
)]
pub struct TriageAgent;
```

Вызов `TriageAgent.prompt(...)` возвращает `Response<TicketTriage>`, поэтому `response.output` уже имеет тип `TicketTriage`:

```rust
let triage = TriageAgent
    .prompt("Checkout returns HTTP 500 for every card.")
    .await?
    .output;
```

#### Структурированный вывод для разового запроса

Если переиспользуемая структура агента не нужна, запросите структурированный вывод в разовом вызове `ai::agent` через `output::<T>()`:

```rust
let triage = ai::agent("Classify incoming customer support tickets.")
    .output::<TicketTriage>()
    .prompt("How do I update my billing email?")
    .await?
    .output;
```

#### Перечисления и описания полей

Перечисление с derive `ai::Schema` можно использовать как поле структуры вывода или как тип самого вывода верхнего уровня. При этом учитываются стандартные атрибуты Serde, например `#[serde(rename_all = "snake_case")]`:

```rust
#[derive(Debug, Clone, Serialize, Deserialize, Schema)]
#[serde(rename_all = "snake_case")]
pub enum Priority {
    Low,
    Normal,
    Urgent,
}

#[derive(Debug, Clone, Serialize, Deserialize, Schema)]
pub struct TicketTriage {
    pub priority: Priority,
    pub summary: String,
}
```

Если имени и типа поля или варианта перечисления недостаточно, добавьте комментарий документации. Laravel передаёт эти комментарии модели в полях `description` в JSON Schema:

```rust
#[derive(Debug, Clone, Serialize, Deserialize, Schema)]
pub struct TicketTriage {
    /// Lowercase team handle without a leading `@`, like "billing" or "infra".
    pub assignee: Option<String>,
}
```

#### Валидация вывода модели

Типы Rust уже задают строгую базовую схему. Необязательными остаются только поля `Option<T>`, а остальные помечаются как `required`; числа и логические значения должны соответствовать своим типам, а перечисления допускают только объявленные варианты.

Если нужны более строгие ограничения, чем позволяет выразить система типов, добавьте к полям атрибуты `#[validate(..)]`. Поддерживаются `min` (или `min_value`), `max` (или `max_value`), `min_length`, `max_length`, `min_items`, `max_items` и `pattern`:

```rust
#[derive(Debug, Clone, Serialize, Deserialize, Schema)]
pub struct TicketTriage {
    #[validate(min_length = 5, max_length = 140)]
    pub summary: String,
    #[validate(min = 0, max = 100)]
    pub confidence: u8,
    pub assignee: Option<String>,
}
```

Если модель возвращает некорректный JSON или нарушает ограничение `#[validate(..)]`, Laravel автоматически добавляет ошибку валидации и повторяет запрос один раз, если остались доступные шаги. Если повтор тоже неудачен, вызов возвращает ошибку `ai::InvalidOutput`.

<a name="tools"></a>
## Инструменты

<a name="defining-tools"></a>
### Определение инструментов

Инструменты позволяют агенту получать данные приложения и выполнять действия при генерации ответа. Каждая функция `#[ai::tool]` выполняется в контексте активного приложения Laravel, поэтому может напрямую обращаться к базе данных и моделям, читать из `cache` или `storage` и получать сервисы из контейнера через внедрение зависимостей.

Пометьте `async fn` атрибутом `#[ai::tool]`, опишите функцию и её параметры в комментариях документации и верните её из метода `tools` агента:

```rust
use laravel::ai::{self, Agent, Tools};
use serde_json::{Value, json};

use crate::models::Order;

pub struct SupportAgent;

/// Look up an order's current status.
#[ai::tool]
async fn lookup_order(
    /// Numeric order ID to inspect.
    #[validate(min = 1)]
    order_id: u64,
) -> laravel::Result<Value> {
    let order = Order::find_or_fail(order_id as i64).await?;

    Ok(json!({ "order_id": order.id, "status": order.status }))
}

#[ai::agent(model = "claude-sonnet-5-5")]
impl Agent for SupportAgent {
    fn instructions(&self) -> String {
        "Answer questions about customer orders.".into()
    }

    fn tools(&self) -> Tools<Self> {
        ai::tools![lookup_order]
    }
}
```

Из типа, комментария документации и правил `#[validate(..)]` каждого параметра формируется JSON Schema для модели. Инструменты, которые не могут завершиться ошибкой, могут обойтись без `laravel::Result` и возвращать напрямую любое значение, реализующее `Serialize`, или значение `ToolOutput`:

```rust
/// Return the current UTC timestamp.
#[ai::tool]
async fn current_time() -> String {
    laravel::now().to_string()
}
```

В методе `tools` агента можно сочетать функции `#[ai::tool]` с [инструментами провайдера](#provider-tools) или добавлять инструмент к отдельному запросу через `.tool(...)`:

```rust
// Combine custom tools and provider tools on an agent...
fn tools(&self) -> Tools<Self> {
    ai::tools![lookup_order, ai::tools::web_search()]
}

// Or attach a tool for a single prompt...
let reply = SupportAgent
    .prompt("What is the latest shipping policy for order #42?")
    .tool(ai::tools::web_search())
    .await?;
```

Атрибут `#[ai::tool]` сохраняет исходную `async fn`, поэтому в модульном тесте можно напрямую вызвать `lookup_order(42).await` без участия модели.

<a name="injecting-the-agent-and-services"></a>
#### Внедрение агента и сервисов

Функция инструмента может заимствовать текущий экземпляр агента через первый параметр `&MyAgent` и получать параметры `Inject<T>` или `Section<T>` из [контейнера сервисов](container.md). Ни один из этих параметров не попадает в JSON Schema, отправляемую модели. Инструменты могут выполняться параллельно, поэтому параметр агента должен быть разделяемой ссылкой:

```rust
use laravel::ai;
use laravel::container::Inject;
use serde_json::{Value, json};

use crate::services::BillingClient;

pub struct SupportAgent {
    pub tenant_id: i64,
}

/// Look up an order for the current tenant.
#[ai::tool]
async fn lookup_order(
    agent: &SupportAgent,
    billing: Inject<BillingClient>,
    /// Numeric order ID to inspect.
    #[validate(min = 1)]
    order_id: u64,
) -> laravel::Result<Value> {
    let status = billing.order_status(agent.tenant_id, order_id).await?;

    Ok(json!({ "order_id": order_id, "status": status }))
}
```

<a name="tool-context"></a>
#### Контекст инструмента

Если инструменту нужны метаданные текущего вызова или он должен передавать сведения о ходе работы потоком, добавьте параметр `ToolContext`. Как и внедряемые сервисы, `ToolContext` не попадает в JSON Schema для модели.

В `ToolContext` доступны `invocation_id`, `tool_call_id` и `step_number` для logging или сопоставления событий, а также `progress` для отправки промежуточных обновлений, пока медленный инструмент ещё работает:

```rust
use laravel::ai::{self, ToolContext};
use serde_json::{Value, json};

/// Generate a sales report for the given month.
#[ai::tool]
async fn build_sales_report(
    ctx: ToolContext,
    /// Month in YYYY-MM format.
    month: String,
) -> laravel::Result<Value> {
    tracing::info!(
        invocation_id = %ctx.invocation_id,
        tool_call_id = %ctx.tool_call_id,
        step = ctx.step_number,
        "Building sales report",
    );

    ctx.progress(format!("Compiling {month} report..."));

    // Run the report query...

    Ok(json!({ "month": month, "total_cents": 482_500 }))
}
```

Сведения о ходе работы передаются клиенту в реальном времени, пока инструмент ещё работает. Провайдер ИИ их не получает, поэтому поведение одинаково для всех провайдеров. В стандартном SSE-потоке Laravel обновление приходит как событие `tool_result` с `preliminary: true`. Поток `.vercel()` отправляет фрагмент `tool-output-available` с `preliminary: true`, а поток `.ag_ui()` — событие `ACTIVITY_SNAPSHOT` (`activityType: "TOOL_OUTPUT"`). Если агент вызван без потоковой передачи, например в job из queue или через `.await`, `ctx.progress` просто ничего не делает.

<a name="concurrency-and-errors"></a>
### Одновременное выполнение и ошибки

Если на одном шаге модель запрашивает несколько вызовов инструментов, Laravel выполняет их параллельно и возвращает результаты в том порядке, в котором модель запросила вызовы. Чтобы ограничить число одновременных вызовов, задайте `tool_call_concurrency` для агента или отдельного запроса:

```rust
// On an agent...
#[ai::agent(model = "claude-sonnet-5-5", tool_call_concurrency = 4)]
impl Agent for SupportAgent {
    // ...
}

// Or on an individual prompt...
let reply = SupportAgent
    .prompt("Check the status of my recent orders.")
    .tool_call_concurrency(4)
    .await?;
```

Чтобы конкретный инструмент выполнялся отдельно от других вызовов на том же шаге, пометьте его как `sequential`:

```rust
/// Append an entry to the account ledger.
#[ai::tool(sequential)]
async fn record_ledger_entry(amount: i64, memo: String) -> laravel::Result<String> {
    // Write the entry...
    Ok("Recorded.".into())
}
```

По умолчанию Laravel обрабатывает ошибки инструментов так, чтобы сведения о внутренних сбоях не попадали в запросы к модели. Ошибки с кодом состояния HTTP `4xx`, например `laravel::abort_with(404, "Order #999 does not exist.")`, и ошибки валидации аргументов модель получает как результат неудачного вызова инструмента и может скорректировать свои действия. Об ошибках `5xx` и любых неожиданных ошибках Laravel сообщает через `laravel::report`, а модели возвращает `"The tool call failed."`.

<a name="sub-agents"></a>
### Вложенные агенты

Сложные процессы часто лучше распределять между узкими специалистами, чем помещать все инструкции и инструменты в один запрос. Через `laravel::ai::tools::agent` можно представить любой `Agent` как инструмент, которому родительский агент может поручить работу.

Когда родительская модель решает передать задачу, она вызывает инструмент вложенного агента со строкой `prompt`. Вложенный агент работает со своими моделью, инструкциями и инструментами и возвращает итоговый результат родительскому агенту. Например, агент поддержки клиентов может поручить подробный разбор вопросов оплаты отдельному агенту `BillingSpecialist`:

```rust
use laravel::ai::{self, Agent, Tools, tools};

#[derive(Default)]
pub struct BillingSpecialist;

#[ai::agent(model = "claude-opus-5-5")]
impl Agent for BillingSpecialist {
    fn instructions(&self) -> String {
        "Investigate billing discrepancies, refunds, and invoice history.".into()
    }

    fn tools(&self) -> Tools<Self> {
        ai::tools![lookup_invoice, calculate_proration]
    }
}

pub struct SupportAgent;

#[ai::agent(model = "claude-sonnet-5-5")]
impl Agent for SupportAgent {
    fn instructions(&self) -> String {
        "Help customers with general questions and delegate billing issues.".into()
    }

    fn tools(&self) -> Tools<Self> {
        ai::tools![
            lookup_order,
            tools::agent(
                "billing_specialist",
                "Investigate billing discrepancies, refunds, and invoice history.",
                BillingSpecialist::default,
            ),
        ]
    }
}
```

Функция `tools::agent` принимает любое замыкание, которое создаёт вложенного агента. Так можно захватить контекст родительского агента, например `tenant_id` или `user_id`, и передать его специалисту:

```rust
fn tools(&self) -> Tools<Self> {
    let tenant_id = self.tenant_id;

    ai::tools![
        tools::agent(
            "billing_specialist",
            "Investigate billing discrepancies for the current tenant.",
            move || BillingSpecialist { tenant_id },
        ),
    ]
}
```

Если вложенный агент определяет тип [структурированного вывода](#structured-output), Laravel автоматически сериализует результат в JSON, прежде чем вернуть его родительскому агенту.

> [!NOTE]
> Вложенные агенты не могут использовать инструменты, требующие [подтверждения от человека](#tool-approvals). Если вложенный агент вызовет такой инструмент, Laravel не выполнит его и сообщит родительскому агенту, что вызов завершился ошибкой. Регистрируйте инструменты, требующие подтверждения, у родительского агента.

<a name="dynamic-and-provider-tools"></a>
### Динамические инструменты и инструменты провайдера

Помимо функций `#[ai::tool]`, известных на этапе компиляции, Laravel поддерживает инструменты со схемами, которые строятся во время выполнения, и встроенные инструменты на стороне провайдера ИИ.

<a name="dynamic-tools"></a>
#### Динамические инструменты

Если схема инструмента становится известна только во время выполнения, как у инструмента MCP или webhook, заданного в базе данных, создайте его через `Tool::dynamic`:

```rust
use laravel::ai::{self, Tool, ToolOutput};
use serde_json::json;

let ping = Tool::dynamic(
    "ping",
    "Check whether a service responds.",
    json!({
        "type": "object",
        "properties": { "host": { "type": "string" } },
        "required": ["host"],
    }),
    |_ctx, args| async move {
        let host = args["host"].as_str().unwrap_or_default();

        Ok(ToolOutput::text(format!("{host} is reachable.")))
    },
);

let reply = ai::agent("Check service health.")
    .tool(ping)
    .prompt("Is api.example.com reachable?")
    .await?;
```

<a name="provider-tools"></a>
#### Инструменты провайдера

Встроенные инструменты, которые выполняются на инфраструктуре провайдера ИИ, доступны в `laravel::ai::tools`:

```rust
use laravel::ai::{Tools, tools};

let tools = Tools::new()
    .with(tools::web_search().max_uses(3))
    .with(tools::web_fetch())
    .with(tools::code_execution());
```

В `ai::tools` доступны `web_search()`, `web_fetch()`, `code_execution()` и `file_search(store_ids)`. Laravel Cloud Model Gateway не выполняет инструменты провайдера, поэтому `laravel-cloud` отклоняет их ещё до отправки запроса.

<a name="tool-choice-and-repair"></a>
### Выбор инструмента и исправление вызовов

Чтобы модель вызвала инструмент на первом шаге, передайте `ToolChoice::Required` или `ToolChoice::tool("...")` в `.tool_choice(...)`. Чтобы отключить инструменты для запроса, передайте `ToolChoice::None`:

```rust
use laravel::ai::ToolChoice;

// Require the model to call at least one tool on the first step...
let response = SupportAgent { tenant_id: 7 }
    .prompt("Check order #42")
    .tool_choice(ToolChoice::Required)
    .await?;

// Or require a specific tool by name...
let response = SupportAgent { tenant_id: 7 }
    .prompt("Check order #42")
    .tool_choice(ToolChoice::tool("lookup_order"))
    .await?;
```

После первого шага Laravel автоматически снимает ограничение и возвращает автоматический выбор. Так модель может дать итоговый ответ, не зацикливаясь на вызовах.

Если модель придумывает имя инструмента или передаёт некорректные аргументы, можно включить `repair_unknown_tools(true)`. Тогда неизвестное имя приведёт к исправимой ошибке со списком доступных инструментов. Для собственной логики исправления, например сопоставления псевдонима с настоящим именем инструмента или правки структуры JSON, добавьте `repair_tool_call`:

```rust
let response = SupportAgent { tenant_id: 7 }
    .prompt("Check order #42")
    .repair_tool_call(|failed| async move {
        if failed.tool_call.name == "get_order" {
            let mut fixed = failed.tool_call;

            fixed.name = "lookup_order".into();

            return Ok(Some(fixed));
        }

        Ok(None)
    })
    .await?;
```

<a name="controlling-the-step-loop"></a>
## Управление циклом шагов

Для любой многошаговой генерации Laravel использует один и тот же цикл шагов как с `.await`, так и с `.stream()`. Цикл можно настроить двумя способами. Простые hook `prepare_step` и `stop_when` задают поведение отдельного агента, а переиспользуемый `Middleware` отвечает за общие задачи, например работу с cache, лимиты, защитные ограничения и телеметрию. Оба способа работают в одном конвейере `PendingStep` и могут применяться вместе.

<a name="preparing-steps-and-stop-conditions"></a>
### Подготовка шагов и условия остановки

Используйте `prepare_step`, чтобы посмотреть завершённые шаги и изменить следующий шаг до отправки провайдеру. Например, агент может начать с более дешёвой модели и собрать факты инструментами только для чтения, а для итогового ответа переключиться на более мощную модель без инструментов:

```rust
use laravel::ai::{self, Agent, PendingStep, Stop};

#[derive(Default)]
pub struct ResearchAgent;

#[ai::agent(model = "claude-sonnet-5-5")]
impl Agent for ResearchAgent {
    fn instructions(&self) -> String {
        "Gather facts first, then synthesize a clear report.".into()
    }

    async fn prepare_step(&self, step: PendingStep) -> laravel::Result<PendingStep> {
        if step.number >= 3 {
            return Ok(step.with_model("claude-opus-5-5").without_any_tools());
        }

        Ok(step)
    }

    fn stop_when(&self) -> Vec<Stop> {
        vec![
            Stop::after_steps(8),
            Stop::on_token_budget(40_000),
        ]
    }
}
```

Можно также добавить `prepare_step` и `stop_when` к одному запросу, передав одно условие `Stop` или список таких условий:

```rust
use laravel::ai::Stop;

let response = ResearchAgent
    .prompt("Summarize Q3 churn drivers.")
    .prepare_step(|step| async move {
        Ok(step.with_max_tokens(1_024))
    })
    .stop_when([
        Stop::after_steps(6),
        Stop::on_tool_call("finish"),
        Stop::on_token_budget(25_000),
    ])
    .await?;
```

Кроме `after_steps`, `on_tool_call` и `on_token_budget`, тип `Stop` предоставляет `Stop::on_any_tool_call(["a", "b"])` и `Stop::when(|ctx| ...)` для собственных предикатов.

Когда запрос завершится, посмотрите в `response.stopped_by`, почему закончился цикл:

```rust
use laravel::ai::StoppedBy;

match response.stopped_by {
    StoppedBy::Model => { /* The model finished normally... */ }
    StoppedBy::MaxSteps | StoppedBy::StopCondition => { /* Hit a step or stop condition limit... */ }
    StoppedBy::Middleware => { /* Halted by step middleware... */ }
    StoppedBy::Approval => { /* Paused waiting for tool approval... */ }
    _ => {}
}
```

<a name="pruning-messages"></a>
### Сокращение истории сообщений

За долгий цикл вызова инструментов могут накопиться объёмные результаты и блоки рассуждений. Они увеличивают расходы на входные token и занимают место в контекстном окне модели. В `prepare_step` вызовите `ai::prune_messages`, чтобы убрать старые рассуждения или payload инструментов из хранящихся в памяти сообщений для модели. Каждый оставшийся вызов при этом сохранит связь со своим результатом. Это влияет только на содержимое запроса к провайдеру и не удаляет сообщения из сохранённого [диалога](#conversations).

Передайте сокращённый список сообщений в `with_messages`, если он нужен только на текущем шаге, или в `replace_history`, если хотите использовать его и на следующих шагах цикла:

```rust
use laravel::ai::{self, Keep, PendingStep, Prune};

async fn prepare_step(&self, step: PendingStep) -> laravel::Result<PendingStep> {
    if step.messages().len() > 20 {
        let pruned = ai::prune_messages(
            step.messages(),
            &Prune::default()
                .reasoning(Keep::LastMessages(1))
                .tool_calls(Keep::LastMessages(4)),
        );

        return Ok(step.replace_history(pruned));
    }

    Ok(step)
}
```

<a name="step-middleware"></a>
### Middleware шага

Реализуйте `ai::Middleware`, чтобы обернуть сам вызов провайдера, вернуть ответ из cache без обращения к провайдеру, досрочно остановить цикл или применить одно правило к нескольким агентам. Как и в middleware HTTP, каждый слой получает `PendingStep` и дескриптор `Next`, а возвращает `StepResult`:

```rust
use laravel::ai::{Middleware, Next, PendingStep, StepResponse, StepResult};

pub struct EnforceTokenBudget {
    pub max_tokens: u64,
}

impl Middleware for EnforceTokenBudget {
    async fn handle(&self, step: PendingStep, next: Next) -> laravel::Result<StepResult> {
        if step.usage().total_tokens() >= self.max_tokens {
            return Ok(StepResult::stop());
        }

        let result = next.run(step).await?;

        Ok(result.on_complete(|response: &StepResponse| {
            tracing::info!(
                model = %response.model,
                tokens = response.usage.total_tokens(),
                "AI step completed"
            );
        }))
    }
}
```

Добавьте middleware к агенту через `#[ai::agent(middleware = [...])]` или `Agent::middleware` либо к отдельному вызову через `.middleware(EnforceTokenBudget { max_tokens: 50_000 })`. Последний метод принимает один middleware или `ai::middleware![...]`:

```rust
use laravel::ai::{self, Agent};

#[ai::agent(
    instructions = "You are a helpful support assistant.",
    middleware = [EnforceTokenBudget { max_tokens: 50_000 }],
)]
pub struct BudgetedSupportAgent;
```

Middleware может вернуть `next.run(step).await?` для продолжения, `StepResult::respond(response)` для выдачи сохранённого в cache или искусственно сформированного ответа шага без вызова провайдера либо `StepResult::stop()` для штатного завершения цикла с причиной `StoppedBy::Middleware`. Используйте `prepare_step` и `stop_when` для правил отдельного агента. Выбирайте `Middleware`, если нужно обернуть вызов провайдера, сохранять ответы в cache или применять общее правило к нескольким агентам.

<a name="tool-approvals"></a>
## Подтверждение вызовов инструментов

<a name="requiring-approval"></a>
### Когда требуется подтверждение

Некоторые инструменты выполняют действия, которые требуют особой осторожности или которые нельзя отменить, например удаляют файлы, отправляют письма или возвращают платежи. Перед таким вызовом нужно дождаться подтверждения от человека. Добавьте `approve` в `#[ai::tool]`, чтобы каждый вызов инструмента требовал подтверждения:

```rust
use laravel::ai;
use laravel::storage;

/// Delete a file from storage.
#[ai::tool(approve)]
async fn delete_file(path: String) -> laravel::Result<String> {
    storage::delete(&path).await?;

    Ok(format!("Deleted {path}."))
}
```

Если требовать подтверждение для каждого вызова — слишком строгое правило, передайте предикат через `approve = predicate`. Он проверит предложенные аргументы и определит, нужно ли подтверждение. Предикат получает параметры по разделяемым ссылкам (`&u64`, `&String`), поэтому при проверке аргументы не клонируются. Если предикат вернёт `None`, инструмент выполнится сразу. Если он вернёт `Some(Approval::required(..))`, цикл приостановится, а проверяющий увидит причину:

```rust
use laravel::ai::{self, Approval};
use laravel::prelude::*;

use crate::models::Order;
use crate::policies::order::OrderPolicy;

/// Issue a refund for an order.
#[ai::tool(approve = requires_confirmation)]
async fn issue_refund(
    agent: &BillingAgent,
    order_id: u64,
    amount: u64,
) -> laravel::Result<String> {
    let order = Order::find_or_fail(order_id).await?;

    agent.user.authorize(OrderPolicy::refund, &order).await?;

    // Process the refund...

    Ok(format!("Refunded {amount} cents on order #{order_id}."))
}

fn requires_confirmation(
    _agent: &BillingAgent,
    order_id: &u64,
    amount: &u64,
) -> Option<Approval> {
    (*amount > 5_000).then(|| {
        Approval::required(format!(
            "Refund ${:.2} on order #{order_id}?",
            *amount as f64 / 100.0
        ))
    })
}
```

Подтверждение вызова инструмента не проверяет права пользователя на выполнение действия. Проверяйте эти права в самом инструменте, как в обработчике маршрута. В этом примере метод `refund` у `OrderPolicy` определяет, может ли пользователь вернуть платёж по заказу. Подробнее о написании policy читайте в [руководстве по авторизации](authorization.md#writing-policies).

Настройку подтверждения для отдельного агента можно переопределить в `fn tools(&self)` через `.without_approval()` или `.require_approval(...)`:

```rust
fn tools(&self) -> Tools<Self> {
    Tools::new()
        .with(send_notification::tool().without_approval())
        .with(delete_file::tool().require_approval("Deletion review required."))
}
```

<a name="resuming-after-approval"></a>
### Просмотр запросов на подтверждение и возобновление работы

Если вызван инструмент, который требует подтверждения, `prompt().await` штатно приостанавливается без выполнения инструмента. Проверка `response.is_awaiting_approval()` возвращает `true`, а в `response.pending_approvals` появляется список ожидающих подтверждения вызовов. Каждый `PendingApproval` содержит идентификатор вызова `id`, имя инструмента `tool`, предложенные аргументы `arguments` и необязательную причину `reason`:

```rust
let response = BillingAgent { user: user.clone() }
    .for_user(&user)
    .prompt("Refund $120 on order #99.")
    .await?;

if response.is_awaiting_approval() {
    for approval in &response.pending_approvals {
        // approval.id, approval.tool, approval.arguments, approval.reason...
    }
}
```

Чтобы возобновить приостановленный [диалог](#conversations), вызовите `.for_user(&user).resume(conversation_id).approvals(decisions)` со значением `Decisions`, в котором есть решение по каждому ожидающему вызову инструмента. Поскольку `resume` ограничивает поиск пользователем `user`, Laravel автоматически проверяет владельца диалога и возвращает `404`, если диалог принадлежит другому пользователю:

```rust
use laravel::ai::{Decision, Decisions};

let decisions = Decisions::new()
    .with("call_abc", Decision::approve())
    .with("call_def", Decision::reject("The invoice must be retained."));

let response = BillingAgent { user: user.clone() }
    .for_user(&user)
    .resume(conversation_id)
    .approvals(decisions)
    .await?;
```

Можно также изменить предложенные моделью аргументы перед выполнением инструмента или задать решение для всех оставшихся вызовов через `.approve_remaining()` или `.reject_remaining(...)`:

```rust
use laravel::ai::Decisions;
use serde_json::json;

// Approve with edited arguments...
let decisions = Decisions::edit("call_abc", json!({ "order_id": 99, "amount": 5_000 }));

// Or approve one call and reject the rest...
let decisions = Decisions::approve("call_abc")
    .reject_remaining("Not approved.");
```

Для отдельных вызовов или сразу для всех предусмотрены короткие формы `Decisions::approve(id)`, `Decisions::approve_all()`, `Decisions::reject(id, reason)` и `Decisions::reject_all(reason)`.

Если вы не храните диалоги в базе данных, сохраните `paused.messages` самостоятельно, например в сессии или cache, а затем передайте их в `resume_approvals`:

```rust
let final_response = BillingAgent { user }
    .resume_approvals(paused.messages, decisions)
    .await?;
```

Отказ с указанием причины возвращается модели как результат вызова инструмента, чтобы она могла скорректировать план и дать ответ. Пустая причина (`""`) штатно завершает цикл без повторного вызова модели. Решение нужно передать по каждому ожидающему вызову. Устаревший, пропущенный или неизвестный идентификатор вызова приводит к ошибке `409` `ApprovalMismatch`.

При [потоковой передаче](#streaming) приостановка порождает событие `tool_approval_request` в стандартном SSE-потоке Laravel, встроенные элементы подтверждения в потоках `.vercel()` и прерывания в потоках `.ag_ui()`.

<a name="complete-approval-flow"></a>
### Полный цикл подтверждения

В веб-приложении один endpoint чата может принимать новые сообщения пользователя и его решения по ожидающим вызовам в существующем диалоге. Обработчик ниже загружает диалог вошедшего пользователя, передаёт агенту либо новое сообщение, либо решения пользователя и возвращает обновлённое состояние фронтенду:

```rust
use std::collections::HashMap;

use laravel::ai::{Agent, Decision, Decisions};
use laravel::auth::Authenticated;
use laravel::prelude::*;
use serde_json::json;

use crate::ai::BillingAgent;
use crate::models::User;

#[laravel::input]
#[validate(authenticated)]
pub struct ChatInput {
    pub message: Option<String>,
    pub decisions: Option<HashMap<String, bool>>,
}

pub async fn chat(
    Authenticated(user): Authenticated<User>,
    Params(conversation_id): Params<String>,
    Valid(input): Valid<ChatInput>,
) -> laravel::Result<Json<serde_json::Value>> {
    let agent = BillingAgent { user: user.clone() }
        .for_user(&user)
        .resume(conversation_id);

    let response = if let Some(decisions) = input.decisions {
        let decisions: Decisions = decisions
            .into_iter()
            .map(|(id, approved)| match approved {
                true => (id, Decision::approve()),
                false => (id, Decision::reject("The user declined.")),
            })
            .collect();

        agent.approvals(decisions).await?
    } else if let Some(message) = input.message {
        agent.prompt(message).await?
    } else {
        return Err(laravel::abort_with(422, "Provide either a message or decisions."));
    };

    Ok(Json(json!({
        "conversation_id": response.conversation_id,
        "status": if response.is_awaiting_approval() { "awaiting_approval" } else { "complete" },
        "message": response.output,
        "approvals": response.pending_approvals,
    })))
}
```

Когда статус ответа — `awaiting_approval`, фронтенд показывает ожидающие вызовы из `approvals` и отправляет решения пользователя обратно на тот же endpoint, передавая `true` или `false` для каждого идентификатора вызова инструмента:

```json
{
    "decisions": {
        "call_abc": true,
        "call_def": false
    }
}
```

<a name="combining-approvals-with-workflows"></a>
### Подтверждения в workflow

Если подтверждение вызова может занять несколько часов или дней, например пока финансовый менеджер проверяет крупный возврат, используйте подтверждения вместе с [workflow с сохранением состояния](workflows.md). Типы `Response`, `Message` и `Decisions` реализуют `Serialize` и `Deserialize`, поэтому workflow может вызвать агента на одном шаге, приостановиться через `run.wait_for` с сохранением состояния до ответа проверяющего, а затем продолжить работу агента на следующем шаге. Пока идёт ожидание, queue worker остаётся свободен:

```rust
use laravel::ai::{Agent, Decisions};
use laravel::queue::Queueable;
use laravel::workflow::{Run, workflow};

use crate::ai::BillingAgent;
use crate::models::User;

#[derive(Queueable)]
pub struct ProcessRefund {
    pub user: User,
    pub order_id: u64,
}

#[workflow(name = "billing.process_refund")]
impl ProcessRefund {
    async fn handle(self, run: &Run) -> laravel::Result<()> {
        let paused = run
            .step(
                "draft refund",
                BillingAgent { user: self.user.clone() }
                    .prompt(format!("Refund order #{}", self.order_id)),
            )
            .await?;

        if paused.is_awaiting_approval() {
            let token = format!("refunds.{}.approval", self.order_id);

            run.step(
                "notify manager",
                self.notify_manager(&paused.pending_approvals),
            )
            .await?;

            let decisions = run.wait_for::<Decisions>(token).await?;

            run.step(
                "finish refund",
                BillingAgent { user: self.user.clone() }
                    .resume_approvals(paused.messages, decisions),
            )
            .await?;
        }

        Ok(())
    }
}
```

Когда менеджер проверит ожидающий подтверждения возврат в приложении, обработчик маршрута передаст его `Decisions` ожидающему workflow через `workflow::resume`:

```rust
use laravel::ai::Decisions;
use laravel::auth::Authenticated;
use laravel::prelude::*;
use laravel::workflow;

use crate::models::User;

pub async fn approve_refund(
    Authenticated(user): Authenticated<User>,
    Params(order_id): Params<u64>,
) -> laravel::Result<Redirect> {
    laravel::abort_unless(user.is_manager, 403)?;

    workflow::resume(
        format!("refunds.{order_id}.approval"),
        Decisions::approve_all(),
    )
    .await?;

    Ok(Redirect::back())
}
```

Token ожидания — идентификатор, а не секрет. Защитите маршрут подтверждения [авторизацией](authorization.md) или [подписанным URL](urls.md#signed-urls). Когда `workflow::resume` передаст решения, Laravel пробудит workflow, при replay возьмёт сохранённый результат шага `"draft refund"` без повторного вызова модели и запустит `"finish refund"`, чтобы завершить обмен с агентом.

<a name="images"></a>
## Изображения

Helper `ai::image` генерирует и редактирует изображения через `gemini`, `openai`, `xai` или любого провайдера `OpenAiCompatible`. Метод `bytes()` у полученного `ImageResponse` даёт байты закодированного изображения (`&[u8]`, например PNG или JPEG), а `mime_type()` — его MIME-тип. Изображение можно вернуть в HTTP-ответе, закодировать через `to_data_url()` или [сохранить на диск](#storing-images):

```rust
use laravel::ai;
use laravel::prelude::*;

let image = ai::image("A watercolor coffee shop at sunrise").await?;

let response = image
    .bytes()
    .to_vec()
    .with_header("content-type", image.mime_type());
```

Импорт `laravel::prelude::*` вводит в область видимости trait расширения для ИИ, поэтому можно вызвать `.to_image()` на любой строке и получить тот же запрос `PendingImage`:

```rust
use laravel::prelude::*;

let image = "A watercolor coffee shop at sunrise"
    .to_image()
    .landscape()
    .await?;
```

В `image.usage` доступны счётчики расхода token, которые передал провайдер (`total_tokens()`, `image_input_tokens` и `image_output_tokens`). Провайдер и модель доступны в `image.provider` и `image.model`.

<a name="generating-and-editing-images"></a>
### Генерация и редактирование изображений

Задайте соотношение сторон через `.square()`, `.portrait()`, `.landscape()` или `.size("16:9")`, а качество результата выберите через `ImageQuality::Low`, `ImageQuality::Medium` или `ImageQuality::High`. Генерация изображения может занимать больше времени, чем запрос текста, поэтому `.timeout(...)` по умолчанию составляет 120 секунд и принимает любой промежуток времени:

```rust
use laravel::ai::{self, ImageQuality};
use laravel::time::ToSpan;

let image = ai::image("A donut sitting on a sunlit kitchen counter")
    .landscape()
    .quality(ImageQuality::High)
    .timeout(90.seconds())
    .await?;
```

Чтобы встроить сгенерированное изображение прямо в тег `<img>` или в ответ JSON без предварительной записи на диск, вызовите `to_data_url()`. Метод закодирует его в URI `data:` с base64:

```rust
let image = ai::image("A minimal logo for a weather app").await?;

let data_url = image.to_data_url();
// "data:image/png;base64,..."
```

<a name="editing-images"></a>
#### Редактирование изображений

Чтобы отредактировать готовое изображение или задать стиль нового, добавьте изображения-образцы через `.attach(...)` или `.attachments([...])`. Можно передать `Attachment` из хранилища, по локальному пути или URL либо из байтов, а также передать `&UploadedFile` прямо из запроса. При редактировании через OpenAI можно также передать маску прозрачности через `.mask(...)`:

```rust
use laravel::ai::{self, Attachment};

let styled = ai::image("Make this photo look like an oil painting.")
    .attach(&input.photo)
    .landscape()
    .await?;

let edited = ai::image("Replace the background with a mountain lake.")
    .attach(Attachment::from_storage("products/mug.png"))
    .mask(Attachment::from_storage("products/mug-mask.png"))
    .provider("openai")
    .await?;
```

<a name="returning-multiple-images"></a>
#### Получение нескольких изображений

OpenAI и xAI могут вернуть несколько изображений одним запросом, если передать `n` через `.provider_option(...)`. Все сгенерированные изображения доступны в `response.images`, их число — через `response.len()`, а первое — через `response.first()`:

```rust
use laravel::ai;
use serde_json::json;

let response = ai::image("A minimal logo for a weather app")
    .provider("openai")
    .provider_option("openai", "n", json!(4))
    .await?;

for generated in &response.images {
    generated.store("logos").await?;
}
```

<a name="image-providers-and-failover"></a>
#### Провайдеры и переключение при сбое

В любом вызове можно переопределить провайдера или модель через `.provider(...)` и `.model(...)`. Передайте `ai::failover(["gemini", "openai"])` для автоматического переключения при недоступности провайдера или задайте конфигурацию провайдера при вызове, например через `OpenAi::with_api_key(...)` или `Xai::with_api_key(...)`:

```rust
use laravel::ai;
use laravel::config::ai::OpenAi;

let image = ai::image("A minimalist mountain cabin at dusk")
    .provider(ai::failover(["gemini", "openai"]))
    .await?;

let custom = ai::image("A minimalist mountain cabin at dusk")
    .provider(OpenAi::with_api_key(&user.openai_key))
    .model("gpt-image-2.6-flare")
    .await?;
```

<a name="storing-images"></a>
### Хранение изображений

У каждого `ImageResponse` и `GeneratedImage` есть методы `.store(...)` и `.store_as(...)` для записи сгенерированного изображения на настроенные [диски хранилища](filesystem.md). Оба возвращают `PendingMediaStore`, который при ожидании результата записывает файл на диск по умолчанию или на именованный диск, если добавить `.disk(...)`:

```rust
use laravel::ai;

let image = ai::image("A vintage travel poster of Lisbon")
    .portrait()
    .await?;

let path = image.store("posters").await?;

let public_path = image
    .store_as("posters", "lisbon.png")
    .disk("public")
    .await?;
```

Генерация изображения может занять несколько секунд. Её можно поручить [job в queue](queues.md), чтобы не блокировать HTTP-запрос.

<a name="audio"></a>
## Аудио

Helper `ai::audio` озвучивает текст через `openai`, `gemini`, `eleven` или любого провайдера `OpenAiCompatible`. Метод `bytes()` у полученного `AudioResponse` даёт байты закодированного аудиофайла (`&[u8]`, например MP3 или WAV), а `mime_type()` — его MIME-тип. Аудио можно вернуть из HTTP-обработчика, встроить в тег `<audio>` через `to_data_url()` или [сохранить на диск](#storing-audio):

```rust
use laravel::ai;
use laravel::prelude::*;

let audio = ai::audio("Welcome to your weekly digest.").await?;

let response = audio
    .bytes()
    .to_vec()
    .with_header("content-type", audio.mime_type());
```

После импорта `laravel::prelude::*` можно также вызвать `.to_audio()` прямо на любой строке:

```rust
use laravel::prelude::*;

let audio = "Welcome to your weekly digest."
    .to_audio()
    .female()
    .await?;
```

Расход token, который передал провайдер, доступен в `audio.usage`, а провайдер и модель — в `audio.provider` и `audio.model`.

<a name="generating-speech"></a>
### Синтез речи

Выберите голос по умолчанию через `.female()` или `.male()` либо передайте имя голоса у провайдера или идентификатор голоса ElevenLabs через `.voice(...)`. Темп, интонацию или акцент можно задать через `.instructions(...)`:

```rust
use laravel::ai;

let audio = ai::audio("All hands on deck, the release is live!")
    .female()
    .instructions("Speak with warm enthusiasm.")
    .await?;

let custom = ai::audio("Your shipment arrives tomorrow morning.")
    .voice("nova")
    .provider("openai")
    .await?;
```

Чтобы сменить провайдера, вызовите `.provider(...)`. Для автоматического переключения при сбое передайте `ai::failover(["openai", "eleven"])`. Настройки конкретного провайдера, такие как `output_format` и `voice_settings` у ElevenLabs, можно передать через `.provider_option(...)`:

```rust
use laravel::ai;
use serde_json::json;

let audio = ai::audio("Breaking news from the studio.")
    .female()
    .provider("eleven")
    .provider_option(
        "eleven",
        "output_format",
        json!("mp3_44100_128"),
    )
    .provider_option(
        "eleven",
        "voice_settings",
        json!({ "stability": 0.6 }),
    )
    .await?;
```

OpenAI и ElevenLabs по умолчанию возвращают аудио в MP3 (`audio/mpeg`). Gemini возвращает необработанное аудио PCM. Laravel автоматически упаковывает его в стандартный файл WAV (`audio/wav`), чтобы браузеры и проигрыватели могли сразу его воспроизвести.

<a name="storing-audio"></a>
### Хранение аудио

Сохраняйте сгенерированное аудио на [дисках хранилища](filesystem.md) приложения через `.store(...)` или `.store_as(...)`. Чтобы записать файл на именованный диск, например `public` или `s3`, добавьте `.disk(...)`, прежде чем дожидаться результата:

```rust
use laravel::ai;

let audio = ai::audio("Thanks for subscribing.").female().await?;

let path = audio.store("announcements").await?;

let public_path = audio
    .store_as("announcements", "welcome.mp3")
    .disk("public")
    .await?;
```

<a name="transcriptions"></a>
## Расшифровка аудио

Helper `ai::transcribe` преобразует речь в текст через `openai`, `gemini`, `eleven` или любого провайдера `OpenAiCompatible`. Например, приложение для подкастов или встреч может принять загруженную запись и расшифровать её прямо через `ai::transcribe` или вызвав `.to_transcription()` на `UploadedFile` или `Attachment`:

```rust
use laravel::prelude::*;

let transcript = input.recording.to_transcription().await?;

// transcript.text -> "Welcome to episode twelve..."
```

В `transcript.usage` доступны данные о расходе token и, если провайдер её сообщил, длительность аудио (`transcript.usage.audio_seconds`). Провайдер и модель доступны в `transcript.provider` и `transcript.model`.

<a name="transcribing-audio"></a>
### Преобразование речи в текст

Передайте в `ai::transcribe` любой `Attachment` или `&UploadedFile`, в том числе файл из хранилища, по локальному пути, из байтов или по удалённому URL. Если язык речи известен заранее, укажите код языка по ISO-639-1 через `.language(...)`, чтобы повысить точность:

```rust
use laravel::ai::{self, Attachment};
use laravel::time::ToSpan;

let transcript = ai::transcribe(
    Attachment::from_storage("recordings/call.mp3"),
)
.language("en")
.timeout(60.seconds())
.await?;
```

Переопределите провайдера или модель через `.provider(...)` и `.model(...)` либо передайте `ai::failover(["openai", "gemini"])` для автоматического переключения при недоступности провайдера.

<a name="speaker-diarization"></a>
### Разделение речи по говорящим

Если на записи несколько голосов, добавьте `.diarize()`, чтобы получить сегменты с метками времени и указанием, кто произнёс каждую фразу. Переберите `transcript.segments`, чтобы прочитать каждый `TranscriptionSegment`:

```rust
use laravel::ai::{self, Attachment};

let transcript = ai::transcribe(
    Attachment::from_storage("meetings/standup.mp3"),
)
.diarize()
.provider("gemini")
.await?;

for segment in &transcript.segments {
    println!(
        "[{:.1}s - {:.1}s] {}: {}",
        segment.start_seconds,
        segment.end_seconds,
        segment.speaker,
        segment.text,
    );
}
```

Gemini (`gemini-3.5-transcribe`) и ElevenLabs (`scribe_v2`) умеют разделять речь по говорящим на моделях по умолчанию. Модель OpenAI по умолчанию `gpt-transcribe` этого не поддерживает, поэтому для разделения речи через OpenAI выберите `gpt-4o-transcribe-diarize`:

```rust
let transcript = ai::transcribe(&input.recording)
    .diarize()
    .provider("openai")
    .model("gpt-4o-transcribe-diarize")
    .await?;
```

<a name="embeddings"></a>
## Векторные представления

Векторные представления преобразуют текст, изображения, аудио и документы в плотные массивы чисел, которые передают их смысл. Это основа семантического поиска, рекомендаций и генерации с дополнением из поиска (RAG). Можно создавать векторные представления для одного входного элемента или тысяч фрагментов, автоматически сохранять их в cache, записывать в векторные столбцы PostgreSQL или MariaDB и искать по ним прямо из моделей или агентов.

<a name="generating-embeddings"></a>
### Генерация векторных представлений

Если нужен один вектор, вызовите `ai::embed` и дождитесь результата. Возвращаемый `EmbeddingResponse` содержит `embedding`, `usage`, `provider`, `model` и флаг `cached`. Поле `response.embedding` можно сохранить прямо в [векторном столбце](#querying-embeddings):

```rust
use laravel::ai;
use laravel::model::create;

use crate::models::Document;

let response = ai::embed("Napa Valley has great wine.").await?;

let document = create!(Document {
    title: "Napa Valley Guide",
    content: "Napa Valley has great wine.",
    embedding: response.embedding,
})
.await?;
```

После импорта `laravel::prelude::*` можно для краткости вызвать `.to_embedding()` прямо на любой строке, `UploadedFile` или `Attachment`. Все те же методы построителя доступны:

```rust
use laravel::prelude::*;

let response = "Napa Valley has great wine."
    .to_embedding()
    .dimensions(1536)
    .for_document()
    .cache()
    .await?;
```

<a name="embedding-multiple-inputs"></a>
#### Генерация векторов для нескольких элементов

Если вы индексируете несколько абзацев или документов разом, передайте любой итератор строк в `ai::embeddings`. Laravel отправит строки вместе и вернёт `EmbeddingsResponse`, в котором порядок векторов в поле `embeddings` совпадает с порядком входных данных:

```rust
use laravel::ai;

let response = ai::embeddings([
    "Napa Valley has great wine.",
    "Laravel is a Rust web framework.",
])
.dimensions(1536)
.provider("openai")
.model("text-embedding-3-small")
.await?;

for embedding in &response.embeddings {
    // Store each vector alongside its document...
}
```

После импорта `laravel::prelude::*` можно также вызвать `.to_embeddings()` прямо на срезе, массиве или `Vec` строк.

<a name="document-and-query-hints"></a>
#### Указание назначения документов и запросов

При индексации статей для поиска вызовите `for_document` для статьи и `for_query` для поискового запроса. Такие модели, как Gemini и Amazon Nova, по этому признаку отличают индексируемый материал от поисковых запросов:

```rust
use laravel::ai;

let doc_embedding = ai::embed("Napa Valley has great wine.")
    .for_document()
    .await?;

let query_embedding = ai::embed("best wineries in Napa")
    .for_query()
    .await?;
```

Если вы группируете статьи по темам и поиск по ним не нужен, через `purpose` можно сообщить Gemini, как вы собираетесь использовать векторы:

```rust
use laravel::ai::{self, EmbeddingPurpose};

let articles = ai::embeddings(["Growing wine grapes", "Choosing a vineyard"])
    .provider("gemini")
    .purpose(EmbeddingPurpose::Clustering)
    .await?;
```

<a name="per-request-embedding-options"></a>
#### Провайдеры и настройки отдельных запросов

Если клиенты предоставляют собственные ключи API, провайдера можно настроить для одного запроса. Также можно задать тайм-аут, HTTP-заголовки и параметры провайдера:

```rust
use laravel::ai;
use laravel::config::ai::OpenAi;
use laravel::time::ToSpan;
use serde_json::json;

let response = ai::embed("Summarize quarterly revenue trends.")
    .provider(OpenAi::with_api_key("user-openai-key"))
    .timeout(30.seconds())
    .header("X-Tenant-Id", "acme")
    .provider_option("openai", "user", json!("user-42"))
    .await?;
```

<a name="openai-compatible-embedding-endpoints"></a>
#### Endpoint, совместимые с OpenAI

Для endpoint, совместимых с OpenAI, например LM Studio, vLLM, Mistral или OpenRouter, задайте `embedding_model` у `OpenAiCompatible` в `src/app.rs`. Если оставить `embedding_dimensions` незаданным и не вызывать `.dimensions(..)`, Laravel не передаст параметр `dimensions`, и endpoint будет использовать размерность самой модели:

```rust
use laravel::config::ai::{Ai, OpenAiCompatible};

.with_config(|config, env| {
    let mut ai = Ai::from_env(env);

    ai.add_provider(
        "local",
        OpenAiCompatible::new("http://localhost:1234/v1")
            .embedding_model("text-embedding-qwen3-embedding-0.6b")
            .embedding_dimensions(1024),
    );

    config.set(ai);
})
```

> [!NOTE]
> У Anthropic нет endpoint для векторных представлений, поэтому `AI_EMBEDDINGS_PROVIDER` по умолчанию равен `laravel-cloud`, даже если в `AI_PROVIDER` указан `anthropic`. В файле `.env` укажите в `AI_EMBEDDINGS_PROVIDER` `laravel-cloud`, `openai`, `gemini`, `ollama` или другого провайдера, который генерирует векторные представления.

<a name="multimodal-embeddings"></a>
### Мультимодальные векторные представления

Мультимодальные векторные представления позволяют искать фотографии, аудио и видео по тексту, даже если у файлов нет подписей или расшифровок. Их поддерживают Laravel Cloud (по умолчанию использует `amazon/nova-2-multimodal-embeddings`) и Gemini (`gemini-embedding-2`).

Например, можно передать фотографию из хранилища как [вложение](#attachments), сохранить её вектор в базе данных, а затем искать фотографии по тексту:

```rust
use laravel::ai::{self, Attachment};
use laravel::model::create;

use crate::models::Photo;

// Embed and store a photo...
let response = ai::embed(Attachment::from_storage("vineyard.jpg"))
    .for_document()
    .await?;

let photo = create!(Photo {
    path: "vineyard.jpg",
    embedding: response.embedding,
})
.await?;

// Later, find matching photos using plain text...
let photos = Photo::query()
    .similar_to(Photo::embedding, "Grapevines at sunset", 0.5)
    .limit(10)
    .get()
    .await?;
```

В одном пакете можно смешивать текст и медиафайлы, добавляя каждое вложение через `input`. Laravel возвращает отдельный вектор для каждого элемента в порядке передачи:

```rust
let batch = ai::embeddings(["A vineyard at sunset."])
    .input(Attachment::from_storage("vineyard.jpg"))
    .input(Attachment::from_path("resources/interview.wav"))
    .input(Attachment::from_path("resources/tour.mp4"))
    .provider("laravel-cloud")
    .await?;

for embedding in &batch.embeddings {
    // Store each vector alongside its item...
}
```

Модель Gemini `gemini-embedding-2` также поддерживает PDF и может объединить фотографию и её подпись в один вектор через `EmbeddingInput::multimodal`:

```rust
use laravel::ai::EmbeddingInput;

let joint = ai::embed(EmbeddingInput::multimodal(
    "A vineyard at sunset.",
    [Attachment::from_storage("vineyard.jpg")],
))
.provider("gemini")
.await?;
```

Laravel читает локальные файлы и файлы из хранилища при выполнении запроса. Если включено [сохранение векторных представлений в cache](#caching-embeddings), хеш содержимого файлов используется при формировании ключа cache.

> [!NOTE]
> В Laravel Cloud передавайте вложения из байтов, по локальному пути или с диска хранилища. Удалённые URL не подходят. Длительность аудио- и видеофрагментов не должна превышать 30 секунд. Если размер закодированных файлов в пакете превышает 10 МиБ, используйте [пакеты меньшего размера](#batching-and-streaming).

<a name="querying-embeddings"></a>
### Запросы к векторным представлениям

Векторные представления можно хранить в [векторном столбце](schema.md#vector-columns) в PostgreSQL или MariaDB версии 11.7 и новее. Если используете PostgreSQL, установите `pgvector` на сервере. Затем включите расширение в [миграции](migrations.md) до создания таблицы. MariaDB поддерживает векторы без расширения.

Размерность столбца должна совпадать с размерностью векторов, которые возвращает модель. Например, `text-embedding-3-small` от OpenAI по умолчанию возвращает векторы размерности 1 536:

```rust
use laravel::db::{Driver, Transaction};

pub async fn migrate(tx: &mut Transaction<'_>) -> laravel::Result<()> {
    if tx.driver() == Driver::Postgres {
        tx.schema().ensure_vector_extension().await?;
    }

    tx.schema()
        .create("documents", |table| {
            table.id();
            table.string("title");
            table.text("content");
            table.boolean("published").default(false);
            table.vector("embedding", 1536).index();
            table.timestamps();
        })
        .await
}
```

Объявите столбец в [модели](models.md) с типом `laravel::db::Vector`:

```rust
use laravel::db::Vector;
use laravel::model::model;

#[model]
pub struct Document {
    pub id: i64,
    pub title: String,
    pub content: String,
    pub published: bool,
    pub embedding: Vector,
}
```

При вставке документа через [построитель запросов](queries.md) передайте текст документа в `db::vector`. Laravel сгенерирует вектор до вставки строки. Если вектор уже сгенерирован, можно передать `response.embedding` прямо в `values!`:

```rust
use laravel::db::{self, values};

db::table("documents")
    .insert(values! {
        title: "Napa Valley Guide",
        content: "Napa Valley has great wine.",
        published: true,
        embedding: db::vector("Napa Valley has great wine."),
    })
    .await?;
```

Если передать строку в `similar_to` или `cosine_distance`, Laravel сгенерирует вектор запроса и сохранит его в cache:

```rust
use crate::models::Document;

let documents = Document::query()
    .similar_to(Document::embedding, "best wineries in Napa Valley", 0.4)
    .limit(10)
    .get()
    .await?;
```

В любой из этих методов можно также передать `Embedding`, `EmbeddingResponse`, `db::Vector` или `&[f32]`. Чтобы получить расстояние вместе с каждым заголовком, используйте построитель запросов. Laravel генерирует вектор для поисковой фразы только один раз, хотя запрос использует расстояние трижды:

```rust
use laravel::db;

use crate::models::Document;

let distance = Document::embedding.cosine_distance("best wineries in Napa Valley");

let documents: Vec<(String, f64)> = db::table("documents")
    .select(("title", distance.clone().alias("distance")))
    .filter(distance.clone().le(0.3))
    .order_by(distance)
    .limit(10)
    .get()
    .await?;
```

<a name="similarity-search-tool"></a>
### Инструмент поиска по сходству

Поиск по сходству в таблице базы данных часто нужен агентам, поэтому Laravel предоставляет готовый инструмент `tools::similarity_search`. Передайте векторный столбец модели в `tools::similarity_search`, и агент получит подходящие записи без самого векторного столбца. Через `query` можно ограничить доступные агенту записи, например оставить только опубликованные статьи:

```rust
use laravel::ai::{self, Agent, Tools, tools};

use crate::models::Document;

pub struct DocsAgent;

#[ai::agent(model = "claude-sonnet-5-5")]
impl Agent for DocsAgent {
    fn instructions(&self) -> String {
        "Answer questions using the documentation search tool.".into()
    }

    fn tools(&self) -> Tools<Self> {
        ai::tools![
            tools::similarity_search(Document::embedding)
                .min_similarity(0.5)
                .limit(10)
                .query(|q| q.filter(Document::published.eq(true)))
                .description("Search published documentation articles."),
        ]
    }
}
```

Чтобы выбрать, какие поля получит агент, передайте замыкание в `tools::similarity_search_using`. Например, инструмент для рекомендации статей может возвращать только их заголовки:

```rust
use laravel::ai::{self, tools};

use crate::models::Document;

let search = tools::similarity_search_using(
    "search_docs",
    "Find published articles to recommend.",
    |query| async move {
        Document::query()
            .filter(Document::published.eq(true))
            .similar_to(Document::embedding, query, 0.5)
            .limit(5)
            .pluck(Document::title)
            .await
    },
);

let reply = ai::agent("Answer questions about our docs.")
    .tool(search)
    .prompt("Which articles cover Redis configuration?")
    .await?;
```

<a name="caching-embeddings"></a>
### Cache для векторных представлений

Повторная генерация векторов для одинаковых запросов или неизменившихся абзацев занимает время и увеличивает расходы на API. В файле `.env` можно включить общий cache для векторных представлений через переменные окружения:

```ini
AI_EMBEDDINGS_CACHE=true
AI_EMBEDDINGS_CACHE_STORE=redis
AI_EMBEDDINGS_CACHE_INDIVIDUALLY=true
```

Когда cache включён, векторные представления по умолчанию хранятся 30 дней. Ключ формируется из провайдера, модели, размерности, назначения, параметров провайдера и содержимого входных данных. HTTP-заголовки отдельных запросов в ключ не входят. При `AI_EMBEDDINGS_CACHE_INDIVIDUALLY=true` (значение по умолчанию) у каждого элемента пакета свой ключ. Если в пакете есть элементы, для которых векторы уже генерировались, Laravel за одно обращение забирает готовые результаты из cache, запрашивает у провайдера только недостающие и возвращает все векторы в исходном порядке.

Можно также включить cache для одного вызова, выбрать свой TTL или хранилище cache либо обойти cache для отдельного вызова, даже если он включён глобально:

```rust
use laravel::ai;
use laravel::time::ToSpan;

// Cache with the default 30-day TTL...
let cached = ai::embeddings(["Napa Valley has great wine."])
    .cache()
    .await?;

// Cache for a custom duration on a specific cache store...
let query = ai::embed("best wineries in Napa Valley")
    .cache_for(1.hour())
    .cache_store("redis")
    .await?;

// Bypass caching when global caching is enabled...
let fresh = ai::embed("live breaking update")
    .without_cache()
    .await?;
```

<a name="batching-and-streaming"></a>
### Пакетная и потоковая обработка

Когда вы генерируете сотни или тысячи векторов за раз, например заполняете таблицу в [job из queue](queues.md) или в консольной команде, Laravel автоматически делит большие пакеты, чтобы уложиться в лимит провайдера на один запрос (96 элементов у Laravel Cloud, 100 у Gemini и 2 048 у OpenAI). Можно также добавить в цепочку `batch` и `concurrency`, чтобы отправлять меньшие порции параллельно и получить векторы в исходном порядке:

```rust
use laravel::ai;

let response = ai::embeddings(document_chunks)
    .batch(256)
    .concurrency(4)
    .await?;
```

По умолчанию Laravel также убирает дубликаты внутри одного пакета. Вектор для каждого уникального элемента строится один раз и подставляется во все соответствующие позиции. Передайте `.deduplicate(false)`, если нужно отправить все элементы как есть.

При индексации большого набора данных можно вызвать `stream`, чтобы сохранять каждый пакет сразу по готовности. Пакеты выполняются параллельно и могут завершиться в другом порядке, поэтому каждый `EmbeddingBatch` содержит смещение `offset` первого входного элемента. По нему можно сопоставить каждый вектор с исходной моделью:

```rust
use futures_util::StreamExt;
use laravel::ai;
use laravel::model::update;

use crate::models::Document;

let mut documents = Document::query().get().await?;

let contents: Vec<String> = documents
    .iter()
    .map(|doc| doc.content.clone())
    .collect();

let mut stream = ai::embeddings(contents)
    .batch(256)
    .concurrency(4)
    .stream();

while let Some(chunk) = stream.next().await {
    let chunk = chunk?;

    for (index, embedding) in chunk.embeddings.into_iter().enumerate() {
        let document = &mut documents[chunk.offset + index];

        update!(document { embedding }).await?;
    }
}
```

Типы `Embedding`, `EmbeddingResponse` и `EmbeddingsResponse` реализуют `Serialize` и `Deserialize`, поэтому векторы можно возвращать прямо из шагов [workflow](workflows.md) с сохранением состояния. При повторах плата за уже сгенерированные векторы повторно не взимается.

<a name="classification"></a>
## Классификация

Если приложению нужно быстро направлять обращения по нужному маршруту, отфильтровывать спам, модерировать содержимое или распределять обращения по приоритету, запрос к чат-модели с последующим разбором текста замедляет обработку и повышает риск ошибок. Модели классификации оценивают текст, структурированный JSON или изображения по типизированным вопросам и сразу возвращают калиброванные вероятности.

По умолчанию Laravel направляет запросы классификации через `laravel-cloud` (`cloudflare/clef-2`). Также поддерживаются TypeSafe (`jev-1.14.0`) и Google Gemini (`gemini-decision-2`).

<a name="yes-no-decisions"></a>
### Решения «да» или «нет»

Чтобы задать вопрос с ответом «да» или «нет» о тексте, загруженном файле или вложении, вызовите `ai::classify` с `.decide(...)`. После ожидания вы получите `ClassificationResponse<BooleanAnswer>`, который разыменовывается прямо в `BooleanAnswer`. В нём доступны `probability`, `is_true()`, `is_false()`, `is_true_above(threshold)`, `is_false_above(threshold)` и `is_confident(threshold)`:

```rust
use laravel::ai;

let spam = ai::classify(&comment.body)
    .decide("Is this comment spam?")
    .await?;

if spam.is_true_above(0.85) {
    // Hold the comment for moderation...
}
```

После импорта `laravel::prelude::*` можно также вызвать `.decide(...)` прямо на любой строке, `UploadedFile` или `Attachment`. После ожидания возвращается обычный `bool` с порогом `0.5` по умолчанию. Через `.threshold(...)` можно повысить порог, через `.if_true(...)` и `.if_false(...)` уточнить критерии, а через `.answer()` перед ожиданием получить полный `BooleanAnswer`:

```rust
use laravel::prelude::*;

if comment.body
    .decide("Is this comment spam?")
    .threshold(0.85)
    .await?
{
    // Hold the comment for moderation...
}
```

<a name="choosing-an-option"></a>
### Выбор варианта

Чтобы отнести входные данные к одной из нескольких категорий, вызовите `.choose(...)` на `ai::classify`. После ожидания вы получите `ClassificationResponse<ChoiceAnswer<String>>`, который разыменовывается в `ChoiceAnswer<String>`. В нём доступны выбранный вариант `choice`, его вероятность `probability`, показатель уверенности `confidence`, а также `is_confident(threshold)` и `probability_of(key)`:

```rust
use laravel::ai;

let team = ai::classify(&ticket.body)
    .choose("Which team should handle this?", [
        "billing",
        "shipping",
        "technical",
    ])
    .await?;

// team.choice                    -> "shipping"
// team.probability               -> 0.94
// team.probability_of("billing") -> Some(0.04)
```

После импорта `laravel::prelude::*` можно вызвать `.decide(question, input)` прямо на массиве, срезе или `Vec` строк, пар `(key, description)` либо значений перечисления с `#[derive(ai::Choice)]`, чтобы сразу получить выбранный элемент:

```rust
use laravel::prelude::*;

let team = ["billing", "shipping", "technical"]
    .decide("Which team should handle this?", &ticket.body)
    .await?;
```

Для моделей и собственных структур добавьте `.by(...)`, чтобы задать метку каждого элемента. Чтобы дать модели дополнительные критерии, можно добавить `.describe(...)`. После ожидания возвращается ссылка на выбранный элемент среза:

```rust
use laravel::prelude::*;

let department = departments
    .decide("Which department should handle this?", &ticket.body)
    .by(|d| &d.name)
    .describe(|d| &d.description)
    .await?;
```

Чтобы отдельно обработать результаты с низкой уверенностью, добавьте `.threshold(...)`, прежде чем дожидаться ответа. Возвращаемый тип изменится на `Option<...>`, а если вероятность наиболее подходящего варианта ниже указанного порога, результатом будет `None`:

```rust
let team = ["billing", "shipping", "technical"]
    .decide("Which team should handle this?", &ticket.body)
    .threshold(0.8)
    .await?;

if let Some(team) = team {
    // Assign the ticket to the chosen team...
}
```

Чтобы посмотреть полное распределение вероятностей в `ChoiceAnswer<String>`, вызовите `.answer()`, прежде чем дожидаться результата выбора из коллекции.

<a name="rating-on-a-scale"></a>
### Оценка по шкале

Чтобы оценить входные данные по упорядоченной шкале, вызовите `.rate(...)` на `ai::classify` и передайте именованные уровни или их количество, например `5usize`. Во втором случае уровни получат номера от `"1"` до `"5"`. После ожидания возвращается `ClassificationResponse<ScoreAnswer>`, который разыменовывается в `ScoreAnswer`. Поле `score` содержит позицию на шкале, взвешенную по вероятностям, поэтому значение может оказаться между соседними уровнями. Метод `normalized()` переводит его в диапазон `0.0..=1.0`, а `top_level()` и `top_label()` возвращают наиболее вероятный уровень и его метку соответственно:

```rust
use laravel::ai;

let clarity = ai::classify(&draft.body)
    .rate("How clear are the instructions?", [
        "Unclear",
        "Adequate",
        "Crystal clear",
    ])
    .await?;

// clarity.score        -> 1.24 (probability-weighted position across levels 0..=2)
// clarity.top_level()  -> Some(1)
// clarity.top_label()  -> Some("Adequate")
// clarity.normalized() -> 0.62 (score as a fraction of the highest level)

if !clarity.meets_normalized(0.7) {
    // Flag the draft for editing...
}
```

<a name="asking-multiple-questions"></a>
### Несколько вопросов в одном запросе

Чтобы проверить одни и те же входные данные по нескольким критериям за один запрос, добавьте цепочку вопросов `.boolean`, `.choice` и `.score` к `ai::classify`. Все вопросы обрабатываются за один раз, а ответы возвращаются в `ClassificationResponse`. Методы `.boolean(key)`, `.choice(key)` и `.score(key)` возвращают те же типы `BooleanAnswer`, `ChoiceAnswer<String>` и `ScoreAnswer`, что и в примерах выше:

```rust
use laravel::ai;

let response = ai::classify(&ticket.body)
    .boolean("is_urgent", "Does this message convey urgency?")
    .choice("department", "Which team should handle this?", [
        ("billing", "Payments, invoicing, and refunds"),
        ("shipping", "Damaged, missing, or delayed deliveries"),
        ("technical", "Bugs, outages, and API errors"),
    ])
    .score("frustration", "How frustrated is the customer?", [
        "Calm, stating facts",
        "Frustrated but civil",
        "Very angry",
    ])
    .await?;

if response.boolean("is_urgent")?.is_true_above(0.8) {
    // Escalate immediately...
}

let department = response.choice("department")?;
let frustration = response.score("frustration")?;
```

Если описания вариантов не нужны, передайте только их ключи. Чтобы получить нумерованные уровни (от `"1"` до `"5"`), передайте в `.score` количество уровней, например `5usize`:

```rust
let response = ai::classify(&draft.body)
    .choice("format", "What kind of article is this?", [
        "tutorial",
        "announcement",
        "opinion",
    ])
    .score("actionability", "How actionable are the steps?", 5usize)
    .await?;
```

Если вопросы формируются динамически на основе базы данных или конфигурации, передайте любой итератор пар `(key, Question)` в `.questions(...)`, используя `BooleanQuestion`, `ChoiceQuestion` и `ScoreQuestion`.

<a name="typed-classification-structs"></a>
### Типизированные структуры классификации

Если вы классифицируете один и тот же объект предметной области в нескольких обработчиках или job, при ручном обращении по строковым ключам легко опечататься. Добавьте derive `ai::Choice` к перечислению и derive `ai::Classify` к структуре. Комментарий документации каждого поля или его атрибут `#[ask("...")]` станет вопросом, а компилятор проверит каждое поле и каждую ветку сопоставления:

```rust
use laravel::ai::{Choice, ChoiceAnswer, Classify, ScoreAnswer};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Choice)]
pub enum Department {
    Billing,
    Shipping,
    TechnicalSupport,
}

#[derive(Debug, Classify)]
pub struct TicketTriage {
    /// Does this message convey urgency?
    #[classify(threshold = 0.8)]
    pub is_urgent: bool,

    /// Which team should handle this ticket?
    pub department: ChoiceAnswer<Department>,

    /// How frustrated is the customer?
    #[classify(levels = ["Calm", "Frustrated", "Very angry"])]
    pub frustration: ScoreAnswer,
}
```

Вызовите `TicketTriage::classify(&ticket.body)` или `ai::classify_as::<TicketTriage>(&ticket.body)`. Полученный `ClassificationResponse<TicketTriage>` разыменовывается в `TicketTriage`, поэтому можно сразу сопоставлять варианты перечисления и смотреть вероятности:

```rust
let triage = TicketTriage::classify(&ticket.body).await?;

match triage.department.choice {
    Department::Shipping if triage.is_urgent => {
        // Page the fulfillment team...
    }
    Department::Billing => {
        // Route to billing...
    }
    _ => {
        // Add to the standard queue...
    }
}
```

Имена вариантов перечисления преобразуются в ключи формата обмена в стиле `snake_case` (`TechnicalSupport` становится `"technical_support"`). Атрибут `#[choice(rename = "...")]` переопределяет ключ варианта. В структурах с `#[derive(Classify)]` можно также использовать поля типа `Department` напрямую, если нужен только выбранный вариант, переопределять ключ вопроса в формате обмена через `#[classify(key = "...")]` или задавать явные критерии для ответов «да» и «нет» через `#[classify(true_description = "...", false_description = "...")]`.

Чтобы задать один вопрос с выбором из вариантов перечисления с `#[derive(Choice)]` без отдельной структуры-обёртки, вызовите `Department::decide`:

```rust
let department = Department::decide(
    "Which department should handle this?",
    &ticket.body,
)
.await?;
```

Добавьте `.threshold(0.8)` к `Department::decide(...)`, чтобы получить `Option<Department>`, или вызовите `.answer()` (либо `ai::classify(&ticket.body).choose_enum::<Department>(...)`), чтобы посмотреть полный `ChoiceAnswer<Department>`.

<a name="multimodal-and-structured-inputs"></a>
### Мультимодальные и структурированные входные данные

Помимо простого текста модели классификации могут оценивать структурированные записи JSON и вложения с медиафайлами. Передайте `serde_json::Value` в `ai::classify` или добавьте `.context(&value)`, чтобы дополнить входной текст любой структурой, реализующей `Serialize`. Изображения и документы можно добавить через `.attach(...)`:

```rust
use laravel::ai::{self, Attachment};
use serde_json::json;

let review = ai::classify(&listing.description)
    .context(&json!({
        "price": listing.price,
        "seller_verified": seller.verified,
    }))
    .attach(Attachment::from_storage(&listing.photo_path))
    .boolean("matches_photo", "Does the photo match the item description?")
    .boolean("policy_violation", "Does the listing violate marketplace rules?")
    .await?;
```

Cloudflare Clef 2 и TypeSafe Jev принимают до 32 вложений с изображениями на запрос. Clef 2 принимает изображения в PNG, JPEG и WebP, к которым нужно приложить текст или структурированные данные. Модели Google Gemini для принятия решений принимают вложения с изображениями, аудио, видео и PDF.

<a name="classification-providers-and-failover"></a>
### Провайдеры классификации и переключение при сбое

В любом запросе классификации можно переопределить провайдера или модель через `.provider(...)` и `.model(...)` либо передать `ai::failover([...])` для автоматического переключения, когда провайдер ограничивает частоту запросов или недоступен:

```rust
use laravel::ai;
use laravel::config::ai::TypeSafe;
use laravel::time::ToSpan;

let response = ai::classify(&ticket.body)
    .decide("Is this an active outage?")
    .provider(ai::failover(["laravel-cloud", "gemini"]))
    .timeout(5.seconds())
    .await?;

let direct = ai::classify(&ticket.body)
    .decide("Is this an active outage?")
    .provider(TypeSafe::with_api_key(user.typesafe_key()))
    .await?;
```

<a name="events-and-tracing"></a>
## События и трассировка

При каждом вызове ИИ Laravel отправляет типизированные [события](events.md) из `laravel::ai::events`. Это позволяет записывать расход в log, выставлять счета за token или оповещать о переключениях между провайдерами без добавления middleware к каждому вызову:

- `AgentPrompted` — отправляется по завершении работы агента и содержит число шагов, общий `Usage` и `StoppedBy`.
- `StepCompleted` и `StepFailed` — отправляются после каждого успешного или неудачного шага провайдера.
- `ToolInvoked` и `ToolFailed` — отправляются после завершения каждого вызова инструмента.
- `ToolApprovalRequested` — отправляется при каждой приостановке выполнения в ожидании подтверждения.
- `AgentFailedOver` — отправляется при переключении на следующего провайдера во время генерации текста.
- `GeneratingImage`, `ImageGenerated` и `ImageFailed` — сопровождают генерацию изображений и содержат `provider`, `model`, `image_count` и `ImageUsage`.
- `GeneratingAudio`, `AudioGenerated` и `AudioFailed` — сопровождают генерацию аудио и содержат `provider`, `model`, `mime_type`, `byte_len` и `Usage`.
- `GeneratingTranscription`, `TranscriptionGenerated` и `TranscriptionFailed` — сопровождают расшифровку и содержат `provider`, `model`, `segment_count` и `TranscriptionUsage`.
- `GeneratingEmbeddings`, `EmbeddingsGenerated` и `EmbeddingsFailed` — сопровождают генерацию векторных представлений и содержат число входных элементов, размерность, `Usage`, `cache_hits` и `cache_misses`.
- `Classifying`, `Classified` и `ClassificationFailed` — сопровождают классификацию и содержат `provider`, `model`, `question_count` и `Usage`.

При каждом вызове также создаются span библиотеки `tracing` (`ai.prompt`, `ai.step`, `ai.tool`, `laravel.ai.image`, `laravel.ai.audio`, `laravel.ai.transcribe`, `ai.embed` и `laravel.ai.classify`) с семантическими атрибутами OpenTelemetry (`gen_ai.agent.name`, `gen_ai.system`, `gen_ai.request.model`, `gen_ai.tool.name` и `gen_ai.embeddings.dimension.count`). Экспорт описан в [руководстве по трассировке](tracing.md).

<a name="testing"></a>
## Тестирование

<a name="testing-agents"></a>
### Тестирование агентов

Вызовите `MyAgent::fake()` в тестах, чтобы агент получал детерминированные ответы без реальных вызовов провайдера, а вы могли проверить, какие запросы отправляло приложение. В одном тесте может действовать несколько типизированных fake для агентов. Каждый действует, пока не уничтожен его дескриптор.

Для простых запросов добавьте в цепочку `.reply(...)` с заранее заданным ответом — строкой или структурированным типом `Output` агента. Чтобы сформировать ответ по входящему запросу, используйте `.reply_with(...)`:

```rust
use laravel::ai::Agent;
use laravel::testing::prelude::*;
use serde_json::json;

use crate::ai::agents::SupportAgent;

#[laravel::test]
async fn support_endpoint_prompts_the_agent(app: Application) {
    let fake = SupportAgent::fake()
        .reply("Your subscription renews on the 1st of each month.")
        .prevent_stray_prompts();

    app.post("/support/ask")
        .json(json!({ "question": "When does my subscription renew?" }))
        .await
        .assert_ok();

    fake.assert_prompted(|prompt| prompt.text().contains("subscription"));
    fake.assert_prompted_times(1);
}
```

Вызов `.prevent_stray_prompts()` возвращает ошибку для любого запроса без заданного ответа. Так тесты случайно не обратятся к реальному провайдеру ИИ. С помощью `fake.assert_not_prompted()` также можно проверить, что агент ни разу не вызывался.

Чтобы сформировать ответ в зависимости от запроса приложения, передайте замыкание в `.reply_with(...)`:

```rust
let fake = SupportAgent::fake().reply_with(|prompt| {
    if prompt.text().contains("refund") {
        "Please contact billing for refunds.".into()
    } else {
        "How can I help?".into()
    }
});
```

<a name="scripting-multi-step-tool-runs"></a>
#### Сценарии многошаговых вызовов инструментов

Если агент использует инструменты, один запрос занимает несколько шагов. Сначала модель запрашивает вызов инструмента, Laravel выполняет вашу реальную функцию `#[ai::tool]` и возвращает её результат модели. На следующем шаге модель выдаёт итоговый ответ.

Задайте сценарий через `.script([...])` и методы построителя `Reply`, перечислив шаги по порядку:

- `Reply::call(tool_name, arguments)` задаёт для fake один вызов инструмента на этом шаге. Laravel выполняет реальную функцию инструмента с указанными аргументами JSON.
- `Reply::calls(vec![(name, args), ...])` запрашивает несколько параллельных вызовов инструментов на одном шаге.
- `Reply::text("...")` возвращает итоговый ответ простым текстом и завершает цикл.
- `Reply::output(value)` возвращает сериализованное значение [структурированного вывода](#structured-output) и завершает цикл.

```rust
use laravel::ai::{Agent, Reply};
use laravel::testing::prelude::*;
use serde_json::json;

use crate::ai::agents::SupportAgent;

#[laravel::test]
async fn support_agent_looks_up_orders(app: Application) {
    let fake = SupportAgent::fake()
        .script([
            Reply::call("lookup_order", json!({ "order_id": 42 })),
            Reply::text("Order #42 is out for delivery."),
        ])
        .prevent_stray_prompts();

    app.post("/support/ask")
        .json(json!({ "question": "Where is order #42?" }))
        .await
        .assert_ok();

    fake.assert_prompted(|prompt| prompt.text().contains("#42"));
    fake.assert_tool_called("lookup_order");
}
```

Для агента со структурированным выводом завершите сценарий через `Reply::output(...)`:

```rust
let fake = TriageAgent::fake().script([
    Reply::call("lookup_order", json!({ "order_id": 42 })),
    Reply::output(TicketTriage {
        summary: "Customer asked about order #42.".into(),
        confidence: 95,
        assignee: Some("shipping".into()),
    }),
]);
```

<a name="faking-all-agents"></a>
#### Общий fake для агентов

Если в тесте нужен единый fake для нескольких агентов или разовых вызовов `ai::prompt`, вызовите `ai::fake()` и передайте тип каждого агента в `.reply::<MyAgent>(...)`, `.script::<MyAgent>([...])` и `.assert_prompted::<MyAgent>(...)`:

```rust
use laravel::ai::{self, Agent};
use laravel::testing::prelude::*;

let fake = ai::fake()
    .reply::<SupportAgent>("I've checked your order.")
    .reply::<BillingSpecialist>("No duplicate charges found.")
    .prevent_stray_prompts();

// Run code that invokes one or both agents...

fake.assert_prompted::<SupportAgent>(|prompt| prompt.text().contains("order"));
```

С помощью `fake.assert_nothing_prompted()` можно также проверить, что ни одному агенту не отправили запрос.

<a name="testing-images"></a>
### Тестирование изображений

Вызовите `ai::fake_images()`, чтобы перехватывать вызовы `ai::image` в тестах. По умолчанию каждый вызов возвращает корректное изображение PNG размером 1 × 1 пиксель. Обработчики, которые сохраняют или передают байты, продолжат работать без обращения к реальному провайдеру:

```rust
use laravel::ai;
use laravel::testing::prelude::*;
use serde_json::json;

#[laravel::test]
async fn generating_a_post_cover_stores_the_image(app: Application) {
    let fake = ai::fake_images();

    app.post("/posts/42/cover")
        .json(json!({ "prompt": "A sunrise over coastal cliffs" }))
        .await
        .assert_ok();

    fake.assert_generated(|req| req.contains("sunrise") && req.is_landscape());
    fake.assert_generated_times(1);
    fake.assert_not_generated(|req| req.contains("night"));
}
```

Замыкание, переданное в `assert_generated`, получает `&RecordedImage` с полями `prompt`, `size`, `quality`, `attachments`, `mask`, `provider` и `model` и методами `contains(...)`, `is_square()`, `is_landscape()` и `is_portrait()`.

Если тесту нужны конкретные байты изображения или нужно отклонять неожиданные вызовы, задайте ответы через `.reply(...)`, `.reply_images(...)` или `.reply_with(...)` и добавьте `.prevent_stray_images()`:

```rust
let fake = ai::fake_images()
    .reply(b"fake-png-bytes")
    .prevent_stray_images();
```

С помощью `fake.assert_nothing_generated()` можно также проверить, что ни одного изображения не было сгенерировано.

<a name="testing-audio"></a>
### Тестирование аудио

Вызовите `ai::fake_audio()`, чтобы перехватывать вызовы `ai::audio` в тестах. По умолчанию каждый вызов возвращает байты заглушки с типом `audio/mpeg`. Обработчики, которые сохраняют или возвращают аудио, продолжат работать без обращения к реальному провайдеру:

```rust
use laravel::ai;
use laravel::testing::prelude::*;
use serde_json::json;

#[laravel::test]
async fn narrating_an_article_generates_audio(app: Application) {
    let fake = ai::fake_audio();

    app.post("/articles/7/narrate")
        .json(json!({ "voice": "female" }))
        .await
        .assert_ok();

    fake.assert_generated(|req| req.contains("Laravel") && req.is_female());
    fake.assert_generated_times(1);
}
```

Замыкание, переданное в `assert_generated`, получает `&RecordedAudio` с полями `text`, `voice`, `instructions`, `provider` и `model` и методами `contains(...)`, `is_female()` и `is_male()`.

Если тесту нужны конкретные байты аудио или нужно отклонять неожиданные вызовы, задайте ответы через `.reply(...)`, `.reply_with_mime(...)` или `.reply_with(...)` и добавьте `.prevent_stray_audio()`:

```rust
let fake = ai::fake_audio()
    .reply(b"fake-mp3-bytes")
    .prevent_stray_audio();
```

С помощью `fake.assert_nothing_generated()` можно также проверить, что аудио не генерировалось, а с помощью `fake.assert_not_generated(...)` — что ни один вызов не удовлетворяет предикату.

<a name="testing-transcriptions"></a>
### Тестирование расшифровки аудио

Вызовите `ai::fake_transcriptions()`, чтобы перехватывать вызовы `ai::transcribe` в тестах. По умолчанию каждый вызов возвращает текстовую заглушку, поэтому тесты не обращаются к реальному провайдеру:

```rust
use laravel::ai;
use laravel::http::client::Attachment;
use laravel::testing::prelude::*;

#[laravel::test]
async fn uploading_a_voice_note_transcribes_the_audio(app: Application) {
    let fake = ai::fake_transcriptions();

    app.post("/voice-notes")
        .attach(
            "recording",
            Attachment::from_data(b"RIFF....WAVE".as_slice(), "note.wav"),
        )
        .await
        .assert_created();

    fake.assert_generated(|req| {
        req.language.as_deref() == Some("en") && req.is_diarized()
    });
    fake.assert_generated_times(1);
}
```

Замыкание, переданное в `assert_generated`, получает `&RecordedTranscription` с полями `audio`, `language`, `diarized` (также доступен метод `is_diarized()`), `provider` и `model`.

Если тесту нужны конкретный текст расшифровки, явно заданные сегменты по говорящим или строгое сопоставление вызовов, используйте `.reply(...)`, `.reply_segments(...)` или `.reply_with(...)` и добавьте `.prevent_stray_transcriptions()`:

```rust
use laravel::ai::{self, TranscriptionSegment};

let fake = ai::fake_transcriptions()
    .reply_segments(
        "Ship the release tomorrow.",
        [TranscriptionSegment::new(
            "Ship the release tomorrow.",
            "Speaker 1",
            0.0,
            2.4,
        )],
    )
    .prevent_stray_transcriptions();
```

С помощью `fake.assert_nothing_generated()` можно также проверить, что расшифровка не выполнялась, а с помощью `fake.assert_not_generated(...)` — что ни один вызов не удовлетворяет условию.

<a name="testing-embeddings"></a>
### Тестирование векторных представлений

Вызовите `ai::fake_embeddings()`, чтобы перехватывать вызовы `ai::embed`, `ai::embeddings` и `similar_to` в тестах. Fake возвращает детерминированные векторы нужной размерности и использует свой cache в памяти, пока не уничтожен его дескриптор. Тесты при этом не обращаются к реальному провайдеру:

```rust
use laravel::ai;
use laravel::testing::prelude::*;
use serde_json::json;

#[laravel::test]
async fn publishing_an_article_generates_an_embedding(app: Application) {
    let fake = ai::fake_embeddings();

    app.post("/articles")
        .json(json!({
            "title": "Napa Valley Guide",
            "content": "Napa Valley has great wine.",
        }))
        .await
        .assert_created();

    fake.assert_generated(|req| {
        req.contains("Napa Valley") && req.dimensions == Some(1536)
    });

    fake.assert_generated_times(1);
    fake.assert_not_generated(|req| req.contains("Other"));
}
```

Замыкание, переданное в `assert_generated`, получает `&RecordedEmbedding` с полями `inputs`, `dimensions`, `purpose`, `provider` и `model` и методами `contains(...)` и `texts()`. С помощью `fake.assert_nothing_generated()` можно также проверить, что ни один вектор не был сгенерирован.

<a name="testing-classification"></a>
### Тестирование классификации

Вызовите `ai::fake_classification()`, чтобы перехватывать вызовы классификации в тестах. Для вызова с одним вопросом (`.decide`, `.choose`, `.choose_enum`, а также выбора из коллекции или перечисления) передайте прямо в `.reply(...)` значение `bool`, вероятность типа `f64`, ключ варианта (`"shipping"` или `("shipping", 0.4)`) либо вариант перечисления с `#[derive(ai::Choice)]`:

```rust
use laravel::ai;
use laravel::testing::prelude::*;
use serde_json::json;

#[laravel::test]
async fn spam_comments_are_held_for_moderation(app: Application) {
    let fake = ai::fake_classification().reply(true);

    app.post("/comments")
        .json(json!({ "body": "Free crypto giveaway, click now!" }))
        .await
        .assert_created();

    fake.assert_classified(|req| req.contains("Free crypto"));
    fake.assert_classified_times(1);
}
```

Ответы на отдельные вопросы можно также вычислять на лету в `.reply_with(...)`, возвращая любое из значений в тех же сокращённых формах:

```rust
let fake = ai::fake_classification()
    .reply_with(|req| req.contains("Free crypto"));
```

Замыкание, переданное в `assert_classified`, получает `&RecordedClassification` с полями `input`, `questions`, `provider` и `model` и методами `contains(...)`, `has_question(...)` и `question(...)`.

Если вызов содержит несколько вопросов или использует структуру с `#[derive(Classify)]`, добавьте цепочку `.boolean(...)`, `.choice(...)` и `.score(...)` к `ClassificationReply`. Чтобы вычислять ответы на лету, используйте `.reply_with(...)`. Неожиданные вызовы можно отклонять через `.prevent_stray_classifications()`:

```rust
use laravel::ai::{self, ClassificationReply};

#[laravel::test]
async fn urgent_tickets_are_escalated(app: Application) {
    let fake = ai::fake_classification()
        .reply(
            ClassificationReply::new()
                .boolean("is_urgent", 0.94)
                .choice("department", "shipping", 0.91)
                .score("frustration", 1.85, [0.05, 0.10, 0.85]),
        )
        .prevent_stray_classifications();

    app.post("/tickets")
        .json(json!({
            "body": "My order arrived shattered and I need a replacement today.",
        }))
        .await
        .assert_created();

    fake.assert_classified(|req| {
        req.contains("shattered") && req.has_question("is_urgent")
    });

    fake.assert_classified_times(1);
}
```

Если ответы не заданы, fake возвращает нейтральное значение по умолчанию для типа каждого вопроса. С помощью `fake.assert_nothing_classified()` можно проверить, что вызовов классификации не было.
