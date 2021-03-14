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
short toast
```java
SmartToast.showAtTop("top msg"); 

//or

SmartToast.showAtTop(R.string.top_msg);
```
long toast
```java
SmartToast.showLongAtTop("top msg");

//or

SmartToast.showLongAtTop(R.string.top_msg);
```
### 居中显示
short toast
```java
SmartToast.showInCenter("top msg");

//or

SmartToast.showInCenter(R.string.center_msg);
```
long toast
```java
SmartToast.showLongInCenter("top msg");

//or

SmartToast.showLongInCenter(R.string.center_msg);
```
### 任意位置显示
short toast, x,y偏移量的单位为dp
```java
SmartToast.showAtLocation("certain msg",Gravity.LEFT | Gravity.TOP,10,10);

//or

SmartToast.showAtLocation(R.string.certain_msg,Gravity.LEFT | Gravity.TOP,10,10);
```
long toast, x,y偏移量的单位为dp
```java
SmartToast.showLongAtLocation("certain msg",Gravity.LEFT | Gravity.TOP,10,10);

//or

SmartToast.showLongAtLocation(R.string.certain_msg,Gravity.LEFT | Gravity.TOP,10,10);
```