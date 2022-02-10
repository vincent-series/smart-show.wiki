调用`SmartToast.classic().config()`方法配置ClassicToast的风格，修改完毕调用apply提交更改。
### 设置背景
```kotlin
SmartToast.classic()
        .config()
        .backgroundDrawableResource(R.drawable.my_toast_bg)
        .apply()
        .show("设置背景drawable");
```
### 设置背景颜色
```kotlin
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
### 设置icon及其位置、大小、间距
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
### 禁止跨页面显示Toast
当前页面退出或启动新的页面时，新进入的页面是否自动取消还未消失的Toast。
```java
SmartToast.classic()
        .config()
        //新进入的页面是否自动取消还未消失的Toast，默认false
        .cancelOnActivityExit(true)
        .apply()
        .show("不会在新跳转的页面继续显示");
```
### 页面跳转的同时显示Toast常常无法显示问题
原理：Toast的显示机制依赖通知，关闭app系统通知权限后将无法正常显示。SmartToast在内部实现上，
 如果发现无通知权限，则会使用Dialog代替，而页面跳转时，当前页面要么被盖在下面，要么被finish，
所以导致dialog不可见。此时需要告知SmartToast目前的业务场景，以便做特殊处理。
只需指定transition属性为true即可。
```java
        SmartToast.classic()
                .config()
                //告知SmartToast页面即将跳转,默认false
                .transition(true)
                .apply()
                .show("我要跳转啦");

        //finish掉当前页面或start新页面
        finish();
```
