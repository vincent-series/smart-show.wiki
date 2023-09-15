[返回API首页]()
## 目录导航
* 快速上手
  * [底部展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E5%BA%95%E9%83%A8%E6%98%BE%E7%A4%BA)
  * [居中展示](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin#%E5%B1%85%E4%B8%AD%E5%B1%95%E7%A4%BA)
  * [顶部展示]()
* 配置风格
  * []
## 快速上手
### 底部展示
```kotlin
SmartToast.classic().show("show at bottom")
```
或者，
```kotlin
SmartToast.classic().show(R.string.bottom_toast_msg)
```
### 居中展示
```kotlin
SmartToast.classic().showInCenter("show in center")
```
或者，
```kotlin
SmartToast.classic().showInCenter(R.string.center_toast_msg)
```
### 顶部展示
```kotlin
SmartToast.classic().showAtTop("show at top")
```
或者，
```kotlin

```