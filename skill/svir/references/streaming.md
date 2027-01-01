# Reading an answer

What comes back from a call: events while the answer streams, and the
completion at the end.

## Contents

- [Whole or streamed](#whole-or-streamed)
- [Events](#events)
- [The completion](#the-completion)
- [Streaming and keeping the answer](#streaming-and-keeping-the-answer)
- [Reasoning](#reasoning)
- [Usage and speed](#usage-and-speed)
- [Cancelling and deadlines](#cancelling-and-deadlines)
- [Strict and lenient](#strict-and-lenient)
- [Limits](#limits)
- [When the stream fails](#when-the-stream-fails)

## Whole or streamed

| Call | Returns | Use when |
|---|---|---|
| `client.complete(&request).await?` | `Completion` | Only the finished answer matters |
| `client.stream(&request).await?` | `EventStream` | Text is shown as it arrives |
| `stream.completion().await?` | `Completion` | A stream was opened, and the rest of it is not shown |

The request is streamed on the wire either way; `complete` is `stream`
followed by `completion`. `stream` resolves when the response starts, which
for a local model can be long after the call: the model reads the whole
prompt first.

## Events

`EventStream::next()` yields `Option<Result<Event, Error>>`.

| Event | Carries | Meaning |
|---|---|---|
| `Event::Text(String)` | A piece of the answer | Show it |
| `Event::Reasoning(Reasoning)` | `source`, `text` | A piece of the model's reasoning; show it apart from the answer |
| `Event::ToolCallDelta(ToolCallDelta)` | `index`, `id`, `name`, `arguments` | A piece of a tool call, for display only |
| `Event::Completed(Completion)` | The whole answer | Always the last item |

After `Completed`, or after an `Err`, `next()` returns `None`. `Event` is
`#[non_exhaustive]`: end every `match` with `_ => {}`.

## The completion

| Field | Type | Holds |
|---|---|---|
| `finish` | `FinishReason` | `Stop`, `ToolCalls`, `Length`, `ContentFilter`, `Refusal`, or `SchemaMismatch` |
| `text` | `String` | The answer, exactly as sent |
| `reasoning` | `Vec<Reasoning>` | One entry per source from Chat Completions, per reasoning item from the Responses API, per thinking block from the Messages API |
| `calls` | `Vec<ToolCall>` | Complete tool calls, in order. Empty when the answer stopped short |
| `cut_calls` | `Vec<ToolCallDelta>` | The calls of an answer that stopped short, as far as they arrived: with a `Length` finish, and from the Messages API with `Refusal` or `SchemaMismatch`. To show or record, never to run |
| `parts` | `Vec<Part>` | The text, reasoning, and calls in wire order; empty from Chat Completions. `request.assistant(done)` uses it |
| `usage` | `Option<Usage>` | Token counts, when the server reported them |
| `timing` | `Option<Timing>` | When the first and last visible tokens arrived |
| `request_id` | `Option<String>` | The provider's ID of the response, when it sent one; see `errors.md` |
| `left_out` | `LeftOut` | The optional fields the server refused and the request went without, `reasoning` and `usage`; see `client.md` |

Act on `finish`:

```rust
use svir::prelude::*;

fn describe(done: &Completion) -> &'static str {
    match done.finish {
        FinishReason::Stop => "the answer is complete",
        // Run the tools in `done.calls` and ask again; see tools.md.
        FinishReason::ToolCalls => "the model is waiting for tool results",
        // The output limit cut it off. With a reasoning model the text can be
        // empty: the reasoning used the budget. Raise `max_tokens`. Calls it
        // began are in `done.cut_calls`, never to run.
        FinishReason::Length => "the answer was cut off",
        // The server's content filter stopped it, or flagged it after it was
        // streamed. `done.text` holds what was sent, which may be what was
        // flagged: withdraw what the user was shown.
        FinishReason::ContentFilter => "the answer was filtered",
        // The model would not answer, and `done.text` says why: show it as
        // the answer. It does not have a format the request asked for.
        FinishReason::Refusal => "the model refused",
        // The answer never matched the schema it was held to: discard it.
        // The same request can succeed when sent again.
        FinishReason::SchemaMismatch => "the answer missed its schema",
        _ => "a finish reason this code does not know yet",
    }
}
```

* **`ContentFilter` can come after the whole answer.** Azure OpenAI's
  asynchronous filter vets the answer after streaming it, even after the
  model's own `stop`. Code that shows the deltas takes the text down on this
  finish; a note next to it keeps showing what the filter blocked.
* **`Refusal` has no field of its own.** The refusal is the text, and arrives as
  `Event::Text`, so a chat shows it with no code of its own.
* **After a `SchemaMismatch`**, leave the answer out of the conversation and send
  the same request again, a bounded number of times: neither svir nor `Retry`
  does. The answer is billed, and `usage` is kept.
* **After a `Length`**, `request.assistant(done)` leaves the cut calls out, so
  the next request can ask the model to go on.

## Streaming and keeping the answer

Show the deltas, keep the completion. Do not rebuild the answer from the
deltas: the completion already has it, with the tool calls and the usage.

```rust
use std::io::Write;

use svir::prelude::*;

async fn show(client: &Client, request: &Request) -> Result<Completion, Error> {
    let mut stream = client.stream(request).await?;

    while let Some(event) = stream.next().await {
        match event? {
            Event::Text(piece) => {
                print!("{piece}");
                let _ = std::io::stdout().flush();
            }
            Event::Reasoning(piece) => eprint!("{}", piece.text),
            Event::Completed(done) => return Ok(done),
            _ => {}
        }
    }

    // Unreachable in practice: a stream ends with `Completed` or with an error.
    Err(Error::new(ErrorKind::TruncatedStream))
}
```

`EventStream` is `Send + Unpin + 'static` and owns everything it needs, so it
can be moved into a task or stored in a struct. It also implements
`futures_core::Stream`, for code that wants combinators.

## Reasoning

Servers carry reasoning in several ways, and svir reads all of them into
`Reasoning { source, text, signature, id }`:

| `ReasoningSource` | Where it was |
|---|---|
| `ReasoningContent` | The `reasoning_content` field, or the same text in both `reasoning_content` and `reasoning`, read once |
| `Reasoning` | The `reasoning` field |
| `Think` | `<think>...</think>` inside the answer text |
| `Thinking` | A Messages API thinking block, with its `signature` |
| `RedactedThinking` | A redacted Messages API thinking block: no text, its encrypted data in `signature` |
| `Encrypted` | A Responses API reasoning item: its text where the server returns one, its encrypted content in `signature`, its ID in `id` |

`signature` and `id` are what the server needs back, unchanged: keep them,
never show them. The text of a thinking block or a reasoning item may be empty:
the hosted Responses API returns none.

Inline `<think>` tags are split out of the text by default;
`.think(Think::Keep)` on the client builder leaves them in. A `</think>` with no
`<think>` before it stays in the text: the chat template opened the tag in the
prompt, and the server has no reasoning parser. Turn it on: vLLM's
`--reasoning-parser`, llama.cpp's default `--reasoning-format`.

## Usage and speed

```rust
use svir::prelude::*;

fn report(done: &Completion) {
    if let Some(usage) = done.usage {
        println!("{} tokens in, {} out", usage.input, usage.output);

        if let Some(reasoning) = usage.reasoning {
            println!("{reasoning} of them reasoning");
        }
        if let Some(cached) = usage.cache_read {
            println!("{cached} of the input came from the cache");
        }
    }
    if let Some(rate) = done.tokens_per_second() {
        println!("{rate:.1} tokens per second");
    }
}
```

* A server that does not report usage leaves it `None`, and the answer is still
  complete. Never `unwrap` it.
* `total` and `reasoning` are there only when the server sent them.
* `cache_read` and `cache_write` are within `usage.input`, the whole prompt:
  never add them to it. `Some(0)` is a reported zero, `None` a count the server
  did not send.
* `tokens_per_second()` runs from the first visible token to the last. It is
  `None` for a single token or a window under 50 ms.
* `timing.first_token` is measured from the start of the response, not from
  the call. Time the call itself for the wait a user feels.

## Cancelling and deadlines

Dropping the stream cancels the request and closes the connection. A
cancellation token, a disconnect of the caller's own client, a `select!`
that moves on: all of them cancel by dropping.

```rust
use std::time::Duration;

use svir::prelude::*;

async fn bounded(client: &Client, request: &Request) -> Result<Completion, Error> {
    let answer = tokio::time::timeout(Duration::from_secs(60), client.complete(request));

    match answer.await {
        Ok(result) => result,
        // The future was dropped, and the request with it.
        Err(_) => Err(Error::new(ErrorKind::Timeout).with_detail("no answer in 60 seconds")),
    }
}
```

For deadlines on every call of a client, use the `Timeout` layer instead; see
`client.md`.

## Strict and lenient

Decoding is strict by default: anything svir does not know, or that does not
add up, is an error. `.lenient()` on the client builder relaxes what cannot
make the answer wrong.

| The server sends | Strict | Lenient |
|---|---|---|
| A field svir does not know in a delta or a tool call | `Unsupported` | Skipped |
| An event type or SSE field outside the protocol | `Unsupported` | Skipped |
| Data that is not JSON, or invalid UTF-8 | `Protocol` | Skipped, or replaced lossily |
| A changing `id` or `model`, usage reported twice or incomplete | `Protocol` | Tolerated |
| More than one choice | `Unsupported` | The first is read |
| A finish reason svir does not know, or content after the finish reason | `Unsupported` | `Unsupported` |

Both modes enforce the limits, fail a stream that ends early, and refuse an
answer that contradicts itself: tool calls with missing or duplicate IDs, calls
with a `content_filter` finish, content next to a refusal, a second stop reason
that differs from the first, or a call marked incomplete in a response that
completed. Calls with a `stop` finish, as vLLM sends a named tool's call, are
an answer of calls: the finish is `ToolCalls`.

The Messages and Responses decoders skip event types and fields they do not
know in both modes, as those APIs ask. A block, item, or delta type they do not
know is `Unsupported` in strict mode and skipped in lenient mode.

Choose strict for a server under your control, and to find out what a new
server actually sends. Choose lenient for a server with extensions you do
not need.

## Limits

Every response is bounded, in both modes. Reaching a bound is
`ErrorKind::ResponseLimit`.

| Limit | Default |
|---|---|
| Bytes of the whole response, as they arrive | 64 MiB |
| Bytes of one server-sent event | 256 KiB |
| Tool calls in one answer | 64 |

```rust
use svir::Limits;
use svir::prelude::*;

fn tuned() -> Result<Client, Error> {
    let limits = Limits::default()
        .event_bytes(1024 * 1024)
        .tool_calls(16);

    Client::openai("http://127.0.0.1:1234").limits(limits).build()
}
```

64 MiB on the wire is about a quarter of a million tokens. Two bounds are
fixed: an answer from the Messages or Responses API has at most 16,384 parts,
and a model listing has bounds of its own; see `client.md`.

## When the stream fails

An error is the last item of the stream. What arrived before it is a partial
answer: fine to have shown, wrong to treat as complete, and its tool calls
must not be run.

The kind says what happened; see `errors.md`. Nothing of this is retried by
svir, and the `Retry` layer leaves a started answer alone. Sending the request
again is the application's call.
