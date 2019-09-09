### 显示一条消息
``` java
SmartTopbar.get(activityContext).show("one message");
```
### 指定动作按钮，响应点击
``` java
//不传入动作监听器时，点击动作按钮，执行默认逻辑——Topbar消失

SmartTopbar.get(activityContext).show("one message","ok");

//显示传入动作监听器，执行特定逻辑

SmartTopbar.get(activityContext).show("one message", "see it",
        new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // do something
            }
        });
```