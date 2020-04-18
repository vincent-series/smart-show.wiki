使用系统默认样式的Toast，SmartToast称之为OriginalToast。
### 默认位置显示
```java
SmartToast.show("我是朱志强");
      
SmartToast.showLong("我是朱志强");
```
### 顶部显示
```java
//在屏幕顶部显示，水平居中，距离顶部距离与在默认位置显示时，距离底部的距离一致

SmartToast.showAtTop("我是朱志强");
        
SmartToast.showLongAtTop("我是朱志强");
```


### 中央显示
```java
SmartToast.showInCenter("我是朱志强");
        
SmartToast.showLongInCenter("我是朱志强");
```


### 任意位置显示
```java
//如，在左上角，x，y偏移量为10dp的位置显示

SmartToast.showAtLocation("我是朱志强",Gravity.LEFT | Gravity.TOP,10,10);
        
SmartToast.showLongAtLocation("我是朱志强",Gravity.LEFT | Gravity.TOP,10,10);
```