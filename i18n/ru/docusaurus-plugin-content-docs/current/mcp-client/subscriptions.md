---
sidebar_position: 11
---

# Подписки

В [MCP 2026-07-28](../spec-2026-07-28) клиент получает серверные уведомления,
только *попросив* о них: один долгоживущий запрос
**`subscriptions/listen`** несёт фильтр, а всё, на что клиент подписался,
приходит по потоку ответа этого же запроса.

Один этот запрос заменяет сразу две вещи — отдельный SSE-поток `GET` и пару
RPC-методов `resources/subscribe` / `resources/unsubscribe`. Подписка на
конкретный ресурс никуда не делась: она стала URI внутри фильтра,
привязанным к тому потоку, который её несёт.

## Открытие подписки {#opening-a-subscription}

```rust compile
use neva::prelude::*;
use neva::types::notification::Notification;
use std::time::Duration;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt
            .with_http(|http| http.bind("127.0.0.1:3000").with_endpoint("/mcp"))
            .with_timeout(Duration::from_secs(5)));

    client.connect().await?;

    // Register the handlers first — they are what the stream feeds.
    client.on_tools_changed(|_: Notification| async {
        println!("the tool list changed — time to re-list");
    });
    client.on_resource_changed(|n: Notification| async move {
        let params = n.params::<SubscribeRequestParams>()
            .expect("Expected SubscribeRequestParams");

        println!("resource '{}' has been updated", params.uri);
    });

    // One stream, two notification types.
    let mut subscription = client
        .listen(SubscriptionFilter::new()
            .with_tools_changed()
            .with_resource("res://config"))
        .await?;

    // ... work ...

    subscription.cancel().await?;
    println!("subscription ended: {:?}", subscription.closed().await);

    client.disconnect().await
}
```

