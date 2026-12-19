# MCP SDK: Tools


A tool lets an MCP client, such as an LLM, call your code: for example, to call an API. A tool is a function, `typealias ToolHandler = (ToolRequest) -> ToolResponse`, that you can wrap in a `ToolFilter`. You bind it to a tool definition, which uses the http4k Lens system to describe its arguments and outputs:





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.ToolFilter
import org.http4k.ai.mcp.ToolHandler
import org.http4k.ai.mcp.ToolRequest
import org.http4k.ai.mcp.ToolResponse
import org.http4k.ai.mcp.model.Content
import org.http4k.ai.mcp.model.Tool
import org.http4k.ai.mcp.model.localDate
import org.http4k.ai.mcp.then
import org.http4k.lens.with
import java.time.LocalDate

// tool argument inputs are typesafe lens
val toolArg = Tool.Arg.localDate().required("date", "date in format yyyy-mm-dd")

// the description of the tool exposed to clients
fun toolDefinitionFor(name: String): Tool = Tool(
    "diary_for_${name.replace(" ", "_")}",
    "details $name's diary appointments. Responds with a list of appointments for the given month",
    toolArg,
)

// handles the actual call to tht tool
val diaryToolHandler: ToolHandler = {
    val calendarData = mapOf(
        LocalDate.of(2025, 3, 21) to listOf(
            "08:00 - Breakfast meeting",
            "11:00 - Dentist appointment",
            "16:00 - Project review"
        )
    )

    val date = toolArg(it)
    val appointmentContent = calendarData[date]?.map { Content.Text("$date: $it") } ?: emptyList()

    ToolResponse.Ok(appointmentContent)
}

// use a Filter to perform logging/tracing/metrics
val loggingTool = ToolFilter { next ->
    {
        println("Called with: $it")
        val response = next(it)
        println("Result was: $it")
        response
    }
}.then(diaryToolHandler)

object DiaryTool {
    @JvmStatic
    fun main() = println(
        // invoke/test the tool offline - just invoke it like a function
        loggingTool(
            ToolRequest().with(Tool.Arg.localDate().required("date") of LocalDate.parse("2025-03-21"))
        )
    )
}
```



## Complex arguments

A tool can also take complex arguments in the request, and return complex outputs in the response (the MCP draft adds complex outputs). Use the `auto()` extension function, and pass it an example instance of the argument. The SDK makes the JSON schema from that example.

`auto()` needs the Kotlin Reflection JAR on the classpath. To work without reflection, supply your own instance of `ConfigurableMcpJson`, which uses Moshi. For this case, we recommend the [Kotshi](https://github.com/ansman/kotshi) compiler plugin to make the adapters.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.ToolResponse
import org.http4k.ai.mcp.model.Tool
import org.http4k.ai.mcp.util.McpJson.auto
import org.http4k.lens.with
import org.http4k.routing.bind

// a complex response object
data class MavenJar(val org: String, val name: String, val version: Int)

// the auto() method is imported from McpJson (requires Kotlin Reflect)
val libDescription = Tool.Arg
    .auto(MavenJar("org.http4k", "http4k-ai-mcp-sdk", 6))
    .required("the maven dependency")

// the auto() method is imported from McpJson (requires Kotlin Reflect)
val nextVersion = Tool.Output.auto(
    MavenJar(
        "org.http4k",
        "http4k-ai-mcp-sdk",
        6
    )
).toLens()

val getNextVersion = Tool(
    "nextVersion",
    "get the next maven version for a library",
    libDescription,
    output = nextVersion
)

object MavenTool {
    @JvmStatic
    fun main() = println(
        getNextVersion bind {
            // we can extract the class automatically using the lens
            val lib: content.ecosystem.pro.reference.mcp.MavenJar =
                libDescription(it)

            // and then inject the typesafe response object!
            ToolResponse.Ok().with(nextVersion of lib.copy(version = lib.version + 1))
        }
    )
}
```



## Argument types

`Tool.Arg` has a type-safe builder for each common argument type:

| Type | Builder | Description |
|------|---------|-------------|
| `String` | `Tool.Arg.string()` | Basic string |
| `String` | `Tool.Arg.nonEmptyString()` | Non-empty string |
| `String` | `Tool.Arg.nonBlankString()` | Non-blank string |
| `Boolean` | `Tool.Arg.boolean()` | Boolean |
| `Int` | `Tool.Arg.int()` | Integer |
| `Long` | `Tool.Arg.long()` | Long integer |
| `Double` | `Tool.Arg.double()` | Floating point |
| `Float` | `Tool.Arg.float()` | Float |
| `UUID` | `Tool.Arg.uuid()` | UUID |
| `URI` | `Tool.Arg.uri()` | URI |
| `Instant` | `Tool.Arg.instant()` | Timestamp |
| `Duration` | `Tool.Arg.duration()` | Duration |
| `Period` | `Tool.Arg.period()` | Period |
| `LocalDate` | `Tool.Arg.localDate()` | Date (ISO format) |
| `LocalTime` | `Tool.Arg.localTime()` | Time |
| `ZonedDateTime` | `Tool.Arg.zonedDateTime()` | Zoned datetime |
| `OffsetDateTime` | `Tool.Arg.offsetDateTime()` | Offset datetime |
| `YearMonth` | `Tool.Arg.yearMonth()` | Year-month |
| `ZoneId` | `Tool.Arg.zoneId()` | Timezone |
| `Locale` | `Tool.Arg.locale()` | Locale |
| `Enum<T>` | `Tool.Arg.enum<T>()` | Enum values |
| `Value<T>` | `Tool.Arg.value(factory)` | values4k types |
| `Regex` | `Tool.Arg.regexObject()` | Regex pattern |
| `Base64` | `Tool.Arg.base64()` | Base64 encoded |

