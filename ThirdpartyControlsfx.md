ControlsFX extensions
---------------------

#### Extending coroutines

```kotlin
hyperlinkLabel.onAction {
    doSomethingInBackground()
}
```

#### Extending layouts
ControlsFX has some useful layouts like `CheckListView`, `GridView`, `MasterDetailPane`, etc.

```kotlin
gridView<Person> {
    items = observableListOf(person1, person2)
}

masterDetailPane {
    masterListView<Person> {
        // do something   
    }
    detailPane {
        // do something
    }
}
```