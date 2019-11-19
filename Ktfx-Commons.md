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

Observable values
-----------------
In JavaFX, properties are writable observable values.

```kotlin
val nameProperty = stringProperty() // property with nullable value
val balanceProperty = finalIntProperty(name) // read-only property
val personProperty = property<Person>(Person("Scott")) // custom property

data class Person(val name: String)
```

Property has nullable value, check its nullability and clear.

```kotlin
fun toggle() = when {
    nameProperty.hasValue() -> nameProperty.clear()
    else -> nameProperty.value = "Cool Dude"
}
```

#### Field delegation
Unfortunately, this could only be done by manually importing `getValue` and `setValue`.

```kotlin
import ktfx.beans.value.getValue
import ktfx.beans.value.setValue

val readOnlyNameProperty = finalString("Awesome Dude")
val readOnlyName: String by readOnlyNameProperty

val nameProperty = finalString("Regular Dude")
var name: String by nameProperty
```

#### Number operators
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

#### Primitive conversion
All primitive properties already have a function `asObject`, which converts this primitive into object-based properties. In contrast, function `asPrimitive` will revert the value back to primitive.

```kotlin
val primitive: DoubleProperty = doubleProperty()
val object: Property<Double> = primitive.asObject()
val primitiveAgain: DoubleProperty = object.asPrimitive()
```

Threads and features
--------------------
This part takes a clue from [StandardKt] but specified to work in JavaFX thread.

```kotlin
runLater {
    doSomething()
    isInFx() // is always true
}

val field = withLater(TextField()) {
    focus()
}

val label = Label().applyLater {
    animate()
}

val button = Button().alsoLater {
    it.click()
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

#### Application
Launch JavaFX application by providing type and arguments.

```kotlin
class App : Application {
    companion object {
         @JvmStatic fun main(vararg args: String) = launch<App>(*args)
    }
}
```

#### Pair conversion & destructuring
Both JavaFX and Kotlin have `Pair`, which can be confusing at times.

```kotlin
val kotlin: kotlin.Pair<String, String> = "Hello" to "World"
val fx: javafx.util.Pair<String, String> = kotlin.toFxPair()
val kotlinAgain: kotlin.Pair<String, String> = fx.toKotlinPair()

val person = "Scott" to 32
val (name, age) = person
```

[StandardKt]: https://github.com/JetBrains/kotlin/blob/master/libraries/stdlib/src/kotlin/util/Standard.kt
