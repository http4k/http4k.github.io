# Live Apps with Fanbelt Part 4: Many shows


In this part the theatre has many shows, each with its own seats and its own audience. A reservation at one show changes the pages for that show and no other. The app also runs more than one theatre.

## Step 1. Shows

Change `domain.kt`:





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
import org.http4k.fanbelt.store.eq
import org.http4k.fanbelt.store.invoke
import java.util.UUID

class SeatRef private constructor(value: String) : StringValue(value) {
    val row get() = value.first()
    val number get() = value.drop(1).toInt()

    companion object : StringValueFactory<SeatRef>(::SeatRef, "[A-E][1-8]".regex)
}

val allSeats = ('A'..'E').flatMap { row -> (1..8).map { SeatRef.of("$row$it") } }

class FanId private constructor(value: UUID) : UUIDValue(value) {
    val name get() = names[(value.leastSignificantBits and 0xff).toInt() % names.size]

    companion object : UUIDValueFactory<FanId>(::FanId)
}

private val names = listOf("Otter", "Badger", "Heron", "Lynx", "Panda", "Fox", "Owl", "Hare", "Seal", "Wren")

class ShowId private constructor(value: String) : StringValue(value) {
    companion object : StringValueFactory<ShowId>(::ShowId, "[a-z0-9-]+".regex)
}

class ShowSeat private constructor(value: String) : StringValue(value) {
    val show get() = ShowId.of(value.substringBefore(':'))
    val seat get() = SeatRef.of(value.substringAfter(':'))

    companion object : StringValueFactory<ShowSeat>(::ShowSeat, "[a-z0-9-]+:[A-E][1-8]".regex)
}

fun ShowSeat(show: ShowId, seat: SeatRef) = ShowSeat.of("$show:$seat")

data class Show(override val id: ShowId, val title: String) : Identified<ShowId>

data class Booking(override val id: ShowSeat, val fan: FanId, val show: ShowId = id.show) : Identified<ShowSeat>

val seatField = FieldName.of("seat")

class BoxOffice(tables: Tables) {
    private val shows = tables<ShowId, Show>(TableName.of("shows"))
    private val bookings = tables<ShowSeat, Booking>(TableName.of("bookings"))

    fun addShow(title: String) = shows.insert(Show(ShowId.of(title.lowercase().replace(' ', '-')), title))

    fun shows() = shows.page().items

    fun show(id: ShowId) = shows.get(id)

    fun bookings(show: ShowId) = bookings.page(Booking::show eq show).items

    fun booking(seat: ShowSeat) = bookings.get(seat)

    fun reserve(seat: ShowSeat, fan: FanId) = bookings.insert(Booking(seat, fan))

    fun release(booking: Booking) = bookings.delete(booking.id)
}
```



- **`ShowId` is the show's address,** such as `midnight-owls`.
- **`ShowSeat` is a seat at a show,** such as `midnight-owls:C4`. It is the booking's id, and the booking also keeps its `show`, to filter on.
- **`bookings(show)` reads only that show's bookings.** The filter runs in the database.

## Step 2. A key for each show

Change `feature.kt`:





```kotlin
import org.http4k.fanbelt.feature.Allowed
import org.http4k.fanbelt.feature.Changes
import org.http4k.fanbelt.feature.Denied
import org.http4k.fanbelt.feature.Feature
import org.http4k.fanbelt.feature.Rejected
import org.http4k.fanbelt.state.topic
import org.http4k.fanbelt.tenancy.Tenancy

object BoxOfficeFeature : Feature<BoxOffice, FanId>(::BoxOffice) {
    val shows by state { boxOffice -> boxOffice.shows() }
    val bookings by state(ShowId) { boxOffice, show -> boxOffice.bookings(show) }

    val watching by presence(FanId, ShowId)

    val watch by visit { scope, fan, show: ShowId -> scope.join(watching, fan, show) }

    val yourBooking by rule { ctx, fan, seat: ShowSeat ->
        val booking = ctx.domain.booking(seat)
        when {
            booking == null -> Rejected(seatField, "You have no reservation of ${seat.seat}")
            booking.fan != fan -> Denied
            else -> Allowed(booking)
        }
    }

