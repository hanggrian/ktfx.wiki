Choosing files and directories
------------------------------
Pick files and directories like dialogs.

```kotlin
fileChooser("Any file")
    .showOpenDialog(owner)

fileChooser("Some pdfs", ExtensionFilter("Portable File Document", "*.pdf"))
    .showOpenMultipleDialog()

directoryChooser("Customized folder chooser") {
    otherProperty.bind(titleProperty())
}.showDialog(owner)
```

Stage extensions
----------------
Stage receives some convenient methods to change sizes as in Region.

```kotlin
stage.setMinSize(100.0, 200.0)
stage.maxSize = 300.0
```