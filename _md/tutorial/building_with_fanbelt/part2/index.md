# Live Apps with Fanbelt Part 2: Make it right


In part 1 anyone could take any seat, and nobody could give one back. In this part each fan gets an identity, a seat goes to the first fan who clicks it, and a fan can release their own seats.

## Step 1. Who each fan is

Fanbelt doesn't authenticate anyone: that is your app's job, with ordinary http4k. Here a cookie gives each browser an anonymous id. Create `fans.kt`:





```kotlin
import org.http4k.core.Filter
import org.http4k.core.Request
import org.http4k.core.Response
import org.http4k.core.Status.Companion.SEE_OTHER
import org.http4k.core.cookie.Cookie
import org.http4k.core.cookie.cookie
import org.http4k.lens.location
import java.util.UUID

fun fan(request: Request) = FanId.parse(request.cookie("fan")!!.value)

val EnsureFan = Filter { next ->
    { request ->
        if (request.cookie("fan") != null) next(request)
        else Response(SEE_OTHER).location(request.uri).cookie(fanCookie(FanId.of(UUID.randomUUID())))
    }
}

fun fanCookie(fan: FanId) = Cookie("fan", fan.toString(), path = "/", httpOnly = true)
```



`EnsureFan` gives a browser without the cookie a new id, and sends it back to the page. `fan` reads the id from each request.

## Step 2. Who holds each seat

Change `domain.kt`. A booking now records its fan, and the box office can find and release a booking:





```kotlin
import dev.forkhandles.values.StringValue
import dev.forkhandles.values.StringValueFactory
import dev.forkhandles.values.UUIDValue
import dev.forkhandles.values.UUIDValueFactory
import dev.forkhandles.values.regex
import org.http4k.fanbelt.input.FieldName
import org.http4k.fanbelt.store.Identified
import org.http4k.fanbelt.store.TableName
import org.http4k.fanbelt.store.Tables
import org.http4k.fanbelt.store.invoke
import java.util.UUID

class SeatRef private constructor(value: String) : StringValue(value) {
    val row get() = value.first()
    val number get() = value.drop(1).toInt()

    companion object : StringValueFactory<SeatRef>(::SeatRef, "[A-E][1-8]".regex)
}

val allSeats = ('A'..'E').flatMap { row -> (1..8).map { SeatRef.of("$row$it") } }

class FanId private constructor(value: UUID) : UUIDValue(value) {
    companion object : UUIDValueFactory<FanId>(::FanId)
}

data class Booking(override val id: SeatRef, val fan: FanId) : Identified<SeatRef>

val seatField = FieldName.of("seat")

class BoxOffice(tables: Tables) {
    private val bookings = tables<SeatRef, Booking>(TableName.of("bookings"))

    fun bookings() = bookings.page().items

    fun booking(seat: SeatRef) = bookings.get(seat)

    fun reserve(seat: SeatRef, fan: FanId) = bookings.insert(Booking(seat, fan))

    fun release(booking: Booking) = bookings.delete(booking.id)
}
```



`FanId` is a value type too. `seatField` names the field that an error is shown against.

## Step 3. Rules and refusals

Change `feature.kt`:





```kotlin
import org.http4k.fanbelt.feature.Allowed
import org.http4k.fanbelt.feature.Changes
import org.http4k.fanbelt.feature.Denied
import org.http4k.fanbelt.feature.Feature
import org.http4k.fanbelt.feature.Rejected
import org.http4k.fanbelt.state.topic

object BoxOfficeFeature : Feature<BoxOffice, FanId>(::BoxOffice) {
    val bookings by state { boxOffice -> boxOffice.bookings() }

    val yourBooking by rule { ctx, fan, seat: SeatRef ->
        val booking = ctx.domain.booking(seat)
        when {
            booking == null -> Rejected(seatField, "You have no reservation of $seat")
            booking.fan != fan -> Denied
            else -> Allowed(booking)
        }
    }

    val reserve by operation { boxOffice, fan, seat: SeatRef ->
        val booking = boxOffice.booking(seat)
        when {
            booking == null -> {
                boxOffice.reserve(seat, fan)
                Changes.of(bookings.topic())
            }
            booking.fan == fan -> Changes.none()
            else -> Rejected(seatField, "Someone just took $seat")
        }
    }

    val release by operation(yourBooking) { boxOffice, _, _: SeatRef, booking ->
        boxOffice.release(booking)
        Changes.of(bookings.topic())
    }
}
```



- **The feature's second type is its actor:** who does each operation. Here it is the fan, so each operation gets the `FanId` of the fan who clicked.
- **`reserve` refuses a seat someone else holds.** `Rejected` carries a message that the page shows to that fan only. Two fans can click one seat at the same moment, but a theatre's writes never overlap, so the second fan always sees the first fan's booking.
- **`yourBooking` is a rule.** It decides who may act on a seat, and it hands the booking it found to the operation. A fan with no booking gets `Rejected`. A fan who tries to release someone else's seat gets `Denied`, a 403, because the page never offers them that button.
- **`release` names its rule,** so its block runs only when the rule allows it.

Rules are your security. Anyone can send a POST by hand, so refuse in the rule. The page only hides the button.

