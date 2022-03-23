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
```kotlin
SmartDialog.inputText()
    .config {
        //设置标题
        it.title("输入")
        //设置标题风格，不设置则为默认风格
        it.titleStyle(TextStyle(Color.parseColor("#323232"), 18f, false))
        //设置默认填充好的内容
        it.defaultFilledText("默认填充的文本")
        //设置hint
        it.hint("请输入建议")
        //设置最多可输入的字符数，无限制则传入INPUT_NUM_NO_LIMIT（这是值为-1的Int常量）
        it.mostInputNum(30)
        //设置显示当前输入数的文本颜色，默认为colorPrimary
        it.inputNumMarkColor(R.color.colorPrimary.resourceToColor())
        //设置确认按钮label，默认为"确定"
        it.confirmBtnLabel("确定")
        //设置确认按钮label风格，不设置则为默认风格
        it.confirmBtnLabelStyle(
            TextStyle(
                R.color.colorPrimary.resourceToColor(),
                14f,
                false
            )
        )
        //设置确认按钮监听器
        it.confirmBtnListener { appCompatDialog, s ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter("输入的内容为：$s")
        }
        //设置取消按钮label，默认为"取消"
        it.cancelBtnLabel("取消")
        //设置取消按钮label风格，不设置则为默认风格
        it.cancelBtnLabelStyle(
            TextStyle(Color.LTGRAY, 14f, false)
        )
        //设置取消按钮监听器，不设置则为默认效果——dialog消失
        it.cancelBtnListener { dialog ->
            dialog.dismiss()
            logD("点击取消按钮了")
        }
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
    }
    .create(this)
    .show()
```