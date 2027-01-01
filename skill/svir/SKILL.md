---
name: svir
description: Call LLMs from Rust with the svir crate. Covers whole and streamed answers, tool calling and its loop, structured output, image and file attachments, reasoning, prompt caching, typed errors, retries and timeouts, relaying a stream through a proxy, and tests against a scripted model server, over OpenAI-compatible Chat Completions (LM Studio, llama.cpp, vLLM, mlx-lm, hosted endpoints), the OpenAI Responses API, and the Anthropic Messages API. Use whenever Rust code depends on `svir`, whenever the task is to call a model from Rust through one of these APIs, and when upgrading, reviewing, or debugging such code.
license: MIT OR Apache-2.0
metadata:
  svir-version: "0.2.7"
  msrv: "1.85"
  edition: "2024"
  wire-api: "OpenAI-compatible Chat Completions, OpenAI Responses, and Anthropic Messages, streaming"
  docs: "https://romanemreis.github.io/svir-docs/"
  api-reference: "https://docs.rs/svir"
  repository: "https://github.com/RomanEmreis/svir"
---

# svir -- talking to LLMs from Rust

`svir` is the wire protocol between an application and a model server: types,
an encoder, a decoder, a transport, and the compatibility handling real
servers need. Layers (middleware) and tool sets sit on top, opt-in. It is
**not** an agent framework: the agent loop, the session history, storage, and
MCP belong to the caller's code.

