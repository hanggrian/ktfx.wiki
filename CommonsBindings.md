Bindings
--------
JavaFX bindings are a powerful feature that suffers from code efficiency in Java.
This section explains how it can be simplified using Kotlin extensions.

#### Custom bindings
Create bindings from custom dependencies and logic.

```kotlin
val textsBinding = buildStringBinding(label1.textProperty(), label2.textProperty()) {
    "${label1.text} and ${label2.text}"
}

val checkedBinding = buildBooleanBinding(checkBox1.checkedProperty(), checkBox2.checkedProperty()) {
    checkBox1.isChecked && checkBox2.isChecked
}

val totalBinding = buildIntBinding(qtyProperty, priceProperty) {
    qtyProperty.value * priceProperty.value
}

val personBinding = buildBinding(label.textProperty(), slider.valueProperty()) {
    Person(label.text, )
}

class Person(name: String, age: Int)
```

#### Number binding operators
Number bindings can be chained with other values using operators.
Available operators are: `+`, `-`, `*`, and `/`.

```kotlin
val remainingBinding = totalBinding - debtProperty
val singleDependencyremainingBinding = totalBinding - debtProperty // the other param can be non-property value
```

#### Conditional bindings
If-else like logic while creating bindings.

```kotlin
val imageBinding = When(checkBox.selectedProperty())
    then selectedImage
    otherwise unselectedImage
```