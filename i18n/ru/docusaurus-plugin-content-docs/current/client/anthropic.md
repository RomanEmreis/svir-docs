---
sidebar_position: 2
title: Anthropic Messages
description: Client::anthropic() и чем он отличается от Chat Completions - max_tokens, глубина как адаптивные рассуждения, подписанные рассуждения, отправленные обратно, и кэширование промпта по просьбе.
---

# Anthropic Messages

`Client::anthropic()` работает с Anthropic Messages API за теми же `Request`,
`Event` и `Completion`, что и Chat Completions. Программа, написанная под один
протокол, работает с другим, если сменить конструктор и указать `max_tokens` в
каждом запросе.

```rust
use svir::prelude::*;

async fn ask() -> Result<(), Error> {
    let client = Client::anthropic().api_key_env("ANTHROPIC_API_KEY").build()?;
    let request = Request::new("claude-opus-5-5")
        .max_tokens(16_000)
        .reasoning(Effort::High)
        .user("Why do rivers meander?");

    let mut stream = client.stream(&request).await?;
    while let Some(event) = stream.next().await {
        match event? {
            Event::Reasoning(piece) => eprint!("{}", piece.text),
            Event::Text(piece) => print!("{piece}"),
            Event::Completed(done) => println!("\n{:?}", done.usage),
            _ => {}
        }
    }

    Ok(())
}
```

Хостинговый API работает по HTTPS: сборке нужна фича TLS, `tls-ring` или
`tls-aws-lc`; см. [Фичи и TLS](./features).

## Клиент {/* #the-client */}

| | |
|---|---|
| Сервер | `https://api.anthropic.com`. `.base_url(url)` направляет клиент на другой сервер с эндпоинтом Messages |
| Версия API | `anthropic-version: 2026-10-21`, его пишет svir; через `.header(..)` его не задать |
| Ключ | `api_key`, `api_key_env` или `api_key_file`, отправляется как `Authorization: Bearer`. Шлюз, который читает `x-api-key`, получит его через `.header("x-api-key", key)`, скрытый, как любой заголовок |
| Обработка совместимости | Нет: каждый запрос отправляется один раз |
| Список моделей | Все страницы `GET /v1/models`; `display_name` модели становится её `name` |

Всё остальное из [Настройки](./configuration) — таймауты, слои, лимиты и
строгость — остаётся как есть.

```rust
use svir::prelude::*;

fn local() -> Result<Client, Error> {
    // LM Studio serves the Messages API next to Chat Completions.
    Client::anthropic().base_url("http://127.0.0.1:1234").build()
}
```

## Что говорит запрос {/* #what-a-request-says */}

