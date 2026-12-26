---
sidebar_position: 3
title: Reading an answer
description: Whole or streamed answers, events, the completion, reasoning, usage, and cancelling.
---

# Reading an answer

Every answer is streamed on the wire. You choose whether to read it as it
arrives or wait for the end.

| Call | Returns | Use when |
|---|---|---|
| `client.complete(&request).await?` | `Completion` | Only the finished answer matters |
| `client.stream(&request).await?` | `EventStream` | Text is shown as it arrives |
| `stream.completion().await?` | `Completion` | A stream was opened, and the rest of it is not shown |

`complete` is `stream` followed by `completion`. `stream` resolves when the
response **starts**, which for a local model can be long after the call: the
model reads the whole prompt first.

`complete` and `stream` take the request by reference or by value.

## Events

`EventStream::next()` yields `Option<Result<Event, Error>>`. It is a method of
the stream itself, so no `StreamExt` import is needed.

| Event | Carries | Meaning |
|---|---|---|
| `Event::Text(String)` | A piece of the answer | Show it |
| `Event::Reasoning(Reasoning)` | `source`, `text` | A piece of the model's reasoning; show it apart from the answer. It may be empty, which shows nothing |
| `Event::ToolCallDelta(ToolCallDelta)` | `index`, `id`, `name`, `arguments` | A piece of a tool call, for display only |
| `Event::Completed(Completion)` | The whole answer | Always the last item |

After `Completed`, or after an `Err`, `next()` returns `None`. `Event` is
`#[non_exhaustive]`: end every `match` with `_ => {}`.

## Show the deltas, keep the completion

The completion already holds the whole answer, with its tool calls and usage.
Use the deltas for display and keep what `Completed` carries; never rebuild the
answer from the pieces.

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
can be moved into a task or kept in a struct. It also implements
`futures_core::Stream`, for code that wants combinators.

## The completion

