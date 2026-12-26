---
sidebar_position: 3
title: OpenAI Responses
description: Client::openai_responses(url) и чем он отличается от Chat Completions - ничего не хранится на сервере, зашифрованные рассуждения уходят обратно, только функции-инструменты.
---

# OpenAI Responses

`Client::openai_responses(url)` работает с OpenAI Responses API за теми же
`Request`, `Event` и `Completion`, что и Chat Completions. Программа, написанная
под один протокол, работает с другим, если сменить конструктор.

```rust
use svir::prelude::*;

async fn ask(model: &str) -> Result<(), Error> {
    let client = Client::openai_responses("https://api.openai.com")
        .api_key_env("OPENAI_API_KEY")
        .build()?;
    let request = Request::new(model)
        .reasoning(Effort::High)
        .user("Why do rivers meander?");

    let mut stream = client.stream(&request).await?;
    while let Some(event) = stream.next().await {
        match event? {
            Event::Text(piece) => print!("{piece}"),
            Event::Completed(done) => println!("\n{:?}", done.usage),
            _ => {}
        }
    }

    Ok(())
}
```

Хостинговый API работает по HTTPS: встроенному транспорту нужна фича TLS,
`tls-ring` или `tls-aws-lc`; см. [Фичи и TLS](./features).

## Клиент {/* #the-client */}

| | |
|---|---|
| Сервер | Заданный URL, с `/v1` или без: `https://api.openai.com` для хостингового API или локальный сервер, который обслуживает `/v1/responses` |
| Ключ | `api_key`, `api_key_env` или `api_key_file`, отправляется как `Authorization: Bearer` |
| Хранение | Нет: каждый запрос несёт `store: false`, и вызывающий код этого не изменит |
| Обработка совместимости | Нет: каждый запрос отправляется один раз, только с тем, что задал запрос |
| Список моделей | `GET /v1/models`, как для Chat Completions |

Всё остальное из [Настройки](./configuration) — таймауты, слои, лимиты и
строгость — остаётся как есть.

```rust
use svir::prelude::*;

fn local() -> Result<Client, Error> {
    // LM Studio serves the Responses API next to Chat Completions.
    Client::openai_responses("http://127.0.0.1:1234").build()
}
```

## Что говорит запрос {/* #what-a-request-says */}

