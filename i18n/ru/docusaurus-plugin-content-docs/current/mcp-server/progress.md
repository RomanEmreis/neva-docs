---
sidebar_position: 12
---

# Прогресс

Для долгосрочных инструментов Neva может отправлять **уведомления о прогрессе** (`notifications/progress`), информируя клиентов о ходе выполнения задачи.

## Включение уведомлений о прогрессе {#enabling-progress-notifications}

Уведомления о прогрессе отправляются через [`tracing`](https://docs.rs/tracing). Настройте слой уведомлений с помощью [`notification::fmt::layer()`](https://docs.rs/neva/latest/neva/types/notification/fmt/fn.layer.html):

```rust
use neva::prelude::*;
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() {
    tracing_subscriber::registry()
        .with(notification::fmt::layer())
        .init();

    App::new()
        .with_options(|opt| opt
            .with_tasks()
            .with_default_http())
        .run()
        .await;
}
```

:::tip
[`with_tasks()`](https://docs.rs/neva/latest/neva/app/options/struct.McpOptions.html#method.with_tasks) включает функциональность [Задач](./tasks), необходимую для того, чтобы клиенты могли передавать `progressToken` вместе с вызовом инструмента. Подробнее см. в руководстве [Задачи](./tasks).
:::

:::note Доставка по HTTP-транспорту без состояния
В транспорте MCP 2026-07-28 нет отдельного SSE-потока `GET`, поэтому
уведомления о прогрессе идут по потоку ответа **того самого запроса**:
`POST`, у которого в `_meta` есть `progressToken`, получает ответ
`text/event-stream` со своими `notifications/progress`, а следом — сам
ответ. См. [Логирование → Доставка](./logging#delivery).
:::

## Отчёт о прогрессе из инструмента {#reporting-progress-from-a-tool}

Внедрите [`Meta<ProgressToken>`](https://docs.rs/neva/latest/neva/types/struct.Meta.html) в обработчик инструмента для доступа к токену прогресса, предоставленному клиентом. Затем отправляйте события прогресса с помощью макроса `tracing::info!` с целью `target: "progress"`:

```rust
use neva::prelude::*;

#[tool]
async fn long_running_task(token: Meta<ProgressToken>, command: String) {
    tracing::info!("Starting {command}");

    let mut progress = 0;
    loop {
        if progress == 100 {
            break;
        }

        tokio::time::sleep(tokio::time::Duration::from_secs(2)).await;
        progress += 5;

        tracing::info!(
            target: "progress",
            token = %token,   // The progress token from the client
            value = progress, // Current progress value
            total = 100       // Total (optional)
        );
    }

    tracing::info!("{command} has been successfully completed!");
}
```

### Обязательные поля tracing {#required-tracing-fields}

| Поле | Описание |
|------|----------|
| `target: "progress"` | Направляет событие в обработчик уведомлений прогресса MCP |
| `token = %token` | [`ProgressToken`](https://docs.rs/neva/latest/neva/types/enum.ProgressToken.html) из запроса клиента |
| `value = <число>` | Текущее значение прогресса |
| `total = <число>` | *(Необязательно)* Общее количество шагов; помогает клиентам отображать процент |

Если клиент не включил `progressToken` в запрос, `Meta<ProgressToken>` всё равно будет присутствовать, но пустым — события прогресса, отправленные с ним, будут просто отброшены.

Событие на цели `progress` без `token` или без числового `value` ничего не
отправляет, а нечисловой `total` в уведомление не попадает.

## Обучение на примерах {#learn-by-example}

Полный [пример](https://github.com/RomanEmreis/neva/tree/main/examples/progress) доступен здесь.
