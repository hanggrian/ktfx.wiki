The goal of `ktfx-commons` is to make JavaFX development with Kotlin more
concise, pleasant, and idiomatic.
It is an explicit goal of this artifact to not add any new features to the
existing JavaFX APIs.

General rules:
 * No instances (class, interface, object, etc.), just extension functions.
 * Class and package names are equal to those in `javafx` package.

Properties
----------
Wraps primitive value or object into property.

```kotlin
val readOnlyNameProperty = name.toProperty()
val nameProperty = name.toMutableProperty()
```

Property has nullable value, check its nullability and clear.

```kotlin
fun toggle() = when {
    nameProperty.hasValue() -> nameProperty.clear()
    else -> nameProperty.value = "Cool Dude"
}
```

Observable values
-----------------
Observable values are the base model of JavaFX properties.

#### Observable delegation
Unfortunately, this could only be done by manually importing `getValue` and `setValue`.

```kotlin
import ktfx.beans.value.getValue
import ktfx.beans.value.setValue

val readOnlyNameProperty = "Awesome Dude".toProperty()
val readOnlyName: String by readOnlyNameProperty

val nameProperty = "Regular Dude".toMutableProperty()
var name: String by nameProperty
```

#### Observable number operators
Much like number operators in binding section,
there are operators to compose properties.

```kotlin
val totalProperty = qtyProperty * priceProperty
```

#### Observable infix functions
In addition to number operators, infix functions are available for boolean properties and general comparison.

```kotlin
val reverseProperty = !radioButton.checkedProperty() // natively supported by Kotlin
val allCheckedProperties = checkBox1.checkedProperty() and checkBox2.checkedProperty()
val anyCheckedProperties = toggleButton1.checkedProperty() or toggleButton2.checkedProperty()
val equalProperty = label1.textProperty() eq label2.textProperty()
val notEqualProperty = numberProperty1 neq numberProperty2
```

Launching app
-------------
Launch JavaFX application by providing type and arguments.

```kotlin
class App : Application {
    companion object {
         @JvmStatic fun main(vararg args: String) = launch<App>(*args)
    }
}
```

You can also provide second type as app preloader.

```kotlin
class App : Application {
    companion object {
        @JvmStatic fun main(vararg args: String) = launch<App, Loader>(*args)
    }
}

class Loader : Preloader {
    ...
}
```

Threads and features
--------------------
Run code in JavaFX thread, or check whether or not current code is running on JavaFX thread.

```kotlin
val result = isFxThread()

later {
    doSomething()
    isFxThread() // is always true
}
```

Checking a feature is available directly from `ConditionalFeature`.

```kotlin
if (ConditionalFeature.INPUT_TOUCH.isSupported()) {
    doSomething()
}
```

Task and service
----------------
Create JavaFX service using Kotlin DSL. Following Kotlin standard library convention of builder naming (e.g.: `buildString`, `buildIterator`, `buildSequence`).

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

Duration operators
------------------
`javafx.util.Duration` can be added, substracted, multiplied, and divided using operators.

Pair conversion
---------------
Convert `javafx.util.Pair` to `kotlin.Pair` and vice-versa with `toKotlinPair()` and `toFxPair()`.