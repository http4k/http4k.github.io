# Fanbelt: Testing


The [tutorial](/tutorial/building_with_fanbelt/part5/) builds one contract and runs it three ways: in memory, in an emulated browser and in a real one. This page covers the API.

## Contracts

Write each scenario once, as a contract, against a driver interface of verbs (`adds`, `watches`, `sees`). Each verb returns a `Verdict`: `Accepted`, `Rejected(reasons)`, `Denied`, `Hidden`, or `Unavailable` when the page offered no way to try. Make one user act, and *another* user, already watching, see the result. The domain driver reads the same states, with the same keys, as the regions show. Wrap checks on other people's screens in `eventually { }`. The test kit is in the `http4k-fanbelt-testing` module.

- **Contracts are interfaces.** A scenario is a `@Test` default method, and the one abstract member is `val driver`. Write one contract for each area of the app, and an app contract that extends them all, so a test class runs everything by implementing one interface and naming its driver.
- **Contracts and driver interfaces go in `testFixtures`.** The drivers, and the tests that implement the contracts, stay in `test`.
- **A missed publish is a missing scenario.** Topics are named by hand in `Changes`, and the contract proves them. Say what everyone else sees after each change, and the tests say which topics an operation forgot.
- **An app's contract runs on one node.** Changes reaching viewers on other nodes, and a node dying with its viewers, are Fanbelt's job, and Fanbelt's own tests prove them. Use `InMemoryCluster` only for something your app adds across nodes.

Here, the box office driver gives each fan three verbs:





```kotlin
interface BoxOfficeDriver {
    fun show(title: String): ShowId
    fun fan(name: String): Fan
}

interface Fan {
    fun watches(show: ShowId)
    fun reserves(show: ShowId, seat: SeatRef): Verdict
    fun seesTaken(show: ShowId): Set<SeatRef>
}
```



The contract makes Ann act and checks what Bob sees:





```kotlin
interface BoxOfficeContract {
    val driver: BoxOfficeDriver

    @Test
    fun `a seat one fan reserves shows as taken for everyone watching`() {
        val show = driver.show("Midnight Owls")
        val ann = driver.fan("ann")
        val bob = driver.fan("bob")
        bob.watches(show)

        assertThat(ann.reserves(show, A1), equalTo(Verdict.Accepted))

        eventually { assertThat(bob.seesTaken(show), equalTo(setOf(A1))) }
    }

    @Test
    fun `a seat that is taken can't be reserved again`() {
        val show = driver.show("Midnight Owls")
        driver.fan("ann").reserves(show, A1)

        assertThat(driver.fan("bob").reserves(show, A1), equalTo(Verdict.Rejected("Someone just took A1")))
    }

    companion object {
        val A1 = SeatRef.of("A1")
    }
}
```



The domain driver runs the contract on a `TestTenant`, and a test class names it:





```kotlin
class DomainBoxOfficeDriver : BoxOfficeDriver {
    private val tenant = TestTenant()
    private val boxOffice = BoxOfficeFeature(tenant.runtime.random)

    init {
        tenant.given(Theatres(boxOffice).open, Actor.System, Opening(listOf("Midnight Owls")))
    }

    override fun show(title: String) = tenant.read(boxOffice.shows).single { it.title == title }.id

    override fun fan(name: String): Fan = DomainFan(fanNamed(name))

    private inner class DomainFan(private val actor: Actor.Fan) : Fan {
        override fun watches(show: ShowId) {
            tenant.open(boxOffice.watch, actor, show)
            seesTaken(show)
        }

        override fun reserves(show: ShowId, seat: SeatRef) = tenant.execute(boxOffice.reserve, actor, ShowSeat(show, seat))

        override fun seesTaken(show: ShowId) = tenant.read(boxOffice.bookings, show).map { it.id.seat }.toSet()
    }
}

class BoxOfficeDomainTest : BoxOfficeContract {
    override val driver = DomainBoxOfficeDriver()
}
```



## Domain driver: `TestTenant`

`TestTenant` is one tenant, `acme`, on a deterministic `TestRuntime`. It keeps its data in memory, unless its last argument builds storage from its runtime, as `AppInfra`'s does: `TestTenant { runtime -> storage }`. Build features from `tenant.runtime`.

Here, a box office test opens a theatre with one show. Bob watches the show, Ann reserves a seat, and then Bob tries to reserve the same seat. `Theatres` is the app's tenancy, and `BoxOfficeFeature` has a `bookings` state, a `watching` presence, a `watch` visit and a `reserve` operation:





```kotlin
class BoxOfficeTest {
    private val runtime = TestRuntime()
    private val tenant = TestTenant(runtime)
    private val boxOffice = BoxOfficeFeature(runtime.random)
    private val theatres = Theatres(boxOffice)

