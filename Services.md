## General
There is a service for every resource.

### Convention
Services can be obtain using:
```text
{Resource} + Service
```

For example, to get `Artwork` service:
```kotlin
val artworkService = ArtworkService()
```

### Availability
All resources are available.

## Service configuration
You can configure how a service process requests through its constructor.

For example, to change the `JSon` it uses to parse responses:

```kotlin
    val myCustomJson = Json {
        ignoreUnknownKeys = false
    }

    val artworkService = ArtworkService(
        json = myCustomJson
    )
```