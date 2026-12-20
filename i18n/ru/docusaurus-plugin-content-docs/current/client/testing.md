---
sidebar_position: 7
title: Тесты без сервера
description: svir::testing разыгрывает сервер модели по сценарию, на loopback или без сокета, и код, который вызывает модель, тестируется без неё.
---

# Тесты без сервера

Тесты не должны зависеть от живой модели. `svir::testing` разыгрывает сервер
модели по сценарию и записывает, что отправил клиент, так что код, который
вызывает модель, проверяется без сервера, сети и учётных данных. Это фича
`testing`, только для тестов:

```toml title="Cargo.toml"
[dev-dependencies]
svir = { version = "0.2", features = ["testing"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

```rust features="testing"
use svir::prelude::*;
use svir::testing::{Answer, MockServer, Reply};

#[tokio::test]
async fn the_tool_result_goes_back() -> Result<(), Box<dyn std::error::Error>> {
    let server = MockServer::start([
        Reply::openai(&Answer::new().tool_call("call-1", "now", "{}")),
        Reply::openai(&Answer::new().text("It is noon.")),
    ])
    .await?;
    let client = Client::openai(server.url()).build()?;

    let first = client.complete(Request::new("m").user("What time is it?")).await?;
    assert_eq!(first.calls[0].name, "now");

    let next = Request::new("m")
        .user("What time is it?")
        .assistant(first)
        .tool_result("call-1", "12:00");
    assert_eq!(client.complete(next).await?.text, "It is noon.");

    let sent = server.requests();
    assert_eq!(sent[1].json()?["messages"][2]["role"], "tool");

    Ok(())
}
```

## Сервер или бэкенд {/* #a-server-or-a-backend */}

Один сценарий разыгрывается двумя способами. Оба отвечают на запросы ответами
сценария по порядку, по одному на запрос, а на запрос сверх сценария — `500`.

| | `MockServer` | `Scripted` |
|---|---|---|
| Что это | HTTP-сервер на свободном порту `127.0.0.1` | HTTP-[бэкенд](./custom-backend) без сокета |
| Клиент | `Client::openai(server.url())` или любой HTTP-клиент | `.http(script.clone())` в билдере, с любым URL, который принимает клиент, включая боевой |
| Что ещё проверяет | Встроенный транспорт: соединения, таймауты и собственный HTTP клиента | Только то, что выше транспорта |

`Scripted` не нужна фича TLS для URL `https`, потому что он не открывает
соединений:

```rust features="testing"
use std::time::Duration;

use svir::layer::Retry;
use svir::prelude::*;
use svir::testing::{Answer, Reply, Scripted};

#[tokio::test]
async fn a_503_is_retried() -> Result<(), Error> {
    let script = Scripted::new([Reply::status(503), Reply::openai(&Answer::new().text("Hi."))]);
    let client = Client::openai("https://models.example.com")
        .http(script.clone())
        .layer(Retry::transient(1).backoff(Duration::from_millis(10)))
        .build()?;

    let answer = client.complete(Request::new("m").user("Hello")).await?;
    assert_eq!(answer.text, "Hi.");
    assert_eq!(script.requests().len(), 2);

    Ok(())
}
```

## Сценарий ответа {/* #scripting-a-reply */}

| `Reply` | Что делает сервер |
|---|---|
| `Reply::openai(&answer)`, `Reply::openai_responses(&answer)`, `Reply::anthropic(&answer)` | Отдаёт `answer` потоком, как это делает данный протокол, для клиента с тем же именем |
| `Reply::status(code)` | Отвечает этим статусом без тела; `.json(body)` добавляет ошибку, как её объясняет сервер |
| `Reply::sse(body)` | Отдаёт ваши байты как `text/event-stream` |
| `.header(name, value)`, `.body(bytes)`, `.wait(d)` | Добавляет заголовок, кусок тела или паузу перед следующим куском |
| `.stall()` | Держит ответ открытым после тела, пока клиент его не отпустит |
| `Reply::hang()` | Никогда не отправляет заголовки |
| `Reply::refuse()` | Изображает запрос, который так и не дошёл до сервера |

`429` с `.header("retry-after", "2")` проверяет обработку rate limit, а
`.stall()` с коротким таймаутом простоя — сервер, который перестал присылать
данные.

## Описание ответа {/* #describing-an-answer */}

`Answer` — это типичный ответ в нейтральных терминах, который каждый `Reply`
записывает так, как это делает его протокол:

| `Answer` | Добавляет |
|---|---|
| `.text(s)`, `.reasoning(s)` | Кусок текста или рассуждений, отдельной дельтой |
| `.tool_call(id, name, arguments)` | Вызов целиком, аргументы — JSON-текст, как его написала модель |
| `.usage(input, output)` | Расход токенов, который сообщает сервер |
| `.wait(d)` | Паузу перед тем, что идёт дальше |
| `.length()` | Конец, как от лимита вывода: `FinishReason::Length` |
| `.error(message)` | Ошибку внутри потока: `ErrorKind::Server` или `ContextOverflow`, если сообщение так говорит |
| `.truncated()` | Конец, который ничем не говорит, что ответ закончен: `ErrorKind::TruncatedStream` |

## Что было отправлено {/* #what-was-sent */}

`requests()` возвращает каждый полученный запрос по порядку: его `method`,
`path`, `headers` с именами в нижнем регистре и `body`. `header(name)` читает
один заголовок, а `json()` разбирает тело.

`closed()` считает ответы, которые клиент отпустил до их конца, так что тест
может проверить, что drop потока отменяет запрос; `closed_within(d)` ждёт
такого ответа до `d`. `push(reply)` добавляет ответ в сценарий во время теста,
а `remaining()` говорит, сколько ответов осталось.

## Против настоящего сервера {/* #against-a-real-server */}

`cargo check` ловит ошибки в API, но не может сказать, примет ли сервер
запрос. Две ошибки компилируются чисто и проявляются только на сервере: ID
модели, которой на сервере нет, и круг вызова инструмента без реплики
ассистента или без результата. Вызов инструментов и изображения к тому же
зависят от самой модели.

Держите живые тесты опциональными — например, за `#[ignore]` — и направляйте
их на любой OpenAI-совместимый сервер. LM Studio по умолчанию слушает
`http://127.0.0.1:1234`.

Справочник API — на
[docs.rs](https://docs.rs/svir/latest/svir/testing/index.html).
