## General
Each service exposes endpoints as functions depending on the resource.

## Parsed responses
The default functions return a parsed response as a model object.

### Convention

#### Get items
You can access the base endpoint (for example: `/artworks`) like this:
```text
{yourService}.getItems()
```

For example:
```kotlin
val artworkService = ArtworkService()

val response = artworkService.getItems(limit = 2)
```

#### Search
You can access the search endpoint (for example: `/artworks/search`) like this:
```text
{yourService}.search()
```
For example:
```kotlin
val artworkService = ArtworkService()

val response = artworkService.search(search = "monet")
```


#### By ID
You can access the "get by id" endpoint (for example: `/artworks/4`) like this:
```text
{yourService}.getById()
```

For example:
```kotlin
val artworkService = ArtworkService()

val response = artworkService.getById(id = 4)
```

#### Manifest
This is an artwork-exclusive endpoint (`artworks/4/manifest.json`). You can access it like this:
```text
{yourArtworkService}.getArtworkManifest(id = 4)
```

For example:
```kotlin
val artworkService = ArtworkService()

val response = artworkService.getArtworkManifest(id = 4)
```

### Availability
All endpoints are supported.

## HTTP Responses
You can also obtain the response as `HttpResponse`.

### Convention

To get `HttpResponse` as response:
```text
{yourService}.{NormalEndpoint} + AsHttpResponse()
```

For example:
```kotlin
val artworkService = ArtworkService()

val response = artworkService.getItemsAsHttpResponse(limit = 2)
```
### Availability
For every regular endpoint there is a complementary "AsHttpResponse" endpoint.