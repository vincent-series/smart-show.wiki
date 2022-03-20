## create snackbar
1. 创建一个显示在界面顶部的`snackbar`，传入`activity`参数。
```kotlin
SmartSnackBar.top(this)
```
2. 创建一个显示在界面底部的`snackbar`，传入`activity`参数。
```kotlin
SmartSnackBar.bottom(this)
```
3. 创建一个显示在界面底部的`snackbar`，传入`coordinator`参数。`snackbar`会表现出在`coordinator`中的独有特性，如弹出时，`FloatingActionButton`会升高，手滑会消失等，适用于根布局为`coordinator`的情形。
```kotlin
SmartSnackBar.bottom(coordinatorLayout)
```
## show message
```kotlin
//short
SmartSnackBar.bottom(this)
    .show("one message")

//long
SmartSnackBar.bottom(this)
    .showLong("one message")

//indefinite
SmartSnackBar.bottom(this)
    .showIndefinite("one message")
```
## show message with action
1. 只指定message和actionLabel，点击actionLabel后snackbar消失
```kotlin
//short
SmartSnackBar.bottom(this)
    .show("one message with action","confirm")

//long 
SmartSnackBar.bottom(this)
    .showLong("one message with action","confirm")

//indefinite
SmartSnackBar.bottom(this)
    .showIndefinite("one message with action","confirm")
```
2. 指定message、actionLabel、actionListener
```kotlin
//short
SmartSnackBar.bottom(this)
    .show("one message with action", "confirm") {
        //do something
    }

//long
SmartSnackBar.bottom(this)
    .showLong("one message with action", "confirm") {
        //do something
    }

//indefinite
SmartSnackBar.bottom(this)
    .showIndefinite("one message with action", "confirm") {
        //do something
    }
```
## dismiss snackbar
1. 隐藏当前显示的snackbar
```kotlin
SmartSnackBar.dismiss()
```
2. 只隐藏当前显示在顶部的snackbar
```kotlin
SmartSnackBar.dismissTop()
```
3. 只隐藏当前显示在底部的snackbar
```kotlin
SmartSnackBar.dismissBottom()
```