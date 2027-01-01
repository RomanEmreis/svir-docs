# Глоссарий терминов

Ключевые термины документации svir и их перевод на русский. Термины применяются единообразно во всей документации; имена типов, методов и фич в коде не переводятся.

| Английский термин | Русский перевод | Примечание |
|-------------------|-----------------|------------|
| large language model (LLM) | большая языковая модель (LLM) | Аббревиатура LLM не переводится |
| model server | сервер модели | LM Studio, llama.cpp, vLLM и т. п. |
| wire protocol | протокол обмена | То, что идёт по сети между приложением и сервером |
| request | запрос | Тип `Request` |
| answer, response | ответ | |
| completion | итоговый ответ (`Completion`) | Последнее событие потока, весь ответ целиком |
| stream | поток | `EventStream`, `RawStream` |
| event | событие | `Event` |
| delta | дельта | Кусок ответа в потоке |
| conversation | диалог | История сообщений в запросе |
| system prompt | системный промпт | |
| system message | системное сообщение | Указание внутри диалога; `Message::system`. Не путать с системным промптом |
| message | сообщение | |
| part | часть | Часть сообщения: текст, изображение, файл… |
| role | роль | `User`, `Assistant`, `Tool`, `System` |
| attachment | вложение | `Image`, `TextFile` |
| message from elsewhere | сообщение со стороны | Сообщение в JSON, который написало не ваше приложение, например браузер |
| regular file | обычный файл | Не каталог, не канал (pipe) и не устройство |
| escaped length | длина после экранирования | Длина текста, экранированного в JSON-строку; `TextFile::escaped_len` |
| reasoning | рассуждения | Ход мысли модели (reasoning) |
| reasoning effort | глубина рассуждений | `Effort` |
| thinking block | блок рассуждений | Рассуждения в Messages API; `ReasoningSource::Thinking` |
| adaptive thinking | адаптивные рассуждения | Рассуждения, глубину которых модель выбирает сама в пределах `Effort` |
| signature | подпись | Подпись блока рассуждений; `Reasoning::signature` |
| redacted thinking | скрытые рассуждения | Блок рассуждений без текста; `ReasoningSource::RedactedThinking` |
| reasoning item | элемент рассуждений | Рассуждения в Responses API; `ReasoningSource::Encrypted` |
| encrypted content | зашифрованное содержимое | Рассуждения элемента, которые может прочесть только API; хранятся в `Reasoning::signature` |
| stop reason | причина остановки | Поле `stop_reason` Messages API; svir переводит её в `FinishReason` |
| reasoning parser | парсер рассуждений | Часть сервера, которая отделяет рассуждения от ответа (`--reasoning-parser` у vLLM) |
| chat template | шаблон чата | Шаблон модели, который собирает промпт из сообщений |
| usage | расход токенов | `Usage` |
| prompt cache | кэш промпта | Токены, прочитанные из него и записанные в него: `Usage::cache_read`, `Usage::cache_write` |
| cache mark | метка кэша | Просьба к Messages API кэшировать промпт до этого места; `Cache` |
| finish reason | причина завершения | `FinishReason` |
| refusal | отказ | Отказ модели отвечать; `FinishReason::Refusal` |
| content filter | контент-фильтр | `ErrorKind::ContentFilter`, `FinishReason::ContentFilter` |
| annotation | аннотация | Вердикт асинхронного контент-фильтра Azure по уже отправленному тексту |
| tool | инструмент | Функция, которую модель может вызвать |
| tool call | вызов инструмента | `ToolCall` |
| cut call | обрезанный вызов | Вызов ответа, который остановился раньше времени; `Completion::cut_calls`, не для выполнения |
| tool result | результат инструмента | `ToolResult` |
| failed result | неудачный результат | `ToolResult::error`, флаг `is_error` |
| tool choice | выбор инструмента | `ToolChoice`, `Request::tool_choice` |
| registry | реестр | `Tools` |
| handler | обработчик | |
| schema | схема | JSON Schema входных данных инструмента или ответа; `Schema` |
| strict schema | строгая схема | `Schema::strict`; не путать со строгим режимом разбора |
| strict tool | строгий инструмент | `Tool::strict`: сервер держит аргументы вызова в рамках схемы |
| schema mismatch | несовпадение со схемой | Ответ, который так и не совпал со схемой; `FinishReason::SchemaMismatch` |
| structured output | структурированный вывод | Ответ в JSON или в JSON по схеме |
| response format | формат ответа | `ResponseFormat`, `Request::response_format` |
| loop | цикл | Цикл, возвращающий модели результаты инструментов |
| round | раунд | Один диалог внешнего цикла туториала: от нового запроса до конца цикла с инструментами |
| notes | заметки | Файл, который модель ведёт, чтобы следующий раунд начался с них |
| budget | бюджет | Предел токенов на весь запуск |
| workspace | рабочая область | Крейт, над которым работает модель в туториале; не путать с workspace Cargo |
| layer | слой | Middleware вокруг вызова (`Layer`) |
| middleware | middleware | Не переводится |
| retry | повтор | `Retry` |
| backoff | пауза перед повтором (backoff) | |
| jitter | случайная доля | На сколько `Retry` укорачивает свою паузу; `Retry::jitter` |
| request ID | ID запроса | ID, который провайдер даёт ответу; `Error::request_id`, `Completion::request_id` |
| timeout | таймаут | |
| idle timeout | таймаут простоя | |
| strict / lenient | строгий / мягкий режим | `Mode::Strict`, `Mode::Lenient` |
| limit | лимит | `Limits` |
| encoder / decoder | кодировщик / декодер | `Encoder`, `Decoder` |
| codec | кодек | |
| backend | бэкенд | Реализация `http::Backend` |
| transport | транспорт | |
| header | заголовок | HTTP-заголовок; `ClientBuilder::header` |
| proxy | прокси | |
| relay | ретрансляция | Передача байтов сервера дальше без изменений |
| compatibility handling | обработка совместимости | Запоминание полей, которые сервер отвергает |
| lean retry | повтор без необязательных полей | Следующие попытки обработки совместимости; `ClientBuilder::lean_retry` |
| left out | опущенное поле | Поле, которое запрос задал, а клиент не отправил; `Completion::left_out` |
| crypto provider | криптопровайдер | ring или aws-lc-rs |
| post-quantum key exchange | постквантовый обмен ключами | `X25519MLKEM768`; есть у `tls-aws-lc` |
| feature (Cargo) | фича | Фича Cargo: `client`, `tls-ring`, `schemars`… |
| loopback | loopback | Не переводится |
| drop | drop | Освобождение значения в Rust; не переводится |
| skill | скилл | Agent Skill |
| Messages API | Messages API | Не переводится; Anthropic Messages API |
| Responses API | Responses API | Не переводится; OpenAI Responses API |
| item | элемент | Единица входа и вывода Responses API: сообщение, рассуждения, вызов инструмента |
| script | сценарий | То, что сервер в `svir::testing` делает с каждым запросом; `Reply` |
| scripted model server | сервер модели по сценарию | `MockServer`, `Scripted` |
| gateway | шлюз | Прокси перед API с собственной авторизацией |
| migration | миграция | Страница о том, что менять при обновлении |
| crate | крейт | |
