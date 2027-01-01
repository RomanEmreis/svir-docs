---
sidebar_position: 6
title: Ошибки
description: Один тип ошибки, вид, по которому можно действовать, и сообщение сервера, которое не попадает в логи.
---

# Ошибки

Любой вызов, который может упасть, возвращает `svir::Error`: один тип, у
которого есть **вид** (kind), по которому можно действовать. Сопоставляйте по
виду, а не по тексту.

| Метод | Что даёт |
|---|---|
| `kind()` | `ErrorKind`: что пошло не так — в терминах, по которым код может действовать |
| `is_retryable()` | Может ли тот же запрос успешно выполниться позже: что сказал сервер в `x-should-retry`, а иначе — что говорит вид |
| `retry_after()` | Сколько сервер попросил подождать, если сказал, в `retry-after-ms` или `Retry-After`, в секундах или в виде HTTP-даты (не больше 30 с) |
| `is_unsent()` | Запрос так и не дошёл до сервера: соединение не удалось установить |
| `status()` | HTTP-статус неуспешного ответа; `None` для любого другого сбоя |
| `request_id()` | ID ответа у провайдера; см. [ID запроса](#the-request-id) |
| `detail()` | Короткое описание, написанное svir |
| `server_message()` | Собственные слова сервера, если он что-то прислал |
| `part()` | О каком вложении ошибка `Attachment`; см. [какое вложение](#which-attachment) |
| `source()` | Исходная ошибка, через `std::error::Error` |

`Display` — это описание вида, detail и ID запроса, если он есть:
`could not reach the model server: HTTP 500 (request req_123)`. В нём никогда
нет API-ключа, URL запроса, значений других заголовков или сообщения сервера,
поэтому его безопасно логировать.

## Виды {/* #kinds */}

| Вид | Повторяемо | Когда возникает | Что делать |
|---|---|---|---|
| `Transport` | да | Сервер недоступен; HTTP 409, 500, 502, 503, 529 | Проверить, что сервер запущен; повторить с паузой |
| `Timeout` | да | Прошёл дедлайн подключения, простоя или слоя; HTTP 408, 504 | Повторить или увеличить дедлайн для медленной локальной модели |
| `RateLimited` | да | HTTP 429 | Подождать `retry_after()`, если он есть, и повторить |
| `TruncatedStream` | да | Поток закончился до конца ответа | Отправить запрос снова, если частичный ответ можно выбросить |
| `Authentication` | нет | HTTP 401, 403 | Исправить ключ |
| `ContextOverflow` | нет | Запрос не помещается в контекст модели | Сократить диалог или убрать вложения |
| `ContentFilter` | нет | Контент-фильтр сервера заблокировал промпт | Изменить промпт: тот же заблокируют повторно, и проверка будет оплачена ещё раз |
| `Server` | нет | Сервер сообщил о сбое внутри потока | Прочитать `server_message()`; подробности — в логах сервера |
| `Protocol` | нет | Некорректный или несогласованный ответ | Сообщить об этом, приложив сырой поток |
| `Unsupported` | нет | То, что svir или протокол не может представить, например запрос Messages без `max_tokens`; обязательный вызов инструмента, который запрос сделать не может; неожиданный статус; ответ, который не является event stream | См. [Диагностику](./troubleshooting) |
| `ResponseLimit` | нет | Ответ превысил [лимит](./advanced/strictness#limits) | Осознанно поднять `Limits`, если этот лимит из них |
| `Attachment` | нет | Файл не читается, не обычный файл, не то, чем назван, или изменился; либо клиент [не читает пути](./basics/conversations#messages-from-elsewhere) | Исправить файл или его медиатип; `part()` скажет, какой |
| `Config` | нет | Неприемлемый URL, источник ключа или заголовок | Исправить вызов билдера |

`ErrorKind` помечен `#[non_exhaustive]`: `match` нужна ветка по умолчанию.
Переполнение контекста распознаётся по коду, типу или сообщению ошибки —
говорит ли о нём сервер в ответе с ошибкой или внутри потока со статусом
`200`. Заблокированный промпт распознаётся только по коду ошибки
`content_filter`, который Azure OpenAI присылает со статусом `400`. Ответ,
остановленный фильтром, — не ошибка, а
[`FinishReason::ContentFilter`](./basics/answers#the-completion), и отказ
отвечать — тоже не ошибка, а `FinishReason::Refusal`.

Столбец «Повторяемо» — это ответ самого вида. Сервер может сказать иначе для
одного ответа, прислав `x-should-retry: true` или `false`:
`error.is_retryable()` следует ему, а вид остаётся таким, каким его определяет
статус.

## Обработка {/* #handling-them */}

```rust
use std::time::Duration;

use svir::prelude::*;

enum Next {
    Answer(Completion),
    RetryAfter(Duration),
    Shorten,
    GiveUp(String),
}

async fn ask(client: &Client, request: &Request) -> Next {
    let error = match client.complete(request).await {
        Ok(done) => return Next::Answer(done),
        Err(error) => error,
    };

    match error.kind() {
        ErrorKind::ContextOverflow => Next::Shorten,
        // Ask the error, not the kind: the server may have said not to retry.
        _ if error.is_retryable() => {
            Next::RetryAfter(error.retry_after().unwrap_or(Duration::from_secs(1)))
        }
        // `Display` is safe to log and to show.
        _ => Next::GiveUp(error.to_string()),
    }
}
```

- Сопоставляйте по виду, а не по тексту `Display` или `detail()`: текст может
  меняться между релизами, а виды — часть API.
- `complete` возвращает либо весь ответ, либо ошибку, поэтому повтор там
  чистый. Со `stream` сбой после первого события означает, что пользователь
  уже видел часть ответа: повтор — продуктовое решение, а не поведение по
  умолчанию.
- Для повторов до начала ответа предпочитайте
  [слой `Retry`](./client/layers#retry) самописному циклу.
- Возвращайте из своих функций `svir::Error` или конвертируйте его, сохраняя
  вид.

## Какое вложение {/* #which-attachment */}

`Display` ошибки `Attachment` — это `an attachment could not be sent`, а за
ним случай, например `the file could not be read`. `error.part()` говорит, о
каком вложении речь, в виде `(message, part)`: индекс его сообщения в
`request.messages` и индекс части в `parts` этого сообщения. Ни пути, ни
имени файла ошибка не несёт — они могут быть приватными, — так что назовите
файл человеку сами:

```rust
use svir::prelude::*;

fn describe(error: &Error) -> String {
    match error.part() {
        Some((message, part)) => format!("{error} (message {message}, part {part})"),
        None => error.to_string(),
    }
}
```

## ID запроса {/* #the-request-id */}

Облачные API дают каждому ответу ID, и их поддержка спрашивает его, когда
что-то пошло не так. svir читает его из заголовка `request-id`, как его
называет Messages API, или `x-request-id`, как его называют API OpenAI:

| Где | Что |
|---|---|
| `error.request_id()` | У каждой ошибки после того, как пришёл ответ, включая ошибку внутри потока |
| `done.request_id` | В [итоговом ответе](./basics/answers#the-completion) и в его serde-форме |
| `stream.request_id()` | У `EventStream` и `RawStream`, до первого события |

```rust
use svir::prelude::*;

async fn ask(client: &Client, request: &Request) -> Result<Completion, Error> {
    let stream = client.stream(request).await?;
    eprintln!("request {}", stream.request_id().unwrap_or("without an ID"));

    // The completion, or the error, carries the same ID.
    stream.completion().await
}
```

Он равен `None` для сбоя до какого-либо ответа и для сервера, который не
присылает ни одного из этих заголовков. vLLM присылает его, только если
запущен с `--enable-request-id-headers`. ID длиннее 256 байт или не из видимых
символов ASCII не сохраняется.

Сообщение, созданное из ответа, ID не хранит: чтобы позже проследить
сохранённый диалог, сохраняйте итоговый ответ или ID рядом с сообщением.

## Собственное сообщение сервера {/* #the-servers-own-message */}

`error.server_message()` — то, что сказал сервер, обрезанное до 4 КиБ:

- `error.message` из JSON-тела или сам `error`, если это строка;
- `detail`, если в JSON-теле нет `error`: так сообщают об ошибках серверы на
  FastAPI, в том числе mlx-vlm; если это список ошибок валидации — `msg`
  первой из них;
- тело обычным текстом;
- сообщение внутри потока.

Отклонённый запрос (400, 413 или 422) или ошибка внутри потока — это
`ContextOverflow`, если код ошибки называет переполнение или в сообщении
говорится о длине, размере, окне или бюджете контекста, о сжатом контексте
(compacted context) либо о том, что промпт слишком длинный (prompt is too
long), как это формулирует Messages API.

Оно намеренно не попадает в `Display` и `Debug`. Сообщение сервера может
цитировать промпт, имя файла или внутренний адрес, а им не место в логах.
Показывайте его человеку, который сделал запрос, а логируйте
`error.to_string()`.

Некоторые серверы повторяют ключ, который отвергли. В сообщении из ответа с
ошибкой на месте API-ключа или значения добавленного вами заголовка стоит
`<withheld>`, если сервер повторил его целиком и в нём не меньше 16 символов.
Сообщение внутри потока остаётся таким, каким его прислал сервер.

```rust
use svir::prelude::*;

fn explain(error: &Error) -> String {
    match error.server_message() {
        Some(said) => format!("{error} (the server said: {said})"),
        None => error.to_string(),
    }
}
```

## Собственные ошибки {/* #errors-of-your-own */}

Код вокруг svir — например, цикл инструментов или слой — может завершиться
собственной ошибкой svir, собранной из вида и detail:

```rust
use svir::prelude::*;

fn gave_up() -> Error {
    Error::new(ErrorKind::Unsupported).with_detail("the model kept calling tools")
}
```

`.with_retryable(bool)` задаёт, что ответит `is_retryable()`, поверх вида.
