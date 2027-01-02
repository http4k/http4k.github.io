# Live Apps with Fanbelt Part 3: Who's here


In this part the page shows who else is looking at the show. The list changes when someone opens the page, and again when they close it.

## Step 1. A name for each fan

Add a name to `FanId` in `domain.kt`, so the page can show someone:





```kotlin
class FanId private constructor(value: UUID) : UUIDValue(value) {
    val name get() = names[(value.leastSignificantBits and 0xff).toInt() % names.size]

    companion object : UUIDValueFactory<FanId>(::FanId)
}

private val names = listOf("Otter", "Badger", "Heron", "Lynx", "Panda", "Fox", "Owl", "Hare", "Seal", "Wren")
```



## Step 2. Presence

Add a presence and a visit to `BoxOfficeFeature` in `feature.kt`:





```kotlin
val watching by presence(FanId)

val watch by visit { scope, fan -> scope.join(watching, fan) }
```



- **A presence is the third kind of state:** who is here now. You read it as you read any state, and it has a topic too.
- **It isn't stored.** A fan is in it while their page is open. Joining and leaving publish its topic, as an operation does.
- **A visit runs when a page connects, and returns what to undo when it disconnects.**
- **`join` puts the fan in `watching`, and gives back a `Subscription` that takes them out again.** `watch` returns it, so when the fan closes the page, Fanbelt closes it, and the fan leaves.

## Step 3. Show who is watching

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

data class WatchingView(val names: List<String>) : ViewModel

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
    val watching = Region("watching", renderer, BoxOfficeFeature.watching) { here ->
        WatchingView(here.keys.map { it.name }.sorted())
    }

    val layout = Layout(listOf(seats, yours, watching), renderer, signals = ShowSignals()) { shell, (fan): Admitted<FanId, Unit, Unit> -> ShowPageView(shell, fan) }
    return Page(workspace, layout, Viewing(::fan, BoxOfficeFeature.watch))
}
```



- **The `watching` region shows the presence.** Its model is each fan who is here.
- **`Viewing(::fan, BoxOfficeFeature.watch)`** runs the visit when each page connects.

Add the region to the page template:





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
  {{{shell.regions.watching}}}
</body>
</html>

```



Create its template:





```html
<div id="watching">
  <h2>Watching now</h2>
  <ul>{{#each names}}<li>{{this}}</li>{{/each}}</ul>
</div>

```



## Step 4. Run it

Run `main`, and open the page in a normal window and a private window. Each lists two fans. Close one, and a few seconds later the other lists one.

So far the theatre has one show. In the next part it has many, and each one updates on its own.

