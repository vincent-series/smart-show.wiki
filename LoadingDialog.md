### 创建并显示dialog
```kotlin
SmartDialog.loading()
    .config {
        it.boxSize(BOX_SIZE_MIDDLE)
        it.message("正在加载")
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.loading()
    .config {
        it.boxSize(BOX_SIZE_MIDDLE)
        it.message("正在加载")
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
```kotlin