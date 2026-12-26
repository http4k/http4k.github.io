# MCP SDK: Servers


A server combines the MCP protocol, a set of capabilities, optional security, and a server or serverless backend. Any http4k server backend that supports SSE can run it (see [servers](/ecosystem/http4k/reference/servers)).





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.model.McpEntity
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.protocol.ServerProtocolCapability.ToolsChanged
import org.http4k.ai.mcp.protocol.Version
import org.http4k.ai.mcp.server.security.OAuthMcpSecurity
import org.http4k.core.Uri
import org.http4k.routing.bind
import org.http4k.routing.mcp
import org.http4k.server.Helidon
import org.http4k.server.asServer

object ServerStreamingExample {
    @JvmStatic
    fun main() {
        // call the correct protocol method here - there are 5 to choose from!
        val mcpServer = mcp(
            // give the server an identity
            ServerMetaData(McpEntity.of("http4k MCP Server"), Version.of("1.0.0"), ToolsChanged),

            // insert a security implementation
            OAuthMcpSecurity(Uri.of("https://oauth-server"), Uri.of("https://mcp-server/mcp")) { it == "my_oauth_token" },

            // bind server capabilities here ...
            toolDefinitionFor("David") bind diaryToolHandler,
            promptReference bind completionHandler,
            websiteResource bind getLinksResourceHandler,
            prompt bind greetingPromptHandler
        )

        // simply start it up!
        mcpServer.asServer(Helidon(3002)).start()
    }
}
```



A backend without SSE support can serve the same capabilities as plain request and response, over JSON:





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.model.McpEntity
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.protocol.ServerProtocolCapability.ToolsChanged
import org.http4k.ai.mcp.protocol.Version
import org.http4k.ai.mcp.server.security.NoMcpSecurity
import org.http4k.routing.bind
import org.http4k.routing.mcpHttpNonStreaming
import org.http4k.server.SunHttp
import org.http4k.server.asServer

object ServerNonstreamingExample {
    @JvmStatic
    fun main() {
        // this protocol version does not support SSE connections.
        val mcpServer = mcpHttpNonStreaming(
            ServerMetaData(McpEntity.of("http4k MCP Server"), Version.of("1.0.0"), ToolsChanged),
            NoMcpSecurity,
            toolDefinitionFor("David") bind diaryToolHandler,
        )

        // simply start it up on any server you like!
        mcpServer.asServer(SunHttp(3002)).start()
    }
}
```



## Configuration

You can configure these features of the server. The main SDK is simple to use, so for some of them you must go down one level:

