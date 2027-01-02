# Core: Websockets


http4k models websockets in the same way as HTTP endpoints. They are simple to write and to test, and they get typesafety from lenses. Websocket communication has three main concepts:

1. `WsHandler`, a typealias: `WsHandler = (Request) -> WsResponse`. It matches an HTTP request to a websocket.
1. `WsConsumer`, a typealias: `WsConsumer = (WebSocket) -> Unit`. http4k calls it when a websocket connects, so that your code can react to events from that websocket.
1. `WsMessage`, a message that a websocket sends or receives. It can use the Lens API for typesafety, as other http4k entities do. Like the http4k HTTP messages, a `WsMessage` is an immutable data class.

Websocket routing has an API that is like the HTTP routing API. When you construct a websocket, the dynamic parts of the upgrade request are available:





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.core.Request
import org.http4k.lens.Path
import org.http4k.lens.string
import org.http4k.routing.websocket.bind
import org.http4k.routing.websockets
import org.http4k.websocket.Websocket
import org.http4k.websocket.WsHandler
import org.http4k.websocket.WsMessage
import org.http4k.websocket.WsResponse

class Wrapper(val value: String)

val body = WsMessage.string().map(::Wrapper, Wrapper::value).toLens()

val nameLens = Path.of("name")

val ws: WsHandler = websockets(
    "/hello" bind websockets(
        "/{name}" bind { req: Request ->
            WsResponse { ws: Websocket ->
                val name = nameLens(req)
                ws.send(WsMessage("hello $name"))
                ws.onMessage {
                    val received = body(it)
                    ws.send(body(received))
                }
                ws.onClose {
                    println("closed")
                }
            }
        }
    )
)
```



## Serving

Combine a `WsHandler` with an `HttpHandler` into a `PolyHandler` with the `poly()` DSL. Then mount it in a supported backend server with `asServer()`:





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.core.Method.GET
import org.http4k.core.Request
import org.http4k.core.Response
import org.http4k.core.Status.Companion.OK
import org.http4k.routing.bind
import org.http4k.routing.bindWs
import org.http4k.routing.poly
import org.http4k.routing.routes
import org.http4k.routing.websockets
import org.http4k.server.Jetty
import org.http4k.server.asServer
import org.http4k.websocket.Websocket
import org.http4k.websocket.WsMessage
import org.http4k.websocket.WsResponse

val polyApp = poly(
    routes(
        "/" bind GET to { r: Request -> Response(OK) }
    ),
    websockets(
        "/ws" bindWs { req: Request ->
            WsResponse { ws: Websocket ->
                ws.send(WsMessage("hello!"))
            }
        }
    )
)
val polyServer = polyApp.asServer(Jetty(9000)).start()
```



## Testing

You can also convert a `WsHandler` to a synchronous `WsClient`. Tests then run fully offline, and they are very fast:





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.core.Method.GET
import org.http4k.core.Request
import org.http4k.testing.testWsClient
import org.http4k.websocket.WsMessage
import org.http4k.websocket.WsStatus

val wsClient = polyApp.testWsClient(Request(GET, "ws://localhost:9000/hello/bob"))

val testWs = run {
    wsClient.send(WsMessage("1"))
    wsClient.close(WsStatus(200, "bob"))

    wsClient.received().take(2).forEach(::println)
}
```



