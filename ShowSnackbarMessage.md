### 显示一条消息
``` java
SmartSnackbar.get(activityContext).show("one message");

//or

SmartSnackbar.get(activityContext).show(R.string.message);
```
### 指定动作按钮，响应点击
``` java
//不传入动作监听器，点击动作按钮时执行默认逻辑——Snackbar消失

SmartSnackbar.get(activityContext).show("one message","ok");

//or

SmartSnackbar.get(activityContext).show(R.string.message,R.string.action_text);


//显示传入动作监听器，执行特定逻辑

SmartSnackbar.get(activityContext).show("one message", "see it", new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        //do something
    }
});

//or

SmartSnackbar.get(activityContext).show(R.string.message,R.string.action_text, new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        //do something
    }
});
```
### 为消息文本指定icon
``` java
//调用showXXX方法前，先调用icon方法，如：

SmartSnackbar.get(activityContext)icon(R.drawable.my_icon).show("one message");
```