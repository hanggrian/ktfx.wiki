Creating observable collections
-------------------------------
Following Kotlin standard library convention of collections naming (e.g.: `listOf`, `mutableListOf`, `setOf`, `mapOf`). Create mutable or immutable observable collections.

```kotlin
val empty = emptyObservableList()

val singleton = observableListOf(1)

val list = observableListOf(1, 2, 3)

val mutableSet = mutableObservableSetOf("Hello", "world")

val map = observableMapOf(1 to "Hello", 2 to "world")
```

Existing collections can also be converted.

```kotlin
val list = listOf(1, 2, 3).toObservableList()

val mutableList = setOf("Hello", "world").toMutableObservableList()
```

List bindings
-------------
Observable list has some extra binding composers.

```kotlin
val sizeBinding = observableList.size()

val emptyBinding = observableList.emptyBinding()
```
