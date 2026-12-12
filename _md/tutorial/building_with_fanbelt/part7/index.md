# Live Apps with Fanbelt Part 7: Test it in Chromium


In this part the same contract runs in a real browser: Chromium, driven by Playwright. It tests what only a real browser does, such as the real Datastar script and the real stream.

## Step 1. Set up Playwright

Add the dependency:

```kotlin
dependencies {
    testImplementation("org.http4k:http4k-testing-playwright")
}
```

Playwright downloads Chromium the first time it runs.

## Step 2. The Playwright driver

Create `PlaywrightBoxOfficeDriver.kt`:





```kotlin
import com.microsoft.playwright.Playwright
import org.http4k.fanbelt.infrastructure.AppInfra
import org.http4k.fanbelt.infrastructure.AppRuntime
import org.http4k.fanbelt.tenancy.TenantId
import org.http4k.fanbelt.tenancy.invoke
import org.http4k.fanbelt.testing.playwright.newPage
import org.http4k.fanbelt.testing.playwright.verdictAt
import org.http4k.playwright.Http4kBrowser
import org.http4k.server.Jetty
import org.http4k.server.uri
import org.junit.jupiter.api.AfterEach
import java.util.UUID

class PlaywrightBoxOfficeDriver : BoxOfficeDriver, AutoCloseable {
    private val infra = AppInfra(AppRuntime())
    private val server = App(infra).asServer(Jetty(0)).start()
    private val playwright = Playwright.create()
    private val browser = Http4kBrowser(playwright.chromium().launch(), server.uri())

    init {
        Theatres.open(infra, TenantId.of("demo"), listOf("Midnight Owls"))
    }

    override fun fan(name: String): Fan = PlaywrightFan(FanId.of(UUID.nameUUIDFromBytes(name.toByteArray())))

    override fun close() {
        playwright.close()
        server.stop()
    }

    private inner class PlaywrightFan(id: FanId) : Fan {
        private val page by lazy { browser.newPage(fanCookie(id)) }

        override fun watches(show: ShowId) {
            page.navigate("/theatres/demo/shows/$show")
            page.locator("body[data-init]").waitFor()
        }

        override fun reserves(show: ShowId, seat: SeatRef) = page.run {
            watches(show)
            verdictAt("p.error") { locator("#seat-$seat").click() }
        }

        override fun seesTaken(show: ShowId) = page.locator("#seats .seat").all()
            .filter { it.getAttribute("data-fan").orEmpty().isNotEmpty() }
            .map { SeatRef.of(it.getAttribute("id")!!.removePrefix("seat-")) }
            .toSet()
    }
}

class BoxOfficePlaywrightTest : BoxOfficeContract {
    override val driver = PlaywrightBoxOfficeDriver()

    @AfterEach
    fun close() = driver.close()
}
```



- **The app runs on a real server,** on any free port, with the real runtime.
- **`Http4kBrowser` opens pages on that server,** and `newPage` gives each fan a page with their own cookie.
- **The test closes the browser and the server** after each scenario.

## Step 3. Run it

Run `./gradlew test`. The contract now runs three ways: in memory, in an emulated browser, and in Chromium. Write each new scenario once, in the contract, and it runs in all three.

## Where to next

- **[The overview](/ecosystem/aether/reference/fanbelt/)** explains how Fanbelt works.
- **[The reference](/ecosystem/aether/reference/fanbelt/reference/)** has the API of every concept, including what this tutorial left out: background jobs, many nodes, and failure events.
- **[The how-to guides](/howto/)** have common patterns: [securing an app](/howto/secure_a_fanbelt_app/), [live UI](/howto/build_live_ui_with_fanbelt/), [other systems](/howto/integrate_fanbelt_with_other_systems/), [observing an app](/howto/observe_a_fanbelt_app/) and [production](/howto/run_fanbelt_in_production/).

