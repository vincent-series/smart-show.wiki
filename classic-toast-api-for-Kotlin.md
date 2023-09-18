[返回API首页]()
## 目录导航
* 快速上手
  * [底部展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E5%BA%95%E9%83%A8%E5%B1%95%E7%A4%BA)
  * [居中展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E5%B1%85%E4%B8%AD%E5%B1%95%E7%A4%BA)
  * [顶部展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E9%A1%B6%E9%83%A8%E5%B1%95%E7%A4%BA)
  * [任意位置展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E4%BB%BB%E6%84%8F%E4%BD%8D%E7%BD%AE%E5%B1%95%E7%A4%BA)
* 配置风格
  * []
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