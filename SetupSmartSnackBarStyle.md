调用config方法配置snackbar的风格，然后调用apply方法生效。
### 设置背景颜色
```kotlin
SmartSnackBar.bottom(this)
    .config()
    .backgroundColor(Color.BLACK)
    //or
    .backgroundColorResource(R.color.colorPrimary)
    .apply()
    .show("set background color")
```
### 设置icon及其大小、位置、间距
```kotlin
SmartSnackBar.bottom(this)
    .config()
    //设置icon
    .icon(R.drawable.icon)
    //设置icon大小，默认为drawable原始大小
    .iconSizeDp(24f)
    //icon位置，默认为message左侧
    .iconPosition(SNACK_BAR_ICON_POSITION_RIGHT)
    //icon与message的间距，默认为10dp
    .iconPaddingDp(12f)
    .apply()
    .show("setup icon")
```
### 设置message颜色、大小、粗细
```kotlin
SmartSnackBar.bottom(this)
    .config()
    //设置message颜色，可传入颜色值或颜色资源
    .messageColor(Color.RED) 
    //or 
    .messageColorResource(R.color.colorAccent)
    //设置message大小
    .messageSizeSp(16f)
    //message粗细，默认为false
    .messageBold(true)
    .apply()
    .show("setup message color")
```
### 设置actionLabe颜色、大小、粗细
```kotlin
SmartSnackBar.bottom(this)
    .config()
    //设置actionLable颜色，可传入颜色值或颜色资源
    .actionLabelColor(Color.CYAN)
    //or
    .actionLabelColorResource(R.color.colorAccent)
    //设置actionLabel大小
    .actionLabelSizeSp(15f)
    //设置actionLabel粗细，默认false
    .actionLabelBold(true)
    .apply()
    .show("setup action text style")
```