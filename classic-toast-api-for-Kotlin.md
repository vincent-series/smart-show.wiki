[返回API首页](https://github.com/vincent-series/smart-show/wiki/smart-toast-API-for-Kotlin)
## 目录导航
* 快速上手
  * [底部展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E5%BA%95%E9%83%A8%E5%B1%95%E7%A4%BA)
  * [居中展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E5%B1%85%E4%B8%AD%E5%B1%95%E7%A4%BA)
  * [顶部展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%A1%B6%E9%83%A8%E5%B1%95%E7%A4%BA)
  * [任意位置展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E4%BB%BB%E6%84%8F%E4%BD%8D%E7%BD%AE%E5%B1%95%E7%A4%BA)
* 配置风格
  * [配置背景](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AE%E8%83%8C%E6%99%AF)
  * [配置背景颜色](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AE%E8%83%8C%E6%99%AF%E9%A2%9C%E8%89%B2)
  * [配置消息文本风格](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AE%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E7%9A%84%E9%A3%8E%E6%A0%BC)
  * [配置Icon](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon)
  * [配置Icon大小](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon)
  * [配置Icon位置（位于消息文本左侧还是右侧）](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon%E4%BD%8D%E7%BD%AE%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E5%B7%A6%E4%BE%A7%E8%BF%98%E6%98%AF%E5%8F%B3%E4%BE%A7)
  * [配置Icon与消息文本的间距](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%85%8D%E7%BD%AEicon%E4%B8%8E%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E7%9A%84%E9%97%B4%E8%B7%9D)
  * [自定义时长](#自定义时长)
## 快速上手
### 底部展示
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.classic().show("I'm a short bottom toast")
//long toast
SmartToast.classic().showLong("I'm a long bottom toast")
```
或者，
```kotlin
//short toast
SmartToast.classic().show(R.string.toast_msg)
//long toast
SmartToast.classic().showLong(R.string.toast_msg)
```
### 居中展示
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.classic().showInCenter("I'm a short central toast")
//long toast
SmartToast.classic().showLongInCenter("I'm a long central toast")
```
或者，
```kotlin
SmartToast.classic().showInCenter(R.string.toast_msg)
SmartToast.classic().showLongInCenter(R.string.toast_msg)
```
### 顶部展示
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
SmartToast.classic().showAtTop("I'm a short top toast")
SmartToast.classic().showLongAtTop("I'm a long top toast")
```
或者，
```kotlin
SmartToast.classic().showAtTop(R.string.toast_msg)
SmartToast.classic().showLongAtTop(R.string.toast_msg)
```
### 任意位置展示
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.classic().showAtLocation("I'm a short toast",gravity, xOffsetDp, yOffsetDp)
//long toast
SmartToast.classic().showLongAtLocation("I'm a long toast",gravity, xOffsetDp, yOffsetDp)
```
或者，
```kotlin
//short toast
SmartToast.classic().showAtLocation(R.string.toast_msg,gravity, xOffsetDp, yOffsetDp)
//long toast
SmartToast.classic().showLongAtLocation(R.string.toast_msg,gravity, xOffsetDp, yOffsetDp)
```
## 配置风格
需要配置风格时，调用`config()`方法，配置结束后，调用`commit`方法生效
### 配置背景
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.classic()
    .config()
    .backgroundDrawable(drawable)
    .commit()
    .show("I'm a toast")
```
或者，
```kotlin
SmartToast.classic()
    .config()
    .backgroundResource(R.drawable.toast_bg)
    .commit()
    .show("I'm a toast")
```
### 配置背景颜色
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
配置颜色，并不会替换默认的背景drawable，只会替换其填充色
```kotlin
SmartToast.classic()
    .config()
    .backgroundColor(Color.BLUE)
    .commit()
    .show("I'm a toast")
```
或者，
```kotlin
SmartToast.classic()
    .config()
    .backgroundColorResource(R.color.colorPrimary)
    .commit()
    .show("I'm a toast")
```
### 配置消息文本的风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.classic()
    .config()
    //颜色，大小，是否加粗
    .messageStyle(Color.WHITE, 14f, false)
    .commit()
    .show("I'm a toast")
```
### 配置Icon
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.classic()
    .config()
    .iconDrawable(drawable)
    .commit()
    .show("I'm a toast")
```
或者，
```kotlin
SmartToast.classic()
    .config()
    .iconResource(R.drawable.ic_toast_success)
    .commit()
    .show("I'm a toast")
```
### 配置icon大小
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.classic()
    .config()
    //单位dp
    .iconSize(14f)
    .commit()
    .show("I'm a toast")
```
### 配置Icon位置（消息文本左侧还是右侧）
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.classic()
    .config()
    //IconPosition.LEFT,IconPosition.RIGHT
    .iconPosition(IconPosition.LEFT)
    .commit()
    .show("I'm a toast")
```
### 配置Icon与消息文本的间距
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.classic()
    .config()
    .marginBetweenIconAndMsg(10f)
    .commit()
    .show("I'm a toast")
```
### 自定义时长
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.classic()
    .config()
    //short toast，也是默认的配置
    .duration(Duration.SHORT)
    .commit()
    .show("custom duration")
```
duration方法的参数必须是Duration对象，有三个内置值：
* `Duration.SHORT`
   2s的toast，也是不配置duration时的默认值
* `Duration.LONG`，3.5s的toast
* `Duration.INDEFINITE` 一直展示，直到被下一个toast覆盖，或主动调用SmartToast.dismiss()方法关闭


此外，可通过`Duration.of`方法，获取任意时长的Duration，单位为毫秒
```kotlin
Duration.of(5000)
```