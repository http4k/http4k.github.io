# MCP SDK: A2A bridge


The `http4k-ai-mcp-a2a-bridge` module wraps an [A2A](/ecosystem/pro/reference/a2a/) agent as a full MCP HTTP server. An LLM in any MCP client, such as Claude Desktop or Cursor, can then find the agent and talk to it. You write no integration code.

When you make the bridge, it gets the agent card once. It puts the name, description and skills of the agent into the description of the `send_message` tool, so the LLM knows what the agent can do before it calls it. The bridge has four tools:

- `send_message` sends a text message to the agent. Add a `contextId` for a conversation of more than one turn.
- `get_task` gets the current state of a task: its status, artifacts and history.
- `cancel_task` cancels a running task.
- `list_tasks` lists tasks, filtered by context or status.

Each response is MCP `structuredContent`. The LLM gets the full A2A `Task` or `Message`, with its `taskId`, `contextId` and `artifacts`, so it can make the next call.

The bridge sends the `Authorization` header of each MCP request on to the A2A agent. So each MCP caller authenticates as itself.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.model.McpEntity
import org.http4k.ai.mcp.protocol.ServerMetaData
import org.http4k.ai.mcp.protocol.Version
import org.http4k.ai.mcp.server.security.NoMcpSecurity
import org.http4k.core.Uri
import org.http4k.routing.mcpA2aBridgeServer
import org.http4k.server.Helidon
import org.http4k.server.asServer

fun main() {
    // Point at any A2A agent - the agent card is fetched once at construction.
    // The send_message / get_task / cancel_task / list_tasks tools are exposed
    // under /mcp. The inbound MCP request's Authorization header is forwarded
    // to the A2A agent on every tool call.
    val server = mcpA2aBridgeServer(
        identity = ServerMetaData(McpEntity.of("a2a-bridge"), Version.of("1.0.0")),
        baseUri = Uri.of("https://my-a2a-agent.example.com"),
        security = NoMcpSecurity
    )

    server.asServer(Helidon(3001)).start()
}
```



