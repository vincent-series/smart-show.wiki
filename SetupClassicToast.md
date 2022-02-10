调用`SmartToast.classic().config()`方法配置ClassicToast的风格，修改完毕调用apply提交更改。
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
```java
SmartToast.classic()
        .config()
        //设置文本颜色，默认为白色
        .msgColor(Color.RED)
        .apply()
        .show("设置toast文本颜色");

//or

SmartToast.classic()
        .config()
        //设置文本颜色，默认为白色
        .msgColorResource(R.color.colorAccent)
        .apply()
        .show("设置toast文本颜色");
```
### 设置文本大小、粗细
```java
SmartToast.classic()
        .config()
        //设置文本大小，单位sp，默认14sp
        .msgSize(18)
        //设置文本为粗体，默认false
        .msgBold(true)
        .apply()
        .show("设置toast文本大小、粗细");
```