    val reserve by operation { boxOffice, fan, seat: ShowSeat ->
        if (boxOffice.show(seat.show) == null) return@operation Rejected(seatField, "No such show")
        val booking = boxOffice.booking(seat)
        when {
            booking == null -> {
                boxOffice.reserve(seat, fan)
                Changes.of(bookings.topic(seat.show))
            }
            booking.fan == fan -> Changes.none()
            else -> Rejected(seatField, "Someone just took ${seat.seat}")
        }
    }

    val release by operation(yourBooking) { boxOffice, _, seat: ShowSeat, booking ->
        boxOffice.release(booking)
        Changes.of(bookings.topic(seat.show))
    }
}

object Theatres : Tenancy<BoxOffice, Unit>(::BoxOffice) {
    val open by creating { boxOffice, _, shows: List<String> ->
        shows.forEach(boxOffice::addShow)
        Changes.none()
    }
}
```



- **`bookings` and `watching` now take a key: the show.** `bookings.topic(show)` is a different topic for each show, so a reservation at one show reads and renders that show's pages again, and no others.
- **`Theatres` is a tenancy.** It says how to make a new theatre: here, with its shows. Each theatre has its own storage.

## Step 3. Two pages

Change `page.kt`:





```kotlin
import org.http4k.fanbelt.page.Admitted
import org.http4k.fanbelt.page.Layout
import org.http4k.fanbelt.page.Page
import org.http4k.fanbelt.page.PageShell
import org.http4k.fanbelt.page.Region
import org.http4k.fanbelt.page.Viewing
import org.http4k.fanbelt.tenancy.Workspace
import org.http4k.lens.Path
import org.http4k.lens.value
import org.http4k.template.TemplateRenderer
import org.http4k.template.ViewModel

val showId = Path.value(ShowId).of("show")
val seat = Path.value(SeatRef).of("seat")

data class ShowsView(val shows: List<Show>) : ViewModel

data class TheatrePageView(val shell: PageShell) : ViewModel

data class SeatButton(val seat: SeatRef, val number: Int, val fan: String)

data class SeatRow(val label: Char, val seats: List<SeatButton>)

data class SeatsView(val show: ShowId, val rows: List<SeatRow>) : ViewModel

data class YoursView(val show: ShowId, val seats: List<SeatRef>) : ViewModel

data class WatchingView(val names: List<String>) : ViewModel

data class ShowSignals(val seat: String = "")

data class ShowPageView(val shell: PageShell, val title: String, val fan: FanId) : ViewModel

fun TheatrePage(workspace: Workspace, renderer: TemplateRenderer): Page {
    val shows = Region("shows", renderer, BoxOfficeFeature.shows) { shows -> ShowsView(shows) }
    return Page(workspace, Layout(listOf(shows), renderer) { shell -> TheatrePageView(shell) }, Viewing(::fan))
}

fun ShowPage(workspace: Workspace, renderer: TemplateRenderer): Page {
    val seats = Region("seats", renderer, showId, BoxOfficeFeature.bookings) { bookings, show ->
        val holders = bookings.associate { it.id.seat to it.fan.toString() }
        SeatsView(show, allSeats.groupBy { it.row }.map { (row, seats) ->
            SeatRow(row, seats.map { SeatButton(it, it.number, holders[it].orEmpty()) })
        })
    }
    val yours = Region("yours", renderer, showId, BoxOfficeFeature.bookings) { bookings, fan: FanId, show ->
        YoursView(show, bookings.filter { it.fan == fan }.map { it.id.seat }.sortedBy { it.value })
    }
    val watching = Region("watching", renderer, showId, BoxOfficeFeature.watching) { here, _ ->
        WatchingView(here.keys.map { it.name }.sorted())
    }

    val layout = Layout(listOf(seats, yours, watching), renderer, signals = ShowSignals()) { shell, (fan, show): Admitted<FanId, ShowId, Unit> ->
        ShowPageView(shell, show.value, fan)
    }
    return Page(workspace, layout, Viewing(::fan, showId, BoxOfficeFeature.watch))
}
```



- **`TheatrePage` lists the shows.** Its region has no key.
- **`ShowPage` takes its key from the URL** with the `showId` lens, and each of its regions reads that show. Everyone looking at one show shares one model.
- **The `yours` view gets the fan and the key.**

Create the templates for the list of shows:





```html
<!doctype html>
<html lang="en">
<head>
  <base href="{{shell.base}}">
  <meta charset="utf-8">
  <title>Box office</title>
  <script type="module" src="https://cdn.jsdelivr.net/gh/starfederation/datastar@v1.0.4/bundles/datastar.js"></script>
  <style>body { font-family: system-ui, sans-serif; max-width: 32rem; margin: 3rem auto; }</style>
