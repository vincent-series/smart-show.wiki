### 创建并显示dialog
```kotlin
SmartDialog.clickList()
    .config {
        it.items(listOf("回复", "转发", "私信回复", "复制", "举报"))
        it.itemCenter(true)
        it.itemClickedListener { appCompatDialog, clickedItem ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(clickedItem.value)
        }
    }
    .create(this)
    .show()
```
create方法会返回一个DialogHandle对象，可通过DialogHandle控制Dialog对象。
```kotlin
val dialog: DialogHandle = SmartDialog.clickList()
    .config {
        it.items(listOf("回复", "转发", "私信回复", "复制", "举报"))
        it.itemCenter(true)
        it.itemClickedListener { appCompatDialog, clickedItem ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(clickedItem.value)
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
SmartDialog.clickList()
    .config {
        //设置标题
        it.title("请选择您要进行的操作")
        //设置标题风格，不设置则为默认风格
        it.titleStyle(TextStyle(Color.parseColor("#323232"), 18f, false))
        //设置列表项目
        it.items(listOf("回复", "转发", "私信回复", "复制", "举报"))
        //列表项label是否居中，默认为true
        it.itemCenter(true)
        //列表点击监听器，ClickedItem封装了点击的position和value
        it.itemClickedListener { appCompatDialog, clickedItem ->
            appCompatDialog.dismiss()
            SmartToast.classic().showInCenter(clickedItem.value)
        }
        //列表项文本风格，不设置则为默认风格
        it.itemStyle(TextStyle(Color.parseColor("#323232"), 18f, false))
    }
    .create(this)
    .show()
```