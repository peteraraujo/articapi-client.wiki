## General
The `ArticApiClient` takes an `HttpClientEngine`.
So you can use Ktor testing library's `MockEngine` to perform mock requests.

Example:
```kotlin
val engine = MockEngine { _: HttpRequestData ->
    respond(
        content = "",
        status = HttpStatusCode.OK,
        headers = headersOf(
            HttpHeaders.ContentType,
            "application/json"
        )
    )
}

val client = ArticApiClient(customEngine = engine)

// Test logic...
```