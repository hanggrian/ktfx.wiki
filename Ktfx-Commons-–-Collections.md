Creating observable collections
-------------------------------
Following [Kotlin Collections Overview], create observable collections with similar API.

### ObservableIntArray & ObservableFloatArray

### ObservableList

```kotlin
val emptyList = emptyObservableList()
val singletonList = observableListOf(1)
val list = observableListOf(1, 2, 3)
val mutableList = mutableObservableListOf()

val listFromArray = arrayOf(1, 2, 3).toObservableList()
```

### ObservableSet

```kotlin
val mutableSet = mutableObservableSetOf("Hello", "world")

val setFromSequence = sequenceOf("Hello", "world").toMutableObservableSet()
```

### ObservableMap

```kotlin
val map = observableMapOf(1 to "Hello", 2 to "world")
```

List bindings
-------------
Observable list has some extra binding composers.

```kotlin
val sizeBinding = observableList.size()
val emptyBinding = observableList.emptyBinding()
```

[Kotlin Collections Overview]: https://kotlinlang.org/docs/reference/collections-overview.html
