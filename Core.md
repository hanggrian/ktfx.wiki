Core artifact is the base dependency of any other artifact. It does contains several helpers for general use, otherwise full of internal components.

Padding
-------
In JavaFX, `Insets` usually represents padding. Instead, `Padding` is the extended version of this and it replaces `Insets` everywhere in ktfx.

```kotlin
val noPadding = Padding.EMPTY
val topPadding = Padding.top(10)
val rightPadding = Padding.right(10)
val bottomPadding = Padding.bottom(10)
val leftPadding = Padding.left(10)
val customPadding = Padding(top = 5, bottom = 5)
```

Fonts
-----
Because of a rule that commons artifact could not have any instances, font extensions are implemented with this Kotlin object.

```kotlin
val small = Fonts(10)
val arial = Fonts(family = "Arial")
val custom = Fonts("awesome.ttf")
```

Layout manager
--------------
`LayoutManager` is the base of all dynamic layout DSL, necessary for `ktfx-layouts` and other third-party artifacts.
