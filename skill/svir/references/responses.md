# The OpenAI Responses API

`Client::openai_responses(url)` talks to the OpenAI Responses API, behind the
same `Request`, `Event`, and `Completion` as Chat Completions. Everything in
the other references holds, with the differences below.

## Contents

- [The client](#the-client)
- [What a request says](#what-a-request-says)
- [Reasoning, and sending it back](#reasoning-and-sending-it-back)
- [The answer](#the-answer)
- [Errors](#errors)
- [Compatible servers](#compatible-servers)

## The client

| | |
|---|---|
| Server | The URL given, with or without `/v1`: `https://api.openai.com`, or a local server that serves `/v1/responses`. No default |
| Key | `api_key`, `api_key_env`, `api_key_file`, sent as `Authorization: Bearer` |
| Storage | Every request carries `store: false`; there is no way to change it |
| Compatibility handling | None: each request is sent once, with only what the request set |
| Model listing | `GET /v1/models`, as for Chat Completions |

```rust
use svir::prelude::*;

fn hosted() -> Result<Client, Error> {
    // HTTPS: the crate needs a TLS feature.
    Client::openai_responses("https://api.openai.com")
        .api_key_env("OPENAI_API_KEY")
        .build()
}
```

## What a request says

| | Responses API |
|---|---|
| `system(..)` | `instructions` |
| `Message::system(..)` | A message item with the role `system`, in its place |
| `max_tokens(n)` | `max_output_tokens`; optional. OpenAI rejects fewer than 16 with 400 |
| Parts | One `input` item per user message, its parts in order: text and text files as `input_text`, an image as `input_image` with a data URL |
| Tool results | A `function_call_output` item each; a failed one gets the `error: ` prefix, as in Chat Completions |
| Tools | Function tools only. `strict` is always sent, `false` unless the tool is strict: left out, the API makes the schema strict where it can. The built-in tools (web search, file search, a code interpreter, MCP) are not sent |
| `reasoning(effort)` | `reasoning.effort`: `Off` as `none`, every other level by its name, `Minimal` included. No `reasoning.summary` is asked for |
| `tool_choice(..)` | `"none"`, `"required"`, `{type: "function", name}`; `Auto` sends nothing |
| `response_format(..)` | `text.format`: `{type: "json_schema", name, schema}` (with `strict` only when set), or `{type: "json_object"}` for `Json` |
| `temperature(..)` | Sent as set |
| `send_reasoning(..)`, `include_usage(..)` | Not read: Responses reasoning always goes back, usage is always reported |
| `cache(..)`, `cache_system(..)`, `Message::cache(..)` | Not read: the API caches on its own |

The conversation goes back whole with every request. What needs state on the
server is out of scope: `previous_response_id`, `conversation`, `background`,
compaction, stored prompts.

## Reasoning, and sending it back

A reasoning item is kept in `Completion::reasoning` with
`ReasoningSource::Encrypted`: its encrypted content as `signature`, its ID as
`Reasoning::id`. svir asks for no summary, since the latest models refuse
one to an organization that has not been verified, so the hosted API streams
nothing for it and its `text` is empty. A server that returns the reasoning
in the clear (LM Studio) streams it as `Event::Reasoning`.

The answer goes back item for item with `request.assistant(done)`. With nothing
stored on the server, that is how reasoning reaches the next turn, whatever
`send_reasoning` says. Never rebuild a model turn with
`Message::assistant(text)`: the reasoning items and the call IDs are lost. One
API's reasoning is never sent to another.

## The answer

| The stream ends with | `FinishReason` |
|---|---|
| `response.completed` | `Stop`, or `ToolCalls` for an answer of calls |
| `response.completed` with a refusal | `Refusal`, with the refusal as the text |
| `response.incomplete`, `max_output_tokens` | `Length` |
| `response.incomplete`, `content_filter` | `ContentFilter` |
| `response.incomplete`, another reason | `Unsupported` |
| `response.completed`, and the response says that it is incomplete or failed | What the response says |

An event type svir does not know is skipped in both modes; an unknown output
item or content part type is `Unsupported` in strict mode and skipped in lenient
mode.

## Errors

`response.failed`, or an `error` event after the stream began, is `Server`, or
`ContextOverflow` when it says so. Statuses map as for any server; see
`errors.md`.

## Compatible servers

LM Studio serves `/v1/responses`. With Qwen3.8 it streams the reasoning in
the clear (`reasoning_text`, no encrypted content) and takes it back, so a
tool loop completes. A call's arguments arrive whole when the call is done.
An answer cut off at `max_output_tokens` ends as `completed`, so svir reports
`Stop`. It drops `text.format`: a schema request is answered in prose, where
Chat Completions on the same server holds to the schema.
