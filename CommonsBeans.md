Binding
-------
JavaFX bindings are a powerful feature that suffers from code efficiency in Java. This section explains how it can be simplified using Kotlin extensions.

#### Custom bindings
Create bindings from custom dependencies and logic.

```kotlin
val textsBinding = stringBindingOf(label1.textProperty(), label2.textProperty()) {
    "${label1.text} and ${label2.text}"
}

val checkedBinding = booleanBindingOf(checkBox1.checkedProperty(), checkBox2.checkedProperty()) {
    checkBox1.isChecked && checkBox2.isChecked
}

val totalBinding = intBindingOf(qtyProperty, priceProperty) {
    qtyProperty.value * priceProperty.value
}

val personBinding = bindingOf(label.textProperty(), slider.valueProperty()) {
    Person(label.text, )
}

class Person(name: String, age: Int)
```

#### Number binding operators
Number bindings can be chained with other values using operators. Available operators are: `+`, `-`, `*`, and `/`.

```kotlin
val remainingBinding = totalBinding - debtProperty
val singleDependencyremainingBinding = totalBinding - debtProperty // the other param can be non-property value
```

#### Conditional bindings
If-else like logic while creating bindings.

```kotlin
val imageBinding = `when`(checkBox.selectedProperty())
    `then` selectedImage
    otherwise unselectedImage
```

Property
--------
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

Observable value
----------------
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
Much like number operators in binding section, there are operators to compose properties.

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