| | Messages API |
|---|---|
| `max_tokens` | Обязателен: запрос без него — `Unsupported` ещё до отправки |
| `system(..)` | Поле `system` верхнего уровня |
| `Message::system(..)` | Сообщение `system` на своём месте. API принимает его после сообщения пользователя или результатов инструментов, последним или перед ответом модели; в любом другом месте — `400`. Принимают его только более новые модели: Opus 4.8, Sonnet 5.5, Haiku 5.5 и новее, а также Fable |
| Части | Каждая — отдельный блок, в заданном порядке: текст, изображение в base64, текстовый файл как текст, обёрнутый его именем |
| Инструменты | Имя, описание и схема, с `strict` у [строгого инструмента](../basics/tools#strict-tools) |
| Результаты инструментов | Сообщение пользователя из блоков `tool_result`, с `is_error` у неудачного |
| `reasoning(effort)` | Адаптивные рассуждения с этой глубиной, показанные в виде сводки; `Off` выключает рассуждения, `Minimal` — `Unsupported`. См. [глубину рассуждений](../basics/requests#reasoning-effort) |
| `tool_choice(..)` | `none`, `any` для `Required` или один инструмент по имени; новейшие модели отвергают последние два. См. [Инструменты](../basics/tools#requiring-or-forbidding-a-call) |
| `response_format(..)` | Только схема, в `output_config.format`. См. [Структурированный вывод](../basics/structured-output) |
| `temperature(..)` | Отправляется как задано. Версия API `2026-10-21` отвергает её у хостинговых моделей; совместимый сервер может принять |
| `cache(..)`, `cache_system(..)`, `Message::cache(..)` | `cache_control`; см. [Кэширование промпта](#prompt-caching) |

Подряд идущие сообщения одной роли объединяются в одно, как сообщение
инструмента и следующее за ним сообщение пользователя.

## Рассуждения {/* #thinking */}

Блок рассуждений приходит в потоке как `Event::Reasoning` с источником
`ReasoningSource::Thinking` и сохраняется в итоговом ответе со своей подписью
(`signature`). Скрытый блок тоже сохраняется: без текста, с зашифрованными
данными в качестве подписи, и ничего не показывает. Если задан уровень
`Effort`, svir просит сводку рассуждений, чтобы было что показать; без него
некоторые модели присылают блоки рассуждений с пустым текстом.

Оба вида уходят серверу обратно такими, какими пришли, на своём месте среди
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
        // The text, the thinking blocks with their signatures, and the calls, as they came.
        request = request.assistant(done).tool_results(results);
    }

    Err(Error::new(ErrorKind::Unsupported).with_detail("the model kept calling tools"))
}
```

- Блоки рассуждений уходят обратно всегда, что бы ни говорил `send_reasoning`.
  API их просит и отбрасывает без оплаты то, что текущая модель прочесть не может.
- **Не собирайте ход модели вручную.** Новейшие модели отвергают диалог, в
  котором блоки рассуждений переставлены, изменены или выброшены или в котором
  более ранние сообщения изменились после того, как были написаны.
- Рассуждения из Chat Completions или отделённые из тегов `<think>` никогда не
  отправляются в Messages API.

## Кэширование промпта {/* #prompt-caching */}

Messages API кэширует только то, о чём просит запрос, а иначе берёт за длинный
промпт полную цену на каждом ходу. Попросить можно тремя метками:

| Метка | Что кэшируется | Когда |
|---|---|---|
| `Request::cache(..)` | Весь запрос | Диалог: его следующий запрос начинается со всего этого |
| `Request::cache_system(..)` | Инструменты и системный промпт | Диалоги, у которых они общие |
| `Message::cache(..)` | Всё до конца этого сообщения | Длинный документ, о котором следующие запросы спросят снова |

```rust
use svir::Cache;
use svir::prelude::*;

fn request(rules: &str, question: &str) -> Request {
    Request::new("claude-opus-5-5")
        .max_tokens(16_000)
        .system(rules)
        // Shared by every conversation.
        .cache_system(Cache::Long)
        .user(question)
        // This conversation: set once, it covers each turn added later.
        .cache(Cache::Short)
}
```

`Cache::Short` хранит промпт 5 минут с последнего использования, а
`Cache::Long` — час. Запись в кэш стоит дороже обычного ввода, а на час — ещё
дороже; чтение из него стоит намного меньше. Сколько каждый запрос записал и
прочитал, говорят `usage.cache_write` и `usage.cache_read`.

- **Промпт читается из кэша, только пока его начало не меняется**: сначала
  инструменты, затем системный промпт, затем сообщения. Для нового указания
  посреди диалога добавьте
  [системное сообщение](../basics/conversations#an-instruction-midway), а не
  меняйте системный промпт.
- **Ставьте метку там, где кончается неизменная часть.** Запросу, который каждый
  раз заканчивается чем-то новым, например ещё одним вопросом о том же
  документе, нужна метка на сообщении с документом, а не на запросе.
- **Короткий промпт не кэшируется**, и ошибки об этом нет: `cache_write` и
  `cache_read` оба равны 0. Минимум зависит от модели: от 512 до 4096 токенов.
- **API просматривает 20 блоков назад** от метки в поисках того, что записал
  более ранний запрос. Ходу, который добавляет больше, например с множеством
  вызовов инструментов, нужна метка на сообщении в промежутке.
- **Ограничения API — это `400`**: не больше четырёх меток в запросе, и часовые
  стоят раньше пятиминутных.

Метки нужны только этому API. API OpenAI и локальные серверы кэшируют сами, и
svir ничего не отправляет им вместо метки, поэтому один и тот же запрос подходит
всем трём.

## Ответ {/* #the-answer */}

| Причина остановки | `FinishReason` |
|---|---|
| `end_turn`, `stop_sequence` | `Stop` |
| `tool_use` | `ToolCalls` |
| `max_tokens`, `model_context_window_exceeded` | `Length` |
| `refusal` | `Refusal`, текст, пришедший до него, сохраняется, а вызовы лежат в `cut_calls` |
| `schema_enforcement_failed` | `SchemaMismatch`, текст сохраняется, а вызовы лежат в `cut_calls` |
| `pause_turn` или незнакомая svir | `Unsupported` |

`Usage::input` считает весь промпт, включая токены, прочитанные из кэша и
записанные в него, а сколько их было, говорят `cache_read` и `cache_write`.
`output` — нарастающий итог API, а `reasoning` — токены рассуждений, если API их
сообщает. Остальное из [Чтения ответа](../basics/answers) остаётся как есть.

## Ошибки {/* #errors */}

| API говорит | `ErrorKind` |
|---|---|
| `529`, `overloaded_error` | `Transport`, можно повторить |
| `400`, «prompt is too long» | `ContextOverflow` |
| `400` из-за поля, которое модель не принимает: `temperature`, выключенные рассуждения, принудительный инструмент у новейших моделей, системное сообщение у более старых | `Unsupported`, со словами API в `server_message()` |
| Событие `error` после начала потока | `Server` или `ContextOverflow`, если оно так говорит |

Остальные сопоставляются как для любого сервера; см. [Ошибки](../errors).

## Совместимые серверы {/* #compatible-servers */}

Сервер с эндпоинтом Messages работает с тем же клиентом через `base_url`. Что
там делает LM Studio, по наблюдениям:

- С моделью, формат которой он разбирает, например Qwen3.8, он отдаёт
  рассуждения, текст и вызовы инструментов блоками и принимает блок
  рассуждений обратно без подписи, так что цикл с инструментами завершается.
- Выбор инструмента по имени и формат ответа он там игнорирует: модель
  отвечает как хочет.
- Он кэширует сам и принимает метку кэша без ошибки. Системное сообщение внутри
  диалога он склеивает с системным промптом.
- С моделью, формат которой он не разбирает, рассуждения, служебные маркеры
  модели и её вызовы инструментов приходят простым текстом, как и в Chat
  Completions.

Факты, на которых построена эта страница, из справочника API и живых прогонов,
собраны в репозитории svir в
[заметках о протоколе](https://github.com/RomanEmreis/svir/blob/main/docs/wire-protocol-anthropic.md).