## Step 4. Your seats, and errors

Change `page.kt`:





```kotlin
import org.http4k.fanbelt.page.Admitted
import org.http4k.fanbelt.page.Layout
import org.http4k.fanbelt.page.Page
import org.http4k.fanbelt.page.PageShell
import org.http4k.fanbelt.page.Region
import org.http4k.fanbelt.page.Viewing
import org.http4k.fanbelt.tenancy.Workspace
import org.http4k.template.TemplateRenderer
import org.http4k.template.ViewModel

data class SeatButton(val seat: SeatRef, val number: Int, val fan: String)

data class SeatRow(val label: Char, val seats: List<SeatButton>)

data class SeatsView(val rows: List<SeatRow>) : ViewModel

data class YoursView(val seats: List<SeatRef>) : ViewModel

data class ShowSignals(val seat: String = "")

data class ShowPageView(val shell: PageShell, val fan: FanId) : ViewModel

fun ShowPage(workspace: Workspace, renderer: TemplateRenderer): Page {
    val seats = Region("seats", renderer, BoxOfficeFeature.bookings) { bookings ->
        val holders = bookings.associate { it.id to it.fan.toString() }
        SeatsView(allSeats.groupBy { it.row }.map { (row, seats) ->
            SeatRow(row, seats.map { SeatButton(it, it.number, holders[it].orEmpty()) })
        })
    }
    val yours = Region("yours", renderer, BoxOfficeFeature.bookings) { bookings, fan: FanId ->
        YoursView(bookings.filter { it.fan == fan }.map { it.id }.sortedBy { it.value })
    }

    val layout = Layout(listOf(seats, yours), renderer, signals = ShowSignals()) { shell, (fan): Admitted<FanId, Unit, Unit> -> ShowPageView(shell, fan) }
    return Page(workspace, layout, Viewing(::fan))
}
```



- **The seat map is the same for everyone.** Each seat carries the id of the fan who holds it, and each fan's page colours their own seats with one CSS rule.
- **`yours` lists your seats.** All fans share one model, the bookings, and the view picks the seats of whoever is looking.
- **`Viewing(::fan)`** tells the page how to find the fan for each request.
- **`ShowSignals`** declares the page's signals: small pieces of state in the browser. A `Rejected` on `seatField` sets `$errors.seat`.

Change the templates. The page shows the error, colours your seats and adds the `yours` region:





```html
<!doctype html>
<html lang="en">
<head>
  <base href="{{shell.base}}">
  <meta charset="utf-8">
  <title>Box office</title>
  <script type="module" src="https://cdn.jsdelivr.net/gh/starfederation/datastar@v1.0.4/bundles/datastar.js"></script>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 32rem; margin: 3rem auto; }
    .row { display: flex; gap: .4rem; margin: .4rem 0; }
    .seat { width: 2.4rem; height: 2.4rem; border: 1px solid #ccc; border-radius: .4rem; background: white; cursor: pointer; }
    .seat:not([data-fan=""]) { background: #bbb; color: transparent; }
    .seat[data-fan="{{fan}}"] { background: #f3a634; color: black; }
    .error { color: #b3263f; }
  </style>
</head>
<body data-init="{{shell.connect}}" data-signals="{{shell.signals}}">
  <h1>Midnight Owls</h1>
  {{{shell.regions.seats}}}
  <p class="error" data-show="$errors.seat" data-text="$errors.seat"></p>
  {{{shell.regions.yours}}}
</body>
</html>

```



Each seat says who holds it:





```html
<div id="seats">
{{#each rows}}
  <div class="row">{{label}} {{#each seats}}<button id="seat-{{seat}}" class="seat" data-fan="{{fan}}" data-on:click="@post('seats/{{seat}}/reserve')">{{number}}</button>{{/each}}</div>
{{/each}}
</div>

```



Create the template for your seats:





```html
<div id="yours">
  <h2>Your seats</h2>
  <ul>{{#each seats}}<li>{{this}} <button id="release-{{this}}" data-on:click="@post('seats/{{this}}/release')">Release</button></li>{{/each}}</ul>
</div>

```



## Step 5. The routes

Change `App` in `App.kt`. It binds `release`, gives each operation the fan, and puts `EnsureFan` in front:





```kotlin
fun App(infra: AppInfra): Node {
    val workspace = Workspace(infra, "/theatres/{theatre}")
    val renderer = HandlebarsTemplates().CachingClasspath()

    val theatre = poly(
        listOf(
            routes(
                "/seats/{seat}/reserve" bind POST to workspace.execute(BoxOfficeFeature.reserve, ::fan, input = seat),
                "/seats/{seat}/release" bind POST to workspace.execute(BoxOfficeFeature.release, ::fan, input = seat),
            )
        ),
        "/" bind ShowPage(workspace, renderer),
    )
    return Node(EnsureFan.then(workspace.routes(theatre)), infra)
}
```



## Step 6. Run it

Run `main`, and open the page in two browsers: one normal window and one private window, so that each is a different fan. Reserve a seat in one. It shows in orange there, and in grey in the other. Click the same seat in the second window, and it says "Someone just took" that seat. Release it in the first window, and it is free in both.

In the next part, the page shows who else is watching.

