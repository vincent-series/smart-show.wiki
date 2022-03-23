### 创建并显示dialog
```kotlin
SmartDialog.clickList()
    .config {
        it.items(listOf("回复", "转发", "私信回复", "复制", "举报"))
        it.itemCenter(true)
        it.itemClickedListener { appCompatDialog, clickedItem ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(clickedItem.value)
        }
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.clickList()
    .config {
        it.items(listOf("回复", "转发", "私信回复", "复制", "举报"))
        it.itemCenter(true)
        it.itemClickedListener { appCompatDialog, clickedItem ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(clickedItem.value)
        }
    }
    .create(this)
//显示
dialog.show()
//隐藏
dialog.dismiss()
//是否正在显示
dialog.isShowing()
```
### 更多定制化API