| | Responses API |
|---|---|
| `system(..)` | Поле `instructions` |
| `Message::system(..)` | Элемент-сообщение с ролью `system` на своём месте |
| `max_tokens(n)` | `max_output_tokens`. Меньше 16 OpenAI отвергает с `400` |
| Части | Один элемент `input` на сообщение пользователя, его части в заданном порядке: текст и текстовые файлы как `input_text`, изображение как `input_image` с data URL |
| Результаты инструментов | По элементу `function_call_output` на каждый, с `error: ` перед неудачным, потому что у API нет для этого поля |
| Инструменты | Только функции. Встроенные инструменты, например веб-поиск или интерпретатор кода, работают на сервере и не отправляются. С инструментом всегда уходит `strict`, равный `false`, если это не [строгий инструмент](../basics/tools#strict-tools): без него API делает схему строгой, где может |
| `reasoning(effort)` | `reasoning.effort`: `Off` как `none`, остальные уровни по имени. Сводка не запрашивается. См. [глубину рассуждений](../basics/requests#reasoning-effort) |
| `tool_choice(..)` | `none`, `required` или один инструмент по имени. См. [Инструменты](../basics/tools#requiring-or-forbidding-a-call) |
| `response_format(..)` | `text.format`: схема или `json_object` для JSON. См. [Структурированный вывод](../basics/structured-output) |
| `temperature(..)` | Отправляется как задано |
| `include_usage(..)` | Ничего: API всегда сообщает расход токенов |
| `cache(..)`, `cache_system(..)`, `Message::cache(..)` | Ничего: API кэширует сам |

Диалог уходит целиком с каждым запросом, как и в других API. То, чему нужно
состояние на сервере, остаётся за рамками: `previous_response_id`, диалоги на
сервере, фоновые ответы, сжатие контекста и сохранённые промпты.

## Рассуждения {/* #reasoning */}

Элемент рассуждений сохраняется в итоговом ответе как `Reasoning` с источником
`ReasoningSource::Encrypted`: его зашифрованное содержимое — в `signature`, а
ID элемента — в `Reasoning::id`. svir не просит сводку, потому что новейшие
модели отказывают в ней организации, которая не прошла верификацию, так что
хостинговый API ничего не присылает в потоке, а `text` у элемента пуст.
Сервер, который отдаёт рассуждения открытым текстом, как LM Studio, присылает
их как `Event::Reasoning`, и `text` их хранит.

Каждый элемент уходит серверу обратно таким, каким пришёл, на своём месте среди
текста и вызовов: `Completion::parts` хранит порядок, а
`request.assistant(done)` им пользуется. Это всё, что нужно циклу с рассуждениями:

```rust
use svir::prelude::*;

async fn answer(client: &Client, tools: &Tools, mut request: Request) -> Result<Completion, Error> {
    for _ in 0..8 {
        let done = client.complete(&request).await?;
        if done.calls.is_empty() {
            return Ok(done);
        }

        let results = tools.call_all(&done.calls).await;
        // The text, the reasoning items with their IDs, and the calls, as they came.
        request = request.assistant(done).tool_results(results);
    }

    Err(Error::new(ErrorKind::Unsupported).with_detail("the model kept calling tools"))
}
```

- Элементы рассуждений уходят обратно всегда, что бы ни говорил
  `send_reasoning`. На сервере ничего не хранится, поэтому только так
  рассуждения доходят до следующего хода, а API просит рассуждения вызова
  вместе с его результатом.
- Рассуждения из Chat Completions или Messages API никогда не отправляются в
  Responses API, а рассуждения Responses API — в них.

## Ответ {/* #the-answer */}

| Поток заканчивается | `FinishReason` |
|---|---|
| `response.completed` | `Stop` или `ToolCalls` для ответа из вызовов |
| `response.completed` с отказом | `Refusal`, отказ становится текстом |
| `response.incomplete` из-за `max_output_tokens` | `Length` |
| `response.incomplete` из-за `content_filter` | `ContentFilter` |
| `response.incomplete` по причине, незнакомой svir | `Unsupported` |

`Usage::input` считает весь промпт, включая токены из кэша, а сколько их было,
говорят `cache_read` и `cache_write`; `reasoning` — это
токены рассуждений по данным API. Остальное из [Чтения ответа](../basics/answers)
остаётся как есть.

## Ошибки {/* #errors */}

| API говорит | `ErrorKind` |
|---|---|
| `response.failed` или событие `error` после начала потока | `Server` или `ContextOverflow`, если оно так говорит |

Остальные сопоставляются как для любого сервера; см. [Ошибки](../errors). API
часто добавляет типы событий, поэтому тип события, незнакомый svir,
пропускается в обоих режимах; см.
[Строгость](../advanced/strictness#the-responses-api).

## Совместимые серверы {/* #compatible-servers */}

Сервер с эндпоинтом Responses работает с тем же клиентом. Что там делает
LM Studio с Qwen3.8, по наблюдениям:

- Он отдаёт рассуждения открытым текстом, без зашифрованного содержимого, и
  принимает их обратно, так что цикл с инструментами завершается.
- Аргументы вызова приходят целиком, когда вызов готов, а не по кускам.
- Ответ, обрезанный по `max_output_tokens`, заканчивается как завершённый, так
  что svir сообщает `Stop`, как говорит сервер.
- Формат ответа он отбрасывает и на запрос со схемой отвечает прозой, тогда как
  Chat Completions на том же сервере схему соблюдает.

Факты, на которых построена эта страница, из справочника API и живых прогонов,
собраны в репозитории svir в
[заметках о протоколе](https://github.com/RomanEmreis/svir/blob/main/docs/wire-protocol-responses.md).