</head>
<body data-init="{{shell.connect}}">
  <h1>What's on</h1>
  {{{shell.regions.shows}}}
</body>
</html>

```







```html
<div id="shows">
  <ul>{{#each shows}}<li><a href="shows/{{id}}">{{title}}</a></li>{{/each}}</ul>
</div>

```



The show page's templates now put the show in each URL:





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
  <p><a href="./">What's on</a></p>
  <h1>{{title}}</h1>
  {{{shell.regions.seats}}}
  <p class="error" data-show="$errors.seat" data-text="$errors.seat"></p>
  {{{shell.regions.yours}}}
  {{{shell.regions.watching}}}
</body>
</html>

```







```html
<div id="seats">
{{#each rows}}
  <div class="row">{{label}} {{#each seats}}<button id="seat-{{seat}}" class="seat" data-fan="{{fan}}" data-on:click="@post('shows/{{../../show}}/seats/{{seat}}/reserve')">{{number}}</button>{{/each}}</div>
{{/each}}
</div>

```







```html
<div id="yours">
  <h2>Your seats</h2>
  <ul>{{#each seats}}<li>{{this}} <button id="release-{{this}}" data-on:click="@post('shows/{{../show}}/seats/{{this}}/release')">Release</button></li>{{/each}}</ul>
</div>

```



## Step 4. Routes and theatres

Change `App.kt`:





```kotlin
import org.http4k.core.Method.POST
import org.http4k.core.Request
import org.http4k.core.then
import org.http4k.fanbelt.infrastructure.AppInfra
import org.http4k.fanbelt.infrastructure.AppRuntime
import org.http4k.fanbelt.infrastructure.Node
import org.http4k.fanbelt.page.bind
import org.http4k.fanbelt.tenancy.TenantId
import org.http4k.fanbelt.tenancy.Workspace
import org.http4k.fanbelt.tenancy.execute
import org.http4k.fanbelt.tenancy.invoke
import org.http4k.routing.bind
import org.http4k.routing.poly
import org.http4k.routing.routes
import org.http4k.server.Jetty
import org.http4k.template.HandlebarsTemplates

fun App(infra: AppInfra): Node {
    val workspace = Workspace(infra, "/theatres/{theatre}")
    val renderer = HandlebarsTemplates().CachingClasspath()
    val showSeat = { request: Request -> ShowSeat(showId(request), seat(request)) }

    val theatre = poly(
        listOf(
            routes(
                "/shows/{show}/seats/{seat}/reserve" bind POST to workspace.execute(BoxOfficeFeature.reserve, ::fan, input = showSeat),
                "/shows/{show}/seats/{seat}/release" bind POST to workspace.execute(BoxOfficeFeature.release, ::fan, input = showSeat),
            )
        ),
        "/shows/{show}" bind ShowPage(workspace, renderer),
        "/" bind TheatrePage(workspace, renderer),
    )
    return Node(EnsureFan.then(workspace.routes(theatre)), infra)
}

fun main() {
    val infra = AppInfra(AppRuntime())
    App(infra).asServer(Jetty(9000)).start()
    Theatres.open(infra, TenantId.of("demo"), listOf("Midnight Owls", "The Lantern Choir"))
    Theatres.open(infra, TenantId.of("palace"), listOf("Hamlet"))
    println("Open http://localhost:9000/theatres/demo/ in two browsers")
}
```



`main` opens two theatres, each with its own shows.

## Step 5. Run it

Run `main`, and open `http://localhost:9000/theatres/demo/`. Open one show in two windows, and a different show in a third. Reserve a seat in the first window. The second window shows it, and the third doesn't change. Then open `http://localhost:9000/theatres/palace/`: a different theatre, with its own shows.

The app is complete. In the next three parts you test it, with one scenario that runs three ways.

