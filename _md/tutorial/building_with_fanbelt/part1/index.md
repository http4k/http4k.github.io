# Live Apps with Fanbelt Part 1: A live page


In this tutorial you build a box office. Fans pick seats for a show, and everyone looking at the show sees each seat go, in their own browser, as it happens. At the end of each part you have an app that runs.

In this part you build the smallest live app: one show, a seat map, and a click that reserves a seat for everyone watching.

## Pre-requisites

- JDK 21 or greater, and a Gradle project for Kotlin.
- A familiarity with [Fanbelt](/ecosystem/aether/reference/fanbelt) concepts.

## Step 1. Set up the project

```kotlin
dependencies {
    
    implementation(platform("org.http4k:http4k-bom:6.68.0.0-ee"))

    implementation("org.http4k:http4k-fanbelt")
    implementation("org.http4k:http4k-template-handlebars")
    implementation("org.http4k:http4k-server-jetty")
}
```

Put every Kotlin file in this tutorial in `src/main/kotlin/boxoffice/`, and start each one with `package boxoffice`. Put every template in `src/main/resources/boxoffice/`. http4k finds a template by the name of its view model: `boxoffice.SeatsView` renders `boxoffice/SeatsView.hbs`.

## Step 2. The domain

Create `domain.kt`:





```kotlin
import dev.forkhandles.values.StringValue
import dev.forkhandles.values.StringValueFactory
import dev.forkhandles.values.regex
import org.http4k.fanbelt.store.Identified
import org.http4k.fanbelt.store.TableName
import org.http4k.fanbelt.store.Tables
import org.http4k.fanbelt.store.invoke

class SeatRef private constructor(value: String) : StringValue(value) {
    val row get() = value.first()
    val number get() = value.drop(1).toInt()

    companion object : StringValueFactory<SeatRef>(::SeatRef, "[A-E][1-8]".regex)
}

val allSeats = ('A'..'E').flatMap { row -> (1..8).map { SeatRef.of("$row$it") } }

data class Booking(override val id: SeatRef) : Identified<SeatRef>

class BoxOffice(tables: Tables) {
    private val bookings = tables<SeatRef, Booking>(TableName.of("bookings"))

    fun taken() = bookings.page().items.map { it.id }.toSet()

    fun reserve(seat: SeatRef) {
        if (bookings.get(seat) == null) bookings.insert(Booking(seat))
    }
}
```



- **`SeatRef` is a value type.** It accepts only a seat that exists, such as `C4`, so the rest of the app never handles raw text.
- **`Booking` is a row.** Fanbelt stores each row as a JSON document, keyed by its `id`.
- **`BoxOffice` is your logic.** It gets the tables for one transaction, and it reads and writes the bookings.

## Step 3. The feature

Create `feature.kt`:





```kotlin
import org.http4k.fanbelt.feature.Changes
import org.http4k.fanbelt.feature.Feature
import org.http4k.fanbelt.state.topic

object BoxOfficeFeature : Feature<BoxOffice, Unit>(::BoxOffice) {
    val taken by state { boxOffice -> boxOffice.taken() }

    val reserve by operation { boxOffice, _, seat: SeatRef ->
        boxOffice.reserve(seat)
        Changes.of(taken.topic())
    }
}
```



A feature says what people can see and what they can do.

- **`taken` is a state: a read with a name.** Its name is also its **topic**, which is how Fanbelt says "this state changed".
- **`reserve` is an operation: a change.** It writes in a transaction, and it ends with the topics it changed. After the transaction commits, Fanbelt tells every page that shows `taken` to read it again.

## Step 4. The page

Create `page.kt`:





```kotlin
import org.http4k.fanbelt.page.Layout
import org.http4k.fanbelt.page.Page
import org.http4k.fanbelt.page.PageShell
import org.http4k.fanbelt.page.Region
import org.http4k.fanbelt.tenancy.Workspace
import org.http4k.template.TemplateRenderer
import org.http4k.template.ViewModel

data class SeatButton(val seat: SeatRef, val number: Int, val taken: Boolean)

data class SeatRow(val label: Char, val seats: List<SeatButton>)

data class SeatsView(val rows: List<SeatRow>) : ViewModel

data class ShowPageView(val shell: PageShell) : ViewModel

fun ShowPage(workspace: Workspace, renderer: TemplateRenderer): Page {
    val seats = Region("seats", renderer, BoxOfficeFeature.taken) { taken ->
        SeatsView(allSeats.groupBy { it.row }.map { (row, seats) ->
            SeatRow(row, seats.map { SeatButton(it, it.number, it in taken) })
        })
    }
    return Page(workspace, Layout(listOf(seats), renderer) { shell -> ShowPageView(shell) })
}
```



