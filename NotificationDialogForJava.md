## 快速上手
### 创建并显示NotificationDialog
```java
SmartDialog.builderOfNotification()
        .message("I'm a notification")
        .build(activity)
        .show();
```
### 复用NotificationDialog
```java
NotificationDialogFacade.Handle handle = SmartDialog.builderOfNotification()
        .message("I'm a notification")
        .build(activity);
```
```java
handle.show();
```
## 详细API
### 设置title
```java
SmartDialog.builderOfNotification()
        .title("title")
        .build(activity)
        .show();
```
或者，
```java
SmartDialog.builderOfNotification()
        .titleResource(R.string.notification_title)
        .build(activity)
        .show();
```
### 设置title的文本风格
```java
SmartDialog.builderOfNotification()
        //颜色，大小（单位sp），是否加粗
        .titleStyle(Color.BLUE,18,false)
        .build(activity)
        .show();
```
### 设置message
```java
SmartDialog.builderOfNotification()
        .message("I'm a notification")
        .build(activity)
        .show();
```
或者，
```java
SmartDialog.builderOfNotification()
        .messageResource(R.string.notification)
        .build(activity)
        .show();
```
### 设置message的文本风格
```java
SmartDialog.builderOfNotification()
        //颜色，大小（单位sp），是否加粗
        .messageStyle(Color.RED,14,false)
        .build(activity)
        .show();
```