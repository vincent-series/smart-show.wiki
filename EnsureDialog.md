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
### 更多定制化API
```kotlin
SmartDialog.ensure()
    .config {
        //设置标题，默认不显示标题
        it.title("提示")
        //设置标题风格，不设置则为默认风格
        it.titleStyle(TextStyle(Color.parseColor("#323232"), 18f, false))
        //设置显示的消息
        it.message("确定不再关注此人？")
        it.messageStyle(TextStyle(Color.parseColor("#323232"),16f,false))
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
        it.confirmBtnListener { dialog ->
            dialog.dismiss()
            SmartToast.emotion().success("取消成功")
        }
        //设置禁用确认按钮若干秒，倒计时结束后启用
        it.delayToConfirm(5)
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
