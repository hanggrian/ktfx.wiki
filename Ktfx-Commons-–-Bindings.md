Create bindings
---------------

#### Custom
Create binding specifying its dependencies and logic.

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

val personBinding = bindingOf<Person>(label.textProperty(), slider.valueProperty()) {
    Person(label.text, slider.value)
}

class Person(name: String, age: Int)
```

#### Conditional
If-else like logic while creating bindings.

```kotlin
val imageBinding = given(checkBox.selectedProperty())
    then selectedImage
    otherwise unselectedImage
```

Chain bindings
--------------

#### Boolean binding
Use `and`, `or`, `eq` and `neq` as a replacement to `&&`, `||`, `==` and `!=`.

```kotlin
loginButton.disableProperty().bind(emailField.textProperty().isEmpty or
    passwordField.textProperty().isEmpty)
```

#### Number binding
Number bindings can be chained with other values using Kotlin operators (`+`, `*`, `>`, etc.).

```kotlin
val remainingBinding = totalBinding - debtProperty
val singleDependencyRemainingBinding = totalBinding - debtProperty // the other param can be non-property value
```

#### String binding
Additional `eqIg` and `neqIg` (ignore case).

```kotlin
changeButton.disableProperty().bind(usernameField.textProperty() eqIg
    confirmUsernameField.textProperty())
```
