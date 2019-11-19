Getting started with layout DSL
-------------------------------

#### Understanding invokables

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