- Security: Basic, Bearer, API key, OAuth that the server discovers ([specification](https://modelcontextprotocol.info/specification/draft/basic/authorization)), or your own.
- Session validation, with `SessionProvider`: make sure that the client is authenticated to read the contents of the session.
- Event store, with `SessionEventStore`: store MCP event streams, and resume them with the SSE `Last-Event-ID` header.
- Event tracking, with `SessionEventTracking`: give each event a unique ID, to track the progress of the event stream.
- Origin validation, with `Filter` and `SseFilter`: allow only the origins that you set, to stop DNS rebinding attacks.

## DNS rebinding attacks

An MCP server that uses HTTP streaming or SSE must validate the `Origin` header. Without this, a DNS rebinding attack can let a malicious website talk to your server: the attacker changes the IP address after the first DNS lookup, and can get past the same-origin policy. To validate the origin, attach an HTTP `Filter` and an `SseFilter` to the `PolyHandler` that the `mcpXXX()` call returns.

The SDK has filters that do this:





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.model.McpEntity
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.protocol.ServerProtocolCapability.ToolsChanged
import org.http4k.ai.mcp.protocol.Version
import org.http4k.ai.mcp.server.security.BearerAuthMcpSecurity
import org.http4k.core.Method.DELETE
import org.http4k.core.Method.GET
import org.http4k.core.Method.POST
import org.http4k.core.then
import org.http4k.filter.AnyOf
import org.http4k.filter.CorsAndRebindProtection
import org.http4k.filter.CorsPolicy
import org.http4k.filter.OriginPolicy
import org.http4k.filter.PolyFilters
import org.http4k.filter.ServerFilters
import org.http4k.routing.bind
import org.http4k.routing.mcp
import org.http4k.server.Helidon
import org.http4k.server.asServer

fun main() {
    val mcpServer = mcp(
        ServerMetaData(McpEntity.of("http4k MCP Server"), Version.of("1.0.0"), ToolsChanged),
        BearerAuthMcpSecurity { it == "my_bearer_token" },
        toolDefinitionFor("David") bind diaryToolHandler,
    )

    // Define a CORS policy to protect against cross-origin requests and DNS rebinding attacks
    val corsPolicy = CorsPolicy(
        OriginPolicy.AnyOf("foo.com", "localhost"),
        listOf("allowed-header"), listOf(GET, POST, DELETE)
    )

    PolyFilters.CorsAndRebindProtection(corsPolicy)
        .then(mcpServer)
        .asServer(Helidon(3002)).start()
}
```



## Serverless

You can bind MCP capabilities to [http4k Serverless](/ecosystem/http4k/reference/serverless) functions. Use the HTTP protocol in non-streaming mode, which is a plain `HttpHandler`.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.model.McpEntity
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.protocol.Version
import org.http4k.ai.mcp.server.security.NoMcpSecurity
import org.http4k.routing.bind
import org.http4k.routing.mcpHttpNonStreaming
import org.http4k.serverless.ApiGatewayV2LambdaFunction
import org.http4k.serverless.AppLoader

// This function is an AWS Lambda function.
class McpLambdaFunction : ApiGatewayV2LambdaFunction(AppLoader {
    mcpHttpNonStreaming(
        ServerMetaData(McpEntity.of("http4k mcp over serverless"), Version.of("0.1.0")),
        NoMcpSecurity,
        toolDefinitionFor("David") bind diaryToolHandler
    )
})
```



## Other transports

http4k MCP also supports the WebSocket and JSON-RPC transports.

### WebSocket server





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.ToolResponse
import org.http4k.ai.mcp.model.Content.Text
import org.http4k.ai.mcp.model.Tool
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.server.security.NoMcpSecurity
import org.http4k.routing.bind
import org.http4k.routing.mcpWebsocket
import org.http4k.server.Helidon
import org.http4k.server.asServer

object WebsocketServerExample {
    @JvmStatic
    fun main() {
        // Create a WebSocket-based MCP server
        // Provides full-duplex communication over a single connection
        val server = mcpWebsocket(
            ServerMetaData("WebSocket MCP Server", "1.0.0"),
            NoMcpSecurity,
            Tool("ping", "Ping the server") bind {
                ToolResponse.Ok(Text("pong"))
            }
        )

        // WebSocket endpoint is available at /ws
        server.asServer(Helidon(3001)).start()
    }
}
```



### JSON-RPC server





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.ToolResponse
import org.http4k.ai.mcp.model.Content.Text
import org.http4k.ai.mcp.model.Tool
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.server.security.NoMcpSecurity
import org.http4k.routing.bind
import org.http4k.routing.mcpJsonRpc
import org.http4k.server.SunHttp
import org.http4k.server.asServer

object JsonrpcServerExample {
    @JvmStatic
    fun main() {
        // Create a pure JSON-RPC based MCP server
        // Accepts standard JSON-RPC 2.0 messages
        val server = mcpJsonRpc(
            ServerMetaData("JSON-RPC MCP Server", "1.0.0"),
            NoMcpSecurity,
            Tool("echo", "Echo the input") bind {
                ToolResponse.Ok(Text("Echo received"))
            }
        )

        // JSON-RPC endpoint is available at /jsonrpc
        server.asServer(SunHttp(3001)).start()
    }
}
```



