---
sidebar_position: 1
title: Миграция
description: Что поменять при обновлении neva, начиная с последнего релиза.
---

# Миграция

Остальные страницы описывают neva **0.10** как она есть. Эта перечисляет, что
меняется при обновлении, начиная с последнего релиза. Релиза, который ничего
от вас не требует, здесь нет; все изменения, включая новые возможности, — в
[CHANGELOG](https://github.com/RomanEmreis/neva/blob/main/CHANGELOG.md).

Изменения каждого релиза разделены на две группы:

- **Не компилируется**: компилятор или Cargo найдут каждое место. Исправление
  названо.
- **Компилируется, но ведёт себя иначе**: такое ничто не подсветит, поэтому
  сказано, что искать.

Чтобы перейти через несколько релизов сразу, примените разделы от вашего
релиза вверх по порядку.

## 0.10.0 {#0100}

### Не компилируется {#0100-does-not-compile}

- **Мосту svir нужен svir 0.2.** `neva::svir` передаёт инструменты в
  `Toolbox` из svir 0.2, поэтому крейт, который сам зависит от svir, переходит
  на него же — иначе Cargo соберёт две версии svir с несовместимыми типами.
  TLS-фича svir 0.2 называется `tls-ring`, а его сборка по умолчанию TLS не
  содержит:

  ```toml title="Cargo.toml"
  [dependencies]
  neva = { version = "0.10", features = ["full", "svir"] }
  svir = { version = "0.2", features = ["tls-ring"] }
  ```

  Остальное о svir 0.2 — в
  [заметках о миграции svir](https://romanemreis.github.io/svir-docs/docs/reference/migration).
- **`neva::auth` реэкспортирует volga 0.15.** `DecodingKey`, `Algorithm`,
  `Authorizer`, `AuthClaims` и `ClaimsDerive` — типы volga 0.15. Крейт,
  который зависит от volga напрямую и смешивает её типы с типами neva,
  переходит на `volga = "0.15"`.

### Компилируется, но ведёт себя иначе {#0100-compiles-answers-differently}

- **Пустой HMAC-секрет не даёт серверу запуститься.**
  `AuthConfig::set_decoding_key` с пустым секретом останавливает `App::run` с
  ошибкой, а `DecodingKey::from_secret` на нём паникует. Обычная причина —
  секрет из переменной окружения, которая в каком-то окружении пуста.
  `DecodingKey::try_from_secret` возвращает ошибку вместо паники. См.
  [HTTP → Параметры конфигурации аутентификации](../mcp-server/http#auth-configuration-options).
- **`next(ctx)` возвращает заглушку.** В промежуточном обработчике
  `next(ctx).await` после ответа на запрос возвращает идентификатор запроса и
  результат `null`, а не ответ обработчика: сам ответ уже отправлен
  вызывающему. Ищите промежуточные обработчики, которые читают `Response`,
  полученный от `next`, чтобы записать в лог или проверить результат, и берите
  нужное из запроса. См.
  [Промежуточные обработчики → Ответ на запрос самостоятельно](../mcp-server/middlewares#answering-a-request-yourself).
- **Обработчики клиента больше не задерживают ответы.** Клиент обрабатывает
  уведомления по порядку в отдельной задаче, а каждый запрос сервера
  (elicitation, sampling, roots) — в своей задаче. Поэтому вызов может
  вернуться раньше, чем обработано уведомление, пришедшее перед его ответом.
  Ищите код, который рассчитывает, что обработчик `subscribe` или `on_*` уже
  отработал к возврату вызова; ждите того, что обработчик записывает. См.
  [Клиент → Основы](../mcp-client/basics#notifications-and-server-requests).
- **JSON-массив — всегда пакет.** Сообщение вида `["2.0", 1, "ping", null]`
  читается как пакет, и на каждый элемент отвечают отдельно. Объект, который не
  является сообщением, отклоняется с ошибкой «not a JSON-RPC request, response
  or notification».
- **Собственные ответы HTTP-сервера `401`, `403`, `404` и `405` содержат
  короткое текстовое тело.** Тест, ожидающий там пустое тело, упадёт.
- **`spawn_fair!` и `shared::mt::yield_fair` устарели.** Используйте
  `tokio::spawn` и `tokio::task::yield_now`; предупреждение их называет.

## 0.9.0 {#090}

### Не компилируется {#090-does-not-compile}

- **`ErrorCode` помечен `#[non_exhaustive]`.** `match` по нему вне neva
  требует ветки по умолчанию. Код, для которого у neva нет варианта, хранится
  как `ErrorCode::Other(i32)`.
- **`ErrorCode` преобразуется через `From<i32>` и не имеет дискриминантов.**
  `ErrorCode::try_from(n)` становится `ErrorCode::from(n)`, а `code as i32` —
  `i32::from(code)`. `Error::new` принимает `impl Into<ErrorCode>`, так что
  подходит и просто число.
- **`neva` требует `neva_macros` своей же версии** (`=0.9.0`). Крейт, который
  указывает `neva_macros` напрямую, указывает ту же версию или убирает
  зависимость: макросы реэкспортирует `neva`.

### Компилируется, но ведёт себя иначе {#090-compiles-answers-differently}

- **Ошибка с кодом, которого neva не знает, доходит до вызывающего.** Ответ с
  таким кодом раньше не разбирался; теперь вызывающий получает код, сообщение
  и `data`, которые прислал узел, как `ErrorCode::Other(code)`. А
  `Error::new(-32001, ..)` сохраняет `-32001`, а не превращает его в
  `InternalError`. Ищите код, который по ошибке разбора или по
  `InternalError` распознавал собственные коды сервера.
- **Клиент в двойном режиме откатывается к `initialize` при ошибке
  `server/discover` с кодом от `-32000` до `-32099`** — диапазоне, который
  JSON-RPC оставляет реализациям. Собственный код сервера вне этого диапазона
  доходит до вызвавшего `connect`, а не запускает откат.
- **Рекурсивный тип аргумента описывается через `$defs`.** Аргумент `#[tool]`
  рекурсивного типа с `JsonSchema` встраивается один раз, а его ссылки на
  самого себя указывают в таблицу `$defs` в корне `inputSchema`, где они
  разрешаются. Тест, фиксирующий `inputSchema` такого инструмента, увидит новую
  форму; написанная вручную `input_schema` для него больше не нужна.

## 0.8.1 {#081}

### Компилируется, но ведёт себя иначе {#081-compiles-answers-differently}

- **Структурированный аргумент не несёт `$schema` и `title` с именем типа.**
  Схема аргумента `#[tool]` типа с `JsonSchema`, в том числе `Json<T>`, больше
  не содержит внутри `properties` ни `$schema`, ни имени типа в `title`;
  `#[schemars(title = "...")]` сохраняется. Тесту, фиксирующему `inputSchema`
  инструмента, нужна новая форма.
- **Сервер с аутентификацией за прокси, завершающим TLS,** отвечает `400` на
  простой HTTP от узла не с loopback. Отключите проверку через
  [`require_https(false)`](../mcp-server/http#plain-http-behind-a-proxy).

## 0.8.0 {#080}

### Не компилируется {#080-does-not-compile}

- **`DefaultClaims.aud` — это `Vec<String>`**, все аудитории, которые
  называет токен; было `Option<String>`. Ещё в `DefaultClaims` есть
  `client_id` и `scope`. Структура, собранная через `..Default::default()`,
  компилируется как раньше; код, который читает `aud` или перечисляет все поля,
  меняется:

  ```rust
  // before
  let aud: Option<String> = claims.aud.clone();

  // after: or `claims.aud`, the Vec itself
  let aud: &[String] = claims.audience();
  ```

- **В `ErrorCode` новый вариант** — `InsufficientScope` (`-31403`).
  Исчерпывающему `match` нужна ветка для него.

### Компилируется, но ведёт себя иначе {#080-compiles-answers-differently}

- **`AuthConfig::with_alg` заменяет `HS256` по умолчанию**, а не добавляется к
  нему; последующие вызовы добавляют. Перечислите все алгоритмы, которыми
  подписаны токены. Статический ключ, не подходящий им всем, не даёт серверу
  запуститься, и сообщение называет алгоритмы, которые ключ поддерживает.
- **`AuthConfig::with_iss` требует claim `iss`.** Токен без него отклоняется.
  Режим OAuth издателя проверял всегда, так что затронута только
  JWT-конфигурация, токены которой не несут `iss`.
- **Токен, у которого `aud` — массив, принимается.**
- **Собственный ответ промежуточного обработчика доходит до вызывающего**,
  если тот возвращается, не вызвав `next`, или перестаёт его ждать. Раньше
  такой ответ терялся, и вызывающий ждал до своего таймаута.
- **`requestState` привязан к издателю вызывающего, а не только к его
  subject.** При поэтапном обновлении с 0.7 elicitation, пришедшийся на обе
  версии, начинается заново; состояния истекают в пределах 5-минутного TTL.
  Неаутентифицированного вызывающего это не касается.
- **`scopes_supported` выводится** из областей, которые объявляют элементы
  сервера, если `with_scopes` не вызван.
- **Ошибки запуска попадают в stderr без подписчика.** При включённом
  `tracing` и без установленного подписчика неудачный запуск и предупреждение
  о ресурсе MCP Apps идут в stderr; stdout, которым владеет транспорт stdio, не
  затрагивается.
- **Адаптеру Volga нужна volga 0.13.3**, что важно только крейту, который
  зависит от volga напрямую.

## 0.7.0 {#070}

Вызовы клиента и `Context` разнесены по пространствам имён, по одному на
префикс метода MCP. Старые написания компилируются с предупреждением об
устаревании, которое называет замену, — кроме `ctx.tools()`, имя которого
заняло новое пространство имён.

### Не компилируется {#070-does-not-compile}

- **`ctx.tools()` — пространство имён инструментов.** Раньше он возвращал
  список инструментов сервера:

  ```rust
  // before
  let tools = ctx.tools().await;

  // after
  let tools = ctx.tools().list().await;
  ```

- **Методы `TaskApi` принимают `&self`**, а `wait_to_completion` — `&A`.
  Затронута только реализация трейта вне neva.
- **`map_sampling` ограничен
  `ClientHandler<_, Result<CreateMessageResult, Error>, _>`**, поэтому
  обработчик сэмплирования [может завершиться ошибкой](../mcp-client/sampling#a-handler-that-can-fail).
  Обработчик, возвращающий просто `CreateMessageResult`, по-прежнему подходит;
  меняется только код, который называет старое ограничение.

Устаревшие вызовы и их замены на клиенте:

| 0.6 | 0.7 |
|---|---|
| `client.list_tools(cursor)` | `client.tools().list(cursor)` или `list_all()` для всех страниц |
| `client.call_tool(name, args)` | `client.tools().call(name, args)` |
| `client.call_tool_raw(params)` | `client.tools().call_raw(params)` |
| `client.task().call_tool(name, args)` | `client.tools().as_task().call(name, args)` |
| `client.call_tool_as_task(name, args, ttl)` | `client.tools().as_task().with_ttl(ttl).call(name, args)` |
| `client.list_resources(cursor)` | `client.resources().list(cursor)` |
| `client.list_resource_templates(cursor)` | `client.resources().templates(cursor)` |
| `client.read_resource(uri)` | `client.resources().read(uri)` |
| `client.subscribe_to_resource(uri)` / `unsubscribe_from_resource(uri)` | `client.resources().subscribe(uri)` / `unsubscribe(uri)`, только для легаси-узлов |
| `client.list_prompts(cursor)` | `client.prompts().list(cursor)` |
| `client.get_prompt(name, args)` | `client.prompts().get(name, args)` |

И на сервере, в обработчике:

| 0.6 | 0.7 |
|---|---|
| `ctx.find_tool(name)` / `find_tools(names)` | `ctx.tools().find(name)` / `find_many(names)` |
| `ctx.use_tool(tool)` / `use_tools(tools)` | `ctx.tools().call(tool)` / `call_all(tools)` |
| `ctx.add_tool(tool)` / `remove_tool(name)` | `ctx.tools().add(tool)` / `remove(name)` |
| `ctx.prompt(name, args)` | `ctx.prompts().get(name, args)` |
| `ctx.add_prompt(prompt)` / `remove_prompt(name)` | `ctx.prompts().add(prompt)` / `remove(name)` |
| `ctx.resource(uri)` | `ctx.resources().read(uri)` |
| `ctx.add_resource(res)` / `remove_resource(uri)` | `ctx.resources().add(res)` / `remove(uri)` |
| `ctx.resource_updated(uri)` | `ctx.resources().notify_updated(uri)` |
| `ctx.is_subscribed(&uri)` | `ctx.resources().is_subscribed(&uri)` |
| `ctx.subscribe_to_resource(uri)` / `unsubscribe_from_resource(&uri)` | `ctx.resources().subscribe(uri)` / `unsubscribe(&uri)`, только `legacy-spec` |

Построитель пакета сохраняет плоские методы: `client.batch().call_tool(..)` не
устарел.

### Компилируется, но ведёт себя иначе {#070-compiles-answers-differently}

- **Запросы `Client` принимают `&self`**, поэтому подключённый клиент можно
  [разделять](../mcp-client/basics#sharing-a-client) как `Arc<Client>`. Методы
  `Context` тоже принимают `&self`, и оставшийся `mut ctx` вызывает
  предупреждение `unused_mut`.
- **Запрос, который клиент перестал ждать, отменяется** — по таймауту или при
  сбросе вызова. Сервер останавливает обработчик; запрос, который раньше тихо
  доходил до конца после того, как вызывающий сдался, теперь не доходит. См.
  [Таймауты и отмена](../mcp-client/basics#timeouts-and-cancellation).
- **Закрытие потока запроса отменяет его** на HTTP-сервере 2026-07-28; раньше
  обработчик продолжал работу.
- **`call_batch` нумерует запросы сам** и возвращает ваши идентификаторы в
  ответах.
- **`tasks/update` или `tasks/cancel`, отклонённые сервером, — это ошибка**, а
  не `Ok(())`, и `wait_to_completion` на ней останавливается.

## 0.6.1 {#061}

### Компилируется, но ведёт себя иначе {#061-compiles-answers-differently}

- **Фича [`registry`](../mcp-server/registry) входит в `server-full`.** Список
  фич, составленный вручную, добавляет её явно.
- **Транспорт, который не может запуститься, проваливает `connect()` и
  `run()`**, а не истекает по таймауту позже, и неудачный
  [`Client::connect`](../mcp-client/basics#when-connect-fails) можно повторить
  на том же клиенте.

## 0.6.0 {#060}

### Не компилируется {#060-does-not-compile}

- **`UiResource::with_permissions` задаёт, кто может читать ресурс**, как и у
  любого другого ресурса. Браузерные разрешения iframe — это
  `with_ui_permissions`:

  ```rust
  // before
  app.add_ui_resource("ui://scan/app.html", "scan", html)
      .with_permissions(UiPermissions::new().with_camera());

  // after
  app.add_ui_resource("ui://scan/app.html", "scan", html)
      .with_ui_permissions(UiPermissions::new().with_camera());
  ```

- **Методы регистрации принимают ещё один обобщённый параметр** — маркер формы
  обработчика, благодаря которому один вызов принимает и `async fn`, и обычную
  `fn`. Он выводится, поэтому меняется только вызов, где обобщённые параметры
  выписаны явно:

  ```rust
  // before
  app.map_tool::<_, _, (String,)>("greet", greet);

  // after
  app.map_tool::<_, _, (String,), _>("greet", greet);
  ```

  Затронуты `App::map_tool`, `map_prompt`, `map_resource`, `map_ui_resource`,
  `map_handler`, `map_resources`, `map_completion`, `Tool::new` и
  `Prompt::new`. Ограничения вида `where F: ToolHandler<Args, Output = R>`
  сохраняют смысл: у маркера есть значение по умолчанию.

## 0.5.0 {#050}

MCP 2026-07-28 стал поколением протокола по умолчанию.

### Не компилируется {#050-does-not-compile}

- **Фичи `proto-2026-07-28-rc` больше нет**: то, что она включала, теперь по
  умолчанию. Уберите её. Сборка, которая полагалась на прежнее поведение по
  умолчанию, добавляет [`legacy-spec`](../legacy-spec), чтобы сохранить старый
  протокол, или переходит на [MCP 2026-07-28](../spec-2026-07-28).
- **Удалённые вызовы**: `ping`, `complete_elicitation`,
  `on_elicitation_completed`, `with_logging` и `set_log_level`. См.
  [Удалено в этом поколении](../spec-2026-07-28#removed-in-this-generation).
- **Задачи**: `opt.with_tasks()` не принимает замыкание, `list_tasks()` больше
  нет (опрашивайте `tasks/get`), а `Task::ttl` — это `Option<usize>`,
  сериализуемый как `ttlMs`.
- **Адаптеры HTTP-движков**: `SseResponse` стал `StreamResponse` (его вариант
  `Status` — `Complete`), а `handlers::dispatch_post` возвращает
  `StreamResponse<…>`. См. [Собственный HTTP-стек](../mcp-server/custom-http).
- **Подписки на ресурсы** — это URI в фильтре
  [`subscriptions/listen`](../spec-2026-07-28#subscriptions): замените
  `client.subscribe_to_resource(uri)` на
  `client.listen(SubscriptionFilter::new().with_resource(uri))` и уберите
  `ctx.subscribe_to_resource(..)` из обработчиков.
- **Макрос `#[sampling]`** относится к легаси-модели push; подключайте
  обработчик через `map_sampling`.

### Компилируется, но ведёт себя иначе {#050-compiles-answers-differently}

- **Каждый успешный результат несёт `resultType`.** Код, который разбирает
  сырые ответы, читает его через `Response::result_type()`.
- **Sampling и roots — это input-запросы MRTR**, помеченные `#[deprecated]`; см.
  [Виды input-запросов](../spec-2026-07-28#input-request-kinds-elicitation-sampling-roots).

## Более ранние релизы {#older-releases}

Про 0.4 и раньше — в
[CHANGELOG](https://github.com/RomanEmreis/neva/blob/main/CHANGELOG.md).