[`Client::listen`](https://docs.rs/neva/latest/neva/client/struct.Client.html#method.listen)
возвращает управление только после того, как сервер **подтвердил** подписку,
поэтому полученный `Subscription` — это уже живой поток.

## Фильтр {#the-filter}

[`SubscriptionFilter`](https://docs.rs/neva/latest/neva/types/subscription/struct.SubscriptionFilter.html)
— набор явных согласий: сервер не имеет права доставлять категорию, о которой
его не просили, а отсутствующее поле означает ровно «не подписан»:

| Метод построителя | Поле протокола | Что доставляет |
|---|---|---|
| `with_tools_changed()` | `toolsListChanged` | `notifications/tools/list_changed` |
| `with_prompts_changed()` | `promptsListChanged` | `notifications/prompts/list_changed` |
| `with_resources_changed()` | `resourcesListChanged` | `notifications/resources/list_changed` |
| `with_resource(uri)` / `with_resources(uris)` | `resourceSubscriptions` | `notifications/resources/updated` для этих URI |

[Логи](../mcp-server/logging#delivery) и
[прогресс](../mcp-server/progress) подписки не требуют — они остаются в
области запроса и идут по потоку ответа того запроса, который их породил.
`notifications/tasks` в спецификации *является* категорией подписки, но в
фильтре neva его нет, поэтому [статус задачи](./tasks) узнают опросом
`tasks/get`.

## Обработчики — сначала, и после `connect()` {#handlers-come-first--and-after-connect}

Уведомления, пришедшие по потоку, направляются в обычные обработчики,
зарегистрированные через
[`Client::subscribe`](https://docs.rs/neva/latest/neva/client/struct.Client.html#method.subscribe)
и его помощники (`on_tools_changed`, `on_prompts_changed`,
`on_resources_changed`, `on_resource_changed`) — именно поэтому в neva нет
отдельного потока на каждую подписку, который пришлось бы читать. Они
выполняются по одному, в порядке прихода уведомлений, и никогда не задерживают
ответы на вызовы клиента; см.
[Уведомления и запросы сервера](./basics#notifications-and-server-requests).

Отсюда два правила порядка:

* Регистрируйте обработчики **после `connect()`**. Помощники проверяют, что
  сервер объявляет соответствующую возможность, а возможности неизвестны, пока
  не выполнен discovery.
* Регистрируйте их **до `listen()`**. Подтверждение — первое сообщение в
  потоке, и уведомления могут пойти сразу за ним.

## Сервер может сузить ваш фильтр {#the-server-may-narrow-your-filter}

Принятый фильтр — это запрошенный, пересечённый с тем, что сервер реально
объявляет. Категория, которую сервер не объявил, **исключается из
подтверждения**, а не приводит к отказу: подписка открывается, и вы сразу
узнаёте, какие типы никогда не придут, вместо того чтобы бесконечно ждать
push, которого и не планировалось:

```rust
if !subscription.is_fully_honored() {
    println!("requested: {:?}", subscription.requested());
    println!("accepted:  {:?}", subscription.acknowledged());
}
```

Подтверждение *шире* запроса — нарушение протокола: `listen` отклоняет его с
`InvalidRequest`, и подписка не устанавливается.

## Дескриптор `Subscription` {#the-subscription-handle}

Дескриптор отвечает за **жизненный цикл** потока, а не за его содержимое:

| Метод | Что даёт |
|---|---|
| [`id()`](https://docs.rs/neva/latest/neva/client/struct.Subscription.html#method.id) | Идентификатор подписки — JSON-RPC-идентификатор запроса `subscriptions/listen`, который несёт `_meta` каждого сообщения |
| [`requested()`](https://docs.rs/neva/latest/neva/client/struct.Subscription.html#method.requested) | Фильтр, который запросил клиент |
| [`acknowledged()`](https://docs.rs/neva/latest/neva/client/struct.Subscription.html#method.acknowledged) | Подмножество, которое согласился обслуживать сервер |
| [`is_fully_honored()`](https://docs.rs/neva/latest/neva/client/struct.Subscription.html#method.is_fully_honored) | Ничего ли не было отсечено |
| [`cancel()`](https://docs.rs/neva/latest/neva/client/struct.Subscription.html#method.cancel) | Завершает подписку |
| [`closed()`](https://docs.rs/neva/latest/neva/client/struct.Subscription.html#method.closed) | Дожидается завершения и сообщает, как оно произошло |

## Как завершается подписка {#how-a-subscription-ends}

[`closed()`](https://docs.rs/neva/latest/neva/client/struct.Subscription.html#method.closed)
разрешается в
[`SubscriptionEnd`](https://docs.rs/neva/latest/neva/client/enum.SubscriptionEnd.html):

| Вариант | Значение |
|---|---|
| `Cancelled` | Этот клиент вызвал `cancel()` |
| `Graceful(SubscriptionsListenResult)` | Сервер ответил на запрос listen результатом закрытия. Результат называет подписку, которую закрывает, и ответ с чужим идентификатором сообщается как `Abrupt` |
| `Abrupt` | Поток исчез без финального результата — разорванное соединение, таймаут или упавший сервер |

:::info `Abrupt` — не обязательно ошибка на этой стороне
Сервер, завершающий подписку по собственной инициативе, СЛЕДУЕТ сначала
отправить пустой результат, и сервер на neva так и делает — см.
[Сервер → Корректная остановка](../mcp-server/shutdown). Доставляют его не все
пиры, поэтому `Abrupt` при остановке читайте как «пир остановился», а не как
локальную ошибку.
:::

Подписки **не восстанавливаются**: клиент, который хочет слушать дальше,
отправляет `subscriptions/listen` заново.

Уничтожение дескриптора также завершает подписку, равно как и
`Client::disconnect` — ни то, ни другое не может оставить сервер вещающим в
клиент, которому уже нечем его остановить.

:::tip Почему по HTTP — `Cancelled`, а не `Graceful`
Отмена закрывает тело ответа на `POST` с listen, и именно это и есть механизм
отмены по спецификации на HTTP. Канала для финального результата не остаётся,
и его никто не ждёт.
:::

## Каждое сообщение несёт идентификатор подписки {#every-message-carries-the-subscription-id}

Каждое сообщение потока — подтверждение, любое уведомление, финальный
результат — несёт `_meta["io.modelcontextprotocol/subscriptionId"]`. Именно
это позволяет клиенту разделять несколько подписок, идущих по одному каналу
(а на `stdio` это всегда так). neva проверяет это за вас: подписочное
уведомление, пришедшее без метки, вне области фильтра или раньше
подтверждения, отбрасывается, а не передаётся обработчикам, которые ничего не
знают о подписках.

## Транспорты {#transports}

| Транспорт | Как устроен поток |
|---|---|
| Streamable HTTP | Подписка едет в теле `text/event-stream` того самого `POST` с listen; его закрытие завершает подписку |
| `stdio` | Сообщения перемежаются с выводом в stdout; подписка завершается по `notifications/cancelled` |

:::warning Недоступно в батче
[`call_batch`](./batch) отклоняет `subscriptions/listen` внутри батча с
`InvalidRequest`. Слот батча — обычный слот запроса: конечный TTL, простой
`Response`, никакого дескриптора, — поэтому открытая так подписка не имела бы
чем отмениться и пережила бы вызов, её породивший. Используйте
`Client::listen`.
:::

## Переход с `resources/subscribe` {#migrating-from-resourcessubscribe}

Спецификация не удаляет `resources/subscribe` и `resources/unsubscribe`, а
сворачивает их в `resourceSubscriptions`. На клиенте старые методы остаются
скомпилированными — двойной режим по-прежнему достаёт до легаси-серверов, — но
на узле 2026-07-28 отвечают `MethodNotFound`:

```rust
// Before (legacy)
client.resources().subscribe("res://some-resource").await?;
// ...
client.resources().unsubscribe("res://some-resource").await?;

// After (MCP 2026-07-28)
let mut subscription = client
    .listen(SubscriptionFilter::new().with_resource("res://some-resource"))
    .await?;
// ...
subscription.cancel().await?;
```

Серверная половина пары исчезает целиком:
`ctx.resources().subscribe(..)` / `unsubscribe(..)` существуют только под
флагом [`legacy-spec`](../legacy-spec), потому что подпиской теперь владеет
клиент. См. [Сервер → Подписки](../mcp-server/subscriptions).

## Обучение на примерах {#learn-by-example}

* [`examples/subscriptions`](https://github.com/RomanEmreis/neva/tree/main/examples/subscriptions)
  — сервер и клиент по HTTP
* [`examples/subscription`](https://github.com/RomanEmreis/neva/tree/main/examples/subscription)
  — легаси-сценарий с `resources/subscribe`
