[回到API首页](https://github.com/vincent-series/smart-show/wiki/smart-dialog-API-doc-for-Java)
## 效果图
<img src="https://github.com/vincent-series/smart-show/blob/master/images/large_box_loading_dialog.jpg" width="30%"/> <img src="https://github.com/vincent-series/smart-show/blob/master/images/middle_box_loading_dialog.jpg" width="30%"/> <img src="https://github.com/vincent-series/smart-show/blob/master/images/small_box_loading_dialog.jpg" width="30%"/>

## 目录导航
* 快速上手
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [复用dialog](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E5%A4%8D%E7%94%A8dialog)
* 详细API
  * [设置加载提示文本](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8A%A0%E8%BD%BD%E6%8F%90%E7%A4%BA%E6%96%87%E6%9C%AC)
  * [设置加载提示文本风格](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8A%A0%E8%BD%BD%E6%8F%90%E7%A4%BA%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置加载框的大小](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%8A%A0%E8%BD%BD%E6%A1%86%E7%9A%84%E5%A4%A7%E5%B0%8F)
  * [设置是否dim（显示时周围背景是否变暗）](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6dim%E6%98%BE%E7%A4%BA%E6%97%B6%E5%91%A8%E5%9B%B4%E8%83%8C%E6%99%AF%E6%98%AF%E5%90%A6%E5%8F%98%E6%9A%97)
  * [设置是否可通过BACK键取消](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87back%E9%94%AE%E5%8F%96%E6%B6%88)
  * [设置是否可通过触碰周边区域取消dialog](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87%E8%A7%A6%E7%A2%B0%E5%91%A8%E8%BE%B9%E5%8C%BA%E5%9F%9F%E5%8F%96%E6%B6%88dialog)
  * [dialog显示监听器](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#dialog%E6%98%BE%E7%A4%BA%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog隐藏监听器](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#dialog%E9%9A%90%E8%97%8F%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog取消监听器](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#dialog%E5%8F%96%E6%B6%88%E7%9B%91%E5%90%AC%E5%99%A8)
## 快速上手
### 创建并显示dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
    .message("正在加载")
    .boxSize(BoxSize.LARGE)
    .build(activity)
    .show();
```
### 复用dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
LoadingDialogFacade.Handle handle = SmartDialog.builderOfLoading()
        .message("正在加载")
        .boxSize(BoxSize.LARGE)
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
### 设置加载提示文本
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
    .message("正在加载")
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfLoading()
    .messageResource(R.string.loading_tip)
    .build(activity)
    .show();
```
### 设置加载提示文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
    //颜色，大小（sp），是否加粗
    .messageStyle(Color.WHITE,15f,false)
    .build(activity)
    .show();
```
### 设置加载框的大小
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
    //BoxSize.LARGE,BoxSize.MIDDLE,BoxSize.SMALL
    .boxSize(BoxSize.LARGE)
    .build(activity)
    .show();
```
### 设置是否dim（显示时周围背景是否变暗）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
//默认为false
.dimBehind(false)
.build(activity)
.show();
```
### 设置是否可通过BACK键取消
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
//默认为true
.cancelable(true)
.build(activity)
.show();
```
### 设置是否可通过触碰周边区域取消dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
//默认false
.cancelOnTouchOutside(false)
.build(activity)
.show();
```
### dialog显示监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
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
SmartDialog.builderOfLoading()
        .dialogShowListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```
### dialog隐藏监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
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
SmartDialog.builderOfLoading()
        .dialogDismissListener(dialog -> {
            //do something   
        })
        .build(activity)
        .show();
```
### dialog取消监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/loading-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfLoading()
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
SmartDialog.builderOfLoading()
        .dialogCancelListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```