- **A region is a live part of a page.** It shows one state through a view model. When the state changes, the region renders again and sends the new HTML to every browser that shows it.
- **A page is one URL.** It sends the first render, and then the browser asks the same URL for a stream that carries each new render.

Create the two templates. The page:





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
    .seat.taken { background: #bbb; color: transparent; }
  </style>
</head>
<body data-init="{{shell.connect}}">
  <h1>Midnight Owls</h1>
  {{{shell.regions.seats}}}
</body>
</html>

```



And the region:





```html
<div id="seats">
{{#each rows}}
  <div class="row">{{label}} {{#each seats}}<button id="seat-{{seat}}" class="seat{{#if taken}} taken{{/if}}" data-on:click="@post('seats/{{seat}}/reserve')">{{number}}</button>{{/each}}</div>
{{/each}}
</div>

```



The browser side is [Datastar](https://data-star.dev), a small script that gives HTML attributes behaviour:

- **`data-init="{{shell.connect}}"`** opens the page's stream when it loads.
- **`data-on:click="@post('…')"`** posts to the server when you click.
- **`id="seats"`** is how Datastar finds where to put the next render of the region. The template's first element must carry the region's id.

## Step 5. The app

Create `App.kt`:





```kotlin
import org.http4k.core.Method.POST
import org.http4k.fanbelt.infrastructure.AppInfra
import org.http4k.fanbelt.infrastructure.AppRuntime
import org.http4k.fanbelt.infrastructure.Node
import org.http4k.fanbelt.page.bind
import org.http4k.fanbelt.tenancy.PlainTenancy
import org.http4k.fanbelt.tenancy.TenantId
import org.http4k.fanbelt.tenancy.Workspace
import org.http4k.fanbelt.tenancy.execute
import org.http4k.fanbelt.tenancy.invoke
import org.http4k.lens.Path
import org.http4k.lens.value
import org.http4k.routing.bind
import org.http4k.routing.poly
import org.http4k.routing.routes
import org.http4k.server.Jetty
import org.http4k.template.HandlebarsTemplates

val seat = Path.value(SeatRef).of("seat")

fun App(infra: AppInfra): Node {
    val workspace = Workspace(infra, "/theatres/{theatre}")
    val renderer = HandlebarsTemplates().CachingClasspath()

    val theatre = poly(
        listOf(routes("/seats/{seat}/reserve" bind POST to workspace.execute(BoxOfficeFeature.reserve, input = seat))),
        "/" bind ShowPage(workspace, renderer),
    )
    return Node(workspace.routes(theatre), infra)
}

fun main() {
    val infra = AppInfra(AppRuntime())
    App(infra).asServer(Jetty(9000)).start()
    PlainTenancy.create(infra, TenantId.of("demo"))
    println("Open http://localhost:9000/theatres/demo/ in two browsers")
}
```



- **The route binds `reserve` to a POST.** The path lens turns `C4` into a `SeatRef`, and text such as `Z9` gets a 400.
- **The workspace puts each theatre at its own URL.** A theatre is a **tenant**: it has its own storage, and code in one theatre can't see another. Here there is only `demo`.
- **`Node` is the server.** It holds the app and the storage, and it starts them both.

## Step 6. Run it

Run `main`, and open `http://localhost:9000/theatres/demo/` in two browsers. Click a seat in one. It turns grey in both.

The click posted to `reserve`. The operation wrote the booking and named the topic `taken`. The seat map in each browser read `taken` again, rendered, and Datastar put the new HTML in place. The [overview](/ecosystem/aether/reference/fanbelt/#how-it-works) follows that loop step by step.

Anyone can take any seat, and nobody can give one back. In the next part you make it right.

