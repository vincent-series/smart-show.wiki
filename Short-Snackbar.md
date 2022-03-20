### 创建snackbar
1. 创建一个显示在界面顶部的snackbar，传入activity参数。
```kotlin
SmartSnackBar.top(this)
```
2. 创建一个显示在界面底部的snackbar，传入activity参数。
```kotlin
SmartSnackBar.bottom(this)
```
3. 创建一个显示在界面底部的snackbar，传入coordinator参数。snackbar会表现出在coordinator中的独有特性，如弹出时，FloatingActionButton会升高，手滑会消失等，适用于根布局为coordinator的情形。
```kotlin
SmartSnackBar.bottom(coordinatorLayout)
```