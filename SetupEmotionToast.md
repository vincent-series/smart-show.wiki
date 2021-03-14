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
### 设置自定义图标及大小
```java
SmartToast.emotion()
        .config()
        //设置icon
        .iconResource(R.drawable.my_custom_info_icon)
        //设置icon大小，默认为原始大小
        .iconSizeDp(32)
        .apply()
        .info("设置自定义icon");
```
### 设置离开页面时强制隐藏正在显示的Toast
如果你的业务场景是：离开当前界面，不要继续显示该业务场景下的消息提示，可设置该属性
```java
SmartToast.emotion()
        .config()
        //设置离开当前页面时，新跳转的界面上不会继续显示还未消失的Toast，默认false
        .cancelOnActivityExit(true)
        .apply()
        .info("不在新跳转的页面继续显示");
```