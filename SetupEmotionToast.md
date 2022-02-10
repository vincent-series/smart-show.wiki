调用`SmartToast.emotion().config()`配置emotion toast的风格，配置完毕调用apply提交更改。
### 设置背景颜色
```kotlin
SmartToast.emotion()
        .config()
        .backgroundColor(Color.BLUE)
        //or
        .backgroundColorResource(R.color.emotion_toast_bg_color)
        .apply()
        .info("set background color");
```
### 设置自定义图标及其大小、间距
```kotlin
SmartToast.emotion()
        .config()
        //设置icon
        .iconResource(R.drawable.my_custom_info_icon)
        //设置icon大小，默认为原始大小
        .iconSizeDp(32f)
        //设置icon与文本的间距，默认10dp
        .iconPaddingDp(12f)
        .apply()
        .info("设置自定义icon");
```
### 设置文本颜色
```kotlin
SmartToast.emotion()
        .config()
        //设置文本颜色，默认为白色
        .messageColor(Color.BLUE)
        //or
        .messageColorResource(R.color.colorAccent)
        .apply()
        .info("set message color");
```
### 设置本文大小及粗细
```kotlin
SmartToast.emotion()
        .config()
        //设置文本大小，默认为14sp
        .messageSizeSp(16f)
        //设置粗体，默认false
        .messageBold(true)
        .apply()
        .info("set message size and bold");
```