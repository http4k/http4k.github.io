# MCP SDK: Observability


`McpFilters.OpenTelemetryTracing` adds OpenTelemetry tracing to an MCP server. Span names follow the [OTel semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/mcp/):

- `tools/call show_ui`: the method and the tool name
- `prompts/get my-prompt`: the method and the prompt name
- `resources/read`: the method only, because URIs have high cardinality
- `tools/list`, `prompts/list`: the method only

## Default span modifiers

These modifiers are in `defaultMcpOtelSpanModifiers`, and are on by default:

| Modifier | Attributes Set |
|----------|---------------|
| `CallToolSpanModifiers` | `gen_ai.tool.name`, `gen_ai.operation.name` |
| `GetPromptSpanModifiers` | `gen_ai.prompt.name`, `gen_ai.operation.name` |
| `ReadResourceSpanModifiers` | `mcp.resource.uri`, `gen_ai.operation.name` |
| `CompletionSpanModifiers` | `mcp.completion.ref`, `gen_ai.operation.name` |

## Detail span modifiers

These modifiers record the MCP request arguments and response payloads as span attributes. The payloads can contain sensitive data, so you must add these modifiers yourself:





```kotlin
package ecosystem.ai.reference.mcp

import io.opentelemetry.api.GlobalOpenTelemetry
import org.http4k.filter.CallToolDetailSpanModifiers
import org.http4k.filter.CompletionDetailSpanModifiers
import org.http4k.filter.GetPromptDetailSpanModifiers
import org.http4k.filter.McpFilters
import org.http4k.filter.OpenTelemetryTracing
import org.http4k.filter.ReadResourceDetailSpanModifiers
import org.http4k.filter.defaultMcpOtelSpanModifiers

val mcpFilter = McpFilters.OpenTelemetryTracing(
    openTelemetry = GlobalOpenTelemetry.get(),
    spanModifiers = defaultMcpOtelSpanModifiers
        + CallToolDetailSpanModifiers
        + GetPromptDetailSpanModifiers
        + CompletionDetailSpanModifiers
        + ReadResourceDetailSpanModifiers
)
```



| Modifier | Request Attribute | Response Attribute |
|----------|------------------|-------------------|
| `CallToolDetailSpanModifiers` | `gen_ai.tool.call.arguments` | `gen_ai.tool.call.result` |
| `GetPromptDetailSpanModifiers` | `gen_ai.prompt.arguments` | `gen_ai.prompt.result` |
| `CompletionDetailSpanModifiers` | `gen_ai.completion.arguments` | `gen_ai.completion.result` |

