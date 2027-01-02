# Core: Filters


A filter adds processing to a request or a response. In http4k, a filter is:





```kotlin
fun interface Filter : (HttpHandler) -> HttpHandler
```



Filters compose with `then()` into stacks of behaviour, which you can put in front of any `HttpHandler`. This example adds Basic Auth and latency reports to a service:





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.core.Filter
import org.http4k.core.HttpHandler
import org.http4k.core.Request
import org.http4k.core.Response
import org.http4k.core.Status.Companion.OK
import org.http4k.core.then
import org.http4k.filter.ServerFilters

val filterHandler = { _: Request -> Response(OK) }

val myFilter = Filter { next: HttpHandler ->
    { request: Request ->
        val start = System.currentTimeMillis()
        val response = next(request)
        val latency = System.currentTimeMillis() - start
        println("I took $latency ms")
        response
    }
}
val latencyAndBasicAuth: Filter = ServerFilters.BasicAuth("my realm", "user", "password").then(myFilter)
val filterApp: HttpHandler = latencyAndBasicAuth.then(filterHandler)
```



The `http4k-core` module has filters for server and client `HttpHandlers`. They cover:

- Request tracing headers (x-b3-traceid etc)
- Basic Auth
- Cache Control
- CORS
- Cookie handling
- Compression and decompression
- Cross-cutting concerns such as logging and exception handling
- Debugging requests and responses

The `org.http4k.filter` package has the full list.

## Compression

From version 6.64.0.0, the `Compression` and `Decompression` filters agree a content encoding with the other side, through the `accept-encoding` and `content-encoding` headers. They choose from the `ContentEncoding`s you give them, in your order of preference. `http4k-core` has `ContentEncoding.Gzip()` and `ContentEncoding.Deflate()`. The [http4k-compression](/ecosystem/http4k/reference/compression/) module has Brotli and Zstandard.

- On a server, `ServerFilters.Compression` decompresses requests and compresses responses. To limit which responses it compresses, use `shouldCompress`, for example with `compressibleContentTypes(...)`.
- On a client, `ClientFilters.Compression` compresses requests and decompresses responses. `ClientFilters.Decompression` only decompresses responses.

`maxDecompressedSize` sets the largest size that decompression can make.





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.core.ContentEncoding
import org.http4k.core.ContentType.Companion.TEXT_PLAIN
import org.http4k.core.Deflate
import org.http4k.core.Gzip
import org.http4k.core.Method.GET
import org.http4k.core.Request
import org.http4k.core.Response
import org.http4k.core.Status.Companion.OK
import org.http4k.core.then
import org.http4k.core.with
import org.http4k.filter.ClientFilters
import org.http4k.filter.ServerFilters
import org.http4k.filter.compressibleContentTypes
import org.http4k.lens.Header

fun main() {
    // encodings are offered in order of server preference
    val server = ServerFilters.Compression(
        ContentEncoding.Gzip(),
        ContentEncoding.Deflate(),
        shouldCompress = compressibleContentTypes(TEXT_PLAIN)
    ).then { Response(OK).with(Header.CONTENT_TYPE of TEXT_PLAIN).body("hello world ".repeat(100)) }

    val raw = server(Request(GET, "/").header("accept-encoding", "deflate"))
    println(raw.header("content-encoding"))

// Produces:
//    deflate

    // asks for gzip and decompresses the response
    val client = ClientFilters.Decompression(ContentEncoding.Gzip()).then(server)
    println(client(Request(GET, "/")).bodyString().length)

// Produces:
//    1200
}
```



## Testing





```kotlin
package content.ecosystem.http4k.reference.core

import com.natpryce.hamkrest.and
import com.natpryce.hamkrest.assertion.assertThat

import org.http4k.core.Filter
import org.http4k.core.HttpHandler
import org.http4k.core.Method.GET
import org.http4k.core.Request
import org.http4k.core.Response
import org.http4k.core.Status.Companion.OK
import org.http4k.core.then
import org.http4k.hamkrest.hasHeader
import org.http4k.hamkrest.hasStatus
import org.junit.jupiter.api.Test

val AddLatency = Filter { next ->
    {
        next(it).header("x-extra-header", "some value")
    }
}

class FilterTest {
    @Test
    fun `adds a special header`() {
        val handler: HttpHandler = AddLatency.then { Response(OK) }
        val response: Response = handler(Request(GET, "/echo/my+great+message"))
        assertThat(response, hasStatus(OK).and(hasHeader("x-extra-header", "some value")))
    }
}
```



