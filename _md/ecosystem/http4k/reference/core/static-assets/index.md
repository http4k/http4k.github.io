# Core: Static assets


To serve static assets, bind a path to a `static` block, as below. Give the block a `ResourceLoader`: `Classpath`, or `Directory` for hot reloading. The `ResourceLoader` companion object has both. Use `Directory` during development, and `Classpath` to serve assets from an UberJar in production. A "devmode" flag, set when you construct your app, usually chooses between them.

**Note:** do not set the `Classpath` to the root. If you do, it serves everything on your classpath, including Java class files.





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.routing.ResourceLoader.Companion.Classpath
import org.http4k.routing.ResourceLoader.Companion.Directory
import org.http4k.routing.bind
import org.http4k.routing.routes
import org.http4k.routing.static

val staticRoutes = routes(
    "/static" bind static(Classpath("/org/http4k/some/package/name")),
    "/hotreload" bind static(Directory("path/to/static/dir/goes/here"))
)
```



