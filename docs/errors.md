---
sidebar_position: 6
title: Errors
description: One error type, a kind to act on, and the server's own message kept out of logs.
---

# Errors

Every fallible call returns `svir::Error`: one type, with a **kind** to act on.
Match on the kind, never on the text.

| Accessor | Gives |
|---|---|
| `kind()` | An `ErrorKind`: what went wrong, in terms code can act on |
| `is_retryable()` | Whether the same request can succeed later: what the server said with `x-should-retry`, or else what the kind says |
| `retry_after()` | How long the server asked to wait, if it said, with `retry-after-ms` or `Retry-After`, in seconds or as an HTTP date (capped at 30 s) |
| `is_unsent()` | The request never reached the server: the connection could not be made |
| `status()` | The HTTP status of a response that was not a success; `None` for any other failure |
| `request_id()` | The provider's ID of the response; see [the request ID](#the-request-id) |
| `detail()` | A short description written by svir |
| `server_message()` | The server's own words, if it sent any |
| `part()` | Which attachment an `Attachment` error is about; see [which attachment](#which-attachment) |
| `source()` | The underlying error, through `std::error::Error` |

`Display` is the kind's description, the detail, and the request ID when there
is one: `could not reach the model server: HTTP 500 (request req_123)`. It
never contains the API key, the request URL, the value of any other header, or
the server's message, so it is safe to log.

## Kinds

| Kind | Retryable | Raised for | What to do |
|---|---|---|---|
| `Transport` | yes | The server could not be reached; HTTP 409, 500, 502, 503, 529 | Check that the server runs; retry with backoff |
| `Timeout` | yes | A connect, idle, or layer deadline passed; HTTP 408, 504 | Retry, or raise the deadline for a slow local model |
| `RateLimited` | yes | HTTP 429 | Wait `retry_after()` if present, then retry |
| `TruncatedStream` | yes | The stream ended before the answer was complete | Send the request again if the partial answer can be discarded |
| `Authentication` | no | HTTP 401, 403 | Fix the key |
| `ContextOverflow` | no | The request does not fit in the model's context | Shorten the conversation, or drop attachments |
| `ContentFilter` | no | The server's content filter blocked the prompt | Change the prompt: the same one is blocked again, and billed again |
| `Server` | no | The server reported a failure inside the stream | Read `server_message()`; the server's logs say more |
| `Protocol` | no | A malformed or inconsistent response | Report it, with the raw stream |
| `Unsupported` | no | Something svir or the wire API cannot represent, such as a Messages request without `max_tokens`; a tool call required that the request cannot make; an unexpected status; a response that is not an event stream | See [Troubleshooting](./troubleshooting) |
| `ResponseLimit` | no | The response passed a [limit](./advanced/strictness#limits) | Raise `Limits` on purpose, where the limit is one of them |
| `Attachment` | no | A file could not be read, is not a regular file, is not what it claims, or changed; or the client [reads no paths](./basics/conversations#messages-from-elsewhere) | Fix the file or its media type; `part()` says which |
| `Config` | no | The URL, the key source, or a header is not acceptable | Fix the builder call |

`ErrorKind` is `#[non_exhaustive]`: a `match` needs a wildcard arm. A context
overflow is recognized by the error's code, type, or message, whether the
server says it in an error response or inside a `200` stream. A blocked
prompt is recognized by the error's code alone, `content_filter`, as Azure
OpenAI sends it with a `400`. An answer the filter stops is not an error but
[`FinishReason::ContentFilter`](./basics/answers#the-completion), and neither
is a refusal to answer: that is `FinishReason::Refusal`.

The "Retryable" column is the kind's own answer. A server can say otherwise for
one response, with `x-should-retry: true` or `false`: `error.is_retryable()`
follows it, and the kind stays what the status says.

## Handling them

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

- Match on the kind, never on the text of `Display` or `detail()`: the text can
  change between releases, the kinds are part of the API.
- `complete` either returns the whole answer or an error, so a retry there is
  clean. With `stream`, a failure after the first event means the user has
  seen part of an answer: retrying is a product decision, not a default.
- For retries before the response starts, prefer the
  [`Retry` layer](./client/layers#retry) to a hand-written loop.
- Return `svir::Error` from your functions, or convert it and keep the kind.

## Which attachment

`Display` of an `Attachment` error is `an attachment could not be sent`, then
the case, such as `the file could not be read`. `error.part()` says which
attachment it was, as `(message, part)`: the index of its message in
`request.messages` and of the part in that message's `parts`. The error carries
no path and no file name, which may be private, so name the file to the person
yourself:

```rust
use svir::prelude::*;

fn describe(error: &Error) -> String {
    match error.part() {
        Some((message, part)) => format!("{error} (message {message}, part {part})"),
        None => error.to_string(),
    }
}
```

## The request ID

The hosted APIs give every response an ID, and their support asks for it when
something went wrong. svir reads it from the `request-id` header, as the
Messages API names it, or `x-request-id`, as the OpenAI APIs do:

| Where | What |
|---|---|
| `error.request_id()` | On every error after a response arrived, one inside the stream included |
| `done.request_id` | On the [completion](./basics/answers#the-completion), and in its serde form |
| `stream.request_id()` | On `EventStream` and `RawStream`, before the first event |

```rust
use svir::prelude::*;

async fn ask(client: &Client, request: &Request) -> Result<Completion, Error> {
    let stream = client.stream(request).await?;
    eprintln!("request {}", stream.request_id().unwrap_or("without an ID"));

    // The completion, or the error, carries the same ID.
    stream.completion().await
}
```

It is `None` for a failure before any response, and from a server that sends
neither header. vLLM sends one only when started with
`--enable-request-id-headers`. An ID that is longer than 256 bytes, or is not
visible ASCII, is not kept.

A message made from an answer does not hold the ID: to trace a stored
conversation later, store the completion, or the ID next to the message.

## The server's own message

`error.server_message()` is what the server said, cut to 4 KiB:

- `error.message` from a JSON body, or `error` itself when it is a string;
- `detail`, when a JSON body has no `error`, as servers built on FastAPI
  (mlx-vlm among them) report errors; when it is a list of validation errors,
  the first one's `msg`;
- a plain-text body;
- a message inside the stream.

A rejected request (400, 413, or 422) or an error inside the stream is
`ContextOverflow` when its code names an overflow, or its message speaks of
the context's length, size, window, or budget, or of compacted context, or
says the prompt is too long, as the Messages API does.

It is kept out of `Display` and `Debug` on purpose. A server's message can
quote the prompt, a file name, or an internal address, and those do not belong
in logs. Show it to the person who made the request; log `error.to_string()`.

Some servers repeat the key they refused. In the message of an error response,
`<withheld>` stands where the API key or the value of a header you added was
repeated whole, if it has 16 characters or more. A message inside the stream is
kept as the server sent it.

```rust
use svir::prelude::*;

fn explain(error: &Error) -> String {
    match error.server_message() {
        Some(said) => format!("{error} (the server said: {said})"),
        None => error.to_string(),
    }
}
```

## Errors of your own

Code around svir, such as a tool loop or a layer, can fail with an svir
`Error` of its own, built from a kind and a detail:

```rust
use svir::prelude::*;

fn gave_up() -> Error {
    Error::new(ErrorKind::Unsupported).with_detail("the model kept calling tools")
}
```

`.with_retryable(bool)` sets what `is_retryable()` answers, over the kind.
