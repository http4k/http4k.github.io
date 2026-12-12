# Live Apps with Fanbelt Part 5: Test it in memory


In this part you write one test scenario: Ann reserves a seat, and Bob, who is watching, sees it taken. You write it once, as a **contract**, and in the next two parts you run the same contract in a browser. Here it runs against the feature, with no HTTP.

## Step 1. Set up the tests

Add the test dependencies:

```kotlin
dependencies {
    testImplementation("org.http4k:http4k-fanbelt-testing")
    testImplementation("org.http4k:http4k-testing-hamkrest")
    testImplementation(platform("org.junit:junit-bom:6.1.3"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}
```

Put the test files in `src/test/kotlin/boxoffice/`, also with `package boxoffice`.

## Step 2. The contract

Create `BoxOfficeContract.kt`:





```kotlin
import com.natpryce.hamkrest.assertion.assertThat
import com.natpryce.hamkrest.equalTo
import org.http4k.fanbelt.testing.Verdict
import org.http4k.fanbelt.testing.eventually
import org.junit.jupiter.api.Test

interface BoxOfficeDriver {
    fun fan(name: String): Fan
}

interface Fan {
    fun watches(show: ShowId)
    fun reserves(show: ShowId, seat: SeatRef): Verdict
    fun seesTaken(show: ShowId): Set<SeatRef>
}

interface BoxOfficeContract {
    val driver: BoxOfficeDriver

    @Test
    fun `a seat one fan reserves shows as taken for everyone watching`() {
        val ann = driver.fan("ann")
        val bob = driver.fan("bob")
        bob.watches(OWLS)

        assertThat(ann.reserves(OWLS, C4), equalTo(Verdict.Accepted))

        eventually { assertThat(bob.seesTaken(OWLS), equalTo(setOf(C4))) }
    }

    companion object {
        val OWLS = ShowId.of("midnight-owls")
        val C4 = SeatRef.of("C4")
    }
}
```



- **The driver is what a fan can do and see,** in the words of the app, not of HTTP or HTML. Each way of running the app gets its own driver.
- **The contract is an interface.** Its scenario is a default method, written against the driver, so a test class runs it by naming a driver.
- **Ann acts, and Bob sees.** If you only check what the fan who acted sees, you don't know that anyone else sees it.
- **`eventually`** retries a check until it passes. In memory it passes at once. A real browser needs a moment.

## Step 3. The domain driver

Create `DomainBoxOfficeDriver.kt`:





```kotlin
import org.http4k.fanbelt.testing.TestTenant
import java.util.UUID

class DomainBoxOfficeDriver : BoxOfficeDriver {
    private val tenant = TestTenant().apply { given(Theatres.open, Unit, listOf("Midnight Owls")) }

    override fun fan(name: String): Fan = DomainFan(FanId.of(UUID.nameUUIDFromBytes(name.toByteArray())))

    private inner class DomainFan(private val id: FanId) : Fan {
        override fun watches(show: ShowId) {
            tenant.open(BoxOfficeFeature.watch, id, show)
            seesTaken(show)
        }

        override fun reserves(show: ShowId, seat: SeatRef) = tenant.execute(BoxOfficeFeature.reserve, id, ShowSeat(show, seat))

        override fun seesTaken(show: ShowId) = tenant.read(BoxOfficeFeature.bookings, show).map { it.id.seat }.toSet()
    }
}

class BoxOfficeDomainTest : BoxOfficeContract {
    override val driver = DomainBoxOfficeDriver()
}
```



- **`TestTenant` is one theatre, in memory, with no HTTP.** It has the same storage, bus and presence as the app, and the test controls its clock.
- **`given` sets up the theatre** through the tenancy, as `main` does.
- **The driver reads the same state as the page:** `bookings`, for the same show. So it checks what the seat map would show.

## Step 4. Run it

Run `./gradlew test`. The scenario passes.

Now break the app. In `reserve`, change `Changes.of(bookings.topic(seat.show))` to `Changes.none()`, and run the test again. It fails at Ann's reservation: the bookings changed, but the operation didn't say so. The test tenant checks every state the test has read after each step, so it catches a change that forgets its topic. That is the likeliest mistake in a Fanbelt app. Put the topic back.

In the next part, the same contract runs through the real app in a browser.

