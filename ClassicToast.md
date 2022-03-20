Classic Toast是经典风格的Toast。
### 底部显示
short toast
```kotlin
SmartToast.classic().show("bottom msg")

//or

SmartToast.classic().show(R.string.bottom_msg)   
```
long toast
```kotlin
SmartToast.classic().showLong("bottom msg")

//or 

SmartToast.classic().showLong(R.string.bottom_msg)
```
### 顶部显示
short toast
```kotlin
SmartToast.classic().showAtTop("top msg")

//or

SmartToast.classic().showAtTop(R.string.top_msg)
```
long toast
```kotlin
SmartToast.classic().showLongAtTop("top msg")

//or

SmartToast.classic().showLongAtTop(R.string.top_msg)
```
### 居中显示
short toast
```kotlin
SmartToast.classic().showInCenter("center msg")

//or

SmartToast.classic().showInCenter(R.string.center_msg)
```
long toast
```kotlin
SmartToast.classic().showLongInCenter("center msg")

//or

SmartToast.classic().showLongInCenter(R.string.center_msg)
```
### 任意位置显示
short toast, x,y偏移量的单位为dp
```kotlin
SmartToast.classic().showAtLocation("certain msg",Gravity.LEFT | Gravity.TOP,10f,10f)

//or

SmartToast.classic().showAtLocation(R.string.certain_msg,Gravity.LEFT | Gravity.TOP,10f,10f)
```
long toast, x,y偏移量的单位为dp
```kotlin
SmartToast.classic().showLongAtLocation("certain msg",Gravity.LEFT | Gravity.TOP,10f,10f)

//or

SmartToast.classic().showLongAtLocation(R.string.certain_msg,Gravity.LEFT | Gravity.TOP,10f,10f);
```
### 当前是否有Toast在显示
```kotlin
SmartToast.isShowing()
```
### 隐藏当前显示的Toast
```kotlin
SmartToast.dismiss()