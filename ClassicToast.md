Classic Toast是经典风格的Toast。
### 默认位置显示
传递CharSequence对象
```java
SmartToast.show("默认位置");
      
SmartToast.showLong("默认位置");
```
传递字符串资源
```java
SmartToast.show(R.string.default_position);
      
SmartToast.showLong(R.string.default_position);
```
### 顶部显示
```java
//在屏幕顶部显示，水平居中，距离顶部距离与在默认位置显示时，距离底部的距离一致

SmartToast.showAtTop("顶部显示");
        
SmartToast.showLongAtTop("顶部显示");
```


### 中央显示
```java
SmartToast.showInCenter("居中显示");
        
SmartToast.showLongInCenter("居中显示");
```


### 任意位置显示
```java
//如，在左上角，x，y偏移量为10dp的位置显示

SmartToast.showAtLocation("我是朱志强",Gravity.LEFT | Gravity.TOP,10,10);
        
SmartToast.showLongAtLocation("我是朱志强",Gravity.LEFT | Gravity.TOP,10,10);
```