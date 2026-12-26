---
sidebar_position: 1
title: Запросы
description: Системный промпт, сообщения и их части, глубина рассуждений и параметры сэмплирования.
---

# Запросы

`Request` говорит, на что модель должна ответить: какая модель, системный
промпт, диалог на данный момент, инструменты, которые она может вызвать, и
несколько параметров. Он собирается через `Request::new(model)` и цепочку
методов.

```rust
use svir::prelude::*;

fn request(question: &str) -> Request {
    Request::new("qwen3-27b")
        .system("Answer in one paragraph.")
        .reasoning(Effort::Low)
        .max_tokens(2048)
        .temperature(0.2)
        .user(question)
}
```

## Билдер {/* #the-builder */}

Каждый метод принимает `self` и возвращает его, поэтому запрос собирается
одной цепочкой или переприсваивается по мере роста:
`request = request.user(line);`. Вызов метода с отброшенным результатом ничего
не меняет.

| Метод | Что делает |
|---|---|
| `system(text)` | Системный промпт. Один на запрос; повторный вызов заменяет его |
| `user(text)` | Добавляет сообщение пользователя с этим текстом |
| `message(message)` | Добавляет сообщение, собранное через [`Message`](#messages-and-parts) |
| `assistant(completion)` | Добавляет ответ модели — с текстом, вызовами инструментов и рассуждениями |
| `tool_result(call_id, content)` | Добавляет результат одного вызова инструмента |
| `tool_results(results)` | Добавляет результаты, по сообщению на каждый |
| `tool(tool)` / `tools(&toolbox)` | Описывает инструменты, которые модель может вызвать; см. [Инструменты](./tools) |
| `tool_choice(choice)` | Может ли или должна ли модель вызвать инструмент; см. [Инструменты](./tools#requiring-or-forbidding-a-call) |
| `response_format(format)` | Ответ в JSON или в JSON по схеме; см. [Структурированный вывод](./structured-output) |
| `reasoning(effort)` | Насколько глубоко модели рассуждать |
| `cache(lifetime)` | Просит Messages API кэшировать весь запрос. Остальные API кэшируют сами, и им для этого ничего не отправляется; см. [Кэширование промпта](../client/anthropic#prompt-caching) |
| `cache_system(lifetime)` | То же, но только для инструментов и системного промпта |
| `max_tokens(n)` | Максимум генерируемых токенов. На большинстве серверов рассуждения тоже в него входят. Messages API требует его |
| `temperature(t)` | Температура сэмплирования |
| `include_usage(bool)` | Переопределяет умолчание клиента (включено) — запрашивать ли расход токенов. Только Chat Completions: Responses API и Messages API сообщают его всегда |
| `send_reasoning(bool)` | Отправляет рассуждения Chat Completions из прошлых ответов обратно (по умолчанию выключено). Responses API и Messages API свои получают всегда |

Неустановленное не отправляется: запрос без `max_tokens` или `temperature`
оставляет их на усмотрение сервера, а выбор инструмента или формат ответа,
оставленные по умолчанию, тоже не отправляются. Исключение одно —
`max_tokens` для Messages API, который его требует: запрос без него —
`Unsupported` ещё до отправки.

Поля открыты для чтения (`request.model`, `request.messages`) — этим
пользуется [слой](../client/layers). `Request` реализует `Clone` и
сериализуется; см. [Диалоги](./conversations#storing-and-restoring).

:::info[Системный промпт — поле, а не сообщение]
Каждый протокол кладёт системный промпт в своё место, поэтому он живёт в
`Request::system`, а размещает его адаптер. `Message::system` — для указания,
данного позже, внутри диалога; см.
[Указание посреди диалога](./conversations#an-instruction-midway).
:::

## Сообщения и части {/* #messages-and-parts */}

`Message` — это роль и её части по порядку. `request.user(text)` — сокращение
для частого случая; соберите `Message`, когда в реплике больше, чем текст.

```rust
use svir::prelude::*;

fn compare() -> Request {
    let question = Message::user("What changed between these two?")
        .with(Image::path("before.png"))
        .with(Image::path("after.png"))
        .with(TextFile::path("diff.patch"));

    Request::new("qwen3-27b").message(question)
}
```

| Конструктор | Назначение |
|---|---|
| `Message::user(text)` | Реплика пользователя. Пустой текст не добавляет части, поэтому `Message::user("")` с изображениями несёт только изображения |
| `Message::assistant(text)` | Реплика модели, восстановленная из сохранённого текста. Для живого ответа используйте `request.assistant(done)` |
| `Message::tool_result(result)` | Один результат инструмента |
| `Message::system(text)` | Указание, которое действует начиная со своего места в диалоге; см. [Указание посреди диалога](./conversations#an-instruction-midway) |
| `.with(part)` | Добавляет часть: `&str`, `String`, `Image`, `TextFile`, `ToolCall`, `ToolResult`, `Reasoning` |
| `.cache(lifetime)` | Просит Messages API кэшировать всё до конца этого сообщения; см. [Кэширование промпта](../client/anthropic#prompt-caching) |

Какие части допустимы для роли, проверяется при отправке запроса. Нарушение —
`ErrorKind::Unsupported`: ничего не выбрасывается молча.

| Роль | Части |
|---|---|
| `User` | Текст, изображения, текстовые файлы |
| `Assistant` | Текст, рассуждения, вызовы инструментов |
| `Tool` | Только результаты инструментов |
| `System` | Только текст |

Изображения и текстовые файлы описаны во [Вложениях](./attachments).

## Глубина рассуждений {/* #reasoning-effort */}

`Effort` — это `Off`, `Minimal`, `Low`, `Medium`, `High`, `XHigh` или `Max`.
`Max` — столько, сколько модель способна, а `XHigh` — уровень под ним. Если
не задано, ничего не отправляется и выбор остаётся за сервером. `Off` просит
не рассуждать; послушается ли модель — её дело. Уровень отправляется как
задан и никогда не подменяется тем, который сервер примет: какие уровни
принимать, решает сама модель.

| `Effort` | Chat Completions | Responses API | Messages API |
|---|---|---|---|
| не задан | ничего | ничего | ничего |
| `Off` | `reasoning_effort: "none"` | `reasoning.effort: "none"` | `thinking: {type: "disabled"}` |
| `Minimal` | `"minimal"` | `"minimal"` | `Unsupported`: такого уровня у API нет |
| от `Low` до `Max` | `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"` | Те же имена | `thinking: {type: "adaptive", display: "summarized"}` и `output_config.effort` этого уровня |

Responses API отправляет только глубину и не просит сводку рассуждений:
новейшие модели отказывают в ней организации, которая не прошла верификацию.

В Messages API уровень включает адаптивные рассуждения, потому что некоторые
модели без просьбы не рассуждают, и просит их краткое изложение, потому что
некоторые по умолчанию возвращают блоки рассуждений с пустым текстом. Модели,
которые не умеют отключать рассуждения, отвечают на `Off` кодом `400`.

```rust
use svir::prelude::*;

fn think_hard(question: &str) -> Request {
    Request::new("qwen3-27b")
        .reasoning(Effort::High)
        // Reasoning spends the output budget too; leave room for the answer.
        .max_tokens(8192)
        .user(question)
}
```

Некоторые серверы Chat Completions сразу отвергают поле `reasoning_effort`.
Клиент справляется с этим сам: запрос отправляется снова без поля, и отказ
запоминается. См.
[обработку совместимости](../client/configuration#compatibility-handling).

vLLM передаёт глубину в шаблон чата модели, а тот может знать не все
значения: шаблон Qwen3.8 отвергает `High` с `400`. Тогда ответ приходит с
глубиной, которая задана в шаблоне по умолчанию, `done.left_out.reasoning` равен
`true`, и клиент перестаёт отправлять `High` этой модели. Выбирайте глубину,
которую шаблон знает. Код, который записывает, с какой глубиной просил, может
[отключить это](../client/configuration#turning-it-off) и получить `400`, в
сообщении которого перечислены уровни, известные шаблону.

Сами рассуждения приходят как `Event::Reasoning`, пока ответ стримится, и в
`Completion::reasoning` в конце; см. [Чтение ответа](./answers#reasoning).

## Чего запрос сказать не может {/* #what-a-request-cannot-say */}

В svir нет стоп-последовательностей, и запрашивается один вариант ответа.
Ответ всегда приходит потоком; `complete` собирает его. Если серверу нужно
поле, которого нет в таблице выше, — svir его не передаёт.
