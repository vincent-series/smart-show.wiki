### 创建并显示dialog
```kotlin
SmartDialog.chooseList()
    .config {
        it.title("请选择语言")
        it.defaultChoosePos(listOf(0))
        it.choiceMode(LIST_CHOICE_MODE_SINGLE)
        it.items(listOf("Java", "Kotlin", "C", "C++", "C#", "Html"))
        it.confirmBtnListener { appCompatDialog, list ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(list.toString())
        }
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.chooseList()
    .config {
        it.title("请选择语言")
        it.defaultChoosePos(listOf(0))
        it.choiceMode(LIST_CHOICE_MODE_SINGLE)
        it.items(listOf("Java", "Kotlin", "C", "C++", "C#", "Html"))
        it.confirmBtnListener { appCompatDialog, list ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(list.toString())
        }
    }
    .create(this)
    .show()
//显示
dialog.show()
//隐藏
dialog.dismiss()
//是否正在显示
dialog.isShowing()
```
### 更多定制化API
```kotlin
SmartDialog.chooseList()
    .config {
        //设置标题
        it.title("请选择语言")
        //设置标题风格，不设置则为默认风格
        it.titleStyle(TextStyle(Color.parseColor("#323232"), 18f, false))
        //默认选中的项，默认为0，在多选模式下支持默认选中多项
        it.defaultChoosePos(listOf(0))
        //选择模式，LIST_CHOICE_MODE_SINGLE或LIST_CHOICE_MODE_MULTIPLE，默认单选
        it.choiceMode(LIST_CHOICE_MODE_SINGLE)
        //列表条目
        it.items(listOf("Java", "Kotlin", "C", "C++", "C#", "Html"))
        //列表项是否居中，默认false
        it.itemCenter(false)
        it.iconPosition(LIST_ITEM_ICON_POSITION_LEFT)
        //列表项文本风格，不设置则为默认风格
        it.itemLabelStyle(TextStyle(Color.parseColor("#323232"), 18f, false))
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
        //确认按钮监听器
        it.confirmBtnListener { appCompatDialog, list ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(list.toString())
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