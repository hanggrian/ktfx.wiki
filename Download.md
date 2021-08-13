### Old method (deprecated since JCenter was shutdown):
All artifacts are hosted in [Bintray], it is also linked to [JCenter].

```gradle
repositories {
    jcenter() // add this line
    maven { url `https://bintray.com/hendraanggrian/ktfx` } // or this one
}
```
### New method: 
Refer to this [issue](https://github.com/hendraanggrian/ktfx/issues/14) for more infos.

```gradle
repositories {
    maven { url `https://s01.oss.sonatype.org/content/repositories/snapshots/` } // add this line
}
```

### Main artifacts
To download all of the main artifacts (Commons, Layouts, Listeners and Coroutines), use:

```gradle
dependencies {
    compile 'com.hendraanggrian.ktfx:ktfx:$version'
}
```

Or download separate libraries if only specific artifacts are desired:

```gradle
dependencies {
    compile 'com.hendraanggrian.ktfx:ktfx-commons:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-layouts:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-listeners:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-coroutines:$version'
}
```

### Third-party artifacts
There are also a number of third-party extensions, using the same format as the main artifacts:

```gradle
dependencies {
    compile 'com.hendraanggrian.ktfx:ktfx-controlsfx:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-controlsfx-commons:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-controlsfx-layouts:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-controlsfx-listeners:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-controlsfx-coroutines:$version'

    compile 'com.hendraanggrian.ktfx:ktfx-jfoenix:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-jfoenix-commons:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-jfoenix-layouts:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-jfoenix-listeners:$version'
    compile 'com.hendraanggrian.ktfx:ktfx-jfoenix-coroutines:$version'
}
```

[Bintray]: https://bintray.com/hendraanggrian/ktfx
[JCenter]: https://bintray.com/bintray/jcenter
