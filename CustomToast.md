调用`SmartToast.emotion()`方法对emotion toast进行配置，配置完毕调用apply方法提交配置。
### 设置背景颜色
```java
SmartToast.emotion()
        .backgroundColor(Color.BLACK)
        .apply()
        .success("重置成功");

或

SmartToast.emotion()
        .backgroundColorRes(R.color.colorPrimary)
        .apply()
        .success("重置成功");
```
### 设置自定义图标
```java
SmartToast.emotion()
        .icon(R.drawable.my_custom_success_icon)
        .apply()
        .success("重置成功");
```
### 设置离开页面时强制隐藏正在显示的Toast
如果你的业务场景是离开当前界面，不要继续显示该业务场景下的消息提示，可设置该属性
```java
SmartToast.emotion()
        .forceDismissWhenLeave(true)
        .apply()
        .success("finish当前页面或启动新的页面时隐藏当前正在显示的Toast");
```
### 显示标识该Toast在页面跳转的场合下显示
如果系统关闭了app的通知权限，SmartToast会使用Dialog承载Toast的View来显示。如果在某个业务场景，你需要弹出一个Toast，并同时跳转到新的页面，如finish当前页面或者start新的页面，那么Toast会因为Activity的销毁而不展示。通过显示通知SmartToast该调用场景可解决该问题。
```java
SmartToast.emotion()
        .goForAnotherPage()
        .apply()
        .success("密码修改成功！");
//finish 当前页面
finish();
```