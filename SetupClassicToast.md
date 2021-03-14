调用`SmartToast.classic().config()`方法配置ClassicToast的风格，修改完毕调用apply提交更改。
### 设置背景drawable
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
### 设置icon及icon相对于文本的位置
```java
SmartToast.classic()
        .icon(R.drawable.my_toast_icon)
         //icon默认位于文本左边
        .iconPosition(IOriginalToast.ICON_POSITION_RIGHT)
        .apply()
        .show("设置icon及icon位置");
```
### 设置文本颜色
```java
SmartToast.classic()
        .textColor(Color.RED)
        .apply()
        .show("设置文本颜色");

或

SmartToast.classic()
        .textColorRes(R.color.colorAccent)
        .apply()
        .show("设置文本颜色");
```
### 设置文本大小
```java
SmartToast.classic()
        .textSizeSp(14)
        .apply()
        .show("设置文本大小");
```
### 设置离开页面时强制隐藏正在显示的Toast
如果你的业务场景是离开当前界面，不要继续显示该业务场景下的消息提示，可设置该属性
```java
SmartToast.classic()
        .forceDismissWhenLeave(true)
        .apply()
        .show("finish当前页面或启动新的页面时隐藏当前正在显示的Toast");

```
### 显示标识该Toast在页面跳转的场合下显示
如果系统关闭了app的通知权限，SmartToast会使用Dialog承载Toast的View来显示。如果在某个业务场景，你需要弹出一个Toast，并同时跳转到新的页面，如finish当前页面或者start新的页面，那么Toast会因为Activity的销毁而不展示。通过显示通知SmartToast该调用场景可解决该问题。
```java
SmartToast.classic()
        .goForAnotherPage()
        .apply()
        .show("密码修改成功！");
//finish 当前页面
finish();
```