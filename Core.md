Core artifact is the base dependency of any other artifact.
It contains internal components used across ktfx libraries, while some are extendable.

Managers for layout DSL
-----------------------
A layout manager manages its children to be added with Kotlin DSL,
they include `NodeManager`, `TitledPaneManager`, `MenuManager`, `MenuItemManager`, and `TabManager`.

```kotlin
class MyPane : MyOtherPane, NodeManager {

    override fun getChildren() = getNodes()

    init {
        label("Hi")
        button("Hi back") {
            setOnAction {
                sayHi()
            }
        }
    }
}

open class MyOtherPane : Node {

    fun getNodes(): MutableCollection<Node> = ...
}
```

Annotations
-----------
Use `LayoutDsl` to delimit DSL.