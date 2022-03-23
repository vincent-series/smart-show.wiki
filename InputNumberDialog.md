### 创建并显示dialog
```kotlin
SmartDialog.inputNumber()
    .config {
        it.title("请输入货物件数")
        it.defaultFilledNumber("5")
        it.numberUnit("件")
        it.numberType(NUMBER_TYPE_INT)
        it.confirmBtnListener { appCompatDialog, s ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter("您选择的件数为:$s")
        }
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.inputNumber()
    .config {
        it.title("请输入货物件数")
        it.defaultFilledNumber("5")
        it.numberUnit("件")
        it.numberType(NUMBER_TYPE_INT)
        it.confirmBtnListener { appCompatDialog, s ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter("您选择的件数为:$s")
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
SmartDialog.inputNumber()
    .config {
        //设置标题
        it.title("请输入货物件数")
        //设置标题风格，不设置则为默认风格
        it.titleStyle(TextStyle(Color.parseColor("#323232"), 18f, false))
        //设置hint
        it.hint("0")
        //默认填充的数字
        it.defaultFilledNumber("5")
        //数字单位，如"件"
        it.numberUnit("件")
        //数字类型，NUMBER_TYPE_INT（整数）或 NUMBER_TYPE_DECIMAL（可以带小数）
        it.numberType(NUMBER_TYPE_INT)
        //设置是否可以带符号，支持负数，默认false
        it.numberSigned(false)
        it.confirmBtnListener { appCompatDialog, s ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter("您选择的件数为:$s")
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