# The Anthropic Messages API

`Client::anthropic()` talks to the Anthropic Messages API, behind the same
`Request`, `Event`, and `Completion` as Chat Completions, with a `max_tokens` on
every request. Everything in the other references holds, with the differences
below.

## Contents

- [A call](#a-call)
- [The client](#the-client)
- [What a request says](#what-a-request-says)
- [Thinking, and sending it back](#thinking-and-sending-it-back)
- [Prompt caching](#prompt-caching)
- [The answer](#the-answer)
- [Errors](#errors)
- [Compatible servers](#compatible-servers)

## A call

```rust
use svir::prelude::*;

async fn ask() -> Result<(), Error> {
    let client = Client::anthropic().api_key_env("ANTHROPIC_API_KEY").build()?;
    let request = Request::new("claude-opus-5-5")
        .max_tokens(16_000)
        .reasoning(Effort::High)
        .user("Why do rivers meander?");

    let done = client.complete(&request).await?;
    println!("{}", done.text);

    Ok(())
}
```

The hosted API is HTTPS: the crate needs a TLS feature.

## The client

| | |
|---|---|
| Server | `https://api.anthropic.com`; `.base_url(url)` for another server with a Messages endpoint |
| API version | `anthropic-version: 2026-10-21`, written by svir; `.header(..)` cannot set it |
| Key | `api_key`, `api_key_env`, `api_key_file`, sent as `Authorization: Bearer`. A gateway that reads `x-api-key`: `.header("x-api-key", key)` |
| Compatibility handling | None: each request is sent once |
| Model listing | Every page of `GET /v1/models`; `name` is the model's `display_name` |

## What a request says

| | Messages API |
|---|---|
| `max_tokens` | **Required.** A request without it is `Unsupported` before anything is sent |
| `system(..)` | The top-level `system` field |
| `Message::system(..)` | A `system` message in its place: after a user message or tool results, and last or before the model's answer; anywhere else, first included, is a 400. Taken by Opus 4.8, Sonnet 5.5, Haiku 5.5, and later, and Fable |
| Parts | Each a block of its own, in the order given: text, an image as base64, a text file as text wrapped with its name |
| Tools | Name, description, and schema, with `strict: true` for a strict tool; see `tools.md` |
| Tool results | A user message of `tool_result` blocks, with `is_error` for a failed one; no `error: ` prefix |
| `reasoning(effort)` | `Low` to `Max`: adaptive thinking, shown as a summary, at that `output_config.effort`. `Off`: thinking turned off. `Minimal`: `Unsupported` |
| `tool_choice(..)` | `{type: "none"}`, `{type: "any"}` for `Required`, `{type: "tool", name}`. The newest models reject `any` and a named tool with 400: use a strict tool, and ask for the call in the prompt |
| `response_format(..)` | A schema only, in `output_config.format`; `ResponseFormat::Json` is `Unsupported` |
| `temperature(..)` | Sent as set; hosted models reject it with 400 on API version `2026-10-21` |
| `cache(..)`, `cache_system(..)`, `Message::cache(..)` | `cache_control`; see [Prompt caching](#prompt-caching) |
| `send_reasoning(..)`, `include_usage(..)` | Not read: thinking always goes back, usage is always reported |

Messages of one role in a row are joined into one, as a tool message and the
user message after it are.

## Thinking, and sending it back

A thinking block streams as `Event::Reasoning` with
`ReasoningSource::Thinking`, and is kept in `Completion::reasoning` with its
`signature`. A redacted block is kept with no text and its data as the
signature, and emits no event. With an `Effort` level set, svir asks for a
summary, so there is text to show.

The answer goes back block for block with `request.assistant(done)`, whatever
`send_reasoning` says. **Never rebuild a model turn by hand**: the newest models
reject a conversation whose thinking blocks were reordered, edited, or dropped,
or whose earlier messages changed ("Invalid signature in thinking block"). Keep
the history append-only. One API's reasoning is never sent to another.

## Prompt caching

The Messages API caches only what a request asks it to, and otherwise bills a
long prompt in full on every turn. `Cache` is not in the prelude.

| Mark | What is cached | When |
|---|---|---|
| `Request::cache(..)` | The whole request | A conversation: its next request begins with all of this one |
| `Request::cache_system(..)` | The tools and the system prompt | Conversations that share them |
| `Message::cache(..)` | Everything up to the end of that message | A long document that later requests ask about again |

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

* `Cache::Short` is 5 minutes from the last use, `Cache::Long` an hour. Writing
  costs more than plain input, and more for the hour; reading costs far less.
* A cached prompt is read only while its beginning stays the same: the tools,
  then the system prompt, then the messages. Keep a timestamp or anything else
  that changes out of the system prompt, and instruct midway with
  `Message::system`.
* A request that ends in something new each time, such as another question about
  the same document, needs the mark on the document's message, not on the
  request.
* A prompt under the model's minimum, 512 to 4096 tokens, is not cached, with no
  error: `usage.cache_write` and `usage.cache_read` are both 0.
* The API looks back 20 blocks from a mark for what an earlier request wrote. A
  turn that adds more needs a mark on a message in between.
* At most four marks in a request, and those of an hour before those of 5
  minutes: anything else is a 400. svir does not check.

## The answer

| Stop reason | `FinishReason` |
|---|---|
| `end_turn`, `stop_sequence` | `Stop` |
| `tool_use` | `ToolCalls` |
| `max_tokens`, `model_context_window_exceeded` | `Length` |
| `refusal` | `Refusal`, with the text that streamed before it kept, and any calls in `cut_calls` |
| `schema_enforcement_failed` | `SchemaMismatch`, with the text kept, and any calls in `cut_calls`: discard the answer, and send the request again |
| `pause_turn`, or an unknown one | `Unsupported` |

A second stop reason that differs from the first is `Protocol`, and a block after
the stop reason `Unsupported`. Unknown event types and added fields are skipped
in both modes; an unknown block or delta type is `Unsupported` in strict mode.

## Errors

| The API says | `ErrorKind` |
|---|---|
| `529`, `overloaded_error` | `Transport`, retryable |
| `400`, "prompt is too long" | `ContextOverflow` |
| `400` for a field the model does not take | `Unsupported`, the API's words in `server_message()` |
| An `error` event after the stream began | `Server`, or `ContextOverflow` when it says so |

## Compatible servers

LM Studio serves `/v1/messages`. With a model whose format it parses
(Qwen3.8), it streams thinking, text, and tool calls as blocks, and takes a
thinking block back without a signature. It ignores a named tool choice and
a response format there. It caches on its own, takes a cache mark without an
error, and joins a system message inside the conversation with the system
prompt. With a model whose format it does not parse, the reasoning, the
model's markers, and its tool calls arrive as plain text.
