Table columns
-------------
Columns appear on `TableView` and `TreeTableView`, they can be modified within FXML or programatically. However, using Kotlin DSL is much easier to read.

```kotlin
val paymentTable = TableView<Payment>(payments.toObservableList())
paymentTable.columns {
    "Date and Time"<DateTime> {
        setCellValueFactory { finalProperty(it.value.dateTime) }
    }
    "Customer"<String> {
        setCellValueFactory { finalStringProperty(it.value.customerName) }
    }
    "Total"<Double> {
        setCellValueFactory { finalDoubleProperty(it.value.total) }
    }
}

data class Payment(
    val dateTime: DateTime,
    val customerName: String,
    val total: Double
)
```

### Multiple columns
It is possible to have more than 1 column lines.

```kotlin
val itemTable = TableView<Item>(items.toObservableList())
itemTable.columns {
    "Expiry date"<DateTime> {
        setCellValueFactory { finalProperty(it.value.expiryDate) }
    }
    "Item" {
        columns {
            "Product name" {
                setCellValueFactory { finalStringProperty(it.value.productName) }
            }
            "Serial number" {
                setCellValueFactory { finalStringProperty(it.value.serialNo) }
            }    
        }
    }
}

data class Item(
    val expiryDate: DateTime,
    val productName: String,
    val serialNo: String
)
```

Animations
----------
Compose JavaFX native animations with extension functions.

```kotlin
val fade = node.fadeTransition()
val fill = shape.fillTransition()
```
