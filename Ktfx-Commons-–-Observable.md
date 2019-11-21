Creating properties
-------------------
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

Field delegation
----------------
Unfortunately, this could only be done by manually importing `getValue` and `setValue`.

```kotlin
import ktfx.beans.value.getValue
import ktfx.beans.value.setValue

val readOnlyNameProperty = finalString("Awesome Dude")
val readOnlyName: String by readOnlyNameProperty

val nameProperty = finalString("Regular Dude")
var name: String by nameProperty
```

Number operators
----------------
Much like number operators in binding section,
there are operators to compose properties.

```kotlin
val totalProperty = qtyProperty * priceProperty
```

Observable infix functions
--------------------------
In addition to number operators, infix functions are available for boolean properties and general comparison.

```kotlin
val reverseProperty = !radioButton.checkedProperty() // natively supported by Kotlin
val allCheckedProperties = checkBox1.checkedProperty() and checkBox2.checkedProperty()
val anyCheckedProperties = toggleButton1.checkedProperty() or toggleButton2.checkedProperty()
val equalProperty = label1.textProperty() eq label2.textProperty()
val notEqualProperty = numberProperty1 neq numberProperty2
```

Primitive conversion
--------------------
All primitive properties already have a function `asObject`, which converts this primitive into object-based properties. In contrast, function `asPrimitive` will revert the value back to primitive.

```kotlin
val primitive: DoubleProperty = doubleProperty()
val object: Property<Double> = primitive.asObject()
val primitiveAgain: DoubleProperty = object.asPrimitive()
```
