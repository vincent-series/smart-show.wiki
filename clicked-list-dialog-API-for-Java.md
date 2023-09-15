[回到API首页](https://github.com/vincent-series/smart-show/wiki/smart-dialog-API-doc-for-Java)
## 效果图
<img src="https://github.com/vincent-series/smart-show/blob/master/images/clicked_list_dialog.jpg" width="30%"/>

## 目录导航
* 快速上手
  * [创建并显示dialog](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%98%BE%E7%A4%BAdialog)
  * [复用dialog](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E5%A4%8D%E7%94%A8dialog)
* 详细API
  * [设置title](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle)
  * [设置title的文本风格](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AEtitle%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置列表项](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E9%A1%B9)
  * [设置列表项的文本风格](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E9%A1%B9%E7%9A%84%E6%96%87%E6%9C%AC%E9%A3%8E%E6%A0%BC)
  * [设置列表项点击选中监听器](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E9%A1%B9%E7%82%B9%E5%87%BB%E7%9B%91%E5%90%AC%E5%99%A8)
  * [设置是否dim（显示时周围背景是否变暗）](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6dim%E6%98%BE%E7%A4%BA%E6%97%B6%E5%91%A8%E5%9B%B4%E8%83%8C%E6%99%AF%E6%98%AF%E5%90%A6%E5%8F%98%E6%9A%97)
  * [设置是否可通过BACK键取消](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87back%E9%94%AE%E5%8F%96%E6%B6%88)
  * [设置是否可通过触碰周边区域取消dialog](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E8%AE%BE%E7%BD%AE%E6%98%AF%E5%90%A6%E5%8F%AF%E9%80%9A%E8%BF%87%E8%A7%A6%E7%A2%B0%E5%91%A8%E8%BE%B9%E5%8C%BA%E5%9F%9F%E5%8F%96%E6%B6%88dialog)
  * [dialog显示监听器](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#dialog%E6%98%BE%E7%A4%BA%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog隐藏监听器](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#dialog%E9%9A%90%E8%97%8F%E7%9B%91%E5%90%AC%E5%99%A8)
  * [dialog取消监听器](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#dialog%E5%8F%96%E6%B6%88%E7%9B%91%E5%90%AC%E5%99%A8)
## 快速上手
### 创建并显示dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
        .items(Arrays.asList("回复", "转发", "私信回复", "复制", "举报"))
        .itemClickedListener(new ItemClickedListener() {
            @Override
            public void onItemClicked(DialogInterface dialog, ClickedItem clickedItem) {
                dialog.dismiss();
                SmartToast.classic().showInCenter(clickedItem.getValue());
            }
        })

        .build(activity)
        .show();
```
监听器可用lambda简写，
```java
SmartDialog.builderOfClickedList()
        .items(Arrays.asList("回复", "转发", "私信回复", "复制", "举报"))
        .itemClickedListener((ItemClickedListener) (dialog, clickedItem) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter(clickedItem.getValue());
        })

        .build(activity)
        .show();
```
### 复用dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
ClickedListDialogFacade.Handle handle = SmartDialog.builderOfClickedList()
        .items(Arrays.asList("回复", "转发", "私信回复", "复制", "举报"))
        .itemClickedListener((ItemClickedListener) (dialog, clickedItem) -> {
            dialog.dismiss();
            SmartToast.classic().showInCenter(clickedItem.getValue());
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
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
.title("title")
.build(activity)
.show();
```
或者，
```java
SmartDialog.builderOfClickedList()
.titleResource(R.string.clicked_list_title)
.build(activity)
.show();
```
### 设置title的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
    //颜色，大小（单位sp），是否加粗
    .titleStyle(Color.BLUE,18f,false)
    .build(activity)
    .show();
```
### 设置列表项
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
    .items(Arrays.asList("回复", "转发", "私信回复", "复制", "举报"))
    .build(activity)
    .show();
```
或者，
```java
SmartDialog.builderOfClickedList()
    .itemsResource(R.array.clicked_list_items)
    .build(activity)
    .show();
```
### 设置列表项的文本风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
    //颜色，大小（sp），是否加粗
    .itemStyle(Color.parseColor("#333333"), 14f, false)
    .build(activity)
    .show();
```
### 设置列表项点击监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
        .itemClickedListener(new ItemClickedListener() {
            @Override
            public void onItemClicked(DialogInterface dialog, ClickedItem clickedItem) {
                dialog.dismiss();
                //do something with clickedItem  
            }
        })
        .build(activity)
        .show();
```
或者简写为，
```java
SmartDialog.builderOfClickedList()
        .itemClickedListener((ItemClickedListener) (dialog, clickedItem) -> {
            dialog.dismiss();
            //do something with clickedItem
        })
        .build(activity)
        .show();
```
### 设置是否dim（显示时周围背景是否变暗）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
//默认为true，也就是常见的配置，dialog显示时，周围背景是灰色蒙层
.dimBehind(true)
.build(activity)
.show();
```
### 设置是否可通过BACK键取消
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
//默认为true
.cancelable(true)
.build(activity)
.show();
```
### 设置是否可通过触碰周边区域取消dialog
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
//默认false
.cancelOnTouchOutside(false)
.build(activity)
.show();
```
### dialog显示监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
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
SmartDialog.builderOfClickedList()
        .dialogShowListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```
### dialog隐藏监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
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
SmartDialog.builderOfClickedList()
        .dialogDismissListener(dialog -> {
            //do something   
        })
        .build(activity)
        .show();
```
### dialog取消监听器
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/clicked-list-dialog-API-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```java
SmartDialog.builderOfClickedList()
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
SmartDialog.builderOfClickedList()
        .dialogCancelListener(dialog -> {
            //do something
        })
        .build(activity)
        .show();
```