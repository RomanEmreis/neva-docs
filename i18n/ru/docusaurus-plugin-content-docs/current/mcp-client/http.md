---
sidebar_position: 8
---

# HTTP-транспорт

Помимо `stdio`, клиенты Neva поддерживают подключение к MCP-серверам по **потоковому HTTP**.

## Что делает `connect()` {#what-connect-does}

`connect()` открывает соединение единственным запросом **`server/discover`** —
рукопожатия `initialize` / `initialized` нет. `Client::discover()` — явный
вызов, а `Client::init()` — его псевдоним.

Каждый последующий `POST` несёт:

* заголовок `MCP-Protocol-Version`, зафиксированный на `2026-07-28`;
* `_meta` с `io.modelcontextprotocol/protocolVersion` и
  `io.modelcontextprotocol/clientCapabilities`;
* заголовки маршрутизации `Mcp-Method`, `Mcp-Name` и все `Mcp-Param-{name}`,
  которых требует схема вызываемого инструмента.

Всё это neva формирует за вас. Сервер отклоняет запрос, у которого заголовки
расходятся с телом, — поэтому, если вы находитесь за прокси, переписывающим
заголовки, при внезапных `400` начинайте искать именно там.

`Client::server_info` читается из
`_meta["io.modelcontextprotocol/serverInfo"]`, который несёт каждый
результат, а не из результата discovery. А
[инструкции](./basics#server-instructions) сервера — в результате discovery, и
`Client::server_instructions` читает их оттуда.

Отдельного SSE-потока `GET` в транспорте нет, и `connect()` его не
открывает. Серверные уведомления вместо этого приходят на
запросе [`subscriptions/listen`](./subscriptions): ответ на этот `POST` и есть
поток, а открывает его `Client::listen`.

### Работа с легаси-сервером {#talking-to-a-legacy-server}

Клиент работает в **двойном режиме**. Если `server/discover` отклонён на
уровне протокола — `MethodNotFound`, `InvalidRequest` либо ответ не в формате
JSON-RPC или с неизвестным кодом, — он откатывается к легаси-рукопожатию
`initialize` и до конца соединения говорит с этим узлом на старом протоколе:
`Mcp-Session-Id`, отдельный SSE-поток `GET`, серверный push для
сэмплирования, корневых каталогов и логов, без MRTR и без заголовков
маршрутизации.

Сетевые ошибки отката **не** вызывают. Переключение происходит один раз на
соединение, необратимо и до любого другого трафика — то есть сборка с
`legacy-spec` не нужна только ради подключения к старому серверу.

`with_mcp_version(...)` на клиенте выбирает лишь
**версию, о которой договаривается откат**; он никогда не заставит
`server/discover` отклонить корректный сервер MCP 2026-07-28.

Версия, которую клиент предлагает в этом рукопожатии, — **предложение, а не
требование**: сервер, который её не поддерживает, отвечает той, которую
поддерживает, и соединение продолжается, если клиент говорит и на ней.
Соединение обрывает только версия, о которой neva ничего не знает: настаивать
на предложенной версии значило бы отказывать каждому серверу, который на шаг
старше клиента, — а ровно ради этого случая согласование и существует.

## Подключение через HTTP {#connecting-via-http}

Используйте [`with_http()`](https://docs.rs/neva/latest/neva/client/options/struct.McpOptions.html#method.with_http) для настройки клиента на HTTP-транспорт:

```rust
use neva::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt
            .with_http(|http| http
                .bind("127.0.0.1:3000")));

    client.connect().await?;

    // Call tools, read resources, etc.

    client.disconnect().await
}
```

## Конфигурация HTTP по умолчанию {#default-http-configuration}

Для быстрого старта используйте [`with_default_http()`](https://docs.rs/neva/latest/neva/client/options/struct.McpOptions.html#method.with_default_http), который подключается к `127.0.0.1:3000` с конечной точкой `/mcp` по умолчанию:

```rust
let mut client = Client::new()
    .with_options(|opt| opt.with_default_http());
```

## TLS / HTTPS {#tls--https}

Для подключения к HTTPS-серверу настройте TLS на клиенте:

```rust
let mut client = Client::new()
    .with_options(|opt| opt
        .with_http(|http| http
            .bind("localhost:7878")
            .with_tls(|tls| tls
                .with_certs_verification(false)))); // Disable for self-signed certs
```

:::warning
Отключение проверки сертификатов (`with_certs_verification(false)`) предназначено только для локальной разработки.
В продакшене всегда используйте корректно подписанный сертификат и не отключайте проверку.
:::

## Аутентификация по токену Bearer {#bearer-token-authentication}

Если MCP-сервер требует JWT-аутентификацию, прикрепите токен Bearer с помощью [`with_auth()`](https://docs.rs/neva/latest/neva/client/options/http/struct.HttpClient.html#method.with_auth):

```rust
const ACCESS_TOKEN: &str = "eyJhbGci..."; // Your JWT bearer token

let mut client = Client::new()
    .with_options(|opt| opt
        .with_http(|http| http
            .bind("localhost:7878")
            .with_auth(ACCESS_TOKEN)));

client.connect().await?;
```

Токен отправляется в заголовке `Authorization: Bearer <token>` при каждом запросе.

:::tip Держать токен самому нужно редко
`with_auth` — для токена, который у приложения уже есть. Против сервера,
защищённого сервером авторизации, используйте [OAuth 2.1](./oauth):
`with_oauth(|oauth| oauth)` — и клиент сам обнаружит, зарегистрируется,
авторизуется и обновит токен, отталкиваясь от первого `401`.
:::

## Полный пример: HTTPS + Auth {#full-example-https--auth}

```rust
use neva::prelude::*;

const ACCESS_TOKEN: &str = "eyJhbGci...";

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt
            .with_http(|http| http
                .bind("localhost:7878")
                .with_tls(|tls| tls
                    .with_certs_verification(false))
                .with_auth(ACCESS_TOKEN)));

    client.connect().await?;

    let result = client.tools().call("my_tool", ("input", "value")).await?;
    println!("{:?}", result.content);

    client.disconnect().await
}
```

## Обучение на примерах {#learn-by-example}

* [MRTR-клиент](https://github.com/RomanEmreis/neva/tree/main/examples/mrtr/client) — цикл раундов от начала до конца
* [HTTP-клиент (корневые каталоги)](https://github.com/RomanEmreis/neva/tree/main/examples/roots/client)
* [Клиент сэмплирования](https://github.com/RomanEmreis/neva/tree/main/examples/sampling/client)
* [OAuth-клиент](https://github.com/RomanEmreis/neva/tree/main/examples/oauth-client) — весь поток авторизации внутри `connect()`
