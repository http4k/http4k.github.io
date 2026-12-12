# Integrate Fanbelt with other systems


### Gradle setup

```kotlin
dependencies {
    
    implementation(platform("org.http4k:http4k-bom:6.68.0.0-ee"))

    implementation("org.http4k:http4k-fanbelt")
}
```

The [reference](/ecosystem/aether/reference/fanbelt/reference/) has the API.

### Input from another system

Another system changing what people see is an operation with a non-human actor. Here, a CI server reports each build, and a page shows the latest builds. The feature's actor is `Ci`:





```kotlin
data object Ci

data class BuildPosted(val status: String, val commit: String)

class BuildsFeature(random: Random) : Feature<BuildLog, Ci>({ tables -> BuildLog(tables, random) }) {
    val latest by state { it.latest() }

    val report by operation { log, _, posted: BuildPosted ->
        val (status, commit) = FieldName.of("status").check<BuildStatus>(posted.status, "A build is passing, failing or running")
            .zip(FieldName.of("commit").check(Commit, posted.commit, "A commit is 7 to 40 hex characters")) { status, commit -> status to commit }
            .orElse { return@operation it }
        log.record(status, commit)
        Changes.of(latest.topic())
    }
}
```



Bind the operation with `Statuses()` as its feedback, so it answers with status codes: `202` when accepted, `400` with the errors as text when rejected, and `403` or `404` when a rule refuses:





```kotlin
"/builds" bind POST to CatchLensFailure().then(ServerFilters.BearerAuth(ciToken)).then(
    workspace.execute(builds.report, { Ci }, Statuses()) { it.json<BuildPosted>() }
),
```



The operation returns its `Changes`, and every page showing the builds updates. Mount these routes beside the people's, outside their authentication ([Secure a Fanbelt app](/howto/secure_a_fanbelt_app/#authentication)).

### Reading from another system

A state can show what an outside service says: call its client inside the read. Here, a status page shows what a status service says about the tenant:





```kotlin
class StatusFeature(private val http: HttpHandler, private val clock: Clock) : Feature<Unit, Unit>({ }) {
    val current by derived { ctx ->
        ctx.stale(at = clock.instant() + ofMinutes(1))
        val response = http(Request(GET, "/status/${ctx.tenant}"))
        if (response.status.successful) ServiceStatus(response.bodyString()) else ServiceStatus.UNKNOWN
    }
}
```



Build the client over `AppRuntime.http`, so tests answer with a fake service:





```kotlin
StatusFeature(ClientFilters.SetBaseUriFrom(statusService).then(runtime.http), runtime.clock)
```

 A `Region` over `current` is written like any other, and a rule can ask a service the same way, to guard operations and pages ([who may see a page](/howto/secure_a_fanbelt_app/#who-may-see-a-page)).

- **`ctx.tenant` names the tenant to the service.** Code can read its tenant, never choose one.
- **There's no cache.** Every read calls the service, but a region's read is shared by everyone watching it, so calls follow redraws, not viewers. An operation's rule always decides on a fresh answer.
- **A change made in the service publishes nothing.** The region re-reads when a topic it watches is published, or at `ctx.stale(at = …)` (here, a minute on); otherwise it shows the old answer. A `read` inside a `TestTenant` fails a test if a state changes without either.
- **Decide what a failure means.** Here a failed call shows as `Unknown`. A rule should fail closed, and a derived state that throws shows its region's fallback and reports `RedrawFailed`.
- **Gotcha:** the call runs inside the transaction. A region's read holds a read transaction while it waits; an operation's rule holds the write lock, which on Postgres's default locking queues every other write in the tenant. Keep the call fast, and give the client a timeout.

### Showing work in progress

A job's lock keeps other runners away, not other writers. Here, a job charges each order with a payment provider, and a customer can cancel an order while its charge is with the provider. When the domain should know a job has started, the body says so with an operation before it calls out:





```kotlin
val charge by job(OrderId) { scope, id ->
    val order = scope.read(order, id)?.takeIf { it.status == Pending || it.status == Charging } ?: return@job
    if (order.status == Pending) scope.execute(charging, Actor.System, id)
    take(scope, order)
}
```



`charging` records the fact, and `paid` or `declined` records the provider's answer. `cancel` checks the status first:





```kotlin
val cancel by operation { orders, actor, id: OrderId ->
    val order = orders.order(id)
    if (actor !is Actor.Customer || order?.customer != actor.id) return@operation Denied
    if (order.status != Pending) return@operation Rejected(FieldName.of("order"), "This order can't be cancelled now")
    orders.mark(id, Cancelled)
    Changes.of(this.order.topic(id))
}
```



- **`Charging` is a fact,** so pages show it and rules use it: `cancel` refuses a charging order, and `paid` and `declined` accept only a charging one.
- **A run that dies mid-charge isn't stuck.** Its recorded key stays, so it runs again at start-up or the next heal, finds `Charging`, and carries on. The key's lock means no other runner is charging it, so there's no lease or timeout to keep; the provider call must be idempotent, as for any job.
- **Without it,** the operation that records the result decides from current state: `paid` for an order cancelled meanwhile is the domain's to settle, with a refund, say.