    private val ann = Actor.Fan(FanId.of(UUID.randomUUID()))
    private val bob = Actor.Fan(FanId.of(UUID.randomUUID()))

    @Test
    fun `a seat goes to the first fan who reserves it, and everyone watching sees it go`() = with(tenant) {
        given(theatres.open, Actor.System, Opening(listOf("Midnight Owls")))
        val show = read(boxOffice.shows).single().id
        val a1 = ShowSeat(show, SeatRef.of("A1"))

        val watching = open(boxOffice.watch, bob, show)
        assertThat(read(boxOffice.watching, show).keys, equalTo(setOf(bob.id)))
        assertThat(read(boxOffice.bookings, show), equalTo(emptyList()))

        assertThat(execute(boxOffice.reserve, ann, a1), equalTo(Verdict.Accepted))
        assertThat(execute(boxOffice.reserve, bob, a1), equalTo(Verdict.Rejected(setOf("Someone just took A1"))))
        assertThat(read(boxOffice.bookings, show).map { it.fan }, equalTo(listOf(ann.id)))

        watching.close()
    }
}
```




- **The tenant doesn't exist until a step creates it,** and a step before then is `Hidden`, as in the app. Arrange with `given(theatres.open, Actor.System, opening)`, which returns the new `Tenant` and fails the test if refused, or `given(PlainTenancy.create)` for an empty tenant. `create(creation, actor, input)` and `delete(deletion, actor)` return a `Verdict`, to test the app's own creations and deletions. Build the runtime first, then the features and the tenancy from it: `TestTenant(runtime)`.
- **Steps run in the tenant,** with the operation or state as the first argument: `tenant.execute(boxOffice.reserve, actor, seat)` returns a `Verdict`; `read(bookings, show)`, `join(watching, actor, show)` and `carry(looking, actor, key, value)` (no key: `read(state)`, `join(presence, actor)`, `carry(presence, actor, value)`). For several steps, use `with(tenant) { … }`.
- **Arrange with `given(operation, actor, input)`:** it returns the operation's result, and fails the test if it is refused. `tables { … }` reads the tenant's rows no state shows, `tick(duration)` moves the clock and `settle()` runs what's pending.
- The `TestRuntime` you give it records events in `runtime.events`, so a test can check a failure path.
- **Attached to an app:** attach the tenant to the app's infra, so the test acts and reads in the app it drives over HTTP. Build the infra with `val infra = AppInfra(runtime)`, and give it to `App` with `App(runtime) { infra }.apply { start() }`. Then create the tenant through the app's tenancy on that infra, and attach to it with `TestTenant(infra, TenantId.of("acme"))`. The app's runtime needs a `TestScheduler`, which the tenant runs as it settles. The node starts and closes the infra.
- `tenant.runs(orders.charge)` runs those jobs on the tenant's node (here, the payment job from [Jobs](/ecosystem/aether/reference/fanbelt/jobs/)): a named job has run by the time `execute` returns, and its retries run as `tick` moves the clock. Build the features from the tenant first, so they can be given to it.

Here, the payment provider is down for the first charge. The job fails, and it runs again when the clock moves:





```kotlin
class FakePaymentProvider : HttpHandler {
    var up = true

    override fun invoke(request: Request) = if (up) Response(OK) else Response(SERVICE_UNAVAILABLE)
}

class ChargeTest {
    private val payments = FakePaymentProvider()
    private val events = RecordingEvents()
    private val runtime = TestRuntime(events = events, http = payments)
    private val tenant = TestTenant(runtime)
    private val orders = OrdersFeature(runtime.http, runtime.random)
    private val ann = Actor.Fan(FanId.of(UUID.randomUUID()))

    @Test
    fun `a charge that fails runs again until the provider answers`() = with(tenant) {
        given(PlainTenancy.create)
        runs(orders.charge)
        payments.up = false

        given(orders.checkout, ann, 2)
        val placed = tables { it<OrderId, Order>(TableName.of("orders")).page().items.single() }.id

        assertThat(read(orders.order, placed)?.status, equalTo(OrderStatus.Pending))
        assertThat(failedKeys(), equalTo(listOf(placed.toString())))

        payments.up = true
        tick(Duration.ofSeconds(1))

        assertThat(read(orders.order, placed)?.status, equalTo(OrderStatus.Confirmed))
    }

