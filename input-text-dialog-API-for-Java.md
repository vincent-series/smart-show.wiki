[回到API首页](https://github.com/vincent-series/smart-show/wiki/smart-dialog-API-doc-for-Java)
## 效果图
<img src="https://github.com/vincent-series/smart-show/blob/master/images/input_text_dialog.jpg" width="30%"/>

## 目录导航
* 快速上手
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [复用dialog](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E5%A4%8D%E7%94%A8dialog)
* 详细API
  * [设置title](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle)
  * [设置title的文本风格](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置默认填充的文本](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E9%BB%98%E8%AE%A4%E5%A1%AB%E5%85%85%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置hint](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEhint)
  * [设置最大输入长度](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%9C%80%E5%A4%A7%E8%BE%93%E5%85%A5%E9%95%BF%E5%BA%A6)
  * [设置输入长度计数器的文本颜色](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E8%BE%93%E5%85%A5%E9%95%BF%E5%BA%A6%E8%AE%A1%E6%95%B0%E5%99%A8%E6%96%87%E6%9C%AC%E7%9A%84%E9%A2%9C%E8%89%B2)
  * [设置确定按钮的文本](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置确定按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置确定按钮监听器](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置取消按钮的文本](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置取消按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置取消按钮监听器](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置是否dim（显示时周围背景是否变暗）](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6dim%E6%98%BE%E7%A4%BA%E6%97%B6%E5%91%A8%E5%9B%B4%E8%83%8C%E6%99%AF%E6%98%AF%E5%90%A6%E5%8F%98%E6%9A%97)
  * [设置是否可通过BACK键取消](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87back%E9%94%AE%E5%8F%96%E6%B6%88)
  * [设置是否可通过触碰周边区域取消dialog](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87%E8%A7%A6%E7%A2%B0%E5%91%A8%E8%BE%B9%E5%8C%BA%E5%9F%9F%E5%8F%96%E6%B6%88dialog)
  * [dialog显示监听器](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#dialog%E6%98%BE%E7%A4%BA%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog隐藏监听器](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#dialog%E9%9A%90%E8%97%8F%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog取消监听器](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#dialog%E5%8F%96%E6%B6%88%E7%9B%91%E5%90%AC%E5%99%A8)
## 快速上手
### 创建并显示dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
        .title("输入")
        .defaultFilledText("默认填充的文本")
        .hint("请输入建议")
        .maxInputLength(30)
        .confirmBtnListener(new InputTextConfirmListener() {
            @Override
            public void onInputTextConfirmed(DialogInterface dialog, String content) {
                dialog.dismiss();
                SmartToast.classic().showInCenter("您输入的内容是:" + content);
            }
        })
        .build(activity)
        .show();
```
监听器可用lambda简写，
```java
SmartDialog.builderOfInputText()
        .title("输入")
        .defaultFilledText("默认填充的文本")
        .hint("请输入建议")
        .maxInputLength(30)
        .confirmBtnListener((InputTextConfirmListener) (dialog, content) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter("您输入的内容是:" + content);
        })
        .build(activity)
        .show();
```
### 复用dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
InputTextDialogFacade.Handle handle = SmartDialog.builderOfInputText()
        .title("输入")
        .defaultFilledText("默认填充的文本")
        .hint("请输入建议")
        .maxInputLength(30)
        .confirmBtnListener((InputTextConfirmListener) (dialog, content) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter("您输入的内容是:" + content);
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
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
.title("title")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfInputText()
.titleResource(R.string.input_text_title)
.build(activity)
.show();
```
### 设置title的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
    //颜色，大小（单位sp），是否加粗
    .titleStyle(Color.BLUE,18f,false)
    .build(activity)
    .show();
```
### 设置默认填充的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认填充的文本并不hint，默认填充文本是指dialog显示时，输入框内默认已填充的文本，可编辑，可删除。
```java
SmartDialog.builderOfInputText()
    .defaultFilledText("默认填充的文本")
    .build(activity)
    .show();
```
### 设置hint
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
    .hint("请输入建议")
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfInputText()
    .hintResource(R.string.input_hint)
    .build(activity)
    .show();
```
### 设置最大输入长度
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认为30，设置为常量INPUT_NUM_NO_LIMIT(值为-1),表示长度不限
```java
SmartDialog.builderOfInputText()
    .maxInputLength(30)
    .build(activity)
    .show();
```
### 设置输入长度计数器文本的颜色
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```java
SmartDialog.builderOfInputText()
    .inputCounterColor(Color.BLUE)
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfInputText()
    .inputCounterColorResource(R.color.colorPrimary)
    .build(activity)
    .show();
```
### 设置确定按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认为“确定”
```java
SmartDialog.builderOfInputText()
    .confirmBtnLabel("确定")
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfInputText()
    .confirmBtnLabelResource(R.string.confirm_btn_label)
    .build(activity)
    .show();
```
### 设置确定按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
//颜色，大小（单位sp），是否加粗
.confirmBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置确定按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```java
SmartDialog.builderOfInputText()
        .confirmBtnListener(new InputTextConfirmListener() {
            @Override
            public void onInputTextConfirmed(DialogInterface dialog, String content) {
                dialog.dismiss();
                //do something with content
            }
        })
        .build(activity)
        .show();
```
或简写为，
```java
SmartDialog.builderOfInputText()
        .confirmBtnListener((InputTextConfirmListener) (dialog, content) -> {
            dialog.dismiss();
            //do something with content
        })
        .build(activity)
        .show();
```
### 设置取消按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
.cancelBtnLabel("取消")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfInputText()
.cancelBtnLabelResource(R.string.cancel_btn_label)
.build(activity)
.show();
```
### 设置取消按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
//颜色，大小（单位sp），是否加粗
.cancelBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置取消按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
可以不设置监听器，默认监听器的效果是隐藏对话框。如想设置监听器，则通过函数confirmBtnListener：
```java
SmartDialog.builderOfInputText()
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
SmartDialog.builderOfInputText()
        .cancelBtnListener((CancelBtnListener) dialog -> {
            //do something
            dialog.dismiss();
        })
        .build(activity)
        .show();
```
### 设置是否dim（显示时周围背景是否变暗）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
//默认为true，也就是常见的配置，dialog显示时，周围背景是灰色蒙层
.dimBehind(true)
.build(activity)
.show();
```
### 设置是否可通过BACK键取消
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
//默认为true
.cancelable(true)
.build(activity)
.show();
```
### 设置是否可通过触碰周边区域取消dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
//默认false
.cancelOnTouchOutside(false)
.build(activity)
.show();
```
### dialog显示监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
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
SmartDialog.builderOfInputText()
        .dialogShowListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```
### dialog隐藏监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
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
SmartDialog.builderOfInputText()
        .dialogDismissListener(dialog -> {
            //do something   
        })
        .build(activity)
        .show();
```
### dialog取消监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-text-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputText()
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
SmartDialog.builderOfInputText()
        .dialogCancelListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```