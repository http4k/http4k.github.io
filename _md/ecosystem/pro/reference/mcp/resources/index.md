# MCP SDK: Resources


A resource lets a client read the contents of a data source, such as a file system, a database or a website. A resource is a function, `typealias ResourceHandler = (ResourceRequest) -> ResourceResponse`, that you can wrap in a `ResourceFilter`. A resource is static or templated. A template sets the limits of what the client can read.





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.ResourceFilter
import org.http4k.ai.mcp.ResourceHandler
import org.http4k.ai.mcp.ResourceRequest
import org.http4k.ai.mcp.ResourceResponse
import org.http4k.ai.mcp.model.Resource
import org.http4k.ai.mcp.model.ResourceName
import org.http4k.ai.mcp.then
import org.http4k.client.JavaHttpClient
import org.http4k.core.Method.GET
import org.http4k.core.Request
import org.http4k.core.Response
import org.http4k.core.Uri
import org.jsoup.Jsoup


val websiteResource = Resource.Static(Uri.of("https://http4k.org"), ResourceName.of("HTTP4K"), "description")

// this function provides a static resource that contains all the links from the http4k website
val getLinksResourceHandler: ResourceHandler = {
    val htmlPage = JavaHttpClient()(Request(GET, it.uri))

    val links = getAllLinksFrom(htmlPage)
        .map { Resource.Content.Text(it.text(), Uri.of(it.attr("href"))) }

    ResourceResponse.Ok(links)
}

// use a Filter to perform logging/tracing/metrics
val loggingResource = ResourceFilter { next ->
    {
        println("Called with: $it")
        val response = next(it)
        println("Result was: $it")
        response
    }
}.then(getLinksResourceHandler)


private fun getAllLinksFrom(htmlPage: Response) = Jsoup.parse(htmlPage.bodyString())
    .allElements.toList()
    .filter { it.tagName() == "a" }
    .filter { it.hasAttr("href") }

object LookupAllLinksFromWebResource {
    @JvmStatic
    fun main() = println(
        // invoke/test the prompt offline - just invoke it like a function
        loggingResource(ResourceRequest(Uri.of("https://http4k.org")))
    )
}
```



## Templated resources

A templated resource uses an RFC 6570 URI template. A client can read each resource whose URI matches the pattern:





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.ResourceHandler
import org.http4k.ai.mcp.ResourceResponse
import org.http4k.ai.mcp.model.Resource
import org.http4k.routing.bind
import java.io.File

// Define a templated resource using RFC 6570 URI templates
val templatedFileResource = Resource.Templated(
    uriTemplate = "file://{+path}",      // {+path} allows slashes in the path
    name = "files",
    description = "Access files by path"
)

// Handler extracts the path from the URI and reads the file
val templatedFileResourceHandler: ResourceHandler = { request ->
    val path = request.uri.toString().substringAfter("file://")
    val file = File("/data", path)

    when {
        file.exists() && file.isFile -> ResourceResponse.Ok(
            Resource.Content.Text(file.readText(), request.uri)
        )

        else -> throw IllegalArgumentException("File not found: $path")
    }
}

// Bind the templated resource to its handler
val boundTemplatedFileResource = templatedFileResource bind templatedFileResourceHandler
```



## Directory resources

`DirectoryResources` exposes a directory of files as resources that a client can browse:





```kotlin
package content.ecosystem.pro.reference.mcp

import org.http4k.ai.mcp.server.capability.DirectoryResources
import org.http4k.ai.mcp.server.capability.RecursionMode.Flat
import org.http4k.ai.mcp.server.capability.RecursionMode.Recursive
import java.io.File

object DirectoryResourcesExample {
    @JvmStatic
    fun main() {
        // Expose a directory as browsable MCP resources
        // DirectoryResources implements the Resources interface
        val recursiveResources = DirectoryResources(
            dir = File("/path/to/documents"),
            recursive = Recursive  // walks subdirectories
        )

        val flatResources = DirectoryResources(
            dir = File("/path/to/documents"),
            recursive = Flat  // only top-level files
        )

        // DirectoryResources provides:
        // - listResources() - Lists all files in the directory
        // - listTemplates() - Returns URI templates for dynamic access
        // - read() - Reads file content by URI

        // Pass to McpProtocol constructor for use with custom server setup,
        // or use individual Resource.Static bindings for simpler cases
    }
}
```



