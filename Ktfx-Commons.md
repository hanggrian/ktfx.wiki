Durations
---------
Create a duration quickly by specifying its division, starting from hour to millisecond.

```kotlin
val blink = 100.millis
val peek = 2.seconds
val poo = 5.minutes
val sleep = 8.hours
```

Duration value may be modified using Kotlin operator functions.

```
val addition = 1.5.minutes + 42.seconds
val substraction = 300.millis - 25.millis
val multiplication = 5.minutes * 3.0
val division = 10.2.hours / 2.5
val negation = -23.millis
```

Task and service
----------------
Create JavaFX service using Kotlin DSL.

```kotlin
val service = buildService {
    call {
        val resultCode = doSomethingInBackground()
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

String converter
----------------
Create custom `StringConverter` with Kotlin DSL.

```kotlin
val converter = buildStringConverter<Car> {
    fromString { Car(it) }
    toString { it.maker }
}

data class Car(val maker: String)
```

Once built, convert using Kotlin operators.

```kotlin
val subaru = Car("Subaru")
val maker1 = converter(subaru) // equivalent to toString

val maker2 = "Honda"
val honda = converter[maker2] // equivalent to fromString
```

Others
------

### Application
Launch JavaFX application by providing type and arguments.

```kotlin
class App : Application {
    companion object {
         @JvmStatic fun main(vararg args: String) = launch<App>(*args)
    }
}
```

### Pair conversion & destructuring
Both JavaFX and Kotlin have `Pair`, which can be confusing at times.

```kotlin
val kotlin: kotlin.Pair<String, String> = "Hello" to "World"
val fx: javafx.util.Pair<String, String> = kotlin.toFxPair()
val kotlinAgain: kotlin.Pair<String, String> = fx.toKotlinPair()

val person = "Scott" to 32
val (name, age) = person
```

[StandardKt]: https://github.com/JetBrains/kotlin/blob/master/libraries/stdlib/src/kotlin/util/Standard.kt
