[回到API首页](https://github.com/vincent-series/smart-show/wiki/smart-dialog-API-doc-for-Java)
## 效果图
<img src="https://github.com/vincent-series/smart-show/blob/master/images/single_choice_dialog.jpg" width="30%"/> <img src="https://github.com/vincent-series/smart-show/blob/master/images/multiple_choice_dialog.jpg" width="30%"/>

## 目录导航
* 快速上手
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [复用dialog](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E5%A4%8D%E7%94%A8dialog)
* 详细API
  * [设置title](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle)
  * [设置title的文本风格](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置列表项](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E9%A1%B9)
  * [设置列表项的文本风格](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E9%A1%B9%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置列表项文本是否居中显示](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E9%A1%B9%E7%9A%84%E6%96%87%E6%9C%AC%E6%98%AF%E5%90%A6%E5%B1%85%E4%B8%AD%E6%98%BE%E7%A4%BA)
  * [设置列表项是单选还是多选](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E9%A1%B9%E6%98%AF%E5%8D%95%E9%80%89%E8%BF%98%E6%98%AF%E5%A4%9A%E9%80%89)
  * [设置默认选中的列表项](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E9%BB%98%E8%AE%A4%E9%80%89%E4%B8%AD%E7%9A%84%E9%A1%B9)
  * [设置选中图标位于列表项文本的左侧还是右侧](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E9%80%89%E4%B8%AD%E5%9B%BE%E6%A0%87%E4%BD%8D%E4%BA%8E%E5%88%97%E8%A1%A8%E9%A1%B9%E6%96%87%E6%9C%AC%E7%9A%84%E5%B7%A6%E4%BE%A7%E8%BF%98%E6%98%AF%E5%8F%B3%E4%BE%A7)
  * [设置选中图标的主题色](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E9%80%89%E4%B8%AD%E5%9B%BE%E6%A0%87%E7%9A%84%E4%B8%BB%E9%A2%98%E8%89%B2)
  * [设置确定按钮的文本](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置确定按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置确定按钮监听器](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E7%A1%AE%E5%AE%9A%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置取消按钮的文本](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC)
  * [设置取消按钮的文本风格](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置取消按钮监听器](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8F%96%E6%B6%88%E6%8C%89%E9%92%AE%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置是否dim（显示时周围背景是否变暗）](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6dim%E6%98%BE%E7%A4%BA%E6%97%B6%E5%91%A8%E5%9B%B4%E8%83%8C%E6%99%AF%E6%98%AF%E5%90%A6%E5%8F%98%E6%9A%97)
  * [设置是否可通过BACK键取消](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87back%E9%94%AE%E5%8F%96%E6%B6%88)
  * [设置是否可通过触碰周边区域取消dialog](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87%E8%A7%A6%E7%A2%B0%E5%91%A8%E8%BE%B9%E5%8C%BA%E5%9F%9F%E5%8F%96%E6%B6%88dialog)
  * [dialog显示监听器](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#dialog%E6%98%BE%E7%A4%BA%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog隐藏监听器](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#dialog%E9%9A%90%E8%97%8F%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog取消监听器](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#dialog%E5%8F%96%E6%B6%88%E7%9B%91%E5%90%AC%E5%99%A8)
## 快速上手
### 创建并显示dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
        .title("请选择语言")
        .items(Arrays.asList("Java", "Kotlin", "C", "C++", "C#", "Html"))
        .confirmBtnListener(new ItemChosenListener() {
            @Override
            public void onItemChosen(DialogInterface dialog, List<ChosenItem> chosenItems) {
                dialog.dismiss();
                SmartToast.classic().showInCenter(chosenItems.toString());
            }
        })

        .build(activity)
        .show();
```
监听器可用lambda简写，
```java
SmartDialog.builderOfChosenList()
        .title("请选择语言")
        .items(Arrays.asList("Java", "Kotlin", "C", "C++", "C#", "Html"))
        .confirmBtnListener((ItemChosenListener) (dialog, chosenItems) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter(chosenItems.toString());
        })

        .build(activity)
        .show();
```
### 复用dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
ChosenListDialogFacade.Handle handle = SmartDialog.builderOfChosenList()
        .title("请选择语言")
        .items(Arrays.asList("Java", "Kotlin", "C", "C++", "C#", "Html"))
        .confirmBtnListener((ItemChosenListener) (dialog, chosenItems) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter(chosenItems.toString());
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
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
.title("title")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfChosenList()
.titleResource(R.string.choose_list_title)
.build(activity)
.show();
```
### 设置title的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
    //颜色，大小（单位sp），是否加粗
    .titleStyle(Color.BLUE,18f,false)
    .build(activity)
    .show();
```
### 设置列表项
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
    .items(Arrays.asList("Java", "Kotlin", "C", "C++", "C#", "Html"))
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfChosenList()
    .itemsResource(R.array.choose_list_items)
    .build(activity)
    .show();
```
### 设置列表项的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
    //颜色，大小（sp），是否加粗
    .itemLabelStyle(Color.parseColor("#333333"), 14f, false)
    .build(activity)
    .show();
```
### 设置列表项的文本是否居中显示
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认为false，即靠左
```java
SmartDialog.builderOfChosenList()
    .itemCenter(false)
    .build(activity)
    .show();
```
### 设置列表项是单选还是多选
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```java
SmartDialog.builderOfChosenList()
    //默认为true，即单选，false表示多选
    .singleChoice(false)
    .build(activity)
    .show();
```
### 设置默认选中的项
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认选中第一项
```java
SmartDialog.builderOfChosenList()
        .defaultChosenPos(Arrays.asList(0))
        .build(activity)
        .show();
```
### 设置选中图标位于列表项文本的左侧还是右侧
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认在左侧
```java
SmartDialog.builderOfChosenList()
    .iconPosition(IconPosition.LEFT)
    .build(activity)
    .show();
```
### 设置选中图标的主题色
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认为R.color.colorPrimary
```java
SmartDialog.builderOfChosenList()
    .iconColor(Color.BLUE)
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfChosenList()
    .iconColorResource(R.color.colorPrimary)
    .build(activity)
    .show();
```
### 设置确定按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
默认为“确定”
```java
SmartDialog.builderOfChosenList()
    .confirmBtnLabel("确定")
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfChosenList()
    .confirmBtnLabelResource(R.string.confirm_btn_label)
    .build(activity)
    .show();
```
### 设置确定按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
//颜色，大小（单位sp），是否加粗
.confirmBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置确定按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```java
SmartDialog.builderOfChosenList()
        .confirmBtnListener(new ItemChosenListener() {
            @Override
            public void onItemChosen(DialogInterface dialog, List<ChosenItem> chosenItems) {
                dialog.dismiss();
                //do something with chosenItems
            }
        })
        .build(activity)
        .show();
```
或者简写为，
```java
SmartDialog.builderOfChosenList()
        .confirmBtnListener((ItemChosenListener) (dialog, chosenItems) -> {
            dialog.dismiss();
            //do something with chosenItems
        })
        .build(activity)
        .show();
```
### 设置取消按钮的文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
.cancelBtnLabel("取消")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfChosenList()
.cancelBtnLabelResource(R.string.cancel_btn_label)
.build(activity)
.show();
```
### 设置取消按钮的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
//颜色，大小（单位sp），是否加粗
.cancelBtnLabelStyle(Color.BLUE,14f,false)
.build(activity)
.show();
```
### 设置取消按钮监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
可以不设置监听器，默认监听器的效果是隐藏对话框。如想设置监听器，则通过函数confirmBtnListener：
```java
SmartDialog.builderOfChosenList()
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
或者简写成，
```java
SmartDialog.builderOfChosenList()
        .cancelBtnListener((CancelBtnListener) dialog -> {
            //do something
            dialog.dismiss();
        })
        .build(activity)
        .show();
```
### 设置是否dim（显示时周围背景是否变暗）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
//默认为true，也就是常见的配置，dialog显示时，周围背景是灰色蒙层
.dimBehind(true)
.build(activity)
.show();
```
### 设置是否可通过BACK键取消
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
//默认为true
.cancelable(true)
.build(activity)
.show();
```
### 设置是否可通过触碰周边区域取消dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
//默认false
.cancelOnTouchOutside(false)
.build(activity)
.show();
```
### dialog显示监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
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
SmartDialog.builderOfChosenList()
        .dialogShowListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```
### dialog隐藏监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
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
SmartDialog.builderOfChosenList()
        .dialogDismissListener(dialog -> {
            //do something   
        })
        .build(activity)
        .show();
```
### dialog取消监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/chosen-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfChosenList()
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
SmartDialog.builderOfChosenList()
        .dialogCancelListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```