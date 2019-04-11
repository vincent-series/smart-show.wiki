MessageDialo间接继承了NormalDialog，SmartDialog，实现了只有确定按钮的消息提示Dialog，并且支持确定按钮倒计时确认。
``` java
public abstract class MessageDialog<D extends SmartDialog> extends BranchDialog<D>
```

