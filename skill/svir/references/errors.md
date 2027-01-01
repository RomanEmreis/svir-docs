# Errors

One error type, and a kind to act on. For a message or a symptom to explain, see
`troubleshooting.md`.

## Contents

- [The error](#the-error)
- [Kinds](#kinds)
- [Handling them](#handling-them)
- [The request ID](#the-request-id)
- [The server's own message](#the-servers-own-message)

## The error

Every fallible call returns `svir::Error`.

| Accessor | Gives |
|---|---|
| `kind()` | An `ErrorKind`: what went wrong, in terms code can act on |
| `is_retryable()` | Whether the same request can succeed later: the server's `x-should-retry`, or else what the kind says |
| `retry_after()` | How long the server asked to wait, if it said, with `retry-after-ms` or `Retry-After`, in seconds or as an HTTP date; capped at 30 s |
| `is_unsent()` | The request never reached the server: the connection could not be made |
| `status()` | The HTTP status of a response that was not a success; `None` for any other failure |
| `request_id()` | The provider's ID of the response; see [the request ID](#the-request-id) |
| `detail()` | A short description written by svir |
| `server_message()` | The server's own words, if it sent any |
| `part()` | For an `Attachment` error, which attachment: `(message, part)`, the index into `request.messages` and into that message's `parts` |
| `source()` | The underlying error, through `std::error::Error` |

`Display` is the kind's description, the detail, and `(request req_123)` when
there is a request ID. It never contains the API key, the request URL, the
value of any other header, or the server's message. An `Attachment`
error carries no path or file name either: name the file to the person from
`part()`, as `format!("{error} (message {message}, part {part})")` does.

## Kinds

| Kind | Retryable | Raised for | What to do |
|---|---|---|---|
| `Transport` | yes | The server could not be reached; HTTP 409, 500, 502, 503, and 529 | Check that the server runs; retry with backoff |
| `Timeout` | yes | A connect, idle, or layer deadline passed; HTTP 408, 504 | Retry, or raise the deadline for a slow local model |
| `RateLimited` | yes | HTTP 429 | Wait `retry_after()` if present, then retry |
| `TruncatedStream` | yes | The stream ended before the answer was complete | Send the request again if the partial answer can be discarded |
| `Authentication` | no | HTTP 401, 403 | Fix the key |
| `ContextOverflow` | no | The request does not fit in the model's context | Shorten the conversation, or drop attachments |
| `ContentFilter` | no | The server's content filter blocked the prompt | Change the prompt: the same one is blocked again, and billed again |
| `Server` | no | The server reported a failure inside the stream | Read `server_message()`; the server's logs say more |
| `Protocol` | no | A malformed or inconsistent response | Report it, with the raw stream |
| `Unsupported` | no | Something svir or the wire API cannot represent, such as a Messages request without `max_tokens`; a tool call required that the request cannot make; an unexpected status; a response that is not an event stream | See `troubleshooting.md` |
| `ResponseLimit` | no | The response passed a limit | Raise `Limits` on purpose, where the limit is one of them |
| `Attachment` | no | A file could not be read, is not a regular file, is not what it claims, or changed; or the client reads no paths | Fix the file or its media type; `part()` says which |
| `Config` | no | The URL, the key source, or a header is not acceptable | Fix the builder call |

`ErrorKind` is `#[non_exhaustive]`: a `match` needs a wildcard arm. A blocked
prompt is recognized by the error's code alone, `content_filter`, as Azure
OpenAI sends it with a 400. An answer the filter stops is not an error but
`FinishReason::ContentFilter`, and a refusal to answer is not an error either
but `FinishReason::Refusal`; see `streaming.md`.

## Handling them

```rust
use svir::prelude::*;

enum Next {
    Answer(Completion),
    RetryAfter(std::time::Duration),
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
            Next::RetryAfter(error.retry_after().unwrap_or(std::time::Duration::from_secs(1)))
        }
        // `Display` is safe to log and to show.
        _ => Next::GiveUp(error.to_string()),
    }
}
```

* Match on the kind, never on the text of `Display` or `detail()`: the text
  can change between releases, the kinds are part of the API.
* `complete` either returns the whole answer or an error; a retry there is
  clean. With `stream`, a failure after the first event means the caller has
  shown part of an answer: retrying is a product decision, not a default.
* For retries before the response starts, prefer the `Retry` layer to a
  hand-written loop; see `client.md`.
* A proxy that wants to answer with the upstream's status reads
  `error.status()`. It is `None` for a timeout or a failure inside a stream,
  where the proxy has to pick a status of its own (502, 504).

## The request ID

The hosted APIs give every response an ID, which their support asks for. It is
`error.request_id()`, on every error after a response arrived;
`Completion::request_id`; and `stream.request_id()`, on `EventStream` and
`RawStream`, before the first event. `Display` and the `Trace` layer show it, so
do not add it to a log line that prints the error.

It is `None` before any response, and from a server that sends none; vLLM needs
`--enable-request-id-headers`. A `Message` made from an answer does not hold it.

## The server's own message

`error.server_message()` is what the server said, in its error response or inside
the stream, cut to 4 KiB. It is kept out of `Display` and `Debug` on purpose: it
can quote the prompt, a file name, or an internal address. Show it to the person
who made the request; log `error.to_string()`.

In an error response, `<withheld>` stands where the API key or the value of a
header the caller added was repeated whole, from 16 characters on. A message
inside the stream is kept as the server sent it.

```rust
use svir::prelude::*;

fn explain(error: &Error) -> String {
    match error.server_message() {
        Some(said) => format!("{error} (the server said: {said})"),
        None => error.to_string(),
    }
}
```
