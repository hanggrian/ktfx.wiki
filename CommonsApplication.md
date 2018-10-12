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