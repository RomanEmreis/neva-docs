---
sidebar_position: 6
---

# Сэмплирование

:::warning Устарело с момента появления
MCP 2026-07-28 убрал `sampling/createMessage` как серверный запрос к клиенту,
управляемый возможностями, и перенёс эту способность на
[MRTR](../spec-2026-07-28.md#input-request-kinds-elicitation-sampling-roots)
в виде вида input-запроса — **сразу устаревшего**, в соответствии с
12-месячным жизненным циклом самой спецификации. API на этой странице
помечены `#[deprecated]` и существуют для миграции; местам вызова нужен
`#[allow(deprecated)]`.

Для нового кода предпочтительнее инструмент, предоставленный хостом, а не
заимствование модели клиента.
:::

Model Context Protocol (MCP) предоставляет стандартизированный способ для серверов запрашивать у клиентов [сэмплирование LLM](https://modelcontextprotocol.io/specification/draft/client/sampling) («завершения» или «генерации»). Такая схема позволяет клиентам сохранять контроль над доступом к моделям, их выбором и разрешениями, одновременно давая серверам возможность использовать возможности ИИ — без необходимости хранить ключи API на стороне сервера. Серверы могут запрашивать текстовые, аудио и графические взаимодействия, а также опционально включать контекст из MCP-серверов в свои запросы.

> **Важная концептуальная модель**
>
> * Сервер **запрашивает** сэмплирование
> * Клиент **принимает решение**:
>   * какую модель использовать
>   * разрешено ли сэмплирование
>   * как выполнять инструменты
> * Сервер **никогда** не владеет ключами API и **никогда** не обращается к LLM напрямую

:::note Импорт типов сэмплирования
`neva::types` реэкспортирует типы сэмплирования только в сборках с `client`
или `legacy-spec`, поэтому в обычной сборке `server-full` их **нет** в
prelude. Импортируйте их из собственного модуля — как в примерах ниже и в
апстримном [`examples/sampling`](https://github.com/RomanEmreis/neva/tree/main/examples/sampling):

```rust
use neva::types::sampling::{CreateMessageRequestParams, SamplingMessage};
```
:::

## Базовое использование {#basic-usage}

Для использования сэмплирования внедрите [`Context`](https://docs.rs/neva/latest/neva/app/context/struct.Context.html) в обработчик инструмента и вызовите метод [`sample()`](https://docs.rs/neva/latest/neva/app/context/struct.Context.html#method.sample) с запросом и стабильным **replay-ключом**.
```rust compile
use neva::prelude::*;
use neva::types::sampling::CreateMessageRequestParams;

#[tool]
async fn generate_weather_report(ctx: Context, city: String) -> Result<String, Error> {
    let params = CreateMessageRequestParams::new()
        .with_message(format!("What's the weather in {city}?"))
        .with_sys_prompt("You are a helpful assistant.");

    // Round 1 unwinds the handler with `input_required` and a
    // `sampling/createMessage` envelope; round 2 replays the completion.
    #[allow(deprecated)]
    let result = ctx.sample("weather", params).await?;

    Ok(format!("{:?}", result.content))
}
```

Поскольку сэмплирование идёт по подложке MRTR, обработчик **выполняется с
самого начала на каждом раунде**. Всё дорогое или заметное снаружи выше точки
сэмплирования оборачивайте в `ctx.memo`, `ctx.once` или `ctx.on_commit` — те
же примитивы, что и для
[получения данных](./elicitation#guarding-side-effects).

Сервер может запросить только тот вид, который объявил клиент: именно
регистрация обработчика сэмплирования заставляет клиента выставить
`clientCapabilities.sampling`. Запрос к клиенту, который его не объявил,
приводит к ошибке, а не к подвисанию раунда.

:::tip
Если в вашем MCP-сервере уже объявлен подходящий шаблон промпта, можно использовать метод [prompt()](https://docs.rs/neva/latest/neva/app/context/struct.Context.html#method.prompt) объекта `Context` вместо передачи форматированной строки.
:::

### Настройка запроса на создание сообщения {#configure-create-message-request}

Структура [CreateMessageRequestParams](https://docs.rs/neva/latest/neva/types/sampling/struct.CreateMessageRequestParams.html) предоставляет методы для настройки:
* Температуры
* Системного запроса
* Лимитов токенов
* Предпочтений модели
```rust compile-fragment
use neva::prelude::*;
use neva::types::sampling::{CreateMessageRequestParams, ModelPreferences};

let model_pref = ModelPreferences::new()
    .with_hints(["claude-4.5-sonnet", "gpt-5"])
    .with_cost_priority(0.3)
    .with_speed_priority(0.8)
    .with_intel_priority(0.5);

let params = CreateMessageRequestParams::new()
    .with_message(format!("What's the weather in {city}?"))
    .with_sys_prompt("You are a helpful assistant.")
    .with_max_tokens(1000)
    .with_temp(0.2)
    .with_pref(model_pref);
```
Предпочтения модели являются **подсказками**, а не гарантиями.

Клиент может:
* Проигнорировать их
* Сопоставить с другой моделью
* Применить дополнительные политики

## Использование инструментов {#tool-use}

Если клиент поддерживает возможность `sampling.tools`, сервер может передать список инструментов для использования LLM в процессе сэмплирования. Для этого служит метод [with_tools()](https://docs.rs/neva/latest/neva/types/sampling/struct.CreateMessageRequestParams.html#method.with_tools):

Инструменты всегда выполняются **сервером**, а не клиентом или моделью.
```rust compile-fragment
use neva::prelude::*;
use neva::types::sampling::CreateMessageRequestParams;

let Some(tool) = ctx.tools().find("get_weather").await else {
    return Err(ErrorCode::MethodNotFound.into());
};

let params = CreateMessageRequestParams::new()
    .with_message(format!("What's the weather in {city}?"))
    .with_sys_prompt("You are a helpful assistant.")
    .with_tools([tool]);
```

У [`ctx.tools()`](https://docs.rs/neva/latest/neva/app/context/api/struct.Tools.html) есть также [list()](https://docs.rs/neva/latest/neva/app/context/api/struct.Tools.html#method.list) и [find_many()](https://docs.rs/neva/latest/neva/app/context/api/struct.Tools.html#method.find_many) — чтобы передать модели клиента метаданные сразу нескольких инструментов.

### Настройка выбора инструмента {#configure-the-tool-choice}

По умолчанию метод [with_tools()](https://docs.rs/neva/latest/neva/types/sampling/struct.CreateMessageRequestParams.html#method.with_tools) устанавливает `toolChoice` для LLM как `auto`. Это значение можно изменить с помощью метода [with_tool_choice()](https://docs.rs/neva/latest/neva/types/sampling/struct.CreateMessageRequestParams.html#method.with_tool_choice).
```rust compile-fragment
use neva::prelude::*;
use neva::types::sampling::{CreateMessageRequestParams, ToolChoiceMode};

let Some(tool) = ctx.tools().find("get_weather").await else {
    return Err(ErrorCode::MethodNotFound.into());
};

let params = CreateMessageRequestParams::new()
    .with_message(format!("What's the weather in {city}?"))
    .with_sys_prompt("You are a helpful assistant.")
    .with_tools([tool])
    .with_tool_choice(ToolChoiceMode::Required);
```

Значения [ToolChoiceMode](https://docs.rs/neva/latest/neva/types/sampling/enum.ToolChoiceMode.html):
* `Auto` — модель сама решает, вызывать ли инструменты (по умолчанию).
* `Required` — модель обязана вызвать хотя бы один инструмент.
* `None` — модель не должна вызывать инструменты.

## Цикл сэмплирования {#handle-sampling-loop}

Ниже приведена эталонная реализация цикла сэмплирования с выполнением инструментов.
Большинство реальных MCP-серверов следуют этому паттерну.

Метод `sample()` возвращает [CreateMessageResult](https://docs.rs/neva/latest/neva/types/sampling/struct.CreateMessageResult.html). Необходимо проверять поле [stop_reason](https://docs.rs/neva/latest/neva/types/sampling/struct.CreateMessageResult.html#structfield.stop_reason) и продолжать сэмплирование до достижения конечного состояния.
```rust compile
use neva::prelude::*;
use neva::types::sampling::{CreateMessageRequestParams, SamplingMessage, StopReason, ToolChoiceMode};

#[tool]
async fn generate_weather_report(ctx: Context, city: String) -> Result<String, Error> {
    let Some(tool) = ctx.tools().find("get_weather").await else {
        return Err(ErrorCode::MethodNotFound.into());
    };
    
    let mut params = CreateMessageRequestParams::new()
        .with_message(format!("What's the weather in {city}?"))
        .with_sys_prompt("You are a helpful assistant.")
        .with_tools([tool]);

    let mut step = 0;
    loop {
        // Each iteration needs its **own** replay key — a shared key would
        // replay the first completion forever instead of advancing the loop.
        #[allow(deprecated)]
        let result = ctx.sample(format!("sample-{step}"), params.clone()).await?;

        if result.stop_reason == Some(StopReason::ToolUse) {
            // Getting the tool use requests from sampling response
            let tools: Vec<ToolUse> = result.tools()
                .cloned()
                .collect();

            // Logging them for the "context" as assistant messages
            let assistant_msg = tools
                .iter()
                .fold(SamplingMessage::assistant(), |msg, tool| msg.with(tool.clone()));

            // Calling tools that LLM requested — behind `memo`, so they run
            // once. Without it every earlier step's tools would execute again
            // on each later round, because the handler restarts from the top.
            let tool_results = ctx
                .memo(format!("tools-{step}"), async { Ok(ctx.tools().call_all(tools).await) })
                .await?;

            // Logging the tools results as user messages
            let user_msg = tool_results
                .into_iter()
                .fold(SamplingMessage::user(), |msg, result| msg.with(result));

            // Creating the params for the next step with the previous context and tool results
            params = params
                .with_message(assistant_msg)
                .with_message(user_msg)
                .with_tool_choice(ToolChoiceMode::None);

            step += 1;
        } else {
            // Stopping if we get a reason different from tool use
            return Ok(format!("{:?}", result.content));
        };
    }
}
```

:::note
Каждый шаг сэмплирования **должен** включать:
* Сообщения ассистента с вызовами инструментов
* Сообщения пользователя с результатами инструментов

Это соответствует обучающим данным LLM и позволяет клиенту восстановить полный контекст.
:::

:::warning
В продакшен-коде **всегда** следует:
* Ограничивать количество итераций сэмплирования
* Обрабатывать неожиданные причины остановки

Каждая итерация — это полноценный раунд MRTR, то есть ещё один повтор
запроса со стороны клиента. Клиенты ограничивают их числом
`McpOptions::with_max_mrtr_rounds`.

И ключ **на каждую итерацию** нужен не только вызову `sample`, но и любому
побочному эффекту в теле цикла: обработчик стартует с начала на каждом
раунде, поэтому незащищённый `ctx.tools().call_all` заново выполнял бы инструменты
всех предыдущих шагов.
:::

## Когда не использовать сэмплирование {#when-not-to-use-sampling}

Избегайте сэмплирования, если:
- Задача детерминирована
- Рассуждение на естественном языке не требуется
- Достаточно обычного вызова инструмента или функции

Сэмплирование одалживает модель **клиента**. Сервер со своей моделью может
управлять ею напрямую: [мост svir](../svir#a-tool-that-drives-a-model) прямо
из обработчика отдаёт модели остальные инструменты сервера через
`ctx.tools().toolbox()`, и вызовы выполняются в том же процессе — без
обращения к клиенту и без устаревших API.

## Обучение на примерах {#learn-by-example}
Полный рабочий пример доступен [здесь](https://github.com/RomanEmreis/neva/blob/main/examples/sampling/server/src/main.rs).
