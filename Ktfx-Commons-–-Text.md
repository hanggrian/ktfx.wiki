Font
----
To use system font with custom size, use `pt`.

```kotlin
headerText.font = 24.pt
bodyText.font = 12.pt
captionText.font = 8.5.pt
```

To change more than its size, use `fontOf`.

```kotlin
successLabel.font = fontOf("Helvetica") // default weight and size
warningLabel.font = fontOf(FontWeight.BOLD, 18.0) // default family
errorLabel.font = fontOf("Arial", FontWeight.BLACK, 22.0)
```

To use fonts that are not in the system, use `loadFont`. Compatible with url string or `InputStream`.

```kotlin
inputField.font = loadFont("path/to/ttf", 13.0)
val myFont = fontFile.inputStream().use { loadFont(it) }  // default size
```
