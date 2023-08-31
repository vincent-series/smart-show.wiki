### 创建并显示dialog
```kotlin
SmartDialog.builderOfNotification()
    .message("重置成功")
    .build(context)
    .show()
```
复用同一个dialog。
```kotlin
val dialog = SmartDialog.builderOfNotification()
    .message("重置成功")
    .build(context)
//显示
dialog.show()
//隐藏
dialog.dismiss()
//是否正在显示
dialog.isShowing()
```
