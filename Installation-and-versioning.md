## Installation

Artic API Client is available on Maven Central. To add it to your project, include the dependency below.

### `build.gradle.kts`
```kotlin
implementation("com:peteraraujo.articapi:articapi-client:1.0.1")

// If using toml libs:
implementation(libs.articapi.client)
```

### `build.gradle`
```groovy
implementation 'com:peteraraujo.articapi:articapi-client:1.0.1'

// If using toml libs:
implementation(libs.articapi.client)
```

### `libs.versions.toml`
```toml
[versions]
articapiclient = "1.0.1"

[libraries]
articapi-client = { module = "com:peteraraujo.articapi:articapi-client", version.ref = "articapiclient" }
```

## Versioning
The following chart shows the versions of Artic Api Client dependencies.

| Artic API Client | Kotlin | KTor   |
|------------------|--------|--------|
| 1.0.1            | 2.0.0  | 2.3.11 |