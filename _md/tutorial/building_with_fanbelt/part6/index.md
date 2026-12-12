# Live Apps with Fanbelt Part 6: Test it in a browser


In this part the same contract runs through the real app: its routes, its pages and its stream, in an emulated browser. It still needs no server.

## Step 1. The browser driver

Create `UiBoxOfficeDriver.kt`:





```kotlin
import org.http4k.core.then
import org.http4k.fanbelt.infrastructure.AppInfra
import org.http4k.fanbelt.tenancy.TenantId
import org.http4k.fanbelt.tenancy.invoke
import org.http4k.fanbelt.testing.infrastructure.TestRuntime
import org.http4k.fanbelt.testing.infrastructure.TestScheduler
import org.http4k.fanbelt.testing.webdriver.asFanbeltWebDriver
import org.http4k.fanbelt.testing.webdriver.verdictAt
import org.http4k.filter.ClientFilters
import org.http4k.testing.toHttpHandler
import org.openqa.selenium.By
import java.util.UUID

class UiBoxOfficeDriver : BoxOfficeDriver {
    private val scheduler = TestScheduler()
    private val infra = AppInfra(TestRuntime(scheduler))
    private val node = App(infra).apply { start() }

    init {
        Theatres.open(infra, TenantId.of("demo"), listOf("Midnight Owls"))
    }

    override fun fan(name: String): Fan = UiFan(FanId.of(UUID.nameUUIDFromBytes(name.toByteArray())))

    private inner class UiFan(id: FanId) : Fan {
        private val browser = ClientFilters.SetCookie(fanCookie(id))
            .then(node.handler.toHttpHandler())
            .asFanbeltWebDriver(scheduler)

        override fun watches(show: ShowId) = browser.get("http://localhost/theatres/demo/shows/$show")

        override fun reserves(show: ShowId, seat: SeatRef) = browser.run {
            watches(show)
            findElement(By.id("seat-$seat")).click()
            verdictAt(By.cssSelector("p.error"))
        }

        override fun seesTaken(show: ShowId) = browser.findElements(By.cssSelector("#seats .seat"))
            .filter { it.getAttribute("data-fan").orEmpty().isNotEmpty() }
            .map { SeatRef.of(it.getAttribute("id")!!.removePrefix("seat-")) }
            .toSet()
    }
}

class BoxOfficeUiTest : BoxOfficeContract {
    override val driver = UiBoxOfficeDriver()
}
```



- **The app runs in memory,** on a `TestRuntime` with a `TestScheduler`. The scheduler runs each render when the test asks, so the test needs no sleeps.
- **`asFanbeltWebDriver` is a browser for each fan.** It runs Datastar's attributes: it posts on a click, keeps the stream open and puts each new render in place. It is a Selenium `WebDriver`, so you find elements as you do with Selenium.
- **Each fan gets their own cookie,** so the app sees two different fans.
- **`verdictAt`** reads the result of the last click from the error element: `Accepted` when it is empty, or `Rejected` with its message.
- **`seesTaken` reads the seat map,** as a fan sees it.

## Step 2. Run it

Run `./gradlew test`. The contract now runs twice: in memory, and through the app.

In the last part, it runs in a real browser.

