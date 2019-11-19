Modules listed here are not included in any ktfx artifacts. They are internal tools to support code styling and testing.

Ruleset
-------
This project uses [ktlint] to enforce high-quality code. Below are the rules being implemented in corresponding artifacts.

#### Standard ruleset
Along with custom rules, [standard rules][ktlint-standard-ruleset] are also applied.

#### All ruleset
This ruleset concerns all Ktfx artifacts.
 * Expression function must have return type.
 * Cannot import internal static field/function.
 * Cannot use Kotlin non-null operator `!!`, use `checkNotNull` with appropriate message instead.

#### Single package ruleset
Perhaps the most radical rules involving all artifacts that are not Commons (`ktfx-commons`, `ktfx-controlsfx-commons`, etc.).
 * Classes and extension functions may only be deployed to single pre-defined package.
 * Public classes must remain `open`, unless its name contains `Builder` (usually Kotlin DSL support class) or `Constraints` (only relevant in `ktfx-layouts`).

Testing
-------
Not to be confused with `ktfx-test`, module `testing` only covers Ktfx test scope.

#### JavaFX testing
There are basically 3 types of JavaFX tests:
 * `ToolkitTest`: some tests requires JavaFX toolkit, this test will initialize it upon running.
 * `LayoutToolkitTest`: in addition to `ToolkitTest`, this test is designed for `ktfx-layouts` and its submodules.
 * `AppTest`: few tests requires a full-blown JavaFX app to run like window creation, mouse/keyboard event, etc. It is made possible with [TestFX].

#### Ruleset testing
Even internal tools like ruleset needs testing, use `RuleTest` when doing so.

[ktlint]: https://github.com/pinterest/ktlint
[ktlint-standard-ruleset]: https://github.com/pinterest/ktlint/tree/master/ktlint-ruleset-standard/src/main/kotlin/com/pinterest/ktlint/ruleset/standard
[TestFX]: https://github.com/TestFX/TestFX
