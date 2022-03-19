### show message
1. 底部显示
``` kotlin
//short
SmartSnackBar.create(this).showAtBottom("one message")

//long
SmartSnackBar.create(this).showLongAtBottom("one message")

//indefinite
SmartSnackBar.create(this).showIndefiniteAtBottom("one message")
```
2. 顶部显示
``` kotlin
//short
SmartSnackBar.create(this).showAtTop("one message")

//long
SmartSnackBar.create(this).showLongAtTop("one message")

//indefinite
SmartSnackBar.create(this).showIndefiniteAtTop("one message")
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