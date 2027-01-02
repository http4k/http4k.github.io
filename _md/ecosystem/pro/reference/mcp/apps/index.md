# MCP SDK: MCP Apps


An MCP app combines a tool and a resource to show a UI that the server renders. When the LLM calls the tool, the client shows the HTML from the resource. Use an app for an interactive dashboard, a form or a visualisation.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.ResourceRequest
import org.http4k.ai.mcp.model.Domain
import org.http4k.ai.mcp.model.apps.Csp
import org.http4k.ai.mcp.model.apps.McpAppResourceMeta
import org.http4k.ai.mcp.model.apps.McpAppVisibility.app
import org.http4k.ai.mcp.model.apps.McpAppVisibility.model
import org.http4k.ai.mcp.model.apps.McpApps
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.protocol.withExtensions
import org.http4k.ai.mcp.server.capability.extension.RenderMcpApp
import org.http4k.ai.mcp.server.security.NoMcpSecurity
import org.http4k.core.Uri
import org.http4k.routing.mcp
import org.http4k.server.Helidon
import org.http4k.server.asServer

object McpAppExample {
    @JvmStatic
    fun main() {
        // Create an MCP App that renders a dashboard UI
        val dashboardApp = RenderMcpApp(
            name = "show_dashboard",
            description = "Display the analytics dashboard",
            uiUri = Uri.of("ui://dashboard"),
            meta = McpAppResourceMeta(
                csp = Csp(connectDomains = listOf(Domain.of("https://api.example.com"))),
                prefersBorder = true
            ),
            toolVisibility = listOf(model, app)
        ) { request: ResourceRequest ->
            // Return HTML content based on the request
            """
            <html>
            <body>
                <h1>Analytics Dashboard</h1>
                <p>Requested: ${request.uri}</p>
            </body>
            </html>
            """.trimIndent()
        }

        // Create the MCP server with Apps extension enabled
        val server = mcp(
            ServerMetaData("Dashboard App", "1.0.0").withExtensions(McpApps),
            NoMcpSecurity,
            dashboardApp
        )

        server.asServer(Helidon(3001)).start()
    }
}
```



The metadata of an app sets its security and permissions:

- The Content Security Policy (CSP) sets the domains that the app can connect to, and load resources and frames from.
- Permissions ask for access to the camera, the microphone, the location or the clipboard.
- Visibility sets who can see the app: the model, the app UI, or both.

## Apps host

`McpAppsHost` is a local HTTP server that runs many MCP apps, for example to test them. It has endpoints to list the apps, read their resources and call their tools.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.apps.McpAppsHost
import org.http4k.ai.mcp.model.apps.McpAppResourceMeta
import org.http4k.ai.mcp.model.apps.McpApps
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.protocol.withExtensions
import org.http4k.ai.mcp.server.capability.extension.RenderMcpApp
import org.http4k.ai.mcp.server.security.NoMcpSecurity
import org.http4k.ai.mcp.testing.McpClientFactory
import org.http4k.core.Uri
import org.http4k.routing.mcp
import org.http4k.server.Helidon
import org.http4k.server.asServer

object McpAppsHostExample {
    @JvmStatic
    fun main() {
        // Create MCP app servers
        val dashboardApp = mcp(
            ServerMetaData("Dashboard", "1.0.0").withExtensions(McpApps),
            NoMcpSecurity,
            RenderMcpApp(
                "show_dashboard",
                "Show dashboard",
                Uri.of("ui://dash"),
                McpAppResourceMeta()
            ) {
                "<h1>Dashboard</h1>"
            }
        )

        val settingsApp = mcp(
            ServerMetaData("Settings", "1.0.0").withExtensions(McpApps),
            NoMcpSecurity,
            RenderMcpApp(
                "show_settings",
                "Show settings",
                Uri.of("ui://settings"),
                McpAppResourceMeta()
            ) {
                "<h1>Settings</h1>"
            }
        )

        // Create host with multiple apps
        // Use McpClientFactory.Test for in-memory testing
        // Use McpClientFactory.Http for remote servers
        val host = McpAppsHost(
            McpClientFactory.Test(dashboardApp),
            McpClientFactory.Test(settingsApp)
        )

        // Start the host server - provides endpoints for listing and accessing apps
        host.asServer(Helidon(8099)).start()

        // The host provides these endpoints:
        // GET /               - List all available MCP apps
        // GET /api/resources  - Read UI resource content (?serverId=...&uri=...)
        // POST /api/tools/call - Call a tool from an MCP app
    }
}
```