**This skill describes svir 0.2.7.** Its shape is unlike the LLM SDKs most code
was written against: the conversation is the request, the system prompt is a
field, the answer is one stream whose last item is the whole answer, and an
error is a kind to match on. The [Non-negotiables](#non-negotiables) are the
places where habit compiles and then goes wrong. Read them before writing code.

## Step 1 -- establish the version and the features

```bash
cargo add svir --features tls-ring
cargo add tokio --features macros,rt-multi-thread
```

In an existing project, read `Cargo.toml` and `Cargo.lock` first:

| What you find | What it means |
|---|---|
| `svir = "0.2"`, no `features` | The client over plain HTTP, enough for a server on loopback. A hosted API needs `tls-ring` or `tls-aws-lc` |
| `schemars` | `Tools::add`, `Tool::of`, and `Schema::of`, which derive a schema from a type. The caller's crate needs `schemars = "1"` too |
| `tracing` | The `Trace` layer |
| `testing`, under `[dev-dependencies]` | `svir::testing`, a scripted model server |
| `default-features = false` | Types and the codecs only: no `Client`, no layers, no files read from disk. See `references/codec.md` |
| A lock file on an older svir | Read the sections of `references/migration.md` above that version: what they describe is not there yet. A name from this skill that does not compile is newer than the lock file. Within 0.2, `cargo update -p svir` changes no more than those sections list; 0.1 also named its TLS feature `tls` |

Typed tool arguments and `Completion::parse` also need `serde` with `derive`,
and a schema written by hand needs `serde_json`.

## Step 2 -- route to the reference you need

Each file is self-contained; load only what the task calls for.

| The task | Read |
|---|---|
| Building a request: messages, images and text files, reasoning effort, sampling, an answer as JSON to a schema, a conversation, storing one | `references/requests.md` |
| Reading an answer: events, the completion, finish reasons, reasoning, usage, cancelling, strict and lenient decoding, limits | `references/streaming.md` |
| Tools: the `Tools` registry, typed arguments, strict tools, requiring or forbidding a call, a `Toolbox` of one's own | `references/tools.md` |
| The client: base URL, keys, headers, timeouts, retries and other layers, TLS, a custom HTTP backend, listing models, tests | `references/client.md` |
| The OpenAI Responses API, `Client::openai_responses(url)` | `references/responses.md` |
| The Anthropic Messages API, `Client::anthropic()`, prompt caching | `references/anthropic.md` |
| A proxy that relays the stream; `Encoder` and `Decoder` alone | `references/codec.md` |
| Acting on an error: kinds, retrying, the request ID, the server's message | `references/errors.md` |
| A message or a symptom to explain, at runtime or from the compiler | `references/troubleshooting.md` |
| An upgrade, or code written for an older svir | `references/migration.md`. If the file is not there, open [its source](https://raw.githubusercontent.com/RomanEmreis/svir-docs/main/docs/reference/migration.md) |

## A call that works

```rust
use svir::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let client = Client::openai("http://127.0.0.1:1234").build()?;
    let request = Request::new("qwen3-27b")
        .system("Be precise.")
        .user("Why do rivers meander?");

    // The whole answer.
    let answer = client.complete(&request).await?;
    println!("{}", answer.text.trim());

    // The same answer as it arrives.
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

* The URL is the server's base, with or without `/v1`. `build()` checks it and
  the key.
* The model is an ID the server lists (`client.list_models()`), not a family
  name.
* `next()` is a method of `EventStream`: no `StreamExt` is needed.
* The same code talks to the other two APIs with another constructor:
  `Client::openai_responses(url)`, or `Client::anthropic()`.
* Build one `Client` and clone it: clones share the connection pool and what
  was learned about the server.

## A tool loop that works

```rust
use serde::Deserialize;
use serde_json::json;
use svir::prelude::*;

#[derive(Deserialize)]
struct City {
    city: String,
}

async fn weather(args: City) -> Result<String, String> {
    match args.city.to_lowercase().as_str() {
        "oslo" => Ok("4 C, light snow".to_owned()),
        // The model reads the error, and can correct itself.
        _ => Err(format!("no weather station in {}", args.city)),
    }
}

async fn answer(client: &Client, question: &str) -> Result<Completion, Error> {
    let describe = Tool::new("weather", "The weather in a city right now.").schema(json!({
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"]
    }));
    let tools = Tools::new().add_tool(describe, weather);

    let mut request = Request::new("qwen3-27b").tools(&tools).user(question);

    // The loop is the caller's, and so is its bound: a model can call tools forever.
    for _ in 0..8 {
        let done = client.complete(&request).await?;
        if done.calls.is_empty() {
            return Ok(done);
        }

        // The model's turn goes back first, with its calls and their IDs, then the results.
        let results = tools.call_all(&done.calls).await;
        request = request.assistant(done).tool_results(results);
    }

    Err(Error::new(ErrorKind::Unsupported).with_detail("the model kept calling tools"))
}
```

The loop is the same on all three wire APIs; the Messages API also needs
`max_tokens` on the request.

## Non-negotiables

1. **The system prompt is `Request::system(..)`, not a message.**
   `Message::system(..)` is for an instruction given midway: as the first
   message, the Messages API rejects it with a 400.

2. **The builder consumes the request.** `.user(..)`, `.assistant(..)`, and
   `.tool_results(..)` return it, so a turn is `request = request.user(line);`.

3. **`Event::Completed` is the last item and carries the whole answer.** Deltas
   are for display: do not assemble the answer or a tool call from them. A
   stream that was cut short ends with an error and never completes.

4. **Run only what is in `Completion::calls`.** An answer that stopped short
   has none: the calls it began are in `cut_calls`, never to run. So a loop
   that ends because `calls` is empty still looks at `finish`, which can be
   `Length`, `Refusal`, `ContentFilter`, or `SchemaMismatch`.

5. **Put the `Completion` itself back**, with `request.assistant(done)`. A turn
   rebuilt from `done.text` loses the tool calls, and the reasoning items or
   signed thinking blocks the Responses and Messages APIs expect back: the
   next request is rejected.

6. **A required tool call stays required.** `tool_choice` stays on the request,
   so set it back to `ToolChoice::Auto` with the results, or the model never
   answers. Nor is the choice checked: a local server may ignore it.

7. **Read a structured answer with `done.parse::<T>()`**, not
   `serde_json::from_str(&done.text)`. It refuses an answer that did not finish
   with `Stop`, which can still be valid JSON. Nothing validates the answer
   against the schema: the type is the check.

8. **Match on `error.kind()`, and ask `error.is_retryable()`.** Not the text,
   and not the kind for retrying: the server may have said otherwise.
   `error.server_message()` is for the person who asked, not for logs, and is
   left out of `Display` and `Debug` on purpose.

9. **Nothing is retried unless asked**, with the `Retry` layer, and nothing once
   the answer has started. Do not wrap `stream` in a loop that reads a
   half-delivered answer again. Dropping the stream cancels the request.

10. **Keys and URLs are explicit.** svir reads no environment variable or
    `.env` file unless told to: `.api_key(..)`, `.api_key_env("NAME")`,
    `.api_key_file(path)`. A key never goes in the URL or in
    `.header("authorization", ..)`. Plain HTTP works for loopback only, unless
    `.allow_http()`; `https://` needs a TLS feature.

11. **Messages in JSON from elsewhere are not the application's own.** A
    `Message` read from what a browser sent can claim the `system` role, and its
    attachment can name any file the process can read, which then goes to the
    model. Build the message from the text and the bytes, and turn paths off
    with `.attachment_paths(false)`. See `references/requests.md`.

12. **Decoding is strict.** A field svir does not know is an error, not a
    guess. `.lenient()` is for a server with extensions, not a fix for an error
    nobody read.

13. **The text is what the server sent**, often with blank lines in front: trim
    for display, store as is. Reasoning is apart, in `Event::Reasoning` and
    `Completion::reasoning`: never show it as the answer. A lone `</think>` in
    the text means the server's reasoning parser is off.

14. **A Messages request needs `max_tokens`**, or it is `Unsupported` before
    anything is sent, as `Effort::Minimal` and `ResponseFormat::Json` are there.
    Hosted Claude models reject `temperature`, and the newest ones a required
    tool call: use `Tool::strict(true)`, and ask for the call in the prompt.

15. **Do not write the JSON body, SSE parsing, or the `Authorization` header by
    hand.** If svir cannot express something, such as stop sequences, say so.

## Before handing code back

- [ ] `cargo check` is clean. `match` on a svir enum has a wildcard arm, and
      svir's types are built with their constructors: both are
      `#[non_exhaustive]`
- [ ] The code ran against a server, or against `svir::testing`. A model ID the
      server does not have, and a tool round trip without the assistant turn or
      a result, compile cleanly
- [ ] Tests need no live model: `MockServer` or `Scripted`, in
      `references/client.md`
- [ ] The tool loop has a bound, and the code after it looks at `finish`
- [ ] `usage` is an `Option`: a server may not report it
- [ ] No key is in the code, and no `server_message()` in a log

`use svir::prelude::*;` is the intended import. Outside it: layers in
`svir::layer`, `svir::Cache`, `svir::Limits`, `svir::Think`, the codecs in
`svir::openai::chat`, `svir::openai::responses`, and
`svir::anthropic::messages`, the HTTP seam in `svir::http`.
