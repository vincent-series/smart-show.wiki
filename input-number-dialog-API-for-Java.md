[回到API首页](https://github.com/vincent-series/smart-show/wiki/smart-dialog-API-doc-for-Java)
## 效果图
<img src="https://github.com/vincent-series/smart-show/blob/master/images/input_number_dialog.jpg" width="30%"/>

## 目录导航
* 快速上手
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [复用dialog](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E5%A4%8D%E7%94%A8dialog)
* 详细API
  * [设置title](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle)
  * [设置title的文本风格](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置默认填充的数字](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E9%BB%98%E8%AE%A4%E5%A1%AB%E5%85%85%E7%9A%84%E6%95%B0%E5%AD%97)
  * [设置hint](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEhint)
  * [设置可输入的数字的类型](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E8%BE%93%E5%85%A5%E7%9A%84%E6%95%B0%E5%AD%97%E7%9A%84%E7%B1%BB%E5%9E%8B)
  * [设置是否支持输入正负符号](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E6%94%AF%E6%8C%81%E8%BE%93%E5%85%A5%E6%AD%A3%E8%B4%9F%E7%AC%A6%E5%8F%B7)
  * [设置数字的单位](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%95%B0%E5%AD%97%E7%9A%84%E5%8D%95%E4%BD%8D)
  * [设置确定按钮的文本](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置确定按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置确定按钮监听器](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置取消按钮的文本](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置取消按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置取消按钮监听器](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置是否dim（显示时周围背景是否变暗）](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6dim%E6%98%BE%E7%A4%BA%E6%97%B6%E5%91%A8%E5%9B%B4%E8%83%8C%E6%99%AF%E6%98%AF%E5%90%A6%E5%8F%98%E6%9A%97)
  * [设置是否可通过BACK键取消](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87back%E9%94%AE%E5%8F%96%E6%B6%88)
  * [设置是否可通过触碰周边区域取消dialog](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87%E8%A7%A6%E7%A2%B0%E5%91%A8%E8%BE%B9%E5%8C%BA%E5%9F%9F%E5%8F%96%E6%B6%88dialog)
  * [dialog显示监听器](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#dialog%E6%98%BE%E7%A4%BA%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog隐藏监听器](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#dialog%E9%9A%90%E8%97%8F%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog取消监听器](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#dialog%E5%8F%96%E6%B6%88%E7%9B%91%E5%90%AC%E5%99%A8)
## 快速上手
### 创建并显示dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
        .title("请输入货物件数")
        .defaultFilledNumber("5")
        .numberUnit("件")
        .numberType(NumberType.INTEGER)
        .confirmBtnListener(new InputNumberConfirmListener() {
            @Override
            public void onInputNumberConfirmed(DialogInterface dialog, String number) {
                dialog.dismiss();
                SmartToast.classic().showInCenter("您选择的件数为:" + number);
            }
        })
        .build(activity)
        .show();
```
监听器可用lambda简写，
```java
SmartDialog.builderOfInputNumber()
        .title("请输入货物件数")
        .defaultFilledNumber("5")
        .numberUnit("件")
        .numberType(NumberType.INTEGER)
        .confirmBtnListener((InputNumberConfirmListener) (dialog, number) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter("您选择的件数为:" + number);
        })
        .build(activity)
        .show();
```
### 复用dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
InputNumberDialogFacade.Handle handle = SmartDialog.builderOfInputNumber()
        .title("请输入货物件数")
        .defaultFilledNumber("5")
        .numberUnit("件")
        .numberType(NumberType.INTEGER)
        .confirmBtnListener((InputNumberConfirmListener) (dialog, number) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter("您选择的件数为:" + number);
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
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
.title("title")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfInputNumber()
.titleResource(R.string.input_number_title)
.build(activity)
.show();
```
### 设置title的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
    //颜色，大小（单位sp），是否加粗
    .titleStyle(Color.BLUE,18f,false)
    .build(activity)
    .show();
```
### 设置默认填充的数字
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认填充的数字并不hint，默认填充数字是指dialog显示时，输入框内默认已填充的数字，可编辑，可删除。
```java
SmartDialog.builderOfInputNumber()
    .defaultFilledNumber("5")
    .build(activity)
    .show();
```
### 设置hint
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
    .hint("请输入货物件数")
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfInputNumber()
    .hintResource(R.string.input_hint)
    .build(activity)
    .show();
```
### 设置输入的数字的类型
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
NumberType.INTEGER 整数，<br/>
NumberType.DECIMAL 小数
```java
SmartDialog.builderOfInputNumber()
    .numberType(NumberType.INTEGER)
    .build(activity)
    .show();
```
### 设置是否支持输入正负符号
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```java
SmartDialog.builderOfInputNumber()
    .numberSigned(false)
    .build(activity)
    .show();
```
### 设置数字的单位
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```
SmartDialog.builderOfInputNumber()
    .numberUnit("件")
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfInputNumber()
    .numberUnitResource(R.string.number_unit)
    .build(activity)
    .show();
```
### 设置确定按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认为“确定”
```java
SmartDialog.builderOfInputNumber()
    .confirmBtnLabel("确定")
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfInputNumber()
    .confirmBtnLabelResource(R.string.confirm_btn_label)
    .build(activity)
    .show();
```
### 设置确定按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
//颜色，大小（单位sp），是否加粗
.confirmBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置确定按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```java
SmartDialog.builderOfInputNumber()
        .confirmBtnListener(new InputNumberConfirmListener() {
            @Override
            public void onInputNumberConfirmed(DialogInterface dialog, String number) {
                dialog.dismiss();
                //do something with number
            }
        })
        .build(activity)
        .show();
```
或者简写为，
```java
SmartDialog.builderOfInputNumber()
        .confirmBtnListener((InputNumberConfirmListener) (dialog, number) -> {
            dialog.dismiss();
            //do something with number
        })
        .build(activity)
        .show();
```
### 设置取消按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
.cancelBtnLabel("取消")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfInputNumber()
.cancelBtnLabelResource(R.string.cancel_btn_label)
.build(activity)
.show();
```
### 设置取消按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
//颜色，大小（单位sp），是否加粗
.cancelBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置取消按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
可以不设置监听器，默认监听器的效果是隐藏对话框。如想设置监听器，则通过函数confirmBtnListener：
```java
SmartDialog.builderOfInputNumber()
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
SmartDialog.builderOfInputNumber()
        .cancelBtnListener((CancelBtnListener) dialog -> {
            //do something
            dialog.dismiss();
        })
        .build(activity)
        .show();
```
### 设置是否dim（显示时周围背景是否变暗）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
//默认为true，也就是常见的配置，dialog显示时，周围背景是灰色蒙层
.dimBehind(true)
.build(activity)
.show();
```
### 设置是否可通过BACK键取消
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
//默认为true
.cancelable(true)
.build(activity)
.show();
```
### 设置是否可通过触碰周边区域取消dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
//默认false
.cancelOnTouchOutside(false)
.build(activity)
.show();
```
### dialog显示监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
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
SmartDialog.builderOfInputNumber()
        .dialogShowListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```
### dialog隐藏监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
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
SmartDialog.builderOfInputNumber()
        .dialogDismissListener(dialog -> {
            //do something   
        })
        .build(activity)
        .show();
```
### dialog取消监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/input-number-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfInputNumber()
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
SmartDialog.builderOfInputNumber()
        .dialogCancelListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```