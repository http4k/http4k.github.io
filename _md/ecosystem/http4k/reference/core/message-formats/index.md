# Core: Message formats


## Wire format

The `toString()` of an http4k `HttpMessage` gives the message in HTTP wire format. This makes it simple to capture streams of HTTP messages and replay them later.

## curl

`toCurl()` makes a `curl` command for a request. Put it in audit logs, so that you can replay the exact request when you need to:





```kotlin
package content.ecosystem.http4k.reference.core

import org.http4k.core.Method.POST
import org.http4k.core.Request
import org.http4k.core.body.toBody
import org.http4k.core.toCurl

val curl = Request(POST, "http://httpbin.org/post").body(listOf("foo" to "bar").toBody()).toCurl()
// curl -X POST --data "foo=bar" "http://httpbin.org/post"
```



