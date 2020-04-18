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