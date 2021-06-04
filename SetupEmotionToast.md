调用`SmartToast.emotion().config()`方法对emotion toast进行配置，配置完毕调用apply方法提交配置。
### 设置背景颜色
```java
SmartToast.emotion()
        .config()
        .backgroundColor(Color.BLUE)
        .apply()
        .info("设置背景颜色");

//or

SmartToast.emotion()
        .config()
        .backgroundColorResource(R.color.bg_color)
        .apply()
        .info("设置背景颜色");
```
### 设置自定义图标及其大小、间距
```java
SmartToast.emotion()
        .config()
        //设置icon
        .iconResource(R.drawable.my_custom_info_icon)
        //设置icon大小，默认为原始大小
        .iconSizeDp(32)
        //设置icon与文本的间距，默认10dp
        .iconPaddingDp(12)
        .apply()
        .info("设置自定义icon");
```
### 设置文本颜色
```java
SmartToast.emotion()
        .config()
        //设置文本颜色，默认为白色
        .messageColor(Color.BLUE)
        .apply()
        .info("设置文本颜色");

//or

SmartToast.emotion()
        .config()
        //设置文本颜色，默认为白色
        .messageColorResource(R.color.custom_msg_color)
        .apply()
        .info("设置文本颜色");
```
### 设置本文大小及粗细
```java
SmartToast.emotion()
        .config()
        //设置文本大小，默认为14sp
        .messageSizeSp(16)
        //设置粗体，默认false
        .messageBold(true)
        .apply()
        .info("设置文本大小及颜色");
```
### 禁止跨页面显示Toast
当前页面退出或启动新的页面时，新进入的页面是否自动取消还未消失的Toast。
```java
SmartToast.emotion()
        .config()
        //新进入的页面是否自动取消还未消失的Toast，默认false
        .cancelOnActivityExit(true)
        .apply()
        .info("不会在新跳转的页面继续显示");
```
### 页面跳转的同时显示Toast常常无法显示问题
原理：Toast的显示机制依赖通知，关闭app系统通知权限后将无法正常显示。SmartToast在内部实现上，
 如果发现无通知权限，则会使用Dialog代替，而页面跳转时，当前页面要么被盖在下面，要么被finish，
所以导致dialog不可见。此时需要告知SmartToast目前的业务场景，以便做特殊处理。
只需指定transition属性为true即可。
```java
        SmartToast.emotion()
                .config()
                //告知SmartToast页面即将跳转,默认false
                .transition(true)
                .apply()
                .info("我要跳转啦");

        //finish掉当前页面或start新页面
        finish();
```