_This wiki is a work in progress, and parts of it may still be under construction._

Kotlin extensions for JavaFX app development and more. Written in spirit of [android-ktx] and [anko].

Consists of several parts:
 * *KtFX Commons*: full of helpers for common JavaFX application logic.
 * *KtFX Layouts*: dynamic JavaFX layout with Kotlin DSL.
 * *KtFX Listeners*: write common JavaFX listeners with Kotlin DSL.
 * *KtFX Coroutines*: utilities based on the experimental [kotlinx.coroutines] library.
 * *KtFX Styles*: type-safe inline CSS styling.

Download
--------
All artifacts are hosted on [jcenter]. To download all of them, use KtFX main library:

```gradle
dependencies {
    compile 'com.hendraanggrian.ktfx:ktfx:0.2'
}
```

Or download separate library if only specific feature is desired:

```gradle
dependencies {
    compile 'com.hendraanggrian.ktfx:ktfx-commons:0.2'
    compile 'com.hendraanggrian.ktfx:ktfx-layouts:0.2'
    compile 'com.hendraanggrian.ktfx:ktfx-listeners:0.2'
    compile 'com.hendraanggrian.ktfx:ktfx-coroutines:0.2'
    compile 'com.hendraanggrian.ktfx:ktfx-styles:0.2'
}
```

License
-------
    Copyright 2018 Hendra Anggrian

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

[android-ktx]: https://github.com/android/android-ktx
[anko]: https://github.com/Kotlin/anko