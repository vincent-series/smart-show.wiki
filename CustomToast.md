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
