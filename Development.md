Modules listed here are not included in any ktfx artifacts. They are internal tools to support code styling and testing.

Ruleset
-------
[ktlint] is here to enforce high-quality code. Below are the custom ruleset being implemented in corresponding artifacts, along with [standard rules][ktlint-standard-ruleset]:

### Basic
This ruleset concerns all Ktfx artifacts.
 * Expression function and property must have return type.
 * Mutable property with no getter should static import all members and declaration.
 * Cannot use non-null operator `!!`, use `checkNotNull` with appropriate message instead.

### Layouts
Used in all artifacts with dynamic-layout support.
 * Top-level classes must remain open.

### Non-commons
Perhaps the most radical rules involving all artifacts that are not Commons (`ktfx-commons`, `ktfx-controlsfx-commons`, etc.).
 * Classes and extension functions may only be deployed to single pre-defined package.

Testing
-------
Like ruleset, `testing` module only covers Ktfx test scope.

### JavaFX testing
There are basically 3 types of JavaFX tests:
 * `ToolkitTest`: some tests requires JavaFX toolkit, this test will initialize it upon running.
 * `LayoutToolkitTest`: in addition to `ToolkitTest`, this test is designed for `ktfx-layouts` and its submodules.
 * `AppTest`: few tests requires a full-blown JavaFX app to run like window creation, mouse/keyboard event, etc. It is made possible with [TestFX].

### Ruleset testing
Even internal tools like ruleset needs testing, use `RuleTest` when doing so.

[ktlint]: https://github.com/pinterest/ktlint
[ktlint-standard-ruleset]: https://github.com/pinterest/ktlint/tree/master/ktlint-ruleset-standard/src/main/kotlin/com/pinterest/ktlint/ruleset/standard
[TestFX]: https://github.com/TestFX/TestFX
