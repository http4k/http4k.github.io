# MCP SDK: Capability packs


A `CapabilityPack` puts related capabilities, such as tools, resources and prompts, into one collection. You can reuse a pack, or ship it as a module or a library.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.server.capability.CapabilityPack
import org.http4k.routing.bind

fun SetOfCapabilities() = CapabilityPack(
    toolDefinitionFor("David") bind diaryToolHandler,
    promptReference bind completionHandler,
    websiteResource bind getLinksResourceHandler,
    prompt bind greetingPromptHandler
)
```



