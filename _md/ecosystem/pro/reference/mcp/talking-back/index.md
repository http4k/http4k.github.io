# MCP SDK: Talking back to the client


On a streaming transport, each capability handler gets a `Client` object through its request. The server uses it to send messages back to the client while it handles the request. Some of these calls wait for the client to answer, and some do not. They work best when the client sends a progress token, which identifies the operation. Sampling and elicitation need one.

## Progress

`progress()` reports the progress of a long-running operation to the client.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.CompletionHandler
import org.http4k.ai.mcp.CompletionRequest
import org.http4k.ai.mcp.CompletionResponse

val progress: CompletionHandler = { req ->
    req.client.progress("token", 50, 100.0, "half way done")
    val allUsers = listOf("Alice", "Alex", "Albert", "Bob", "Charlie", "David")
    val prefix = req.argument.value

    CompletionResponse.Ok(allUsers.filter { it.startsWith(prefix) })
}
```



## Sampling

Sampling lets the server send a request, with context, to the client's LLM. The request must have a `ProgressToken`, which identifies the operation.





```kotlin
package content.ecosystem.pro.reference.mcp

import dev.forkhandles.result4k.Failure
import dev.forkhandles.result4k.Result
import dev.forkhandles.result4k.Success
import dev.forkhandles.result4k.allValues
import dev.forkhandles.result4k.map
import org.http4k.ai.mcp.McpError
import org.http4k.ai.mcp.SamplingRequest
import org.http4k.ai.mcp.SamplingResponse
import org.http4k.ai.mcp.ToolHandler
import org.http4k.ai.mcp.ToolResponse.Error
import org.http4k.ai.mcp.ToolResponse.Ok
import org.http4k.ai.mcp.model.Content
import org.http4k.ai.mcp.model.Content.Text
import org.http4k.ai.mcp.model.Message
import org.http4k.ai.model.MaxTokens
import org.http4k.ai.model.Role.Companion.User

val request = SamplingRequest(listOf(Message(User, Text("Roast this tool!"))), MaxTokens.of(1000))

val roastingToolWithSampling: ToolHandler = { req ->

    // at this point, the client will pass context to the model, and return a list of responses
    val allContent: Result<String, McpError> = req.client.sample(request)
        // a list of results is returned, so we can use `allValues` to get all content
        .allValues()
        .map { responses: List<SamplingResponse> ->
            // collect the text from each response
            responses
                .filterIsInstance<SamplingResponse.Ok>()
                .flatMap { it.content }
                .filterIsInstance<Text>()
                .joinToString("")
        }

    when (allContent) {
        is Success<String> -> Ok(listOf(Text(allContent.value)))
        is Failure<McpError> -> Error("Failure sampling: ${allContent.reason}")
    }
}
```



## Elicitation

Elicitation lets the server ask the user for more information to complete a task. The client shows the user a form, made from a schema that the server supplies. Use the `Client` from the request to send the elicitation request, then wait for the answer. The request must have a `ProgressToken`, which identifies the operation.

The user can accept, decline or cancel the request. The server handles each of these answers.





```kotlin
package content.ecosystem.pro.reference.mcp

import dev.forkhandles.result4k.map
import dev.forkhandles.result4k.recover
import org.http4k.ai.mcp.ElicitationRequest
import org.http4k.ai.mcp.ElicitationResponse
import org.http4k.ai.mcp.ToolHandler
import org.http4k.ai.mcp.ToolResponse.Error
import org.http4k.ai.mcp.ToolResponse.Ok
import org.http4k.ai.mcp.model.Elicitation
import org.http4k.ai.mcp.model.Elicitation.Metadata.string.MaxLength
import org.http4k.ai.mcp.model.Elicitation.Metadata.string.MinLength
import org.http4k.ai.mcp.model.ElicitationAction.accept
import org.http4k.ai.mcp.model.int
import org.http4k.ai.mcp.model.string

val userName =
    Elicitation.string().required("name", "What is your name?", "The user's name", MinLength(1), MaxLength(10))
val userAge =
    Elicitation.int().required("age", "How old are you?", "The user's age", Elicitation.Metadata.integer.Min(18))

val greetingToolWithElicitation: ToolHandler = { req ->
    val request = ElicitationRequest.Form("Please fill in your details", userName, userAge)

    // at this point, the client will render
    req.client.elicit(request)
        .map {
            when (it) {
                is ElicitationResponse.Ok -> when (it.action) {
                    accept -> Ok("hello ${(userAge(it))}, when you are twice your age you will be ${2 * userAge(it)}!")
                    else -> Ok("hello stranger!")
                }

                else -> error("not supported in this example")
            }
        }
        .recover { Error("error: $it") }
}
```



