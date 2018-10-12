Dialogs
-------

#### Alerts
Displaying alert is easier than ever with a one-liner.

```kotlin
val plainAlert = alert("Hi")

val infoAlertCustomized = infoAlert("Some information") {
    dialogPane.background = getCoolBackground()
}

val warningAlertWithImage = warningAlert("You have been warned", myImage)

val confirmationAlertWithContent = confirmAlert("Are you sure?", content = "You have to be completely sure.")

val errorAlertWithButtons = errorAlert("Some scary message", ButtonType.HELP)
````

#### Dialogs


Cell factories
--------------

Input
-----

Layout
------
