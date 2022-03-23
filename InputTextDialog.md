### 创建并显示dialog
```kotlin
SmartDialog.inputText()
    .config {
        it.title("输入")
        it.defaultFilledText("默认填充的文本")
        it.hint("请输入建议")
        it.mostInputNum(30)
        it.confirmBtnListener { appCompatDialog, s ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter("输入的内容为：$s")
        }
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.inputText()
    .config {
        it.title("输入")
        it.defaultFilledText("默认填充的文本")
        it.hint("请输入建议")
        it.mostInputNum(30)
        it.confirmBtnListener { appCompatDialog, s ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter("输入的内容为：$s")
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