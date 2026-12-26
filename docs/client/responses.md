---
sidebar_position: 3
title: OpenAI Responses
description: Client::openai_responses(url), and what differs from Chat Completions - nothing stored on the server, encrypted reasoning sent back, function tools only.
---

# OpenAI Responses

`Client::openai_responses(url)` talks to the OpenAI Responses API, behind the
same `Request`, `Event`, and `Completion` as Chat Completions. A program
written for one runs against the other with another constructor.

```rust
use svir::prelude::*;

async fn ask(model: &str) -> Result<(), Error> {
    let client = Client::openai_responses("https://api.openai.com")
        .api_key_env("OPENAI_API_KEY")
        .build()?;
    let request = Request::new(model)
        .reasoning(Effort::High)
        .user("Why do rivers meander?");

    let mut stream = client.stream(&request).await?;
    while let Some(event) = stream.next().await {
        match event? {
            Event::Text(piece) => print!("{piece}"),
            Event::Completed(done) => println!("\n{:?}", done.usage),
            _ => {}
        }
    }

    Ok(())
}
```

The hosted API is HTTPS: the built-in transport needs a TLS feature,
`tls-ring` or `tls-aws-lc`; see [Features and TLS](./features).

## The client

| | |
|---|---|
| Server | The URL given, with or without `/v1`: `https://api.openai.com` for the hosted API, or a local server that serves `/v1/responses` |
| Key | `api_key`, `api_key_env`, or `api_key_file`, sent as `Authorization: Bearer` |
| Storage | None: every request carries `store: false`, and a caller cannot change it |
| Compatibility handling | None: each request is sent once, with only what the request set |
| Model listing | `GET /v1/models`, as for Chat Completions |

Everything else on [Configuration](./configuration), timeouts, layers, limits,
and strictness, holds as it is.

```rust
use svir::prelude::*;

fn local() -> Result<Client, Error> {
    // LM Studio serves the Responses API next to Chat Completions.
    Client::openai_responses("http://127.0.0.1:1234").build()
}
```

## What a request says

| | Responses API |
|---|---|
| `system(..)` | The `instructions` field |
| `Message::system(..)` | A message item with the role `system`, in its place |
| `max_tokens(n)` | `max_output_tokens`. OpenAI rejects fewer than 16 with `400` |
| Parts | One `input` item per user message, its parts in the order given: text and text files as `input_text`, an image as `input_image` with a data URL |
| Tool results | A `function_call_output` item each, with `error: ` before a failed one, as the API has no field for it |
| Tools | Function tools only. The built-in tools, such as web search or a code interpreter, run on the server and are not sent. `strict` always goes with a tool, `false` unless it is a [strict tool](../basics/tools#strict-tools): left out, the API makes the schema strict where it can |
| `reasoning(effort)` | `reasoning.effort`: `Off` as `none`, every other level by its name. No summary is asked for. See [reasoning effort](../basics/requests#reasoning-effort) |
| `tool_choice(..)` | `none`, `required`, or one tool by name. See [Tools](../basics/tools#requiring-or-forbidding-a-call) |
| `response_format(..)` | `text.format`: a schema, or `json_object` for JSON. See [Structured output](../basics/structured-output) |
| `temperature(..)` | Sent as set |
| `include_usage(..)` | Nothing: the API always reports usage |
| `cache(..)`, `cache_system(..)`, `Message::cache(..)` | Nothing: the API caches on its own |

The conversation goes back whole with each request, as for the other APIs.
What needs state on the server stays out: `previous_response_id`,
conversations, background responses, compaction, and stored prompts.

## Reasoning

A reasoning item is kept in the completion as a `Reasoning` with the source
`ReasoningSource::Encrypted`, its encrypted content as the `signature`, and the
item's ID as `Reasoning::id`. svir asks for no summary, since the latest models
refuse one to an organization that has not been verified, so the hosted API
streams nothing for it and its `text` is empty. A server that returns the
reasoning in the clear, as LM Studio does, streams it as `Event::Reasoning`,
and `text` holds it.

Each item goes back to the server as it came, in its place among the text and
the calls: `Completion::parts` keeps the order, and `request.assistant(done)`
uses it. That is all a tool loop with reasoning needs:

```rust
use svir::prelude::*;

async fn answer(client: &Client, tools: &Tools, mut request: Request) -> Result<Completion, Error> {
    for _ in 0..8 {
        let done = client.complete(&request).await?;
        if done.calls.is_empty() {
            return Ok(done);
        }

        let results = tools.call_all(&done.calls).await;
        // The text, the reasoning items with their IDs, and the calls, as they came.
        request = request.assistant(done).tool_results(results);
    }

    Err(Error::new(ErrorKind::Unsupported).with_detail("the model kept calling tools"))
}
```

- Reasoning items always go back, whatever `send_reasoning` says. With nothing
  stored on the server, they are how reasoning reaches the next turn, and the
  API asks for a call's reasoning with its result.
- Reasoning from Chat Completions or the Messages API is never sent to the
  Responses API, and Responses reasoning never goes to them.

## The answer

| The stream ends with | `FinishReason` |
|---|---|
| `response.completed` | `Stop`, or `ToolCalls` for an answer of calls |
| `response.completed` with a refusal | `Refusal`, with the refusal as the text |
| `response.incomplete` for `max_output_tokens` | `Length` |
| `response.incomplete` for `content_filter` | `ContentFilter` |
| `response.incomplete` for a reason svir does not know | `Unsupported` |

`Usage::input` counts the whole prompt, the cached tokens included, and
`cache_read` and `cache_write` say how many those were; `reasoning` is the API's reasoning tokens. The rest of
[Reading an answer](../basics/answers) holds as it is.

## Errors

| The API says | `ErrorKind` |
|---|---|
| `response.failed`, or an `error` event, after the stream began | `Server`, or `ContextOverflow` when it says so |

The others map as for any server; see [Errors](../errors). The API adds event
types often, so an event type svir does not know is skipped in both modes; see
[Strictness](../advanced/strictness#the-responses-api).

## Compatible servers

A server with a Responses endpoint takes the same client. What LM Studio does
there with Qwen3.8, as observed:

- It streams the reasoning in the clear, with no encrypted content, and takes
  it back, so a tool loop completes.
- A call's arguments arrive whole when the call is done, not in pieces.
- An answer cut off at `max_output_tokens` ends as completed, so svir reports
  `Stop`, as the server says.
- It drops the response format and answers a schema request in prose, where
  Chat Completions on the same server holds to the schema.

The facts behind this page, from the API's reference and from live runs, are
in the svir repository's
[wire protocol notes](https://github.com/RomanEmreis/svir/blob/main/docs/wire-protocol-responses.md).
