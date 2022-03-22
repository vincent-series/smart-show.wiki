### 创建并显示dialog
```kotlin
SmartDialog.notification()
    .config {
        it.message("充值成功")
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.notification()
    .config {
        it.message("充值成功")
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
SmartDialog.notification()
    //调用config方法对dialog进行配置
    .config {
        //设置标题，默认不显示标题
        it.title("提示")
        //设置标题风格，不设置则为默认风格
        it.titleStyle(TextStyle(Color.parseColor("#323232"), 19f, true))
        //设置显示的消息文本
        it.message("充值成功")
        //设置消息文本风格，不设置则为默认风格
        it.messageStyle(TextStyle(Color.parseColor("#323232"), 15f, false))
        //设置确认按钮的label，默认值为"确定"
        it.confirmBtnLabel("知道了")
        //设置确认按钮label风格，不设置则为默认风格
        it.confirmBtnLabelStyle(
            TextStyle(
                R.color.colorPrimary.resourceToColor(),
                14f,
                false
            )
        )
        //设置确定按钮监听器，不设置则为默认效果——dialog消失
        it.confirmBtnListener { dialog ->
            dialog.dismiss()
            logD("点击确定按钮了")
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
    //调用create方法创建dialog
    .create(this)
    //调用show方法显示
    .show()
```
