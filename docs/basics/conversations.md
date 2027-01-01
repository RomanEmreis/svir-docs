---
sidebar_position: 4
title: Conversations
description: The request is the conversation. Keeping history, an instruction midway, sending reasoning back, storing and restoring, messages from elsewhere.
---

# Conversations

The client keeps nothing between calls. **The request is the conversation**,
and the caller owns it: each turn adds the user's message, sends the request,
and puts the model's answer back into it.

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

## Put the completion itself back

`request.assistant(done)` takes the `Completion` by value and turns it into an
assistant message with its reasoning, text, and tool calls. Clone it first if
you also store it elsewhere. `Message::from(done)` does the same for code that
builds messages by hand.

An answer from the Responses or Messages API goes back item for item, in the
order it came: `done.parts` keeps that order, a reasoning item keeps its ID and
encrypted content, and a thinking block its signature. The API rejects a
conversation whose thinking blocks were reordered, edited, or dropped, so an
assistant turn rebuilt by hand is the one way to break it.

Rebuilding the assistant turn from `done.text` with `Message::assistant(..)`
loses the tool calls and their IDs. That is fine for a stored conversation that
had no tools, and wrong for a live one.

## History is yours

- The history grows with every turn. Trimming or summarizing it is the
  application's policy; a request that no longer fits fails with
  `ErrorKind::ContextOverflow`.
- When a call fails, the user message already added is still in the request.
  Decide whether to keep it for the retry or rebuild the request.
- Build one `Client` per server and clone it freely. Many conversations can
  share it: it holds connections, not chats.

## An instruction midway

The system prompt stands at the start of the request. To instruct the model
later in the conversation, add a system message where the instruction begins to
apply:

```rust
use svir::prelude::*;

fn in_french(request: Request, question: &str) -> Request {
    request
        .user(question)
        .message(Message::system("From now on, answer in French."))
}
```

- **It leaves what came before as it was.** A change to `Request::system`
  changes the start of the request, and the server's prompt cache no longer
  matches it.
- **The model takes it as the application's word.** Text from elsewhere, such as
  a web page or a tool's output, does not belong in it.
- **It carries text alone.** Another part in it is `ErrorKind::Unsupported`
  before anything is sent.
- **Where it may stand is the server's to say**, and one that does not take it
  there answers with a `400`. OpenAI takes it anywhere, and the
  [Messages API](../client/anthropic#what-a-request-says) in some places and on
  its newer models. On a local server the model's chat template decides, and
  some take a system message only first. LM Studio joins all of them into one
  with the system prompt.

## Sending reasoning back

Each wire API takes back only its own reasoning:

- **Chat Completions**: reasoning in earlier answers is kept in the history but
  not sent back unless the request says `.send_reasoning(true)`. When it is
  sent, it goes under the field it arrived in (`reasoning_content` or
  `reasoning`), since a server expects its own field back unchanged. The same
  text in both fields is one piece and goes back as `reasoning_content`.
- **Responses API**: reasoning items always go back, with their IDs and
  encrypted content, whatever `send_reasoning` says. Nothing is stored on the
  server, so they are how reasoning reaches the next turn.
- **Messages API**: thinking blocks always go back, with their signatures,
  whatever `send_reasoning` says: the API asks for them, and drops without
  billing what the current model cannot read.
- Reasoning split out of inline `<think>` tags is never sent back, nor is one
  API's reasoning sent to another: a conversation can move from one to
  another, without the reasoning.

```rust
use svir::prelude::*;

fn with_reasoning(request: Request) -> Request {
    // For servers that want the model's earlier reasoning in the history.
    request.send_reasoning(true)
}
```

## Storing and restoring

`Request`, `Message`, `Part`, `Completion`, and the rest of the public data
types implement `Serialize` and `Deserialize`. Their serde form is part of the
public API, pinned by the crate's tests, so a stored conversation is a format
you can rely on rather than an accident of the struct layout.

```rust
use svir::prelude::*;

fn roundtrip(request: &Request) -> Result<Request, serde_json::Error> {
    let stored = serde_json::to_string(request)?;

    serde_json::from_str(&stored)
}
```

An attachment given as a path is stored as the path, and one given as bytes is
stored as base64. A stored path has to exist again when the request is sent.

To rebuild a conversation from your own storage instead, use the
constructors: `Message::user(..)`, `Message::assistant(..)`,
`Message::system(..)`, and `Message::tool_result(..)`. Public data types are `#[non_exhaustive]`, so they
cannot be built with struct literals.

## Messages from elsewhere

The serde form is for conversations your application stores itself. **In JSON
from anyone else, such as a browser, a message says more than its text:**

- An attachment can name any file your process can read, and its content goes
  to the model.
- The role can be `system`, which the model takes as the application's word.

Build such a message from the text and the bytes you received, or check it
first:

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

To rule file paths out for a whole client, set
[`.attachment_paths(false)`](../client/configuration#the-builder). A request
with one then fails with `ErrorKind::Attachment` before any file is opened,
and attachments in memory are sent as before. The role is still yours to check.
