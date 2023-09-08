* [快速上手](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [复用dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%A4%8D%E7%94%A8dialog)
* [详细API](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E8%AF%A6%E7%BB%86api)
  * [设置title](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle)
  * [设置title的文本风格](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置message](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEmessage)
  * [设置message的文本风格](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEmessage%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置确定按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/notification-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
## 快速上手
### 创建并显示dialog
```java
SmartDialog.builderOfNotification()
        .message("I'm a notification")
        .build(activity)
        .show();
```
### 复用dialog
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
### 设置确定按钮的文本
```java
SmartDialog.builderOfNotification()
        .confirmBtnLabel("确定")
        .build(activity)
        .show();
```
或者，
```java
SmartDialog.builderOfNotification()
        .confirmBtnLabelResource(R.string.confirm_label)
        .build(activity)
        .show();
```
### 设置确定按钮的文本风格
```java
SmartDialog.builderOfNotification()
        //颜色，大小（单位sp），是否加粗
        .confirmBtnLabelStyle(Color.BLUE,14,false)
        .build(activity)
        .show();
```
### 设置确定按钮监听器
可以不设置监听器，默认监听器的效果是隐藏对话框。如想设置监听器，则通过函数confirmBtnListener：
```java
SmartDialog.builderOfNotification()
        .confirmBtnListener(dialog -> {
            //do something
            //...
            dialog.dismiss();
            return Unit.INSTANCE;
        })
        .build(activity)
        .show();
```
### 设置是否dim（显示时周围背景是否变暗）
```java
SmartDialog.builderOfNotification()
        //默认为true，也就是常见的配置，dialog显示时，周围背景是灰色蒙层
        .dimBehind(true)
        .build(activity)
        .show();
```
### 设置是否可通过BACK键取消
```java
SmartDialog.builderOfNotification()
        //默认为true
        .cancelable(true)
        .build(activity)
        .show();
```
### 设置是否可通过触碰周边区域取消dialog
```java
SmartDialog.builderOfNotification()
        //默认false
        .cancelOnTouchOutside(false)
        .build(activity)
        .show();
```
### dialog显示监听器
```java
SmartDialog.builderOfNotification()
        .dialogShowListener(dialog -> {
            //do something
        })
```
### dialog隐藏监听器
```java
SmartDialog.builderOfNotification()
        .dialogDismissListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```
### dialoig取消监听器
```java
SmartDialog.builderOfNotification()
        .dialogCancelListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```