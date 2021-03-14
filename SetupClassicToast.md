调用`SmartToast.classic().config()`方法配置ClassicToast的风格，修改完毕调用apply提交更改。
### 设置背景
```java
SmartToast.classic()
        .config()
        .backgroundDrawableResource(R.drawable.my_toast_bg)
        .apply()
        .show("设置背景drawable");
```
### 设置背景颜色
```java
SmartToast.classic()
        .config()
        .backgroundColor(Color.BLUE)
        .apply()
        .show("设置背景颜色");

//or

SmartToast.classic()
        .config()
        .backgroundColorResource(R.color.toast_bg_color)
        .apply()
        .show("设置背景颜色");
```
### 设置icon及icon位置、大小、padding
```java
SmartToast.classic()
        .config()
        //设置icon
        .iconResource(R.drawable.toast_icon)
        //设置icon大小，不设置则为原始大小
        .iconSizeDp(30)
        //设置icon位置，默认为文本左边，可设置为文本右边
        .iconPosition(ClassicToast.Config.ICON_POSITION_RIGHT)
        //icon与文本的间距，默认10dp
        .iconPaddingDp(12)
        .apply()
        .show("设置toast图标");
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
### 设置离开当前页面时强制隐藏正在显示的Toast
如果你的业务场景是：离开当前界面，不要继续显示该业务场景下的消息提示，可设置该属性
```java
SmartToast.classic()
        .config()
        //设置当前页面退出时，新进入的页面不会依旧显示还未消失的Toast，默认false
        .cancelOnActivityExit(true)
        .apply()
        .show("不会在新跳转的页面继续显示");
```