Choosing files and directories
------------------------------
Pick files and directories like dialogs.

```kotlin
val file = window.chooseFile("Any file")
val files = window.chooseFiles(ExtensionFilter("Portable File Document", "*.pdf"))
val saveFile = window.chooseSaveFile("File to save")

val directory = window.chooseDirectory("Choose folder")
```

Stage extensions
----------------
Stage receives some convenient methods to change sizes as in Region.

```kotlin
stage.setMinSize(100.0, 200.0)
stage.maxSize = 300.0
```