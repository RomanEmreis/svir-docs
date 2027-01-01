---
sidebar_position: 1
title: Configuration
description: The client builder, base URLs, API keys, extra headers, timeouts, listing models, and compatibility handling.
---

# Configuration

`Client::openai(url)`, `Client::openai_responses(url)`, and
`Client::anthropic()` return a `ClientBuilder`. Every method takes `self` and
returns it, and `build()` returns `Result<Client, Error>`: the URL, the key
source, and the headers are checked there, not on the first request. The
builder is the same for every wire API; what differs is on
[OpenAI Responses](./responses) and [Anthropic Messages](./anthropic).

## The builder

```rust
use std::time::Duration;

use svir::layer::{Retry, Timeout};
use svir::prelude::*;

fn client() -> Result<Client, Error> {
    Client::openai("https://models.example.com/v1")
        .api_key_env("MODELS_API_KEY")
        .connect_timeout(Duration::from_secs(5))
        .layer(Retry::connect(3))
        .layer(Timeout::first_token(Duration::from_secs(120)))
        .build()
}
```

| Method | Effect | Default |
|---|---|---|
| `base_url(url)` | Where the server is: another server than the one the constructor named | The constructor's |
| `api_key(key)` / `api_key_env(name)` / `api_key_file(path)` | Bearer authentication | None |
| `header(name, value)` | A header sent with every request, for a gateway or a hosted endpoint | None |
| `allow_http()` | Plain HTTP to a host that is not loopback | Refused |
| `connect_timeout(d)` | How long connecting may take | 10 s |
| `idle_timeout(d)` / `no_idle_timeout()` | How long the server may send nothing | 5 min |
| `include_usage(bool)` | Ask for token counts when a request does not say | On |
| `lean_retry(bool)` | Send a rejected request again without its optional fields; see [compatibility handling](#compatibility-handling) | On |
| `lenient()` / `mode(Mode)` | How strictly responses are read | Strict |
| `limits(Limits)` | Bounds on one response | 64 MiB, 256 KiB per event, 64 tool calls |
| `think(Think)` | What to do with inline `<think>` tags | Split into reasoning |
| `context_tokens(n)` | Refuse a request that cannot fit, before sending it; see [context admission](../basics/attachments#context-admission) | Off |
| `image_tokens(n)` | The most one image counts for in context admission | 16384 |
| `attachment_paths(bool)` | Read attachments given as file paths. Turn it off when messages come from elsewhere; see [Conversations](../basics/conversations#messages-from-elsewhere) | On |
| `http(backend)` | Another HTTP backend | hyper |
| `layer(l)` / `wrap(closure)` | Middleware around every call | None |

**Build one `Client` per server and clone it.** Clones are cheap and share the
connection pool and what was learned about the server. A client's `Debug` shows
the URL and never the key or a header's value.

Strictness and limits have a page of their own:
[Strict decoding and limits](../advanced/strictness).

## The base URL

Pass the server's base, with or without `/v1` and a trailing slash; svir
appends `/v1/chat/completions` for Chat Completions, `/v1/responses` for the
Responses API, `/v1/messages` for the Messages API, and `/v1/models`. A path in
front is kept: `http://host/openai/v1` calls
`http://host/openai/v1/chat/completions`. `Client::anthropic()` starts at
`https://api.anthropic.com`, and `base_url` points it at another server with a
Messages endpoint.

`build()` fails with `ErrorKind::Config` for:

| The URL | Why |
|---|---|
| `http://` to a host that is not loopback | Keys and prompts would cross the network in the clear. Use `https://`, or `.allow_http()` for a trusted network |
| `https://` without the `tls-ring` or the `tls-aws-lc` feature | Neither is on, and the built-in transport has no HTTPS without one; see [Features and TLS](./features). A [backend of your own](./custom-backend) brings its TLS and needs neither |
| Credentials, a query, or a fragment in the URL | A key belongs in `api_key`, not in the URL |
| No scheme (`127.0.0.1:1234`) | Write `http://127.0.0.1:1234` |

Loopback is `localhost`, `127.0.0.1`, and `[::1]`.

## API keys

| Source | Read |
|---|---|
| `.api_key("...")` | The value given |
| `.api_key_env("NAME")` | The variable, when the client is built; unset is a `Config` error |
| `.api_key_file(path)` | The file, when the client is built; surrounding whitespace is dropped |

**svir reads no environment variable and no `.env` file unless told to.** The
key is sent as `Authorization: Bearer ...` and never appears in `Debug`,
`Display`, errors, or events. A local server without authentication needs no
key at all.

## Extra headers

A gateway or a hosted endpoint may ask for a header of its own: attribution,
an organization or a project, or a key under a name other than
`Authorization`. `header(name, value)` adds one to every request the client
sends, the model listing included.

```rust
use svir::prelude::*;

fn client() -> Result<Client, Error> {
    Client::openai("https://gateway.example.com/v1")
        .api_key_env("GATEWAY_KEY")
        .header("x-title", "My App")
        .build()
}
```

- Names are not case-sensitive and are sent lowercase. Setting a name again
  replaces the earlier value.
- **Every value is treated as a credential**: it never appears in `Debug`, in
  errors, or in events, and the built-in backend sends it marked sensitive.
  An error names the header, never its value.
- svir reads no environment variable for a header. For a value that lives
  there, read it with `std::env::var(..)` and pass it.

`build()` fails with `ErrorKind::Config` for:

| The header | Why |
|---|---|
| A name that is not a header name (`"x title"`, `""`) | It cannot be sent |
| A value with a line break, another control character, or text that is not ASCII | A line break would end the header and start another |
| `authorization`, `content-type`, `content-length`, `accept`, `host`, `transfer-encoding`, `connection`, `anthropic-version` | svir writes these itself, or they frame the request. The Bearer key goes through `api_key` |

The headers are the client's, the same on every request. There are no headers
per request: a [layer](./layers) works above HTTP and cannot add one.

## Timeouts

| What | How | Default |
|---|---|---|
| Connecting | `connect_timeout(d)` | 10 s |
| Silence from the server, before the response and during it | `idle_timeout(d)` | 5 min |
| Time to the first piece of the answer | `Timeout::first_token(d)` [layer](./layers) | None |
| The whole answer | `Timeout::total(d)` [layer](./layers) | None |

There is no total timeout by default, on purpose: a long generation is not a
failure. The idle timeout is long because a local model reads the whole prompt
before its first token. Shorten it for a hosted server, not for a local one.

All of them fail with `ErrorKind::Timeout`.

## Listing models

```rust
use svir::prelude::*;

async fn models(client: &Client) -> Result<Vec<String>, Error> {
    let listed = client.list_models().await?;

    Ok(listed.into_iter().map(|model| model.id).collect())
}
```

The listing is what the server reports, unfiltered: embedding and speech models
are in it next to chat models. `Model` has `id`, the ID to put in a request,
and an optional display `name`. From the Messages API, the listing is every
page of it, and `name` is the model's `display_name`.

Layers do not cover the listing, so it has bounds of its own, for all its pages
together: 5 minutes, or `ErrorKind::Timeout`; 100 pages and 8 MiB (`wire_bytes`
when that is less), or `ErrorKind::ResponseLimit`.

:::tip
Some local servers answer with whatever model is loaded when they do not know
the ID in the request. If every model gives the same answer, list the models
and check the ID.
:::

## Compatibility handling

This is Chat Completions only: the Responses and Messages APIs have no
optional fields in this sense, so their clients send each request once.

Some servers reject optional fields, `reasoning_effort` and `stream_options`,
with a `400` or `422`, and some models take one level of effort and refuse
another. The client then sends the request again, giving up one field at a
time: first without the effort, and if that is rejected too, without asking for
usage either. Nothing was generated by a rejected request, so this is not a
retry in the sense of the `Retry` layer, and it is on by default.

The attempt that is answered shows which field was refused, and the client
remembers it: later requests to that model, from this client and its clones,
leave it out from the start.

What to know about it:

- **A refusal is of one level, by one model.** When a model refuses `High`,
  `Medium` is still sent, usage is still asked for, and other models behind the
  same URL are not affected.
- **It lasts as long as the client.** After the server is upgraded, or loads
  another model under the same name, build a new client.
- A request rejected for another reason, such as a message the chat template
  cannot take, is sent up to three times too. If no attempt is answered, the
  first error is reported, and nothing is remembered.
- A context overflow or a prompt the content filter blocked is reported as it
  is, without another attempt: sent again, a blocked prompt would be billed
  again.
- A [tool choice](../basics/tools#requiring-or-forbidding-a-call) and a
  [response format](../basics/structured-output) are not optional: the answer
  has to meet them. Every attempt keeps them, a request that carries them
  and no optional field is not sent twice, and a server that does not take
  them fails the request with `Unsupported` and its own words.

### What an answer went without

`left_out` says which optional fields the request set and the client did not
send:

```rust
use svir::prelude::*;

async fn ask(client: &Client, request: &Request) -> Result<Completion, Error> {
    let done = client.complete(request).await?;
    if done.left_out.reasoning {
        eprintln!("{} refused this effort and answered at its own", request.model);
    }

    Ok(done)
}
```

- `left_out.reasoning` is the effort, and `left_out.usage` the asking for token
  counts: `Completion::usage` is then `None`.
- It is on the completion and in its serde form, and `stream.left_out()` has it
  before the first event, on `EventStream` and on `RawStream`.
- It says what was not sent, not what the model did instead. A model whose
  effort was left out reasons as its own default has it, which can be more than
  you asked for.
- From the Responses and Messages APIs it is always empty.

### Turning it off

Code that records the settings it asked with, or counts its own attempts,
wants the rejection rather than an answer to a request it did not make:

```rust
use svir::prelude::*;

fn client() -> Result<Client, Error> {
    Client::openai("http://127.0.0.1:8000")
        .lean_retry(false)
        .build()
}
```

The rejection is then the call's error, `Unsupported` with the status and the
server's message, and nothing is learned: the next request carries the fields
again.
