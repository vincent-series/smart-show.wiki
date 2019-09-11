### 显示一条消息
``` java
SmartTopbar.get(activityContext).show("one message");

SmartTopbar.get(activityContext).show(R.string.message);
```
### 指定动作按钮，响应点击
``` java
//不传入动作监听器，点击动作按钮时执行默认逻辑——Topbar消失

SmartTopbar.get(activityContext).show("one message","ok");

SmartTopbar.get(activityContext).show(R.string.message,R.string.action_text);


//显示传入动作监听器，执行特定逻辑

SmartTopbar.get(activityContext).show("one message", "see it",
        new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // do something
            }
        });

SmartTopbar.get(activityContext).show(R.string.message,R.string.action_text,
        new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // do something
            }
        });
```