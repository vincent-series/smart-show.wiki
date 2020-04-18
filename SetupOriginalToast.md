调用`SmartToast.original()`方法对系统默认Toast的样式进行更改，修改完毕调用apply提交更改。
### 设置背景颜色
```java
SmartToast.original()
        .backgroundColor(Color.BLUE)
        .apply()
        .show("设置背景颜色");

或

SmartToast.original()
        .backgroundColorRes(R.color.colorPrimary)
        .apply()
        .show("设置背景颜色");
```
### 设置icon及icon相对于文本的位置
```java
SmartToast.original()
        .icon(R.drawable.my_toast_icon)
         //icon默认位于文本左边
        .iconPosition(IOriginalToast.ICON_POSITION_RIGHT)
        .apply()
        .show("设置icon及icon位置");
```
### 设置文本颜色
```java
SmartToast.original()
        .textColor(Color.RED)
        .apply()
        .show("设置文本颜色");

或

SmartToast.original()
        .textColorRes(R.color.colorAccent)
        .apply()
        .show("设置文本颜色");
```
### 设置文本大小
```java
SmartToast.original()
        .textSizeSp(14)
        .apply()
        .show("设置文本大小");
```