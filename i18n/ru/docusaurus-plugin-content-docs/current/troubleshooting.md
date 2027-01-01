---
sidebar_position: 7
title: Диагностика
description: Симптом → причина, во время выполнения и при компиляции.
---

# Диагностика

Что обычно означает симптом. Что такое каждый вид ошибки — см.
[Ошибки](./errors). Тексты ошибок svir приводятся как есть, по-английски.

## Во время выполнения {/* #at-runtime */}

### Сборка клиента {/* #building-the-client */}

| Симптом | Обычная причина |
|---|---|
| `Config`: «plain HTTP to a host that is not loopback» | URL — `http://` на другую машину. Используйте `https://` или `.allow_http()` для доверенной сети |
| `Config`: «an https URL needs the `tls-ring` or the `tls-aws-lc` feature» | У встроенного транспорта в сборке по умолчанию нет TLS. Добавьте `features = ["tls-ring"]` или `["tls-aws-lc"]`; см. [Фичи и TLS](./client/features#tls-and-the-crypto-provider). Собственному бэкенду не нужна ни одна |
| `Config`: «the API key variable ... is not set» | `api_key_env` называет переменную, которой у процесса нет. svir не читает файл `.env` |
| `Config`: «api_key_env takes the name of a variable, not a key» | В `api_key_env` передали сам ключ, или имя незаданной переменной не состоит из заглавных букв, цифр и подчёркиваний, и ошибка его не повторяет. Ключу место в `api_key` |
| `Config`: «http() must be called before layers are added» | Поднимите `.http(backend)` выше `.layer(..)` и `.wrap(..)` |
| `Config`: «a header name is not valid» | В имени, переданном в `.header(..)`, есть пробел или другой символ, недопустимый в имени заголовка |
| `Config`: «the header ... is set by svir, not by the caller» | `.header(..)` назвал `authorization`, `content-type`, `content-length`, `accept`, `host`, `transfer-encoding`, `connection` или `anthropic-version`. Bearer-ключ передаётся через `api_key` |
| `Config`: «the value of header ... is not valid» | В значении перевод строки, другой управляющий символ или не-ASCII текст. Часто это значение, прочитанное из файла вместе с завершающим переводом строки: обрежьте его |
| Паника в другом месте: «no process-level CryptoProvider available» | Скомпилированы два провайдера rustls: `tls-ring` у svir принёс ring рядом с aws-lc-rs из другого крейта. Возьмите svir с `tls-aws-lc`; см. [Фичи и TLS](./client/features#tls-and-the-crypto-provider) |

### Отправка {/* #sending */}

| Симптом | Обычная причина |
|---|---|
| `Transport`, и `is_unsent()` истинно | По этому URL никто не слушает: сервер не запущен или порт не тот |
| `Transport`: «the server's certificate is not accepted» | Дальше сказано почему. «Its issuer is not known» — обычно частный центр сертификации: встроенный транспорт доверяет только публичным корням, а [собственный бэкенд](./client/custom-backend) может доверять и другим |
| `Unsupported`, detail «HTTP 404» | Базовый URL указывает не на API (лишний сегмент пути, веб-интерфейс), или сервер не знает модель. `server_message()` обычно говорит, что именно |
| `Unsupported`, detail «HTTP 404», в сообщении с изображением | mlx-lm принимает только текст. Отдавайте модель через mlx-vlm |
| Запрос к mlx-lm долго стартует или не может загрузить модель | mlx-lm загружает модель, названную в запросе, если загружена другая. Называйте модель так, как её показывает сервер: путём из `--model` |
| `Unsupported`, detail «HTTP 400» или «HTTP 422» | Сервер отверг запрос. Прочитайте `server_message()`. Частые причины: модель без поддержки инструментов или изображений, или сообщение, которое не принимает шаблон чата сервера |
| `Unsupported`, detail «HTTP 400», в запросе с инструментами: «"auto" tool choice requires --enable-auto-tool-choice and --tool-call-parser to be set» | vLLM запущен без парсера вызовов инструментов. Запустите его с `--enable-auto-tool-choice --tool-call-parser` и парсером для модели |
| `Transport`, detail «HTTP 500», в сообщении с изображением: «image input is not supported» | llama.cpp без проектора изображений модели: запустите его с `--mmproj`. Этот вид ошибки повторяемый, но повторная отправка падает так же |
| `ContentFilter`, detail «HTTP 400» | Контент-фильтр Azure OpenAI заблокировал промпт. Ничего не сгенерировано, но проверка оплачена: промпт нужно менять, а не отправлять снова |
| `Unsupported`: «the response is not an event stream» | Успешный статус с HTML или JSON: страница шлюза или эндпоинт, который игнорирует `stream` |
| `ContextOverflow` ещё до отправки | Задан `context_tokens`, и оценка плюс `max_tokens` его превышает. Каждое изображение засчитывается не больше чем на `image_tokens`, по умолчанию 16384; для модели, которая берёт меньше, уменьшите его. См. [проверку контекста](./basics/attachments#context-admission) |
| `Unsupported`: «the Messages API needs max_tokens» | Messages API требует `max_tokens`. Задайте его в запросе |
| `Unsupported`: «the Messages API has no minimal effort» | У `Effort::Minimal` нет уровня в Messages API. Используйте `Low` |
| `Unsupported`: «the Messages API takes a JSON answer only with a schema» | У `ResponseFormat::Json` нет раскладки в Messages API. Передайте `Schema` |
| `Unsupported`, detail «HTTP 400», от Messages API: «temperature» | Версия API `2026-10-21` не принимает `temperature` у хостинговых моделей. Не задавайте её |
| `Unsupported`, detail «HTTP 400», от Messages API: «thinking.type.disabled is not supported» | Модель не умеет отключать рассуждения. Вместо `Effort::Off` возьмите низкую глубину |
| `Unsupported`, detail «HTTP 400», в запросе с `Message::system` | Сервер не принимает системное сообщение в этом месте, или модель не принимает его внутри диалога вовсе; см. [Указание посреди диалога](./basics/conversations#an-instruction-midway). Сам системный промпт — это `Request::system(..)`, а не первое сообщение |
| `Unsupported`: «a system message carries only text» | В `Message::system` изображение, файл или другая часть. Положите её в сообщение пользователя |
| `ContextOverflow` от сервера | Диалог перерос контекст. Некоторые серверы говорят это внутри потока со статусом `200`; svir сообщает об обоих случаях одинаково |
| `ContextOverflow` от mlx-vlm на каждый запрос | `--max-tokens` сервера входит в его лимит контекста (`MAX_KV_SIZE`), когда в запросе нет `max_tokens`. Задайте `max_tokens` или запустите сервер с меньшим `--max-tokens` |
| `Unsupported`: «a tool call is required, and the request offers no tools» | `ToolChoice::Required` в запросе без инструментов. Добавьте их через `.tool(..)` или `.tools(&toolbox)` |
| `Unsupported`: «a call is required of a tool the request does not offer» | `ToolChoice::tool(name)` называет инструмент, которого в запросе нет: опечатка или инструмент не добавлен |
| `Unsupported`, detail «HTTP 400», в запросе с выбором инструмента или форматом ответа | Сервер его не принимает, а svir никогда не отправляет запрос без него. Новейшие модели Claude отвергают `Required` и названный инструмент (используйте [строгий инструмент](./basics/tools#strict-tools)). LM Studio отвергает названный инструмент (используйте `Required` с этим единственным инструментом) и `ResponseFormat::Json` (используйте `Schema`). OpenAI отвергает `Json`, если в сообщениях нет слова «JSON»; OpenAI и Azure OpenAI отвергают строгую схему, объекты которой не перечисляют все свойства в `required` с `additionalProperties: false` |
| `Unsupported`, detail «HTTP 400», в запросе со строгим инструментом | Такую схему строгий режим не принимает. Каждому объекту нужен `additionalProperties: false`, а у OpenAI — ещё и все свойства в `required`; см. [Строгие инструменты](./basics/tools#strict-tools) |
| `Unsupported`, detail «HTTP 400», от Responses API: «max_output_tokens» | OpenAI принимает не меньше 16. Увеличьте `max_tokens` |
| `Attachment`: «the file could not be read» | Пути нет, или процесс не может его прочитать; `source()` скажет почему. В любой ошибке `Attachment` `error.part()` говорит, о каком вложении речь |
| `Attachment`: «the path is not that of a regular file» | Путь ведёт к каталогу, каналу (pipe) или устройству. Прочитайте его сами и отправьте байты |
| `Attachment`: «the client does not read file paths» | Клиент собран с `.attachment_paths(false)`; см. [Сообщения со стороны](./basics/conversations#messages-from-elsewhere). Отправьте байты |
| `Attachment`: «an image has no media type» | Расширение не из `png`, `jpg`, `jpeg`, `gif`, `webp`. Добавьте `.media_type(..)` |
| `Attachment`: «a text file is not UTF-8» | `TextFile` — для текста. Изображение отправляйте как `Image`, остальное сначала конвертируйте |
| `Attachment`: «a text file is not the escaped length it declares» | `TextFile::escaped_len` объявил длину, которой у файла нет, или файл изменился, сохранив размер. Измерьте весь файл через `svir::body::escaped_len` |
| `Attachment`: «the file changed size after the body was built» или «the file changed after the body was built» | В файл записали между измерением и отправкой |

### Пока ответ стримится {/* #while-the-answer-streams */}

| Симптом | Обычная причина |
|---|---|
| `Unsupported`: «a delta field outside the protocol» или другое «outside the protocol» | Строгий разбор встретил то, чего svir не знает. Посмотрите, что присылает сервер (пример `relay` это печатает); `.lenient()` пропускает такие поля |
| `Unsupported`: «a finish reason outside the protocol» | Сервер остановился по неизвестной svir причине (отфильтрованный ответ — это `FinishReason::ContentFilter`, а не это). Мягкий режим здесь ничего не меняет |
| `Protocol`: «an answer that is both content and a refusal» или «a refusal with tool calls» | Сервер сам себе противоречит в том, что считать ответом. Сообщите об этом, приложив сырой поток; мягкий режим здесь ничего не меняет |
| `Protocol`: «a stop reason that contradicts the one before it» или «an incomplete call in a complete response»; `Unsupported`: «a block after the stop reason» | Сервер сам себе противоречит в том, как закончился ответ, поэтому его вызовы выполнять нельзя. Сообщите об этом, приложив сырой поток; мягкий режим здесь ничего не меняет |
| `Server`, и `server_message()` говорит, что вывод «does not match the expected» формат | llama.cpp не смог разобрать то, что написала модель, — часто вызов инструмента, которого он не ждал, например при `ToolChoice::None` |
| `Timeout`: «the server sent no response» или «the response stalled» | Тишина дольше таймаута простоя (5 мин по умолчанию). Локальной модели на длинном промпте может понадобиться больше; увеличьте `idle_timeout` |
| `Timeout` от слоя `Timeout::first_token` на локальной модели | Дедлайн короче, чем модели нужно на чтение промпта |
| `TruncatedStream` | Соединение оборвалось: собственный таймаут шлюза, упавший сервер или выгруженная модель |
| `ResponseLimit` | Ответ больше 64 МиБ, событие больше 256 КиБ или больше 64 вызовов инструментов: поднимите `Limits`, если это ожидаемо. Больше 16 384 частей или список моделей сверх своих рамок — вина сервера |

### Сам ответ {/* #the-answer-itself */}

| Симптом | Обычная причина |
|---|---|
| `done.usage` равен `None` | Сервер не сообщает расход токенов или отверг сам запрос о нём: `done.left_out.usage` тогда равен `true` |
| `usage.cache_read` остаётся 0 в Messages API | Кэширование никто не просил, промпт короче минимума модели, его начало изменилось между запросами или кэш истёк; см. [Кэширование промпта](./client/anthropic#prompt-caching) |
| `Effort` ничего не меняет, а `done.left_out.reasoning` равен `true` | Модель отвергла этот уровень, и запрос ушёл без него: на vLLM уровни задаёт шаблон чата, и у Qwen3.8 в нём нет `High`. Выбирайте глубину, которую она принимает. С `.lean_retry(false)` ошибкой становится сам `400`, и его сообщение перечисляет уровни |
| `done.text` начинается с пустых строк | Сервер оставил их после рассуждений. Обрезайте при показе |
| В `done.text` рассуждения, затем `</think>` и ответ | У сервера нет парсера рассуждений, а шаблон чата модели открывает `<think>` в промпте. Включите парсер: `--reasoning-parser` у vLLM |
| `done.text` пуст, а `finish` — `Length` | Рассуждения израсходовали весь бюджет вывода. Поднимите `max_tokens` или уменьшите глубину |
| `finish` — `Length`, `done.calls` пуст, а `done.cut_calls` нет | Лимит вывода оборвал модель, пока она писала вызовы инструментов. Поднимите `max_tokens`; обрезанные вызовы — для показа, не для выполнения |
| `done.text` пуст, а `finish` — `ToolCalls` | Это не сбой: модель ждёт результатов инструментов |
| Нет `Event::Reasoning` от хостингового Responses API, хотя модель рассуждает | svir не просит сводку рассуждений: новейшие модели отказывают в ней организации, которая не прошла верификацию. Рассуждения хранятся зашифрованными в `done.reasoning` и уходят обратно со следующим запросом |
| `finish` — `ContentFilter`, хотя весь ответ уже пришёл | Асинхронный контент-фильтр Azure проверяет ответ после того, как тот отправлен, и заблокировал его часть. Уберите текст, который увидел пользователь |
| `finish` — `Refusal` | Модель отказалась отвечать, и `done.text` — её отказ: покажите его. Когда просят формат, модели OpenAI отказываются, а не дают ответ, который не станут в него укладывать |
| `finish` — `SchemaMismatch` | Модель не смогла удержаться в схеме строгого инструмента или формата ответа, и сервер сдался. Отбросьте ответ и отправьте запрос снова; если это повторяется, упростите схему |
| `parse` падает: «the answer is not whole: it finished with Length» | Лимит вывода обрезал ответ: поднимите `max_tokens`. При другой названной причине текст — тоже не тот ответ, о котором просили |
| `parse` падает, а `done.text` пуст | LM Studio с включёнными рассуждениями прислал JSON как рассуждения. Добавьте `.reasoning(Effort::Off)` |
| `parse` падает на ответе, который выглядит правильно | Тип и схема расходятся, или формат ответа не задан, и модель обернула JSON в прозу или блок кода. Выведите схему из типа через `Schema::of` |
| Модель никогда не вызывает инструмент | У модели нет поддержки инструментов, или описание не говорит, когда инструментом пользоваться |
| Модель отвечает без вызова, которого требовал `tool_choice` | Сервер принял выбор и не выполнил его: LM Studio с `Required`, а на своём эндпоинте Messages и с именованным инструментом, llama.cpp с именованным инструментом, mlx-lm с любым выбором. svir это не проверяет: смотрите `done.calls` |
| В `done.text` метки вроде `<\|message_model\|>`, а вызовы инструментов модели — текстом | У сервера нет парсера для формата чата этой модели: LM Studio с inkling-2-mini, в любом протоколе. Возьмите модель, которую сервер разбирает |
| Цикл с обязательным вызовом инструмента никогда не заканчивается ответом | Выбор остаётся в запросе на каждом ходу. Вместе с результатами задайте `.tool_choice(ToolChoice::Auto)` |
| Следующий запрос после вызова инструмента отвергается | Не хватает реплики ассистента или результата: `request.assistant(done).tool_results(results)` |
| Один и тот же ответ, какую модель ни назови | Некоторые локальные серверы отвечают загруженной моделью, если не знают ID. Выведите список моделей |
| Запрос к модели один раз медленный, потом быстрый | Локальный сервер загрузил модель при первом запросе |

## При компиляции {/* #at-compile-time */}

| Компилятор говорит | Причина |
|---|---|
| Cannot create a non-exhaustive struct with a struct expression | Используйте конструктор: `Request::new`, `Tool::new`, `ToolResult::new`, `ToolResult::error`, `Schema::new`, `Usage::new` |
| Non-exhaustive patterns on `Event`, `ErrorKind`, `FinishReason`, `Part`, `ToolChoice`, `ResponseFormat` | Добавьте ветку по умолчанию |
| Use of moved value: `request` | Билдер принимает `self`. Пишите `request = request.user(..)`, а в `complete` и `stream` передавайте `&request` |
| No method `add` on `Tools` | Включите фичу `schemars` у svir или используйте `add_tool` со схемой |
| No function `of` on `Schema` | Включите фичу `schemars` у svir или напишите схему через `Schema::new` |
| `T: DeserializeOwned` is not satisfied, from `parse` | Тип не выводит `Deserialize` или заимствует: `parse` возвращает владеющее значение, поэтому поле — `String`, а не `&str` |
| The trait `JsonSchema` is not implemented | Ваш `schemars` не версии 1, поэтому его derive — другой трейт |
| Cannot find `Trace` in `svir::layer` | Включите фичу `tracing` |
| Cannot find `Client` in `svir` | `default-features = false` выключил фичу `client` |
| `Cache`, `Layer`, `Next`, `Retry` или `Decoder` not found | Их нет в прелюдии: `svir::Cache`, `svir::layer::..`, `svir::openai::chat::..`, `svir::openai::responses::..`, `svir::anthropic::messages::..` |
| Cannot find `testing` in `svir` | Включите фичу `testing` в `[dev-dependencies]` |
| Mismatched types: expected `Client<..>`, found `Client` | Клиент с собственным бэкендом — это `Client<Backend>`; назовите тип или обобщите по `B: svir::http::Backend` |
| A future is not `Send`, в реализации `Layer` или `Toolbox` | Что-то не `Send` (`Rc`, `std::sync::MutexGuard`) удерживается через `.await` |
| Expected `ToolResult`, found `Result<..>` в `Toolbox::call` | `call` возвращает результат для модели, а не ошибку: превратите сбой в `ToolResult::error(&call.id, message)` |
