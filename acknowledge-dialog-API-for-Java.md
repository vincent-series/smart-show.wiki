[回到API首页](https://github.com/vincent-series/smart-show/wiki/smart-dialog-API-doc-for-Java)
## 效果图
<img src="https://github.com/vincent-series/smart-show/blob/master/images/acknowledge_dialog.jpg" width="30%"/>    <img src="https://github.com/vincent-series/smart-show/blob/master/images/acknowledge_delay_dialog.jpg" width="30%"/>

## 目录导航
* 快速上手
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [复用dialog](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E5%A4%8D%E7%94%A8dialog)
* 详细API
  * [设置title](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle)
  * [设置title的文本风格](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置message](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEmessage)
  * [设置message的文本风格](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEmessage%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [倒计时启用确认按钮](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E5%80%92%E8%AE%A1%E6%97%B6%E5%90%AF%E7%94%A8%E7%A1%AE%E8%AE%A4%E6%8C%89%E9%92%AE)
  * [设置确定按钮的文本](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置确定按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置确定按钮监听器](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置取消按钮的文本](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置取消按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置取消按钮监听器](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置是否dim（显示时周围背景是否变暗）](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6dim%E6%98%BE%E7%A4%BA%E6%97%B6%E5%91%A8%E5%9B%B4%E8%83%8C%E6%99%AF%E6%98%AF%E5%90%A6%E5%8F%98%E6%9A%97)
  * [设置是否可通过BACK键取消](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87back%E9%94%AE%E5%8F%96%E6%B6%88)
  * [设置是否可通过触碰周边区域取消dialog](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87%E8%A7%A6%E7%A2%B0%E5%91%A8%E8%BE%B9%E5%8C%BA%E5%9F%9F%E5%8F%96%E6%B6%88dialog)
  * [dialog显示监听器](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#dialog%E6%98%BE%E7%A4%BA%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog隐藏监听器](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#dialog%E9%9A%90%E8%97%8F%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialoig取消监听器](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#dialoig%E5%8F%96%E6%B6%88%E7%9B%91%E5%90%AC%E5%99%A8)
## 快速上手
### 创建并显示dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
        .message("are you sure?")
        .confirmBtnListener(new ConfirmBtnListener() {
            @Override
            public void onConfirmBtnClicked(DialogInterface dialog) {
                dialog.dismiss();
                //do something
            }
        })
        .build(activity)
        .show();
```
监听器可用lambda简写，
```java
SmartDialog.builderOfAcknowledge()
        .message("are you sure?")
        .confirmBtnListener((ConfirmBtnListener) dialog -> {
            dialog.dismiss();
            //do something
        })
        .build(activity)
        .show();
```
### 复用dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
AcknowledgeDialogFacade.Handle handle = SmartDialog.builderOfAcknowledge()
        .message("are you sure?")
        .confirmBtnListener((ConfirmBtnListener) dialog -> {
            dialog.dismiss();
            //do something
        })
        .build(activity);
```
```java
//显示
handle.show();
//隐藏
handle.dismiss();
//是否正在显示
handle.isShowing();
```
## 详细API
### 设置title
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
.title("title")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfAcknowledge()
.titleResource(R.string.acknowledge_title)
.build(activity)
.show();
```
### 设置title的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
//颜色，大小（单位sp），是否加粗
.titleStyle(Color.BLUE,18f,false)
.build(activity)
.show();
```
### 设置message
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
.message("are you sure?")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfAcknowledge()
.messageResource(R.string.acknowledge_message)
.build(activity)
.show();
```
### 设置message的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
//颜色，大小（单位sp），是否加粗
.messageStyle(Color.RED,14f,false)
.build(activity)
.show();
```
### 倒计时启用确认按钮
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
单位秒，禁用若干秒后启用，禁用期间无法点击确认按钮，一般用于提示用户慎重操作。
```java
SmartDialog.builderOfAcknowledge()
    .message("开启开发者模式？")
    .delayToConfirm(5)
    .build(activity)
    .show();
```
### 设置确定按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
.confirmBtnLabel("确定")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfAcknowledge()
.confirmBtnLabelResource(R.string.confirm_label)
.build(activity)
.show();
```
### 设置确定按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
//颜色，大小（单位sp），是否加粗
.confirmBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置确定按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```java
SmartDialog.builderOfAcknowledge()
        .confirmBtnListener(new ConfirmBtnListener() {
            @Override
            public void onConfirmBtnClicked(DialogInterface dialog) {
                //do something
                dialog.dismiss();
            }
        })
        .build(activity)
        .show();
```
或简写为，
```java
SmartDialog.builderOfAcknowledge()
        .confirmBtnListener((ConfirmBtnListener) dialog -> {
            //do something
            dialog.dismiss();
        })
        .build(activity)
        .show();
```
### 设置取消按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
.cancelBtnLabel("取消")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfAcknowledge()
.cancelBtnLabelResource(R.string.cancel_label)
.build(activity)
.show();
```
### 设置取消按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
//颜色，大小（单位sp），是否加粗
.cancelBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置取消按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
可以不设置监听器，默认监听器的效果是隐藏对话框。如想设置监听器，则通过函数confirmBtnListener：
```java
SmartDialog.builderOfAcknowledge()
        .cancelBtnListener(new CancelBtnListener() {
            @Override
            public void onCancelBtnClicked(DialogInterface dialog) {
                //do something
                dialog.dismiss();
            }
        })
        .build(activity)
        .show();
```
或简写为，
```java
SmartDialog.builderOfAcknowledge()
        .cancelBtnListener((CancelBtnListener) dialog -> {
            //do something
            dialog.dismiss();
        })
        .build(activity)
        .show();
```
### 设置是否dim（显示时周围背景是否变暗）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
//默认为true，也就是常见的配置，dialog显示时，周围背景是灰色蒙层
.dimBehind(true)
.build(activity)
.show();
```
### 设置是否可通过BACK键取消
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
//默认为true
.cancelable(true)
.build(activity)
.show();
```
### 设置是否可通过触碰周边区域取消dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
//默认false
.cancelOnTouchOutside(false)
.build(activity)
.show();
```
### dialog显示监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
        .dialogShowListener(new DialogInterface.OnShowListener() {
            @Override
            public void onShow(DialogInterface dialog) {
                //do something
            }
        })
        .build(activity)
        .show();
```
或者简写成，
```java
SmartDialog.builderOfAcknowledge()
        .dialogShowListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```
### dialog隐藏监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
        .dialogDismissListener(new DialogInterface.OnDismissListener() {
            @Override
            public void onDismiss(DialogInterface dialog) {
                //do something   
            }
        })
        .build(activity)
        .show();
```
或者简写成，
```java
SmartDialog.builderOfAcknowledge()
        .dialogDismissListener(dialog -> {
            //do something   
        })
        .build(activity)
        .show();
```
### dialog取消监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/acknowledge-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfAcknowledge()
        .dialogCancelListener(new DialogInterface.OnCancelListener() {
            @Override
            public void onCancel(DialogInterface dialog) {
                //do something
            }
        })
        .build(activity)
        .show();
```
或者简写为，
```java
SmartDialog.builderOfAcknowledge()
        .dialogCancelListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```