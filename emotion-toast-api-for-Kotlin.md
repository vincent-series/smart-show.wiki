[返回API首页](https://github.com/vincent-series/smart-show/wiki/smart-toast-API-for-Kotlin)
## 目录导航
* 快速上手
  * [普通](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E5%B1%85%E4%B8%AD%E5%B1%95%E7%A4%BA)
  * [警告](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%A1%B6%E9%83%A8%E5%B1%95%E7%A4%BA)
  * [](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E4%BB%BB%E6%84%8F%E4%BD%8D%E7%BD%AE%E5%B1%95%E7%A4%BA)
* 配置风格
* [配置背景](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AE%E8%83%8C%E6%99%AF)
* [配置背景颜色](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AE%E8%83%8C%E6%99%AF%E9%A2%9C%E8%89%B2)
* [配置消息文本风格](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AE%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E7%9A%84%E9%A3%8E%E6%A0%BC)
* [配置Icon](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon)
* [配置Icon大小](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon)
* [配置Icon位置（位于消息文本左侧还是右侧）](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon%E4%BD%8D%E7%BD%AE%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E5%B7%A6%E4%BE%A7%E8%BF%98%E6%98%AF%E5%8F%B3%E4%BE%A7)
* [配置Icon与消息文本的间距](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon%E4%B8%8E%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E7%9A%84%E9%97%B4%E8%B7%9D)
## 快速上手
### 普通消息
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().info("当前网络良好")
//long toast
SmartToast.emotion().infoLong("当前网络良好")
```
或者，
```kotlin
//short toast
SmartToast.emotion().info(R.string.net_fine)
//long toast
SmartToast.emotion().infoLong(R.string.net_fine)
```
### 警告消息
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().warning("电量过低，请尽快充电")
//long toast
SmartToast.emotion().warningLong("电量过低，请尽快充电")
```
或者，
```kotlin
//short toast
SmartToast.emotion().warning(R.string.power_low)
//long toast
SmartToast.emotion().warningLong(R.string.power_low)
```
### 成功消息
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().success("删除成功")
//long toast
SmartToast.emotion().successLong("删除成功")
```
或者，
```kotlin
//short toast
SmartToast.emotion().success(R.string.delete_succ)
//long toast
SmartToast.emotion().successLong(R.string.delete_succ)
```
### 错误消息
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().error("数据解析出错")
//long toast
SmartToast.emotion().errorLong("数据解析出错")
```
或者，
```kotlin
//short toast
SmartToast.emotion().error(R.string.data_parse_error)
//long toast
SmartToast.emotion().errorLong(R.string.data_parse_error)
```
### 失败消息
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().fail("保存失败")
//long toast
SmartToast.emotion().failLong("保存失败")
```
或者，
```kotlin
//short toast
SmartToast.emotion().fail(R.string.save_fail)
//long toast
SmartToast.emotion().failLong(R.string.save_fail)
```
### 完成消息
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().complete("下载完成")
//long toast
SmartToast.emotion().completeLong("下载完成")
```
或者，
```kotlin
//short toast
SmartToast.emotion().complete(R.string.download_complete)
//long toast
SmartToast.emotion().completeLong(R.string.download_complete)
```
### 禁止
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().forbid("当前账户不允许汇款操作")
//long toast
SmartToast.emotion().forbidLong("当前账户不允许汇款操作")
```
或者，
```kotlin
//short toast
SmartToast.emotion().forbid(R.string.forbid_op)
//long toast
SmartToast.emotion().forbidLong(R.string.forbid_op)
```
### 等待
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().waiting("已在后台下载，请耐心等待")
//long toast
SmartToast.emotion().waitingLong("已在后台下载，请耐心等待")
```
或者，
```kotlin
//short toast
SmartToast.emotion().waiting(R.string.wait_to_download)
//long toast
SmartToast.emotion().waitingLong(R.string.wait_to_download)
```
## 配置风格
需要配置风格时，调用`config()`方法，配置结束后，调用`commit`方法生效
### 配置背景
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
.config()
.backgroundDrawable(drawable)
.commit()
.show("I'm a toast")
```
或者，
```kotlin
SmartToast.emotion()
.config()
.backgroundResource(R.drawable.toast_bg)
.commit()
.show("I'm a toast")
```
### 配置背景颜色
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
配置颜色，并不会替换默认的背景drawable，只会替换其填充色
```kotlin
SmartToast.emotion()
.config()
.backgroundColor(Color.BLUE)
.commit()
.show("I'm a toast")
```
或者，
```kotlin
SmartToast.emotion()
.config()
.backgroundColorResource(R.color.colorPrimary)
.commit()
.show("I'm a toast")
```
### 配置消息文本的风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
.config()
//颜色，大小，是否加粗
.messageStyle(Color.WHITE, 14f, false)
.commit()
.show("I'm a toast")
```
### 配置Icon
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
.config()
.iconDrawable(drawable)
.commit()
.show("I'm a toast")
```
或者，
```kotlin
SmartToast.emotion()
.config()
.iconResource(R.drawable.ic_toast_success)
.commit()
.show("I'm a toast")
```
### 配置icon大小
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
.config()
//单位dp
.iconSize(14f)
.commit()
.show("I'm a toast")
```
### 配置Icon位置（消息文本左侧还是右侧）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
.config()
//IconPosition.LEFT,IconPosition.RIGHT
.iconPosition(IconPosition.LEFT)
.commit()
.show("I'm a toast")
```
### 配置Icon与消息文本的间距
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
.config()
.marginBetweenIconAndMsg(10f)
.commit()
.show("I'm a toast")
```