| Field | Type | Holds |
|---|---|---|
| `finish` | `FinishReason` | `Stop`, `ToolCalls`, `Length`, `ContentFilter`, `Refusal`, or `SchemaMismatch` |
| `text` | `String` | The answer, exactly as sent |
| `reasoning` | `Vec<Reasoning>` | Reasoning: one entry per source from Chat Completions, one per reasoning item from the Responses API, one per thinking block from the Messages API |
| `calls` | `Vec<ToolCall>` | Complete tool calls, in order. Empty when the answer stopped short |
| `cut_calls` | `Vec<ToolCallDelta>` | The calls of an answer that stopped short, as far as they arrived: with a `Length` finish, and from the Messages API with `Refusal` or `SchemaMismatch`. Never to run |
| `parts` | `Vec<Part>` | The text, reasoning, and calls in the order they arrived, from the Responses and Messages APIs; empty from Chat Completions, whose order is always reasoning, text, calls |
| `usage` | `Option<Usage>` | Token counts, when the server reported them |
| `timing` | `Option<Timing>` | When the first and last visible tokens arrived |
| `request_id` | `Option<String>` | The provider's [ID of the response](../errors#the-request-id), when it sent one |
| `left_out` | `LeftOut` | The optional fields the server refused and the request [went without](../client/configuration#what-an-answer-went-without) |

Act on `finish`:

```rust
use svir::prelude::*;

fn describe(done: &Completion) -> &'static str {
    match done.finish {
        FinishReason::Stop => "the answer is complete",
        // Run the tools in `done.calls` and ask again; see Tools.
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

A `ContentFilter` finish can come after the whole answer. Azure OpenAI's
asynchronous content filter streams the answer before vetting it and reports a
block afterwards, even after the model's own `stop`; svir makes that the
finish. Text before a block may hold what was blocked in Azure's default mode
too. So code that shows the deltas as they arrive takes the text down on this
finish, rather than leaving it up with a note.

A `Length` finish can cut tool calls short: their arguments, their name, even
their ID. `calls` is then empty, and each call the answer began is in
`cut_calls`: a `ToolCallDelta` with its index, its ID and name only if they
arrived, and its arguments as received. Show or record them; do not run them.
`request.assistant(done)` leaves them out, so the next request can ask the
model to go on.

A `Refusal` finish means the model would not answer, and the text is its
refusal. Chat Completions sends a refusal in a field of its own, in place of
the answer; svir streams it as `Event::Text` like any answer, so a chat shows
it with no code of its own. OpenAI's models refuse above all when asked for an
answer in a format they will not give; see
[Structured output](./structured-output#refusals). A refusal the content
filter stopped is `ContentFilter`. The Responses API sends a refusal as a part
of its own, which is this finish too, with the refusal as the text. The
Messages API ends a declined answer with a stop reason of its own, `refusal`,
which is this finish too, with the text that streamed before it kept. It can
stop an answer that has calls in it: they are in `cut_calls`, not to run.

A `SchemaMismatch` finish means the answer never matched the schema it was
held to, of a [strict tool](./tools#strict-tools) or of the response format,
and the server gave up. The newest Claude models end an answer this way. The
text may be JSON cut short, and the calls, whole ones included, are in
`cut_calls`. The answer is billed, and `usage` says for how much. Leave it out
of the conversation; the same request can succeed when sent again, and svir
does not send it again for you.

An answer asked for as JSON is read into a type with `done.parse::<T>()`,
which parses only an answer that finished with `Stop`; see
[Structured output](./structured-output#reading-the-answer).

The text is what the server sent. A server that separates reasoning often
starts the answer with blank lines: trim for display, store as is.

## Reasoning

Servers carry reasoning in several ways, and svir reads all of them into
`Reasoning { source, text, signature, id }`:

| `ReasoningSource` | Where it was |
|---|---|
| `ReasoningContent` | The `reasoning_content` field, or the same text in both `reasoning_content` and `reasoning`, as mlx-vlm sends it |
| `Reasoning` | The `reasoning` field |
| `Think` | `<think>...</think>` inside the answer text |
| `Thinking` | A thinking block of the Messages API, with its `signature` |
| `RedactedThinking` | A redacted thinking block of the Messages API: no text, and its encrypted data in `signature` |
| `Encrypted` | A reasoning item of the Responses API: its text where the server returns one, its encrypted content in `signature`, and its ID in `id` |

`signature` and `id` are what the server needs back with the reasoning,
unchanged. They are opaque: keep them, never show them. A thinking block's
text may be empty, when the server hides it; a redacted block shows nothing
and emits no event. A reasoning item of the hosted Responses API has no text
either, since svir asks for no summary.

Inline `<think>` tags are split out of the text by default, so reasoning is not
shown as the answer even when the server has no reasoning parser. A tag cut in
half by a chunk boundary is held back until the next chunk decides it.
`.think(Think::Keep)` on the client builder leaves the tags in the text.

A `</think>` with no `<think>` before it stays in the text. A chat template
can open the tag in the prompt, and a server without a reasoning parser then
sends the reasoning as the answer, ending in a lone `</think>`; by the time it
arrives, the reasoning has streamed as text. Turn the server's parser on:
vLLM's `--reasoning-parser`, or llama.cpp's default `--reasoning-format`.

From Chat Completions, `Completion::reasoning` has one entry per source, in
order of first appearance, with the pieces joined; from the Responses API, one
entry per reasoning item; from the Messages API, one entry per block. Reasoning
goes to the user as reasoning, never as the answer. How it goes back to the
server is on [Conversations](./conversations).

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

- Usage is asked for by default. A server that does not report it leaves
  `usage` as `None`; the answer is still complete. Never `unwrap` it. When the
  server refused to be asked, `done.left_out.usage` is `true`.
- `usage.total` and `usage.reasoning` are present only when the server sent
  them. svir reports what the server said; estimates are yours.
- `usage.cache_read` and `usage.cache_write` are the tokens the server read
  from its prompt cache and wrote to it. Both are within `usage.input`, which
  is the whole prompt on every API: do not add them to it. `Some(0)` is a zero
  the server reported, and `None` a count it did not send. The Messages API
  caches only what a request asks it to; see
  [Prompt caching](../client/anthropic#prompt-caching).
- `tokens_per_second()` runs from the first visible token to the last, so the
  wait before the first token does not drag it down. It is `None` for a single
  token or a window under 50 ms: there is no honest rate then.
- `timing.first_token` is measured from the start of the response, not from
  the call. Time the call yourself for time to first token as a user feels it.

## Cancelling and deadlines

Dropping the stream cancels the request and closes the connection. There is
nothing to call. A cancellation token, a client that disconnected, a
`select!` that moved on: all of them cancel by dropping.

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

Conversely, a stream dropped early generated tokens nobody read.

For deadlines on every call of a client (time to first token, silence, the
whole answer), use the [`Timeout` layer](../client/layers). The client has one
deadline built in: a server that sends nothing for 5 minutes fails the call.

## When the stream fails

An error is the last item of the stream. What arrived before it is a partial
answer: fine to have shown, wrong to treat as complete, and its tool calls must
not be run. A stream cut short never produces a completion at all.

| Kind | What happened |
|---|---|
| `TruncatedStream` | The connection closed before the answer finished |
| `Timeout` | The server went silent, or a deadline passed |
| `Server` | The server reported a failure inside the stream |
| `ContextOverflow` | The server said, inside the stream, that the request does not fit |
| `Protocol`, `Unsupported` | The stream is malformed, or uses something svir does not read |
| `ResponseLimit` | A [limit](../advanced/strictness#limits) was reached |

svir retries none of this, and the `Retry` layer leaves a started answer
alone: the user has already seen part of it. Sending the request again is the
application's call. See [Errors](../errors).
