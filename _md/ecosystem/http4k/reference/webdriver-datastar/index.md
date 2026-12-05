# Testing: WebDriver (Datastar)



### Installation (Gradle)

```kotlin
dependencies {
    
    implementation(platform("org.http4k:http4k-bom:6.61.0.0"))

    implementation("org.http4k:http4k-testing-webdriver-datastar")
}
```

### About

A [Datastar](/ecosystem/http4k/reference/datastar/)-aware extension of the
[http4k-testing-webdriver](/ecosystem/http4k/reference/webdriver/) module. It runs completely out of container (no
network, no browser) for ultra fast tests, while simulating just enough of a Datastar v1 browser to drive a reactive
app end-to-end with the standard Selenium WebDriver API.

When an event fires, the driver sends the action to your app with the page's signals, reads the returned Server-Sent
Events, and applies them to its in-memory DOM, as Datastar does in a browser.

| Feature | Supported |
|---------|-----------|
| Attributes | `data-signals`, `data-computed`, `data-indicator`, `data-text`, `data-show`, `data-class`, `data-attr`, `data-bind`, `data-on`, `data-init`, `data-ignore-morph` |
| Events | `click`, `submit`, `input`, `change` and `load`. `sendKeys()` fires `keydown`, and `drag()` fires the drag and drop events |
| Modifiers | `__once` and `__window`. Timing modifiers such as `__debounce` fire straight away |
| Actions | `@get`, `@post`, `@put`, `@patch` and `@delete`, with the page's cookies. Relative URLs resolve against the page |
| Patches | `datastar-patch-elements` with every `MorphMode`, and `datastar-patch-signals` |
| Live streams | Events from an open SSE stream are applied before each element lookup. Streams close on navigation and `quit()` |

Any other Datastar attribute, event or modifier throws `UnsupportedDatastarExpression`, so a test can't pass on
behaviour the driver doesn't model.

#### Code





```kotlin
package content.ecosystem.http4k.reference.webdriverdatastar

import org.http4k.core.Method.GET
import org.http4k.core.Response
import org.http4k.core.Status.Companion.OK
import org.http4k.datastar.DatastarEvent.PatchElements
import org.http4k.datastar.Selector
import org.http4k.routing.bind
import org.http4k.routing.routes
import org.http4k.webdriver.datastar.DatastarWebDriver
import org.openqa.selenium.By

fun main() {
    val home = """
        <html><body>
            <button id="btn" data-on:click="@get('/clicked')">go</button>
            <div id="out">before</div>
        </body></html>
    """.trimIndent()

    val app = routes(
        "/" bind GET to { Response(OK).body(home) },
        "/clicked" bind GET to {
            // reply with an SSE patch that morphs the #out element
            val patch = PatchElements("<div id=\"out\">after</div>", selector = Selector.of("#out"))
            Response(OK).body(patch.toSseEvent().toMessage())
        }
    )

    val driver = DatastarWebDriver(app)

    driver.get("/")

    driver.findElement(By.id("btn")).click()

    println(driver.findElement(By.id("out")).text)

// prints:
//
// after
}

```



### Live streams

By default the driver applies the events that have arrived on open streams before each element lookup. To control
this yourself, construct it with `autoSettle = false` and call `settle()`.

`actions()` lists the actions the page fired since it loaded, with each method, URI and status.

### Plugins

Pass `plugins` to model what the driver doesn't:

- An `AttributePlugin` models a `data-*` attribute. A plugin with the name of a built-in attribute replaces it.
- A `WatcherPlugin` sees every element that a patch carries.

`ScriptNavigation` is a `WatcherPlugin` that follows a patched `<script>` which sets `window.location`.

#### Code





```kotlin
package content.ecosystem.http4k.reference.webdriverdatastar

import org.http4k.core.Method.GET
import org.http4k.core.Response
import org.http4k.core.Status.Companion.OK
import org.http4k.routing.bind
import org.http4k.routing.routes
import org.http4k.webdriver.datastar.AttributePlugin
import org.http4k.webdriver.datastar.DatastarAttribute
import org.http4k.webdriver.datastar.DatastarPage
import org.http4k.webdriver.datastar.DatastarWebDriver
import org.http4k.webdriver.datastar.ScriptNavigation
import org.jsoup.nodes.Element
import org.openqa.selenium.By

// models a data-upper attribute: the element's text is its expression in upper case
object Upper : AttributePlugin {
    override val name = "upper"

    override fun render(element: Element, attribute: DatastarAttribute, page: DatastarPage) {
        element.text(page.evaluate(attribute).toString().uppercase())
    }
}

fun main() {
    val home = """
        <html><body data-signals="{name: 'ann'}">
            <p id="out" data-upper="${'$'}name"></p>
            <button id="btn" data-on:click="${'$'}name = 'bob'">go</button>
        </body></html>
    """.trimIndent()

    val app = routes("/" bind GET to { Response(OK).body(home) })

    val driver = DatastarWebDriver(app, plugins = listOf(Upper, ScriptNavigation))

    driver.get("/")

    driver.findElement(By.id("btn")).click()

    println(driver.findElement(By.id("out")).text)

// prints:
//
// BOB
}

```



[http4k]: https://http4k.org
[Datastar]: https://data-star.dev

