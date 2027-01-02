# Core


Apart from the Kotlin standard library, the `http4k-core` module has no dependencies. Each topic has its own page:

- [Filters](/ecosystem/http4k/reference/core/filters/) add processing to requests and responses;
- [Routing](/ecosystem/http4k/reference/core/routing/) binds paths to handlers;
- [Lenses](/ecosystem/http4k/reference/core/lenses/) get and set typesafe values on HTTP messages;
- [Static assets](/ecosystem/http4k/reference/core/static-assets/) serves files from the classpath or from a directory;
- [Single page apps](/ecosystem/http4k/reference/core/single-page-apps/) serves an app next to your API routes;
- [Websockets](/ecosystem/http4k/reference/core/websockets/) routes, serves and tests websockets;
- [Message formats](/ecosystem/http4k/reference/core/message-formats/) prints HTTP messages in wire format or as `curl` commands.

## Installation

```kotlin
dependencies {
    
    implementation(platform("org.http4k:http4k-bom:6.61.0.0"))

    implementation("org.http4k:http4k-core")
}
```

## Features

- Immutable versions of the HTTP spec objects, such as `Request`, `Response` and cookies.
- HTTP handler and filter abstractions, which model services as simple, composable functions.
- A [Lens](https://www.schoolofhaskell.com/school/to-infinity-and-beyond/pick-of-the-week/basic-lensing) mechanism for the typesafe destructuring and construction of HTTP messages.
- Typesafe request context operations with lenses.
- Abstractions for servers, clients, JSON message formats, templating, websockets and more.
- `SunHttp`, a very fast development server backend in one line of code.
- Static file serving, with **caching** and **hot reload**.
- Single page app routing for React and similar frameworks. The [how-to guides](/howto/nestable_routes/) have an example.
- Bundled [WebJars](https://www.webjars.org/) routing, which you turn on in one line of code. The [how-to guides](/howto/deploy_webjars/) have an example.
- APIs to **record and replay** HTTP traffic to disk or memory.

## HttpHandlers

In http4k, an HTTP service is a typealias of a simple function:





```kotlin
typealias HttpHandler = (Request) -> Response
```



The idea comes from the Twitter paper ["Your Server as a Function"](https://monkey.org/~marius/funsrv.pdf). In a language like Kotlin, it makes services very flexible, because it takes away almost all of the effort to construct one. Here is the simplest example. You need no special infrastructure to create an `HttpHandler`, and no real HTTP container to exercise it:





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.core.Method
import org.http4k.core.Request
import org.http4k.core.Response
import org.http4k.core.Status.Companion.OK

val simpleHandler = { request: Request -> Response(OK).body("Hello, ${request.query("name")}!") }
val get = Request(Method.GET, "/").query("name", "John Doe")
val response = simpleHandler(get)

val printStatus = println(response.status)
val printBody = println(response.bodyString())
```



<script>
    (function () {
        var core = "/ecosystem/http4k/reference/core/";
        var moved = {
            "#installation-gradle": "#installation",
            "#about": "#features",
            "#filters": "filters/",
            "#compression-from-66400": "filters/#compression",
            "#testing-filters": "filters/#testing",
            "#routers---nestable-path-based-routing": "routing/",
            "#testing-routers": "routing/#testing",
            "#typesafe-parameter-destructuringconstruction-of-http-messages-with-lenses": "lenses/",
            "#code": "lenses/#example",
            "#serving-static-assets": "static-assets/",
            "#single-page-apps": "single-page-apps/",
            "#typesafe-websockets": "websockets/",
            "#request-and-response-tostring": "message-formats/#wire-format",
            "#curl-format": "message-formats/#curl"
        };
        var target = moved[location.hash];
        if (target) location.replace(core + target);
    })();
</script>

