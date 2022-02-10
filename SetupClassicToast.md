调用`SmartToast.classic().config()`配置ClassicToast的风格，修改完毕调用apply提交更改。
### 设置背景
```kotlin
SmartToast.classic()
    .config()
    .backgroundResource(R.drawable.custom_toast_bg)
    .apply()
    .show("set background resource")
```
### 设置背景颜色
```kotlin
SmartToast.classic()
    .config()
    .backgroundColor(Color.RED)
    //or
    .backgroundColorResource(R.color.toast_bg_color)
    .apply()
    .show("set background color")
```
### 设置icon及其位置、大小、间距
```kotlin
SmartToast.classic()
    .config()
    //设置icon
    .iconResource(R.drawable.check_mark)
    //设置icon大小，不设置则为原始大小
    .iconSizeDp(20f)
    //设置icon位置，默认为文本左边，可设置为文本右边
    .iconPosition(TOAST_ICON_POSITION_LEFT)
    //icon与文本的间距，默认10dp
    .iconPaddingDp(12f)
    .apply()
    .show("set icon")
```
### 设置文本颜色
```kotlin
SmartToast.classic()
    .config()
    //设置文本颜色，默认为白色
    .messageColor(Color.BLUE)
    //or
    .messageColorResource(R.color.colorPrimary)
    .apply()
    .show("set message color")
```
### 设置文本大小、粗细
```kotlin
SmartToast.classic()
    .config()
    //设置文本大小，单位sp，默认14sp
    .messageSize(18f)
    //设置文本为粗体，默认false
    .messageBold(true)
    .apply()
    .show("set message size and bold")
```
### 指定Target Page
跳转页面的同时显示SmartToast偶尔会失效，原因如下：SmartToast内部有三种实现策略，自动动态调整，当app拥有悬浮窗权限时，使用悬浮窗；否则检查是否有通知权限，有则使用Toast，无则使用Dialog。如果采用的是Dialog策略，且在跳转页面时显示SmartToast，那么Dialog要么因当前页面销毁而消失，要么被新的页面所遮盖。此时为了提升体验可指定Target Page
来避免这种情况。
Case 1: 通过Intent跳转页面
当通过Intent跳转页面时，可使用`com.coder.vincent.smart_toast.compact.TargetPage`类，它是Intent的子类
```kotlin
val targetPage = TargetPage(this, SampleActivity::class.java)
SmartToast.classic()
    .config()
    .targetPage(targetPage)
    .apply()
    .show("jump page")
startActivity(targetPage)
```
 