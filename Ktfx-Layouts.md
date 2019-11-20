Getting started
---------------

#### Why Ktfx Layouts?
By default, UI in JavaFX is written using FXML. That is inconvenient in the following ways:
 * It is not typesafe.
 * It is not null-safe.
 * It forces you to write almost the same code for every layout you make.
 * Most of all, it allows no code reuse.

While you can create UI programmatically, it's hardly done because it's somewhat ugly and hard to maintain. Here's a plain Kotlin version (one in Java is even longer):

```kotlin
val box = VBox()
val name = TextField()
val button = Button()
button.text = "Say Hello"
button.setOnClickListener {
    Alert(AlertType.NONE, "Hello").showAndWait()
}
layout.addView(name)
layout.addView(button)
```

A DSL makes the same logic easy to read, easy to write and there is no runtime overhead. Here it is again:

```kotlin
vbox {
    val name = textField()
    val button = button("Say Hello") {
        alert("Hello")
    }
}
```

Constraints
-----------

|            |     Anchorable     |      Alignable     |     Marginable     |      Growable      |  Grid Row & Column |
|------------|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|
| AnchorPane | :heavy_check_mark: |                    |                    |                    |                    |
| BorderPane |                    | :heavy_check_mark: | :heavy_check_mark: |                    |                    |
| FlowPane   |                    |                    | :heavy_check_mark: |                    |                    |
| GridPane   |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| HBox       |                    |                    | :heavy_check_mark: | :heavy_check_mark: |                    |
| StackPane  |                    | :heavy_check_mark: | :heavy_check_mark: |                    |                    |
| TilePane   |                    | :heavy_check_mark: | :heavy_check_mark: |                    |                    |
| VBox       |                    |                    | :heavy_check_mark: | :heavy_check_mark: |                    |