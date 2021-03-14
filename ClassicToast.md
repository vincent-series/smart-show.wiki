Classic Toast是经典风格的Toast。
### 底部显示
short toast
```java
SmartToast.show("bottom");

//or

SmartToast.show(R.string.bottom_msg);    
```
long toast
```java
SmartToast.showLong("bottom msg"); 

//or 

SmartToast.showLong(R.string.bottom_msg);
```
### 顶部显示
CharSequence对象作为参数
```java
SmartToast.showAtTop("顶部显示"); or SmartToast.showAtTop(R.string.top_msg);
        
SmartToast.showLongAtTop("顶部显示"); or SmartToast.showLongAtTop(R.string.top_msg);
```
### 居中显示
```java
SmartToast.showInCenter("居中显示"); or SmartToast.showInCenter(R.string.center_msg);
        
SmartToast.showLongInCenter("居中显示"); or SmartToast.showLongInCenter(R.string.center_msg);
```
### 任意位置显示
x,y偏移量的单位为dp
```java
SmartToast.showAtLocation("我是朱志强",Gravity.LEFT | Gravity.TOP,10,10); or SmartToast.showAtLocation(R.string.some_msg,Gravity.LEFT | Gravity.TOP,10,10);
        
SmartToast.showLongAtLocation("我是朱志强",Gravity.LEFT | Gravity.TOP,10,10);
```