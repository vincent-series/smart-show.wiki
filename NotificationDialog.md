NotificationDialog继承链：MessageDialog、NormalDialog、SmartDialog。
表示消息通知Dialog，只有确定按钮。
``` java
public class NotificationDialog extends MessageDialog<NotificationDialog>
```
NotificationDialog自身没有定义新的方法。<br/>

查看父类方法：[MessageDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/MessageDialog)，[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
#### 代码示例
``` java
    private NotificationDialog mNotificationDialog;

    private void onShowNotificationDialog() {
        if (mNotificationDialog == null) {
            mNotificationDialog = new NotificationDialog()
                    .message("重置成功");
        }
        mNotificationDialog.showInActivity(this);
    }
```