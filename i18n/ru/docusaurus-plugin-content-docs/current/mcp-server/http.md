---
sidebar_position: 8
---

# HTTP-транспорт

Помимо `stdio`, Neva поддерживает **потоковый HTTP**-транспорт для удалённых подключений к MCP-серверу.

Эта страница описывает **HTTP-сервер по умолчанию**, построенный на фреймворке [Volga](https://docs.rs/volga). Он включается флагами `server-full` или `http-server-volga` и не требует дополнительной настройки с вашей стороны.

Если вам нужно разместить MCP-эндпоинт на другом HTTP-стеке — `axum`, `hyper`, `actix-web` или произвольном адаптере, — см. раздел [Свой HTTP-стек](./custom-http). Оба варианта используют одну и ту же конфигурацию `with_http(...)`, JWT-аутентификацию и проверки ролей/прав, описанные ниже.

## Транспорт не хранит состояние {#the-transport-is-stateless}

В [MCP 2026-07-28](../spec-2026-07-28.md#stateless-http-transport)
транспорт работает только по схеме «запрос — ответ»:

* Нет `Mcp-Session-Id` в протоколе и нет `DELETE` сессии.
* Нет отдельного SSE-потока `GET` — серверные уведомления едут на запросе
  [`subscriptions/listen`](./subscriptions), который клиент открывает сам.
* Каждый запрос несёт заголовок `MCP-Protocol-Version`, а также обязательные
  ключи `_meta` с версией протокола и возможностями клиента.
* Заголовки маршрутизации (`Mcp-Method`, `Mcp-Name`, `Mcp-Param-{name}`)
  обязаны совпадать с телом запроса, иначе запрос отклоняется с
  `HeaderMismatch` (`-32020`) и HTTP `400`.

`POST` получает ответ `text/event-stream` в трёх случаях:

| Какой `POST` | Что несёт поток |
|---|---|
| В его `_meta` есть `io.modelcontextprotocol/logLevel` | уведомления [журнала](./logging) этого запроса, а следом — его ответ |
| В его `_meta` есть `progressToken` | уведомления [прогресса](./progress) этого запроса, а следом — его ответ |
| Это запрос [`subscriptions/listen`](./subscriptions) | подтверждение, затем каждое уведомление, допускаемое фильтром, пока поток не завершится |

Все остальные `POST` получают один JSON-объект.

:::note Под флагом `legacy-spec`
Возвращается транспорт с сессиями: `Mcp-Session-Id`, `DELETE` сессии и
SSE-потоки `GET` с воспроизведением по `Last-Event-ID` — сессия держит
столько потоков одновременно, сколько откроет клиент, у каждого свой курсор.
См. [Легаси-спецификация → Одновременные
SSE-потоки](../legacy-spec#concurrent-sse-streams).
:::

## Запуск нескольких экземпляров {#running-more-than-one-instance}

Поскольку транспорт не хранит состояние, multi round-trip запрос может
попасть на любой экземпляр — поэтому, как только экземпляров больше одного,
общие ресурсы становятся обязательными:

```rust
App::new()
    // Without this, cross-instance retries cannot decrypt `requestState`.
    // neva warns at startup if it is missing.
    .with_request_state_secret(std::env::var("MCP_STATE_SECRET").unwrap().as_bytes())
    // Without this, a lost-response retry re-runs the handler and
    // double-fires `on_commit`. The default store is per-process.
    .with_request_state_store(my_redis_store)
    // Without this, a subscriber on one instance never hears about a
    // mutation that happened on another.
    .with_notification_bus(my_redis_bus)
    .with_options(|opt| opt.with_default_http())
    .run()
    .await;
```

| Настройка | От чего защищает |
|---|---|
| [`with_request_state_secret`](../spec-2026-07-28.md#deployment-must-do-for-multi-instance-http) | Повтор MRTR на другом экземпляре не может расшифровать свой `requestState` |
| `with_request_state_store` | Повтор из-за потерянного ответа заново выполняет обработчик и дублирует `on_commit` |
| [`with_notification_bus`](./subscriptions#running-more-than-one-instance) | Поток [подписки](./subscriptions), живущий на одном экземпляре, пропускает то, что произвёл другой |

Если один и тот же `with_request_state_secret` делят несколько сервисов,
добавьте
[`with_request_state_audience`](../spec-2026-07-28.md#binding-state-to-the-service),
чтобы состояние, выпущенное одним, не принималось остальными.

Что именно защищает секрет и как его ротировать — см.
[Обязательный минимум для развёртывания на нескольких экземплярах](../spec-2026-07-28.md#deployment-must-do-for-multi-instance-http).

## Базовая настройка {#basic-setup}

Для запуска сервера на потоковом HTTP используйте [`with_http()`](https://docs.rs/neva/latest/neva/app/options/struct.McpOptions.html#method.with_http) в параметрах:

```rust
use neva::prelude::*;

#[tokio::main]
async fn main() {
    App::new()
        .with_options(|opt| opt
            .with_http(|http| http
                .bind("127.0.0.1:3000")))
        .run()
        .await;
}
```

Это запустит HTTP-сервер на `127.0.0.1:3000` с конечной точкой `/mcp` по умолчанию.

## Кастомная конечная точка {#custom-endpoint}

Путь конечной точки MCP можно изменить с помощью [`with_endpoint()`](https://docs.rs/neva/latest/neva/transport/struct.HttpServer.html#method.with_endpoint):

```rust
App::new()
    .with_options(|opt| opt
        .with_http(|http| http
            .bind("127.0.0.1:3000")
            .with_endpoint("/my-mcp")))
    .run()
    .await;
```

## Конфигурация HTTP по умолчанию {#default-http-configuration}

Для быстрого старта используйте [`with_default_http()`](https://docs.rs/neva/latest/neva/app/options/struct.McpOptions.html#method.with_default_http), который привязывается к `127.0.0.1:3000` с конечной точкой по умолчанию:

```rust
App::new()
    .with_options(|opt| opt.with_default_http())
    .run()
    .await;
```

## Защита от DNS-rebinding {#dns-rebinding-protection}

Сервер на loopback доступен любой странице, которую откроет браузер:
достаточно направить `evil.example.com` на `127.0.0.1` — и браузер
подключится. Запрос при этом действительно локальный; выдаёт атаку *имя*, по
которому к серверу обратились. Поэтому neva проверяет `Origin` и `Host` и
отвечает `403 Forbidden` ещё до чтения тела запроса.

**По умолчанию ничего вызывать не нужно.** При привязке к loopback сервер
принимает только loopback-имена — `localhost`, что угодно из `127.0.0.0/8`,
`[::1]` — на любом порту. При привязке к чему-то другому он принимает всё,
потому что имена, по которым развёртывание правомерно доступно, отсюда
неизвестны: за прокси `Host` — это то, что перешлёт прокси.

Считается ли адрес loopback, решается так же, как `std` читает строку привязки,
поэтому IPv6 без скобок тоже работает: `bind("::1:3000")` слушает `[::1]:3000`
и получает политику loopback. Скобки всё же лучше ставить — `[::1]:3000` говорит
сам за себя, не полагаясь на правило последнего двоеточия.

`Origin` с userinfo сопоставляется по настоящему хосту, а не по имени перед
`@`: у `https://app.example.com:8443@evil.com` хост — `evil.com`.

Развёртывание, которое свои имена *знает*, объявляет их через
[`with_allowed_origins()`](https://docs.rs/neva/latest/neva/transport/struct.HttpServer.html#method.with_allowed_origins):

```rust
let http = HttpServer::new("0.0.0.0:3000")
    .with_allowed_origins(["https://mcp.example.com", "https://app.example.com"]);

App::new()
    .with_options(|opt| opt.set_http(http))
    .run()
    .await;
```

### Что означает запись в списке {#what-an-entry-means}

| Запись | Чему соответствует `Origin` |
|---|---|
| `https://app.example.com` | этой схеме, хосту **и** порту (отсутствующий порт означает порт по умолчанию для схемы) |
| `app.example.com` | этому хосту на любой схеме и любом порту |
| `app.example.com:8443` | этому хосту на любой схеме, но только на этом порту |

Предпочитайте полный origin. Голый хост доверяет всему, что отдаётся под
этим именем, включая то, что висит на другом порту, — доверие к приложению
не должно означать доверия ко всему остальному на его хосте.

`Host` в любом случае сверяется по имени хоста со всеми записями: он
говорит, куда запрос пришёл, а не кто его отправил, схемы не несёт, а за
прокси его порт — дело прокси. Сравнение везде регистронезависимое, loopback
принимается всегда, а запрос без обоих заголовков не трогают — он не от
браузера, а без имени никакого rebinding не бывает.

### Как отключить проверку {#turning-the-gate-off}

```rust
// A tunnel terminates the browser-facing name and forwards here.
let http = HttpServer::new("127.0.0.1:3000").allow_any_origin();
```

[`allow_any_origin()`](https://docs.rs/neva/latest/neva/transport/struct.HttpServer.html#method.allow_any_origin)
имеет смысл только при привязке к loopback, где проверка включена по
умолчанию. Прибегайте к нему, когда имя уже проверяет что-то перед сервером,
а не чтобы заглушить `403`, причину которого не прочитали: этот `403` —
и есть работающая защита.

:::note Работает с любым HTTP-движком
Проверка живёт в ядре транспорта, а не в адаптере Volga, поэтому
[свой HTTP-стек](./custom-http) получает её же — и политика переживает
`with_engine(...)`, поскольку это свойство развёртывания, а не фреймворка,
который его обслуживает.
:::

## TLS {#tls}

Для включения HTTPS настройте TLS с помощью метода [`with_tls()`](https://docs.rs/neva/latest/neva/transport/struct.HttpServer.html#method.with_tls):

```rust
let http = HttpServer::new("localhost:7878")
    .with_tls(|tls| tls
        .with_dev_cert(DevCertMode::Auto));

App::new()
    .with_options(|opt| opt.set_http(http))
    .run()
    .await;
```

[`DevCertMode::Auto`](https://docs.rs/neva/latest/neva/transport/http/enum.DevCertMode.html) автоматически генерирует самоподписанный сертификат для локальной разработки.
В продакшене используйте собственный сертификат и файл ключа.

## JWT-аутентификация {#jwt-authentication}

Neva поддерживает **аутентификацию по токену Bearer** через JWT для HTTP-транспорта.

Для включения используйте [`with_auth()`](https://docs.rs/neva/latest/neva/transport/struct.HttpServer.html#method.with_auth) внутри `with_http()`:

```rust
let secret = std::env::var("JWT_SECRET")
    .expect("JWT_SECRET must be set");

App::new()
    .with_options(|opt| opt
        .with_http(|http| http
            .with_auth(|auth| auth
                .validate_exp(false)
                .with_aud(["my-service"])
                .with_iss(["my-issuer"])
                .set_decoding_key(secret.as_bytes()))))
    .run()
    .await;
```

### Параметры конфигурации аутентификации {#auth-configuration-options}

| Метод | Описание |
|-------|----------|
| `set_decoding_key()` | HMAC-секрет, которым подписаны токены (`HS256`, `HS384`, `HS512`) |
| `with_decoding_key()` | Любой [`DecodingKey`](https://docs.rs/neva/latest/neva/auth/struct.DecodingKey.html): HMAC-секрет или публичная половина пары ключей RSA, EC или Ed25519, из PEM или JSON Web Key — см. [Публичный ключ](#a-public-key) |
| `with_alg()` | Принимаемые алгоритмы подписи. Первый вызов **заменяет** `HS256` по умолчанию, последующие добавляют к нему |
| `with_aud()` | Принимаемые значения audience токена |
| `with_iss()` | Принимаемые значения issuer токена. Токен без `iss` отклоняется |
| `validate_exp()` | Проверять ли срок действия токена (по умолчанию `true`) |
| `require_https()` | Отклоняет ли конечная точка MCP голый HTTP от узла, который не является loopback (по умолчанию `true`) — см. [Голый HTTP за прокси](#plain-http-behind-a-proxy) |

Ключ, чьё семейство не подходит к принимаемым алгоритмам — скажем, EC-ключ при
`HS256` по умолчанию, — останавливает старт сервера, а не отклоняет потом каждый
токен. То же делает пустой HMAC-секрет — обычный признак переменной окружения,
которая задана, но пуста: `set_decoding_key` с ним останавливает `App::run` с
ошибкой. Чтобы обработать такой случай на месте вызова, соберите ключ сами:
`DecodingKey::try_from_secret` возвращает ошибку для пустого секрета, тогда как
`DecodingKey::from_secret` паникует.

### Голый HTTP за прокси {#plain-http-behind-a-proxy}

С включённой аутентификацией конечная точка MCP принимает запросы по HTTPS.
Запрос по голому HTTP от узла, который не является loopback, отклоняется ещё до
чтения токена: `400 Bad Request` с
`WWW-Authenticate: Bearer error="invalid_request", error_description="HTTPS required"`.
Сервер, который сам терминирует TLS ([`with_tls`](#tls)), не отклоняется никогда,
как и loopback-узел, так что для локальной разработки ничего делать не нужно.

Если TLS заканчивается *перед* сервером, каждый запрос приходит по голому HTTP
с адреса того, кто его терминировал: обратного прокси или ingress, sidecar'а
service mesh или опубликованного порта контейнера, который достаётся серверу со
шлюза bridge-сети, а не с loopback. Там проверку нужно выключить:

```rust compile
use neva::prelude::*;

#[tokio::main]
async fn main() {
    let secret = std::env::var("JWT_SECRET")
        .expect("JWT_SECRET must be set");

    App::new()
        .with_options(|opt| opt
            .with_http(|http| http
                .bind("0.0.0.0:3000")
                .with_auth(|auth| auth
                    .set_decoding_key(secret.as_bytes())
                    // TLS ends at the ingress
                    .require_https(false))))
        .run()
        .await;
}
```

Сервер не читает `X-Forwarded-Proto`, поэтому с выключенной проверкой он
примет токен от любого узла, который до него дотянется. Никогда не выключайте
её на сервере, доступном напрямую по голому HTTP. Проверяется только конечная
точка MCP: [документ метаданных](./oauth#publishing-the-metadata-document)
отвечает в любом случае.

:::note Две настройки с именем `require_https`
Эта решает, что сервер **принимает**. Та, что в `with_client_config`
OAuth-конфигурации, решает, с каких URL сервер **забирает** ключи issuer'а, —
см. [Локальный issuer для разработки](./oauth#a-local-development-issuer).
:::

### Публичный ключ {#a-public-key}

Сервер авторизации подписывает токены закрытым ключом и публикует публичную
половину. Если сервер не может её забрать — до issuer'а нет вообще никакого
маршрута, — поставляйте публичный ключ вместе с развёртыванием и проверяйте им
напрямую:

```rust compile
use neva::{prelude::*, auth::{Algorithm, DecodingKey}};

#[tokio::main]
async fn main() {
    // the issuer's public key, shipped with the deployment
    let key = DecodingKey::from_pem_file("/etc/mcp/issuer.pem");

    App::new()
        .with_options(|opt| opt
            .with_http(|http| http
                .with_auth(|auth| auth
                    .with_decoding_key(key)
                    .with_alg(Algorithm::ES256)
                    .with_iss(["https://auth.example.com"])
                    .with_aud(["https://mcp.example.com/mcp"]))))
        .run()
        .await;
}
```

`DecodingKey::from_jwk(..)` принимает вместо PEM-файла одну запись из JWKS
issuer'а. В обоих случаях ключ не следует за ротациями issuer'а: сменил issuer
ключ — перезапускайте сервер с новым. Если набор ключей можно забрать хоть с
*какого-то* URL, [режим OAuth с `with_jwks_uri`](./oauth#an-issuer-the-server-cannot-reach)
следит за ротациями сам. Статический ключ и режим OAuth исключают друг друга:
сервер, у которого настроено и то и другое, не стартует.

## Управление доступом на основе ролей {#role-based-access-control}

После настройки аутентификации можно ограничить доступ к отдельным инструментам, запросам и ресурсам с помощью атрибутов `roles`, `permissions` и `scopes`:

```rust compile
use neva::prelude::*;

/// Accessible to everyone
#[tool]
async fn public_tool(name: String) {
    tracing::info!("Running public tool for {name}");
}

/// Only accessible to users with the "admin" role
#[tool(roles = ["admin"])]
async fn admin_tool(name: String) {
    tracing::info!("Running admin tool for {name}");
}

/// Only accessible to users with the "admin" role and "read" permission
#[prompt(roles = ["admin"], permissions = ["read"])]
async fn restricted_prompt(topic: String) -> PromptMessage {
    PromptMessage::user()
        .with(format!("Restricted topic: {topic}"))
}

/// Only accessible to users with the "read" permission
#[resource(uri = "res://restricted/{name}", permissions = ["read"])]
async fn restricted_resource(uri: Uri, name: String) -> (String, String) {
    (uri.to_string(), name)
}

/// Only accessible with a token granting both scopes
#[tool(scopes = ["notes:read", "notes:write"])]
async fn edit_note(id: String, text: String) -> String {
    format!("note {id}: {text}")
}
```

Роли, права и scope'ы читаются из claims токена. Достаточно любой одной из
перечисленных ролей или прав, а вызывающему, у которого нет ни одной, отказывают
с `InvalidParams` (-32602). Scope — выдача, которую вызывающий может расширить,
поэтому нужны **все** перечисленные scope'ы, а токену, которому не хватает
хотя бы одного, отвечают `403` с вызовом `insufficient_scope`, по которому
клиент может переавторизоваться, — см.
[Роли, права и scope'ы](./oauth#roles-permissions-and-scopes).

Обработчик читает те же claims через [`ctx.claims()`](./oauth#who-is-calling).

:::tip Токены от сервера авторизации
Статический ключ подходит развёртыванию, которое само выпускает JWT или держит
у себя публичный ключ issuer'а. Чтобы проверять токены, выпущенные провайдером
OAuth 2.1 / OIDC, по его JWKS — следуя за ротациями ключей, с документом
метаданных RFC 9728 и вызовом `401`, по которому клиенты его находят, — см.
[OAuth 2.1](./oauth). Проверки выше работают одинаково в обоих случаях.
:::

## Блокирующий запуск {#blocking-runner}

Для сценариев, где необходима синхронная точка входа (например, встраивание в неасинхронный контекст), вместо `.run().await` можно использовать [`run_blocking()`](https://docs.rs/neva/latest/neva/app/struct.App.html#method.run_blocking):

```rust
fn main() {
    App::new()
        .with_options(|opt| opt.with_default_http())
        .run_blocking();
}
```

## Остановка сервера {#stopping-the-server}

Оба варианта запуска останавливаются по `SIGINT` / `SIGTERM` без всякой
настройки. Чтобы остановить сервер из собственного кода — из теста или из
сервиса, который сам управляет своим жизненным циклом, — см.
[Корректная остановка](./shutdown).

## Тестирование с MCP Inspector {#testing-with-mcp-inspector}

Для тестирования потокового HTTP-сервера через [MCP Inspector](https://github.com/modelcontextprotocol/inspector) сначала запустите сервер:

```bash
cargo run
```

Затем откройте Inspector и подключитесь к `http://127.0.0.1:3000/mcp`.

## Обучение на примерах {#learn-by-example}

* [HTTP-сервер](https://github.com/RomanEmreis/neva/tree/main/examples/http)
* [Защищённый сервер с JWT-аутентификацией](https://github.com/RomanEmreis/neva/tree/main/examples/protected-server)
* [Сервер-ресурс OAuth 2.1](https://github.com/RomanEmreis/neva/tree/main/examples/oauth-server)
* [Сервер сэмплирования с TLS](https://github.com/RomanEmreis/neva/tree/main/examples/sampling/server)
* [Свой HTTP-стек (axum)](https://github.com/RomanEmreis/neva/tree/main/examples/axum)
* [Свой HTTP-стек (hyper)](https://github.com/RomanEmreis/neva/tree/main/examples/hyper)
* [Свой HTTP-стек (actix-web)](https://github.com/RomanEmreis/neva/tree/main/examples/actix)
