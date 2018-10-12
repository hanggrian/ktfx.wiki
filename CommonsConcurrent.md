Following Kotlin standard library convention of builder naming (e.g.: `buildString`, `buildIterator`, `buildSequence`).

Task and service
----------------
Create JavaFX service using Kotlin DSL.

```kotlin
val service = buildService {
    call {
        val resultCode = doSomething()
        resultCode
    }
    setOnSucceeded {
        celebrate()
    }
    setOnFailed {
        showSadFaces()
    }
}
service.start()
```