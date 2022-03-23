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
SmartDialog.loading()
    .config {
        //设置loading窗大小，可设置BOX_SIZE_LARGE，BOX_SIZE_MIDDLE，BOX_SIZE_SMALL三种
        it.boxSize(BOX_SIZE_MIDDLE)
        //loading提示语
        it.message("正在加载")
        //设置dialog是否可以cancel，默认为true
        it.cancelable(true)
        //设置点击dialog外部周围区域是否cancel，默认false
        it.cancelOnTouchOutside(false)
        //设置show监听器
        it.dialogShowListener {
            logD("dialog showed")
        }
        //设置dismiss监听器
        it.dialogDismissListener {
            logD("dialog dismissed")
        }
        //设置cancel监听器
        it.dialogCancelListener {
            logD("dialog canceled")
        }
```