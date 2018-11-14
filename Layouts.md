`ktfx-layouts` supports writing dynamic JavaFX layouts with Kotlin DSL.
Due to its complexity, there are instances of class (`LayoutManager`) in this artifact.

General rules:
 * Classes prefixed with `_` character are marked as internal DSL components.
 * All classes are packaged under `ktfx.layouts`.

#### Understanding invokable

A layout invokable manages its children to be added with Kotlin DSL,
they include `NodeInvokable`, `TitledPaneInvokable`, `MenuInvokable`, `MenuItemInvokable`, and `TabInvokable`.

```kotlin
class MyPane : MyOtherPane, NodeInvokable {

    override operator fun Node.invoke(): Node {
         // custom implementation
    }

    init {
        label("Hi")
        button("Hi back") {
            setOnAction {
                sayHi()
            }
        }
    }
}
```
