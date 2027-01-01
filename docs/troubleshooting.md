---
sidebar_position: 7
title: Troubleshooting
description: Symptom to cause, at runtime and at compile time.
---

# Troubleshooting

What a symptom usually means. For what each error kind is, see
[Errors](./errors).

## At runtime

### Building the client

| Symptom | Usual cause |
|---|---|
| `Config`: "plain HTTP to a host that is not loopback" | The URL is `http://` to another machine. Use `https://`, or `.allow_http()` for a trusted network |
| `Config`: "an https URL needs the `tls-ring` or the `tls-aws-lc` feature" | The built-in transport has no TLS in the default build. Add `features = ["tls-ring"]`, or `["tls-aws-lc"]`; see [Features and TLS](./client/features#tls-and-the-crypto-provider). A backend of your own needs neither |
| `Config`: "the API key variable ... is not set" | `api_key_env` names a variable the process does not have. svir reads no `.env` file |
| `Config`: "api_key_env takes the name of a variable, not a key" | The key itself was given to `api_key_env`, or the name of an unset variable is not all capitals, digits, and underscores, so the error does not repeat it. A key goes to `api_key` |
| `Config`: "http() must be called before layers are added" | Move `.http(backend)` above `.layer(..)` and `.wrap(..)` |
| `Config`: "a header name is not valid" | A name given to `.header(..)` has a space or another character a header name cannot have |
| `Config`: "the header ... is set by svir, not by the caller" | `.header(..)` named `authorization`, `content-type`, `content-length`, `accept`, `host`, `transfer-encoding`, `connection`, or `anthropic-version`. The Bearer key goes through `api_key` |
| `Config`: "the value of header ... is not valid" | The value has a line break, another control character, or text that is not ASCII. Often a value read from a file with its trailing newline: trim it |
| A panic elsewhere: "no process-level CryptoProvider available" | Two rustls providers are compiled in: svir's `tls-ring` brought ring next to another crate's aws-lc-rs. Take svir with `tls-aws-lc`; see [Features and TLS](./client/features#tls-and-the-crypto-provider) |

### Sending

| Symptom | Usual cause |
|---|---|
| `Transport`, and `is_unsent()` is true | Nothing listens at the URL: the server is not running, or the port is wrong |
| `Transport`: "the server's certificate is not accepted" | What follows says why. "Its issuer is not known" is usually a private CA: the built-in transport trusts the public roots alone, and a [backend of your own](./client/custom-backend) can trust others |
| `Unsupported`, detail "HTTP 404" | The base URL points somewhere that is not the API (a path too many, a web UI), or the server does not know the model. `server_message()` usually says which |
| `Unsupported`, detail "HTTP 404", on a message with an image | mlx-lm takes text only. Serve the model with mlx-vlm |
| A request to mlx-lm is slow to start, or fails to load a model | mlx-lm loads the model a request names when it is not the loaded one. Name the model as the server lists it: the path `--model` gave |
| `Unsupported`, detail "HTTP 400" or "HTTP 422" | The server rejected the request. Read `server_message()`. Common: a model without tool or image support, or a message the server's chat template cannot take |
| `Unsupported`, detail "HTTP 400", on a request with tools: "\"auto\" tool choice requires --enable-auto-tool-choice and --tool-call-parser to be set" | vLLM started without a tool-call parser. Start it with `--enable-auto-tool-choice --tool-call-parser` and the parser for the model |
| `Transport`, detail "HTTP 500", on a message with an image: "image input is not supported" | llama.cpp without the model's image projector: start it with `--mmproj`. The kind is retryable, but sending the request again fails the same way |
| `ContentFilter`, detail "HTTP 400" | Azure OpenAI's content filter blocked the prompt. Nothing was generated, but the evaluation was billed: change the prompt rather than send it again |
| `Unsupported`: "the response is not an event stream" | A success status with HTML or JSON: a gateway page, or an endpoint that ignores `stream` |
| `ContextOverflow` before anything was sent | `context_tokens` is set and the estimate plus `max_tokens` exceeds it. Each image counts up to `image_tokens`, 16384 by default; lower it for a model that charges less. See [context admission](./basics/attachments#context-admission) |
| `Unsupported`: "the Messages API needs max_tokens" | The Messages API requires `max_tokens`. Set it on the request |
| `Unsupported`: "the Messages API has no minimal effort" | `Effort::Minimal` has no Messages level. Use `Low` |
| `Unsupported`: "the Messages API takes a JSON answer only with a schema" | `ResponseFormat::Json` has no Messages layout. Give a `Schema` |
| `Unsupported`, detail "HTTP 400", from the Messages API: "temperature" | API version `2026-10-21` takes no `temperature` on hosted models. Leave it unset |
| `Unsupported`, detail "HTTP 400", from the Messages API: "thinking.type.disabled is not supported" | The model cannot turn thinking off. Use a low effort instead of `Effort::Off` |
| `Unsupported`, detail "HTTP 400", on a request with a `Message::system` | The server does not take a system message there, or the model takes none inside the conversation; see [An instruction midway](./basics/conversations#an-instruction-midway). The system prompt itself is `Request::system(..)`, not a first message |
| `Unsupported`: "a system message carries only text" | An image, a file, or another part in a `Message::system`. Put it in a user message |
| `ContextOverflow` from the server | The conversation outgrew the context. Some servers say it inside a `200` stream; svir reports both the same way |
| `ContextOverflow` from mlx-vlm on every request | The server's `--max-tokens` counts toward its context limit (`MAX_KV_SIZE`) when a request sets no `max_tokens`. Set `max_tokens`, or start the server with a lower `--max-tokens` |
| `Unsupported`: "a tool call is required, and the request offers no tools" | `ToolChoice::Required` on a request with no tools. Add them with `.tool(..)` or `.tools(&toolbox)` |
| `Unsupported`: "a call is required of a tool the request does not offer" | `ToolChoice::tool(name)` names a tool that is not in the request: a typo, or a tool not added |
| `Unsupported`, detail "HTTP 400", on a request with a tool choice or a response format | The server does not take it, and svir never sends the request without it. The newest Claude models reject `Required` and a named tool (use a [strict tool](./basics/tools#strict-tools)). LM Studio rejects a named tool (use `Required` with that one tool) and `ResponseFormat::Json` (use a `Schema`). OpenAI rejects `Json` unless the messages say "JSON"; OpenAI and Azure OpenAI reject a strict schema whose objects do not list every property as required with `additionalProperties: false` |
| `Unsupported`, detail "HTTP 400", on a request with a strict tool | The schema is one strict mode does not take. Every object needs `additionalProperties: false`, and on OpenAI every property under `required`; see [Strict tools](./basics/tools#strict-tools) |
| `Unsupported`, detail "HTTP 400", from the Responses API: "max_output_tokens" | OpenAI takes no fewer than 16. Raise `max_tokens` |
| `Attachment`: "the file could not be read" | The path does not exist, or the process cannot read it; `source()` says why. In every `Attachment` error, `error.part()` says which attachment it was |
| `Attachment`: "the path is not that of a regular file" | The path names a directory, a pipe, or a device. Read it yourself, and send the bytes |
| `Attachment`: "the client does not read file paths" | The client was built with `.attachment_paths(false)`; see [Messages from elsewhere](./basics/conversations#messages-from-elsewhere). Send the bytes |
| `Attachment`: "an image has no media type" | An extension other than `png`, `jpg`, `jpeg`, `gif`, `webp`. Add `.media_type(..)` |
| `Attachment`: "a text file is not UTF-8" | `TextFile` is for text. Send an image as `Image`; convert anything else first |
| `Attachment`: "a text file is not the escaped length it declares" | `TextFile::escaped_len` declared a length the file does not have, or the file changed and kept its size. Measure the whole file with `svir::body::escaped_len` |
| `Attachment`: "the file changed size after the body was built" or "the file changed after the body was built" | The file was written to between measuring and sending |

### While the answer streams

| Symptom | Usual cause |
|---|---|
| `Unsupported`: "a delta field outside the protocol", or another "outside the protocol" | Strict decoding met something svir does not know. Read what the server sends (the `relay` example prints it); `.lenient()` skips such fields |
| `Unsupported`: "a finish reason outside the protocol" | The server stopped for a reason svir does not know (a filtered answer is `FinishReason::ContentFilter`, not this). Lenient mode does not change this |
| `Protocol`: "an answer that is both content and a refusal", or "a refusal with tool calls" | The server contradicts itself about what the answer is. Report it, with the raw stream; lenient mode does not change this |
| `Protocol`: "a stop reason that contradicts the one before it", or "an incomplete call in a complete response"; `Unsupported`: "a block after the stop reason" | The server contradicts itself about how the answer ended, so its calls are not to run. Report it, with the raw stream; lenient mode does not change this |
| `Server`, and `server_message()` says the output "does not match the expected" format | llama.cpp could not parse what the model wrote, often a tool call it did not expect, such as one under `ToolChoice::None` |
| `Timeout`: "the server sent no response" or "the response stalled" | Silence for longer than the idle timeout (5 min by default). A local model on a long prompt can take longer; raise `idle_timeout` |
| `Timeout` from a `Timeout::first_token` layer on a local model | The deadline is shorter than the model needs to read the prompt |
| `TruncatedStream` | The connection was cut: a gateway's own timeout, or a server that crashed or unloaded the model |
| `ResponseLimit` | A response over 64 MiB, an event over 256 KiB, or more than 64 tool calls: raise `Limits` if that is expected. More than 16,384 parts, or a model listing over its bounds, is a server at fault |

### The answer itself

| Symptom | Usual cause |
|---|---|
| `done.usage` is `None` | The server does not report usage, or refused to be asked for it: `done.left_out.usage` is then `true` |
| `usage.cache_read` stays 0 on the Messages API | Nothing asked for caching, the prompt is under the model's minimum, its beginning changed between the requests, or the cache expired; see [Prompt caching](./client/anthropic#prompt-caching) |
| An `Effort` changes nothing, and `done.left_out.reasoning` is `true` | The model refused that level, and was asked without it: on vLLM the chat template names the levels, and Qwen3.8's has no `High`. Use an effort it takes. With `.lean_retry(false)` the `400` is the error instead, and its message names the levels |
| `done.text` starts with blank lines | The server left them after the reasoning. Trim for display |
| `done.text` holds the reasoning, then `</think>` and the answer | The server has no reasoning parser, and the model's chat template opens `<think>` in the prompt. Turn the parser on: `--reasoning-parser` for vLLM |
| `done.text` is empty and `finish` is `Length` | Reasoning used the whole output budget. Raise `max_tokens`, or lower the effort |
| `finish` is `Length`, `done.calls` is empty, and `done.cut_calls` is not | The output limit cut the model off while it wrote tool calls. Raise `max_tokens`; the cut calls are for display, not to run |
| `done.text` is empty and `finish` is `ToolCalls` | Not a failure: the model is waiting for tool results |
| No `Event::Reasoning` from the hosted Responses API, though the model reasons | svir asks for no reasoning summary, which the latest models refuse to an organization that has not been verified. The reasoning is kept encrypted in `done.reasoning` and goes back with the next request |
| `finish` is `ContentFilter`, though the whole answer streamed | Azure's asynchronous content filter vets the answer after streaming it, and blocked part of it. Withdraw the text the user was shown |
| `finish` is `Refusal` | The model would not answer, and `done.text` is its refusal: show it. Asked for a format, OpenAI's models refuse rather than give an answer they will not put in it |
| `finish` is `SchemaMismatch` | The model could not keep to the schema of a strict tool or of the response format, and the server gave up. Discard the answer and send the request again; if it keeps happening, simplify the schema |
| `parse` fails: "the answer is not whole: it finished with Length" | The output limit cut the answer off: raise `max_tokens`. With another finish named, the text is not the answer asked for either |
| `parse` fails, and `done.text` is empty | LM Studio, with reasoning on, sent the JSON as reasoning. Add `.reasoning(Effort::Off)` |
| `parse` fails on an answer that looks right | The type and the schema disagree, or no response format was set and the model wrapped the JSON in prose or a code fence. Derive the schema from the type with `Schema::of` |
| The model never calls a tool | The model has no tool support, or the description does not say when to use the tool |
| The model answers without the call `tool_choice` required | The server took the choice and did not keep it: LM Studio with `Required`, and with a named tool on its Messages endpoint, llama.cpp with a named tool, mlx-lm with any choice. svir does not check: test `done.calls` |
| `done.text` holds markers such as `<\|message_model\|>`, and the model's tool calls as text | The server has no parser for the model's chat format: LM Studio with inkling-2-mini, on either API. Use a model the server parses |
| A loop with a required tool call never ends with an answer | The choice stays on the request every turn. Set `.tool_choice(ToolChoice::Auto)` with the results |
| The next request after a tool call is rejected | The assistant turn or a result is missing: `request.assistant(done).tool_results(results)` |
| The same answer, whatever model is named | Some local servers answer with the loaded model when they do not know the ID. List the models |
| A request for one model is slow once, then fast | A local server loaded the model on the first request |

## At compile time

| The compiler says | Cause |
|---|---|
| Cannot create a non-exhaustive struct with a struct expression | Use the constructor: `Request::new`, `Tool::new`, `ToolResult::new`, `ToolResult::error`, `Schema::new`, `Usage::new` |
| Non-exhaustive patterns on `Event`, `ErrorKind`, `FinishReason`, `Part`, `ToolChoice`, `ResponseFormat` | Add a wildcard arm |
| Use of moved value: `request` | The builder takes `self`. Write `request = request.user(..)`, and pass `&request` to `complete` and `stream` |
| No method `add` on `Tools` | Enable svir's `schemars` feature, or use `add_tool` with a schema |
| No function `of` on `Schema` | Enable svir's `schemars` feature, or write the schema with `Schema::new` |
| `T: DeserializeOwned` is not satisfied, from `parse` | The type does not derive `Deserialize`, or borrows: `parse` returns an owned value, so a field is a `String`, not a `&str` |
| The trait `JsonSchema` is not implemented | Your `schemars` is not version 1, so its derive is a different trait |
| Cannot find `Trace` in `svir::layer` | Enable the `tracing` feature |
| Cannot find `Client` in `svir` | `default-features = false` turned the `client` feature off |
| `Cache`, `Layer`, `Next`, `Retry`, or `Decoder` not found | They are not in the prelude: `svir::Cache`, `svir::layer::..`, `svir::openai::chat::..`, `svir::openai::responses::..`, `svir::anthropic::messages::..` |
| Cannot find `testing` in `svir` | Enable the `testing` feature, under `[dev-dependencies]` |
| Mismatched types: expected `Client<..>`, found `Client` | A client with a custom backend is `Client<Backend>`; name the type, or be generic over `B: svir::http::Backend` |
| A future is not `Send`, in a `Layer` or `Toolbox` impl | Something that is not `Send` (an `Rc`, a `std::sync::MutexGuard`) is held across an `.await` |
| Expected `ToolResult`, found `Result<..>` in `Toolbox::call` | `call` returns a result for the model, never an error: turn the failure into `ToolResult::error(&call.id, message)` |