    private fun failedKeys() = events.filterIsInstance<MetadataEvent>().map { it.event }.filterIsInstance<JobFailed>().map { it.key.toString() }
}
```



- **Missed publishes fail the step that missed them.** After each `execute`, `given`, `join`, `carry`, `tick` and `settle`, and before each `read`, every state the test has read is read again, and one that changed without its topics being published fails the step. It only checks states the test has read, so read what a page would show before acting. A visit opens as it would when a page connects (`val visit = tenant.open(boxOffice.watch, bob, show)`). The tenant settles after the visit arrives, and again when it closes.

Here, an operation reserves a seat but publishes nothing:





```kotlin
val reserve by operation(fan) { boxOffice, _, pick: ShowSeat, fan ->
    boxOffice.reserve(pick, fan.id)
    Changes.none()
}
```



The test reads the bookings first, so the step that changes them fails:





```kotlin
class MissedPublishTest {
    private val tenant = TestTenant()
    private val boxOffice = ForgetfulBoxOfficeFeature(tenant.runtime.random)

    @Test
    fun `a reservation that publishes nothing fails the step`() = with(tenant) {
        given(PlainTenancy.create)
        val show = ShowId.of(UUID.randomUUID())
        read(boxOffice.bookings, show)

        val missed = assertThrows<IllegalStateException> {
            execute(boxOffice.reserve, fanNamed("ann"), ShowSeat(show, SeatRef.of("A1")))
        }

        assertThat(missed.message.orEmpty(), startsWith("bookings($show) changed without being published"))
    }
}
```



## UI driver: `asFanbeltWebDriver`

`node.handler.toHttpHandler().asFanbeltWebDriver(scheduler)` is a headless Datastar browser over the real app, on a `TestRuntime(scheduler)`. Make one for each user, with that user's cookie. `verdictAt(errorSelector)` reads the last action's result, and `close()` closes the tab.





```kotlin
fun Node.browserFor(fan: Actor.Fan, scheduler: TestScheduler) = ClientFilters.SetCookie(fanCookie(fan))
    .then(handler.toHttpHandler())
    .asFanbeltWebDriver(scheduler)

class UiFan(private val browser: DatastarWebDriver) : Fan {
    override fun watches(show: ShowId) = browser.get("http://localhost/theatres/acme/shows/$show")

    override fun reserves(show: ShowId, seat: SeatRef): Verdict = browser.run {
        watches(show)
        findElement(By.id("seat-$seat")).click()
        verdictAt(By.cssSelector("p.error"))
    }

    override fun seesTaken(show: ShowId) = browser.findElements(By.cssSelector("#seats .seat"))
        .filter { it.getAttribute("data-fan").orEmpty().isNotEmpty() }
        .map { SeatRef.of(it.getAttribute("id")!!.removePrefix("seat-")) }
        .toSet()
}
```



The UI driver runs the same contract. It arranges and reads through a tenant attached to the app, and acts through the browsers:





```kotlin
class UiBoxOfficeDriver : BoxOfficeDriver {
    private val scheduler = TestScheduler()
    private val runtime = TestRuntime(scheduler)
    private val infra = AppInfra(runtime)
    private val node = App(runtime) { infra }.apply { start() }
    private val tenant = TestTenant(infra, TenantId.of("acme"))
    private val boxOffice = BoxOfficeFeature(runtime.random)

    init {
        tenant.given(Theatres(boxOffice).open, Actor.System, Opening(listOf("Midnight Owls")))
    }

    override fun show(title: String) = tenant.read(boxOffice.shows).single { it.title == title }.id

    override fun fan(name: String): Fan = UiFan(node.browserFor(fanNamed(name), scheduler))
}

class BoxOfficeUiTest : BoxOfficeContract {
    override val driver = UiBoxOfficeDriver()
}
```



- **Gotcha:** a control the page hides is `Unavailable` in a UI driver, so assert refusals with `refusedAs(Denied)` or `refusedAs(Hidden)`. The domain driver never answers `Unavailable`, so it proves the exact refusal: rules are the security boundary, not the page.

## Real browser: `Http4kBrowser`

`Http4kBrowser(chromium, uri)` comes from `http4k-testing-playwright`. `browser.newPage(cookie)` gives each user a page in its own context. Close the `Playwright` when you're done. `page.verdictAt`, `page.navigates` and `page.posting` mirror the emulator.

The app runs on a real server, so this driver uses `AppRuntime()`, and it arranges and reads through `infra.scope(tenant)`:





```kotlin
class PlaywrightBoxOfficeDriver : BoxOfficeDriver, AutoCloseable {
    private val infra = AppInfra(AppRuntime())
    private val server = App(infra.runtime) { infra }.asServer(Jetty(0)).start()
    private val playwright = Playwright.create()
    private val browser = Http4kBrowser(playwright.chromium().launch(), server.uri())
    private val boxOffice = BoxOfficeFeature(infra.runtime.random)
    private val acme = TenantId.of("acme")

