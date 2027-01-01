# Requests

How to say what the model should answer: the system prompt, messages and
their parts, attachments, reasoning effort, an answer as JSON, and the
conversation so far.

## Contents

- [The request](#the-request)
- [Messages and parts](#messages-and-parts)
- [Attachments](#attachments)
- [Reasoning effort](#reasoning-effort)
- [Structured output](#structured-output)
- [A conversation](#a-conversation)
- [An instruction midway](#an-instruction-midway)
- [Storing and restoring](#storing-and-restoring)
- [Messages from elsewhere](#messages-from-elsewhere)
- [What a request cannot say](#what-a-request-cannot-say)

## The request

`Request::new(model)` and a chain of methods. Every method takes `self` and
returns it.

| Method | Effect |
|---|---|
| `system(text)` | The system prompt. One per request; a second call replaces it |
| `user(text)` | Adds a user message with this text |
| `message(message)` | Adds a message built with `Message` |
| `assistant(completion)` | Adds the model's answer, with its text, tool calls, and reasoning |
| `tool_result(call_id, content)` | Adds the result of one tool call |
| `tool_results(results)` | Adds results, one message each, from `Vec<ToolResult>` |
| `tool(tool)` / `tools(&toolbox)` | Describes tools the model may call; see `tools.md` |
| `tool_choice(choice)` | Whether the model may or must call a tool; see `tools.md` |
| `response_format(format)` | The answer as JSON, or as JSON that matches a schema; see [Structured output](#structured-output) |
| `reasoning(effort)` | How much the model should reason |
| `cache(lifetime)` / `cache_system(lifetime)` | Asks the Messages API to cache the prompt; see `anthropic.md`. The other APIs cache on their own |
| `max_tokens(n)` | The most tokens to generate. On most servers reasoning counts toward it. **The Messages API requires it** |
| `temperature(t)` | Sampling temperature. Hosted Claude models reject it |
| `include_usage(bool)` | Overrides the client's default (on) of asking for token counts. Chat Completions only |
| `send_reasoning(bool)` | Sends Chat Completions reasoning from earlier answers back (off by default). The Responses and Messages APIs always get their own back |

Nothing is sent unless it is set: what is left out is the server's to choose.

```rust
use svir::prelude::*;

fn request(question: &str) -> Request {
    Request::new("qwen3-27b")
        .system("Answer in one paragraph.")
        .reasoning(Effort::Low)
        .max_tokens(2048)
        .temperature(0.2)
        .user(question)
}
```

The fields are public for reading (`request.model`, `request.messages`), which
is what a layer uses. `Request` is `Clone`.

## Messages and parts

A `Message` is a role and its parts in order.

```rust
use svir::prelude::*;

fn messages() -> Request {
    let question = Message::user("What changed between these two?")
        .with(Image::path("before.png"))
        .with(Image::path("after.png"))
        .with(TextFile::path("diff.patch"));

    Request::new("qwen3-27b").message(question)
}
```

| Constructor | Use |
|---|---|
| `Message::user(text)` | A user turn. Empty text adds no part, so `Message::user("")` followed by images carries only the images |
| `Message::assistant(text)` | A model turn rebuilt from stored text; for a live answer use `request.assistant(done)` |
| `Message::tool_result(result)` | One tool result |
| `Message::system(text)` | An instruction inside the conversation, not the system prompt; see [An instruction midway](#an-instruction-midway) |
| `.with(part)` | Adds a part: a `&str`, a `String`, an `Image`, a `TextFile`, a `ToolCall`, a `ToolResult`, a `Reasoning` |
| `.cache(lifetime)` | Asks the Messages API to cache everything up to the end of this message; see `anthropic.md` |

Which parts a role may carry is checked when the request is sent, and a
violation is `ErrorKind::Unsupported`. Nothing is dropped silently.

| Role | Parts |
|---|---|
| `User` | Text, images, text files |
| `Assistant` | Text, reasoning, tool calls |
| `Tool` | Tool results only |
| `System` | Text only |

## Attachments

```rust
use svir::prelude::*;

fn attachments(photo: Vec<u8>) -> Message {
    Message::user("Describe what you see.")
        // A file: nothing is read until the request is sent.
        .with(Image::path("chart.png"))
        // An extension svir does not know needs its media type.
        .with(Image::path("scan.tif").media_type("image/tiff"))
        // Bytes already in memory always name theirs.
        .with(Image::bytes(photo, "image/jpeg"))
        // A text file, by path or from memory.
        .with(TextFile::path("notes.md"))
        .with(TextFile::text("query.sql", "select 1;"))
}
```

* **Images** travel as base64 data URLs. The media type comes from the
  extension for `png`, `jpg`, `jpeg`, `gif`, and `webp`; anything else needs
  `.media_type(..)`, or sending fails with `ErrorKind::Attachment`.
* **Text files** travel as text inside the message, wrapped with their name.
  They must be UTF-8. `.name(..)` changes the name the model is told.
* **Files are read while the request is sent**, a block at a time, so a large
  image is never in memory whole. A file that is missing, unreadable, or
  changed since the body was measured fails the call with
  `ErrorKind::Attachment`, not the construction of the message.
* Paths are relative to the process's working directory, and name regular
  files: a directory, a pipe, or a device is refused.
* The model has to see images. A text-only model rejects the request or
  ignores the image; svir cannot tell which model can.

A text file is read twice by default: once to measure its length escaped
into JSON, which depends on its contents, and once to send it. An
application that stores files measures once and declares it:

```rust
use svir::prelude::*;

/// When the file arrives: its length once escaped into a JSON string.
fn measure(text: &[u8]) -> u64 {
    svir::body::escaped_len(text)
}

/// When it is sent: the stored length, so the file is read only once.
fn attach(path: &str, escaped: u64) -> TextFile {
    TextFile::path(path).escaped_len(escaped)
}
```

* The lengths of a file's pieces add up to the file's, so an upload can be
  measured chunk by chunk.
* A wrong length, or bytes that are not UTF-8, fail with
  `ErrorKind::Attachment`. Images need no declaration.

## Reasoning effort

`Effort` is `Off`, `Minimal`, `Low`, `Medium`, `High`, `XHigh`, or `Max`.
Unset sends nothing and leaves the choice to the server. A level is sent as
set and never moved to one the model takes.

| `Effort` | Chat Completions | Responses API | Messages API |
|---|---|---|---|
| unset | nothing | nothing | nothing |
| `Off` | `reasoning_effort: "none"` | `reasoning.effort: "none"` | `thinking: {type: "disabled"}`; a model that cannot turn thinking off answers 400 |
| `Minimal` | `"minimal"` | `"minimal"` | `Unsupported` before sending |
| `Low` to `Max` | `"low"` ... `"max"` | the same names; no summary asked for | adaptive thinking with a summarized display, at `output_config.effort` |

A Chat Completions model that refuses the level is asked again without it, and
the refusal is remembered: `done.left_out.reasoning` is then `true`. vLLM hands
the effort to the model's chat template, which may name only some levels:
Qwen3.8's has no `High`. Use one the template names. To get the rejection
instead, see [compatibility handling](client.md#compatibility-handling).

## Structured output

An answer as JSON, or as JSON that matches a schema, read back into a type. It
arrives as text like any other.

<!-- snippet: features="schemars" -->
```rust
use schemars::JsonSchema;
use serde::Deserialize;
use svir::prelude::*;

/// A river, as an atlas lists it.
#[derive(Deserialize, JsonSchema)]
struct River {
    /// The river's name in English.
    name: String,
    /// Its length in kilometres.
    length_km: u32,
    /// The lake or sea it flows into.
    mouth: String,
}

async fn river(client: &Client) -> Result<River, Box<dyn std::error::Error>> {
    let request = Request::new("qwen3-27b")
        .response_format(Schema::of::<River>())
        .user("Describe the river that joins Lake Onega to Lake Ladoga.");

    let answer = client.complete(&request).await?;

    Ok(answer.parse()?)
}
```

| `response_format(..)` | Chat Completions | Responses API | Messages API | The answer |
|---|---|---|---|---|
| `ResponseFormat::Text` | Nothing | Nothing | Nothing | Text of any shape. The default |
| `ResponseFormat::Json` | `{"type": "json_object"}` | `text.format: {"type": "json_object"}` | `Unsupported` | A JSON object of any shape |
| `Schema::new(name, schema)`, `Schema::of::<T>()` | `{"type": "json_schema", ...}` | `text.format: {"type": "json_schema", name, schema}` | `output_config.format`, without the name or `strict` | JSON that matches the schema |

A schema written by hand:

```rust
use serde_json::json;
use svir::prelude::*;

fn weather(city: &str) -> Request {
    let schema = json!({
        "type": "object",
        "properties": {"city": {"type": "string"}, "celsius": {"type": "number"}},
        "required": ["city", "celsius"],
        "additionalProperties": false
    });

    Request::new("qwen3-27b")
        .response_format(Schema::new("weather", schema).strict(true))
        .user(format!("The weather in {city}, please."))
}
```

* **`Schema::of::<T>()`** needs svir's `schemars` feature and `schemars = "1"`
  in the caller's crate. It names the schema after the type and takes the doc
  comments as descriptions. A schema's name is ASCII letters, digits, `_`,
  and `-`, at most 64 characters.
* **`.strict(true)`** is off by default. OpenAI and Azure OpenAI guarantee a
  matching answer only with it, and then want every object to list all of its
  properties under `required` and to set `additionalProperties: false`. A
  derived schema fits when every struct has `#[serde(deny_unknown_fields)]` and
  no `Option` fields. svir never rewrites a schema to fit. Local servers hold
  the answer to the schema, strict or not, except mlx-lm, which reads none.
* **`ResponseFormat::Json`**: OpenAI rejects it unless the messages contain
  the word "JSON"; LM Studio rejects it with a 400 and wants a schema.
* **`done.parse::<T>()`** reads the text, never the reasoning, and only when the
  finish is `Stop`. Its error is a `serde_json::Error`. A rule the type does not
  express is checked after parsing.
* **LM Studio with reasoning on** sends the whole JSON as reasoning, with no
  text. Ask it for `.reasoning(Effort::Off)` with the format.
* **A response format is never dropped.** A server that does not take it fails
  the request with `Unsupported` and its message. Ask for a format it takes; do
  not fall back to text silently.
* Streamed, the JSON is not valid until whole. Parse the completion, not the
  deltas.

## A conversation

The client keeps nothing. The request is the conversation, and the caller
owns it.

```rust
use svir::prelude::*;

async fn converse(client: &Client, lines: Vec<String>) -> Result<(), Error> {
    let mut request = Request::new("qwen3-27b").system("You are a concise assistant.");

    for line in lines {
        request = request.user(line);

        let done = client.complete(&request).await?;
        println!("{}", done.text.trim());

        // The answer goes back as it is: text, tool calls, reasoning.
        request = request.assistant(done);
    }

    Ok(())
}
```

* `request.assistant(done)` takes the `Completion` by value. Clone it first
  if it is also stored elsewhere. `Message::from(done)` makes the same message
  for code that keeps its own list.
* Chat Completions reasoning in earlier answers is not sent back unless
  `.send_reasoning(true)`. Then it goes under the field it arrived in;
  reasoning split out of inline `<think>` tags is never sent.
* When a call fails, the user message already added is still in the request.
  Decide whether to keep it for the retry or rebuild the request.
* The history grows with every turn. Trimming or summarizing it is the
  caller's policy; a request that no longer fits is `ContextOverflow`.

## An instruction midway

To instruct the model later in the conversation, add a system message where
the instruction begins to apply:

```rust
use svir::prelude::*;

fn in_french(request: Request, question: &str) -> Request {
    request
        .user(question)
        .message(Message::system("From now on, answer in French."))
}
```

* It leaves what came before as it was. A change to `Request::system` changes
  the start of the request, and the server's prompt cache no longer matches.
* The model takes it as the application's word: never put text from elsewhere,
  such as a web page or a tool's output, in it.
* It carries text alone; another part is `Unsupported` before anything is sent.
* Where it may stand is the server's to say, and one that does not take it
  there answers 400. OpenAI takes it anywhere; the Messages API in some places,
  see `anthropic.md`. On a local server the chat template decides, and some take
  it only first; LM Studio joins all of them into the system prompt.

## Storing and restoring

`Request`, `Message`, `Part`, `Completion`, and the rest of the public data
types implement `Serialize` and `Deserialize`, and their serde form is a
stable part of the API.

```rust
use svir::prelude::*;

fn roundtrip(request: &Request) -> Result<Request, serde_json::Error> {
    let stored = serde_json::to_string(request)?;

    serde_json::from_str(&stored)
}
```

An attachment given as a path is stored as the path, and one given as bytes
as base64. A stored path has to exist again when the request is sent.

## Messages from elsewhere

The serde form is for conversations the application stores itself. In JSON from
anyone else, such as a browser, an attachment can name any file the process can
read, and its content goes to the model; and the role can be `system`, which
the model takes as the application's word. Build such a message from the text
and the bytes that were received, or check it first:

```rust
use svir::{Message, Part, Role, Source};

/// A message a browser sent: the user's own words, with attachments in memory.
fn from_user(json: &str) -> Option<Message> {
    let message: Message = serde_json::from_str(json).ok()?;
    let in_memory = |part: &Part| match part {
        Part::Text(_) => true,
        Part::Image(image) => matches!(image.source, Source::Bytes(_)),
        Part::File(file) => matches!(file.source, Source::Bytes(_)),
        _ => false,
    };

    (message.role == Role::User && message.parts.iter().all(in_memory)).then_some(message)
}
```

`.attachment_paths(false)` on the client builder refuses every file path, as
`ErrorKind::Attachment`, before any file is opened. The role is still the
caller's to check.

## What a request cannot say

svir has no stop sequences, and asks for one choice. The response is always a
stream; `complete` collects it. Do not reach for a field that is not in the
table above: say that svir does not carry it.
