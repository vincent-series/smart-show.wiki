通过调用SmartToast.toastUI方法创建自定义Toast。传入ToastUI对象，ToastUI负责提供Toast的创建逻辑。
### 自定义View
```java
ToastUI toastUI = new ToastUI() {
    @Override
    protected View createUI(CharSequence msg, UIArguments uiArguments) {
        return Utils.inflate(R.layout.my_custom_toast);
    }
};

SmartToast.toastUI(toastUI)
        .apply()
        .show("自定义toast");
```
### 添加构建参数
如果Toast的UI构建除了文本之外，还有其他参数也需要动态传入，可以通过addArg方法添加，在createUI里通过UIArguments取回。
例如，动态传入一个icon。
```java
ToastUI toastUI = new ToastUI() {
    @Override
    protected View createUI(CharSequence msg, UIArguments uiArguments) {
        //取出参数值并设置
        Object argValue = uiArguments.getArg(UIArguments.ARGUMENT_ICON);
        View toastView = Utils.inflate(R.layout.my_custom_toast);
        ImageView imageView = toastView.findViewById(R.id.icon);
        imageView.setImageResource((int) argValue);
        return toastView;
    }
};

SmartToast.toastUI(toastUI)
         //添加参数，参数名任意设置，取回时保持一致即可，UIArguments中预定义了一些参数名
        .addArg(UIArguments.ARGUMENT_ICON, R.drawable.toast_icon)
        .apply()
        .show("自定义toast");
```
### 设置离开页面时强制隐藏正在显示的Toast
如果你的业务场景是离开当前界面，不要继续显示该业务场景下的消息提示，可设置该属性
```java
ToastUI toastUI = new ToastUI() {
    @Override
    protected View createUI(CharSequence msg, UIArguments uiArguments) {
        return Utils.inflate(R.layout.my_custom_toast);
    }
};

SmartToast.toastUI(toastUI)
        .forceDismissWhenLeave(true)
        .apply()
        .show("finish当前页面或启动新的页面时隐藏当前正在显示的Toast");
```
### 显示标识该Toast在页面跳转的场合下显示
如果系统关闭了app的通知权限，SmartToast会使用Dialog承载Toast的View来显示。如果在某个业务场景，你需要弹出一个Toast，并同时跳转到新的页面，如finish当前页面或者start新的页面，那么Toast会因为Activity的销毁而不展示。通过显示通知SmartToast该调用场景可解决该问题。
```java
ToastUI toastUI = new ToastUI() {
    @Override
    protected View createUI(CharSequence msg, UIArguments uiArguments) {
        return Utils.inflate(R.layout.my_custom_toast);
    }
};

SmartToast.toastUI(toastUI)
        .goForAnotherPage()
        .apply()
        .show("自定义密码修改成功！");
//finish 当前页面
finish();
```