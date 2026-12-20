---
sidebar_position: 7
title: Testing without a server
description: svir::testing plays the model server from a script, on loopback or with no socket, so code that calls a model is tested without one.
---

# Testing without a server

Tests should not depend on a live model. `svir::testing` plays the model
server from a script and records what the client sent, which tests the code
that calls a model with no server, no network, and no credentials. It is the
`testing` feature, for tests only:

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

## A server or a backend

One script plays in two ways. Both answer the requests with the replies in
order, one each, and a request beyond the script with a `500`.

| | `MockServer` | `Scripted` |
|---|---|---|
| What it is | An HTTP server on a free port of `127.0.0.1` | An HTTP [backend](./custom-backend) with no socket |
| The client | `Client::openai(server.url())`, or any HTTP client | `.http(script.clone())` on the builder, with any URL the client accepts, the production one included |
| What it also tests | The built-in transport: connections, timeouts, and the client's own HTTP | Only what is above the transport |

`Scripted` needs no TLS feature for an `https` URL, since it opens no
connection:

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

## Scripting a reply

| `Reply` | What the server does |
|---|---|
| `Reply::openai(&answer)`, `Reply::openai_responses(&answer)`, `Reply::anthropic(&answer)` | Streams `answer` as that wire API does, for the client of the same name |
| `Reply::status(code)` | Answers with that status and no body; `.json(body)` adds the error a server explains |
| `Reply::sse(body)` | Streams bytes of your own, as `text/event-stream` |
| `.header(name, value)`, `.body(bytes)`, `.wait(d)` | Adds a header, a piece of the body, or a pause before the next piece |
| `.stall()` | Keeps the response open after the body, until the client lets it go |
| `Reply::hang()` | Never sends the headers |
| `Reply::refuse()` | Stands for a request that never reaches the server |

A `429` with `.header("retry-after", "2")` tests rate-limit handling; a
`.stall()` with a short idle timeout tests a server that stops sending.

## Describing an answer

An `Answer` is a common answer in neutral terms, which each `Reply` writes as
its wire API does:

| `Answer` | Adds |
|---|---|
| `.text(s)`, `.reasoning(s)` | A piece of text or of reasoning, streamed as a delta of its own |
| `.tool_call(id, name, arguments)` | A whole call, its arguments as the JSON text the model wrote |
| `.usage(input, output)` | The token counts the server reports |
| `.wait(d)` | A pause before what comes next |
| `.length()` | The end the output limit gives: `FinishReason::Length` |
| `.error(message)` | An error inside the stream: `ErrorKind::Server`, or `ContextOverflow` if the message says so |
| `.truncated()` | An end with nothing to say it is over: `ErrorKind::TruncatedStream` |

## What was sent

`requests()` returns each request received, in order: its `method`, its
`path`, its `headers` with lowercase names, and its `body`. `header(name)`
reads one header, and `json()` parses the body.

`closed()` counts the responses the client let go before they were over, so a
test can check that dropping a stream cancels the request; `closed_within(d)`
waits up to `d` for one. `push(reply)` adds a reply to the script while the
test runs, and `remaining()` says how many are left.

## Against a real server

`cargo check` catches API mistakes; it cannot tell whether a server accepts the
request. Two mistakes compile cleanly and fail only against a server: a model
ID the server does not have, and a tool round trip that leaves out the
assistant turn or a result. Tool calling and images also depend on the model
itself.

Keep live tests opt-in, for example behind `#[ignore]`, and point them at any
OpenAI-compatible server. LM Studio listens on `http://127.0.0.1:1234` by
default.

The API reference is on
[docs.rs](https://docs.rs/svir/latest/svir/testing/index.html).
