---
sidebar_position: 1
title: Migration
description: What to change when you upgrade svir, newest release first.
---

# Migration

The other pages describe svir **0.2** as it is. This one lists what changes
when you upgrade, newest release first. A release that asks nothing of you is
not here; every change, additions included, is in the
[changelog](https://github.com/RomanEmreis/svir/blob/main/CHANGELOG.md).

Each release splits its changes in two:

- **Does not compile**: the compiler, or Cargo, finds every place. The fix is
  named.
- **Compiles, answers differently**: nothing flags these, so the entry says what
  to look for.

## 0.2.7

### Compiles, answers differently {/* #027-compiles-answers-differently */}

- **An answer that contradicts itself is not completed.** On the Messages API, a
  second stop reason that differs from the first is `Protocol`, and a block after
  the stop reason `Unsupported`. On the Responses API, a `response.completed`
  whose response says that it is incomplete or failed is read as that, and a call
  marked `incomplete` in a response that completed is `Protocol`. Such an answer
  completed before, with calls that could be cut short: look at scripted streams
  in your tests.
- **A model listing and an answer have more bounds.** A listing takes at most 5
  minutes, 100 pages, and 8 MiB, and an answer from the Messages or Responses API
  has at most 16,384 parts; more is `ResponseLimit`, and the time `Timeout`. A
  Messages listing with a `has_more`, `last_id`, or `display_name` of the wrong
  type is `Protocol`.
- **Logs and errors read differently.** The `Trace` layer records `model` as a
  string, which a subscriber may print in quotes. A transport error no longer
  has the HTTP/2 error code or the names in a refused certificate, and
  `server_message()` has `<withheld>` in place of a
  [key the server repeated](../errors#the-servers-own-message).

## 0.2.6

### Compiles, answers differently {/* #026-compiles-answers-differently */}

- **An older svir cannot read a conversation that has a system message.**
  Conversations stored before read as they did. If several programs share a
  store, upgrade all of them before one writes a
  [`Message::system`](../basics/conversations#an-instruction-midway).

## 0.2.5

### Compiles, answers differently {/* #025-compiles-answers-differently */}

- **One refused effort no longer turns off the rest.** After a model refused a
  level, the client left out the effort and the asking for usage in every later
  request, to every model. It leaves out that level for that model only, so a
  request can carry an effort, and an answer its usage, where they were dropped.
  [`left_out`](../client/configuration#what-an-answer-went-without) says when
  one was.
- **A rejected Chat Completions request may be sent three times**, where it was
  sent twice: without the effort, and then without asking for usage too. A test
  that scripts a `400` needs a reply for the third request, or
  [`.lean_retry(false)`](../client/configuration#turning-it-off).

## 0.2.4

### Compiles, answers differently {/* #024-compiles-answers-differently */}

- **An optional argument of a tool can be left out again on the Responses
  API.** svir sent tools without `strict`, and the API made their schemas
  strict where it could, with every property required. It gets `strict: false`
  now. If you relied on arguments that always fit the schema, ask for it with
  [`Tool::strict(true)`](../basics/tools#strict-tools).
- **An answer that never matched its schema completes.** When a Claude model
  gives up on a schema, the call returned the error `Unsupported`; it returns a
  completion with [`FinishReason::SchemaMismatch`](../basics/answers#the-completion)
  now. Code that takes every `Ok` for an answer should look at `finish`, a tool
  loop above all: `calls` is empty.
- **A Messages refusal with tool calls completes too**, with
  `FinishReason::Refusal` and the calls in `cut_calls`. It was the error
  `Protocol`.
- **A TLS feature needs rustls 0.23.48.** Cargo raises it, unless your build
  pins an older one. With `tls-aws-lc`, a connection prefers a
  [post-quantum key exchange](../client/features#tls-and-the-crypto-provider).

## 0.2.3

### Compiles, answers differently {/* #023-compiles-answers-differently */}

- **The server can overrule the kind on retrying.** `error.is_retryable()`
  follows an `x-should-retry` header, and so does `Retry::transient`.
  `error.kind().is_retryable()` does not know of it: a loop that asks the kind,
  or matches `RateLimited` to retry, should ask
  [the error](../errors#handling-them).
- **HTTP 409 is `ErrorKind::Transport`**, retryable. It was `Unsupported`. Code
  that treated a 409 as final retries it now, and so does `Retry::transient`.
- **`Retry` waits a little less than its backoff**, by a random share of up to a
  quarter, and reads `retry-after-ms`, so a wait the server asked for can be
  shorter than a second. A test that pins the waits needs
  [`.jitter(false)`](../client/layers#retry).
- **`Display` of an error can end with a request ID**, as in
  `HTTP 500 (request req_123)`. Code that compares the text can match `kind()`
  and `status()` instead.

## 0.2.2

### Compiles, answers differently {/* #022-compiles-answers-differently */}

- **An attachment error reads differently.** `Display` is
  `an attachment could not be sent`, then the case, such as
  `the file could not be read`, and the cases a body stream finds are told
  apart. Code that matched the old text can match `kind()` instead, and
  [`error.part()`](../errors#which-attachment) says which attachment it was.
  A message of your own put before `Display` can use `detail()`.
- **A `Retry-After` date is waited for.** A `Retry-After` written as an HTTP
  date was ignored; `error.retry_after()` reads it now, capped at 30 s like
  the seconds, and the `Retry` layer waits that long instead of its own
  backoff. Look at tests and loops that expect the shorter wait.
- **A client with a backend of its own takes an `https://` URL** without
  `tls-ring` or `tls-aws-lc`. `build()` refused it with `Config`. A build that
  turned a TLS feature on only for that can turn it off.

## 0.2.1

### Compiles, answers differently {/* #021-compiles-answers-differently */}

- **A schema derived from a type with no fields has `properties`.**
  `Tools::add` and `Schema::of` derived `{"type": "object"}` for it, which
  LM Studio refuses with 400; they derive
  `{"type": "object", "properties": {}}` now. A tool described with
  `add_tool(Tool::new(..), ..)` to get around it works as before, and can use
  `add` again. A test that compares a derived schema with a fixed value sees
  the new key.

## 0.2.0

### Does not compile {/* #020-does-not-compile */}

- **The `tls` feature is now `tls-ring`.** Cargo stops at a manifest that names
  `tls`. Rename it:

  ```toml title="Cargo.toml"
  [dependencies]
  svir = { version = "0.2", features = ["tls-ring"] }
  ```

### Compiles, answers differently {/* #020-compiles-answers-differently */}

- **The default features have no TLS.** A build on the default features that
  talks to an `https://` URL gets `ErrorKind::Config` from `build()`, with an
  error that names `tls-ring` and `tls-aws-lc`. Look for a svir dependency
  with no `features` key in a crate whose client talks to a hosted server, and
  add `features = ["tls-ring"]`. A build with
  `default-features = false, features = ["client", "tls-aws-lc"]` works as it
  was, and can become `features = ["tls-aws-lc"]`. See
  [Features and TLS](../client/features).
- **An image counts for 16384 tokens at most in context admission.** It
  counted as its base64 length. With `context_tokens` set, requests with
  large images that were refused are admitted now. For a model that charges
  less per image, set `image_tokens`; see
  [context admission](../basics/attachments#context-admission).
- **HTTP 529 is `ErrorKind::Transport`**, retryable. It was `Unsupported`. Code
  that treated a 529 as final retries it now, and so does `Retry::transient`.
- **A `400` that says the prompt is too long is `ContextOverflow`.** It was
  `Unsupported`.
- **`ClientBuilder::header` refuses `anthropic-version`**: svir writes it for
  the Messages API. A client that set it gets `Config` from `build()`.
- **Stored data reads as before.** `Reasoning::signature` and
  `Completion::parts` are new and absent from what 0.1 stored; they read back
  empty. A `match` on `ReasoningSource` takes the new `Thinking` and
  `RedactedThinking` in its wildcard arm.

## 0.1.7

### Compiles, answers differently {/* #017-compiles-answers-differently */}

- **With a `Length` finish, `calls` is empty.** The calls the output limit cut
  off are in `cut_calls`, as `ToolCallDelta`s, never to run. Code that runs
  `calls` without checking the finish ran calls that may have been cut short;
  it runs nothing for such an answer now. Look for `done.calls` read before
  `done.finish`.
- **A cut call with no ID or no name is kept.** With a `Length` finish it was
  `ErrorKind::Protocol`, and the answer was lost with it; now the answer
  completes, and the call is in `cut_calls`.
- **`rustls` 0.23.46 and `tokio` 1.53.3 at the least.** A lockfile pinned
  below them takes them on `cargo update`.

## 0.1.6

### Compiles, answers differently {/* #016-compiles-answers-differently */}

- **A call of a named tool that the server finishes with `stop` completes with
  `ToolCalls`**, as vLLM sends it. It failed with `Protocol`.
- **Reasoning sent under both `reasoning_content` and `reasoning` is one
  entry**, from `ReasoningSource::ReasoningContent`, as mlx-vlm sends it. It
  was two, and showed twice.
- **A server's message is read from `detail`** when its error body has no
  `error`, and a context overflow said there, or in words such as "context
  budget", is `ContextOverflow`. Both were `Unsupported` with no message.

## 0.1.5

### Compiles, answers differently {/* #015-compiles-answers-differently */}

- **A refusal is read.** Strict mode failed it with `Unsupported`, and lenient
  mode completed with `Stop` and no text. Now the refusal is the text, and the
  finish is `FinishReason::Refusal`, which a `match` written before takes in
  its wildcard arm.

## 0.1.4

### Compiles, answers differently {/* #014-compiles-answers-differently */}

- **A failed call from `Tools` is flagged with `is_error`**, and its `content`
  no longer starts with `error: `. What a Chat Completions model reads is the
  same. Code that looked for the prefix reads `is_error` instead.
- **A text file is checked to be UTF-8 while the body streams**, not only when
  it is measured: a file changed in between fails with `Attachment`.

## 0.1.3

### Compiles, answers differently {/* #013-compiles-answers-differently */}

- **A prompt the content filter blocked is `ErrorKind::ContentFilter`**, and is
  sent once. It was `Unsupported`, after a second attempt that was billed
  again.
- **Azure's asynchronous content filter is read.** Its annotations were
  `Unsupported` in strict mode; a block now makes the finish
  `ContentFilter`, even after the whole answer streamed.

## 0.1.2

### Compiles, answers differently {/* #012-compiles-answers-differently */}

- **A filtered answer finishes with `FinishReason::ContentFilter`.** It was
  `Unsupported`.
- **Lenient mode fails on an unknown finish reason and on content after the
  finish reason**, as strict mode does.

## 0.1.1

### Compiles, answers differently {/* #011-compiles-answers-differently */}

- **The default wire limit is 64 MiB.** It was 4 MiB, and cut off long answers
  with `ResponseLimit`.
- **Inline `<think>` tags split across deltas are split out.** A delta that was
  only part of a tag left the tag in the answer text.
