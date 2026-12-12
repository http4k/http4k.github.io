# WebSockets


**http4k** provides WebSocket support using a simple, consistent, typesafe, and testable API on supported server
backends.

WebSocket communication consists of a few main concepts:

### WsMessage

As per the **http4k** ethos, an immutable message object providing duplex communication between the server to the
connected client. [Lenses](/ecosystem/http4k/concepts/lens/) can be used to provide typesafe object marshalling with WsMessages.

### WebSocket





```kotlin
interface Websocket {
    fun send(message: WsMessage)
    fun close(status: WsStatus = NORMAL)
    fun onError(fn: (Throwable) -> Unit)
    fun onClose(fn: (WsStatus) -> Unit)
    fun onMessage(fn: (WsMessage) -> Unit)
}
```



An interface representing the available server callback API to the WebSocket channel. WebSocket objects can `send()`
WsMessages to the client, or react to incoming events by binding behaviour with `onMessage()`, `onError()` or
`onClose()`.

### WsConsumer





```kotlin
typealias WsConsumer = (Websocket) -> Unit
```



The primary callback received when an WebSocket server is connected to a client. API user behaviour is configured here.

### WsHandler





```kotlin
typealias WsHandler = (Request) -> WsResponse
```



Provides the route mapping of an [HTTP Request](/ecosystem/http4k/concepts/http/) to a particular WsResponse (which contains a WsConsumer).

### WsFilter





```kotlin
fun interface WsFilter : (WsHandler) -> WsHandler
```



Applies decoration to a matched WsHandler before it is invoked. WsFilters can be used to apply tangental effects to the
matched WsHandler such as logging/security, or to modify the incoming [HTTP Request](/ecosystem/http4k/concepts/http/).

### RoutingWsHandler





```kotlin
class RoutingWsHandler(
    routes: List<RouteMatcher<WsResponse, WsFilter>>
) : RoutingHandler<WsResponse, WsFilter, RoutingWsHandler>(routes, ::RoutingWsHandler)
```



Applies the route matching functionality when requests for WebSocket connections are received by the server. `websockets()`
combines routes into one handler, and `withBasePath()` and `withFilter()` return a copy with a base path or a filter added.