    init {
        Theatres(boxOffice).open(infra, acme, Actor.System, Opening(listOf("Midnight Owls")))
    }

    override fun show(title: String) = infra.scope(acme).read(boxOffice.shows).single { it.title == title }.id

    override fun fan(name: String): Fan = PlaywrightFan(browser.newPage(fanCookie(fanNamed(name))))

    override fun close() {
        playwright.close()
        server.stop()
    }
}

class PlaywrightFan(private val page: Page) : Fan {
    override fun watches(show: ShowId) {
        page.navigate("/theatres/acme/shows/$show")
        page.locator("body[data-init]").waitFor()
    }

    override fun reserves(show: ShowId, seat: SeatRef): Verdict = page.run {
        watches(show)
        verdictAt("p.error") { locator("#seat-$seat").click() }
    }

    override fun seesTaken(show: ShowId) = page.locator("#seats .seat").all()
        .filter { it.getAttribute("data-fan").orEmpty().isNotEmpty() }
        .map { SeatRef.of(it.getAttribute("id")!!.removePrefix("seat-")) }
        .toSet()
}

class BoxOfficePlaywrightTest : BoxOfficeContract {
    override val driver = PlaywrightBoxOfficeDriver()

    @AfterEach
    fun close() = driver.close()
}
```



## Several nodes

`InMemoryCluster` runs several nodes in one test. Build each app with `App(cluster.runtime, cluster.node())`. Its nodes share one storage, in memory unless the last argument builds it from the cluster's runtime (`InMemoryCluster { runtime -> storage }`). `node.dies()` kills one.





```kotlin
class ClusterTest {
    private val cluster = InMemoryCluster()
    private val scheduler = cluster.runtime.scheduler
    private val firstInfra = cluster.node()(cluster.runtime)
    private val first = App(cluster.runtime) { firstInfra }.apply { start() }
    private val second = App(cluster.runtime, cluster.node()).apply { start() }
    private val tenant = TestTenant(firstInfra, TenantId.of("acme"))
    private val boxOffice = BoxOfficeFeature(cluster.runtime.random)

    @Test
    fun `fans on different nodes see the same seats`() {
        tenant.given(Theatres(boxOffice).open, Actor.System, Opening(listOf("Midnight Owls")))
        val show = tenant.read(boxOffice.shows).single().id
        val ann = UiFan(first.browserFor(fanNamed("ann"), scheduler))
        val bob = UiFan(second.browserFor(fanNamed("bob"), scheduler))
        bob.watches(show)

        assertThat(ann.reserves(show, SeatRef.of("A1")), equalTo(Verdict.Accepted))
        eventually { assertThat(bob.seesTaken(show), equalTo(setOf(SeatRef.of("A1")))) }

        first.dies()

        assertThat(bob.reserves(show, SeatRef.of("A2")), equalTo(Verdict.Accepted))
    }
}
```



## Fakes

Pass fakes for external services to `App`, so the UI driver stays deterministic. A `TestRuntime`'s outbound HTTP answers `501 Not Implemented` until you give it one: `TestRuntime(http = fakePaymentProvider)`. The [jobs test](#domain-driver-testtenant) above uses one.

## Marbles

Register `MarbleEvents()` as a JUnit extension, and give it to the runtime with `withEvents`. It draws each test's steps (operations, topics, re-reads, patches), one lane each, as text and HTML in `build/reports/marbles`. Use it to see how a change spread when a test fails or a page redraws more than it should. The HTML groups the lanes by stage (acted, published, redrawn and sent) and draws a line from each step to the steps it led to. A `○` is a read that found nothing new. See [Recipe: marble traces](/howto/observe_a_fanbelt_app/#marble-traces).





```kotlin
class BoxOfficeMarblesTest {
    @RegisterExtension
    val marbles = MarbleEvents()

    private val scheduler = TestScheduler()
    private val infra = AppInfra(TestRuntime(scheduler).withEvents(marbles))
    private val node = App(infra.runtime) { infra }.apply { start() }
    private val tenant = TestTenant(infra, TenantId.of("acme"))
    private val boxOffice = BoxOfficeFeature(infra.runtime.random)

    @Test
    fun `ann reserves a seat while bob watches`() {
        tenant.given(Theatres(boxOffice).open, Actor.System, Opening(listOf("Midnight Owls")))
        val show = tenant.read(boxOffice.shows).single().id
        val ann = UiFan(node.browserFor(fanNamed("ann"), scheduler))
        val bob = UiFan(node.browserFor(fanNamed("bob"), scheduler))
        bob.watches(show)

        marbles.record { ann.reserves(show, SeatRef.of("A1")) }
    }
}
```



