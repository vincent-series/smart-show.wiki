Classic Toast是经典风格的Toast。
### 底部显示
short toast
```java
SmartToast.classic().show("bottom msg");

//or

SmartToast.classic().show(R.string.bottom_msg);    
```
long toast
```java
SmartToast.classic().showLong("bottom msg"); 

//or 

SmartToast.classic().showLong(R.string.bottom_msg);
```
### 顶部显示
short toast
```java
SmartToast.classic().showAtTop("top msg"); 

//or

SmartToast.classic().showAtTop(R.string.top_msg);
```
long toast
```java
SmartToast.classic().showLongAtTop("top msg");

//or

SmartToast.classic().showLongAtTop(R.string.top_msg);
```
### 居中显示
short toast
```java
SmartToast.classic().showInCenter("center msg");

//or

SmartToast.classic().showInCenter(R.string.center_msg);
```
long toast
```java
SmartToast.classic().showLongInCenter("center msg");

//or

SmartToast.classic().showLongInCenter(R.string.center_msg);
```
### 任意位置显示
short toast, x,y偏移量的单位为dp
```java
SmartToast.classic().showAtLocation("certain msg",Gravity.LEFT | Gravity.TOP,10,10);

//or

SmartToast.classic().showAtLocation(R.string.certain_msg,Gravity.LEFT | Gravity.TOP,10,10);
```
long toast, x,y偏移量的单位为dp
```java
SmartToast.classic().showLongAtLocation("certain msg",Gravity.LEFT | Gravity.TOP,10,10);

//or

SmartToast.classic().showLongAtLocation(R.string.certain_msg,Gravity.LEFT | Gravity.TOP,10,10);
```