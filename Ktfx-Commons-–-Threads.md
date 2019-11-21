Scope functions
---------------
Taking clue from [Kotlin Scope Functions], Ktfx provides similar API to execute a block of code in JavaFX application thread at unspecified near-future.

### runLater
Unlike `kotlin.run`, `ktfx.runLater` does not expect return type, simply because the code is executed later.

```kotlin
// without receiver
ktfx.runLater {
    doSomethingInFxThread()
}

// with receiver
val field = TextField()
field.runLater {
    requestFocus()
}
```

### withLater
Like `ktfx.runLater`, but accepts receiver as function parameter.

```kotlin
val button = Button("OK")
withLater(button) {
    fire()
}
```

### applyLater
Executing the code block later while returning the object of the receiver.

```kotlin
val dialog = Alert(AlertType.WARNING, "Are you sure?").applyLater {
    showAndWait()
}
```

### alsoLater
Like `ktfx.applyLater`, but moved receiver to function type parameter.

```kotlin
val label = Label().alsoLater {
    it.textProperty().bindBidirectional(otherLabel.textProperty())
}
```

### letLater
Like `ktfx.runLater`, but moved receiver to function type parameter.

```kotlin
val hyperlink = Hyperlink()
hyperlink.letLater {
    it.style = "-fx-text-inner-color: red;"
    it.applyCss()
}
```

Checking threads and features
-----------------------------
Simply run `ktfx.isFxThread()` to determines whether or not the calling thread is the JavaFX application thread.

```kotlin
runLater {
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

[Kotlin Scope Functions]: https://kotlinlang.org/docs/reference/scope-functions.html
