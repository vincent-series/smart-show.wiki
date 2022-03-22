### 创建并显示dialog
``` kotlin
SmartDialog.ensure()
    .config {
        it.message("确定不再关注此人？")
        it.confirmBtnListener { dialog ->
            dialog.dismiss()
            SmartToast.emotion().success("取消成功")
        }
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.ensure()
    .config {
        it.message("确定不再关注此人？")
        it.confirmBtnListener { dialog ->
            dialog.dismiss()
            SmartToast.emotion().success("取消成功")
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
