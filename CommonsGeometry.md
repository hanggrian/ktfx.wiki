Mostly Kotlin operators and components de-structuring since `javafx.geometry` is full of data classes.

Positioning
-----------
Combine vertical and horizontal positions, de-structure them, and check matching positions.

```kotlin
val pos = VPos.TOP + HPos.RIGHT

val (hpos, vpos) = pos

if (VPos.BOTTOM in pos) {
    doSomething()
} else if (HPos.LEFT in pos) {
    doSomethingElse()
}
```

Others
------
2D and 3D points have operators.

```kotlin
val pointA = Point2D(0.0, 0.0) + Point2D(1.0, 1.0)
val pointB = Point2D(0.0, 0.0) - Point2D(1.0, 1.0)

val (x, y) = pointA
```

Below are all other type de-structuring.

```kotlin
val (top, right, bottom, left) = Insets(0.0, 15.0, 0.0, 15.0)
```
