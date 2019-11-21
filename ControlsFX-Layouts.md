#### MasterDetailPane
A master / detail pane is used to display two nodes with a strong relationship to each other. Paired with Ktfx Layouts, invoking the dsl first will set its master pane, followed by detail pane.

```kotlin
masterDetailPane {
    val userTable = tableView<User>() // this table will be master
    val phoneNumberList = listView<String>() // this list will be detail
    pane() // invoking the third will throw a runtime error
}
```
