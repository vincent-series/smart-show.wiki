[返回API首页](https://github.com/vincent-series/smart-show/wiki/smart-toast-API-for-Java)
## 目录导航
* 快速上手
  * [普通](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E6%99%AE%E9%80%9A)
  * [警告](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E8%AD%A6%E5%91%8A)
  * [成功](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E6%88%90%E5%8A%9F)
  * [错误](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E9%94%99%E8%AF%AF)
  * [失败](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E5%A4%B1%E8%B4%A5)
  * [完成](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E5%AE%8C%E6%88%90)
  * [禁止](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%A6%81%E6%AD%A2)
  * [等待](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%AD%89%E5%BE%85)
* 配置风格
  * [配置背景](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E9%85%8D%E7%BD%AE%E8%83%8C%E6%99%AF)
  * [配置背景颜色](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E9%85%8D%E7%BD%AE%E8%83%8C%E6%99%AF%E9%A2%9C%E8%89%B2)
  * [配置消息文本风格](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E9%85%8D%E7%BD%AE%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E7%9A%84%E9%A3%8E%E6%A0%BC)
  * [配置Icon](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E9%85%8D%E7%BD%AEicon)
  * [配置Icon大小](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E9%85%8D%E7%BD%AEicon%E5%A4%A7%E5%B0%8F)
  * [配置Icon与消息文本的间距](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E9%85%8D%E7%BD%AEicon%E4%B8%8E%E6%B6%88%E6%81%AF%E6%96%87%E6%9C%AC%E7%9A%84%E9%97%B4%E8%B7%9D)
  * [自定义时长](#自定义时长)
## 快速上手
### 普通
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().info("当前网络良好");
//long toast
SmartToast.emotion().infoLong("当前网络良好");
```
或者，
```kotlin
//short toast
SmartToast.emotion().info(R.string.net_fine);
//long toast
SmartToast.emotion().infoLong(R.string.net_fine);
```
### 警告
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().warning("电量过低，请尽快充电");
//long toast
SmartToast.emotion().warningLong("电量过低，请尽快充电");
```
或者，
```kotlin
//short toast
SmartToast.emotion().warning(R.string.power_low);
//long toast
SmartToast.emotion().warningLong(R.string.power_low);
```
### 成功
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().success("删除成功");
//long toast
SmartToast.emotion().successLong("删除成功");
```
或者，
```kotlin
//short toast
SmartToast.emotion().success(R.string.delete_succ);
//long toast
SmartToast.emotion().successLong(R.string.delete_succ);
```
### 错误
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().error("数据解析出错");
//long toast
SmartToast.emotion().errorLong("数据解析出错");
```
或者，
```kotlin
//short toast
SmartToast.emotion().error(R.string.data_parse_error);
//long toast
SmartToast.emotion().errorLong(R.string.data_parse_error);
```
### 失败
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().fail("保存失败");
//long toast
SmartToast.emotion().failLong("保存失败");
```
或者，
```kotlin
//short toast
SmartToast.emotion().fail(R.string.save_fail);
//long toast
SmartToast.emotion().failLong(R.string.save_fail);
```
### 完成
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().complete("下载完成");
//long toast
SmartToast.emotion().completeLong("下载完成");
```
或者，
```kotlin
//short toast
SmartToast.emotion().complete(R.string.download_complete);
//long toast
SmartToast.emotion().completeLong(R.string.download_complete);
```
### 禁止
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().forbid("当前账户不允许汇款操作");
//long toast
SmartToast.emotion().forbidLong("当前账户不允许汇款操作");
```
或者，
```kotlin
//short toast
SmartToast.emotion().forbid(R.string.forbid_op);
//long toast
SmartToast.emotion().forbidLong(R.string.forbid_op);
```
### 等待
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)
```kotlin
//short toast
SmartToast.emotion().waiting("已在后台下载，请耐心等待");
//long toast
SmartToast.emotion().waitingLong("已在后台下载，请耐心等待");
```
或者，
```kotlin
//short toast
SmartToast.emotion().waiting(R.string.wait_to_download);
//long toast
SmartToast.emotion().waitingLong(R.string.wait_to_download);
```
## 配置风格
需要配置风格时，调用`config()`方法，配置结束后，调用`commit`方法生效
### 配置背景
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
    .config()
    .backgroundDrawable(drawable)
    .commit()
    .info("I'm a toast");
```
或者，
```kotlin
SmartToast.emotion()
    .config()
    .backgroundResource(R.drawable.toast_bg)
    .commit()
    .info("I'm a toast");
```
### 配置背景颜色
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
配置颜色，并不会替换默认的背景drawable，只会替换其填充色
```kotlin
SmartToast.emotion()
    .config()
    .backgroundColor(Color.BLUE)
    .commit()
    .info("I'm a toast");
```
或者，
```kotlin
SmartToast.emotion()
    .config()
    .backgroundColorResource(R.color.colorPrimary)
    .commit()
    .info("I'm a toast");
```
### 配置消息文本的风格
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
    .config()
    //颜色，大小，是否加粗
    .messageStyle(Color.WHITE, 14f, false)
    .commit()
    .info("I'm a toast");
```
### 配置Icon
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
不设置Icon则为默认的Icon
```kotlin
SmartToast.emotion()
    .config()
    .iconDrawable(drawable)
    .commit()
    .info("I'm a toast");
```
或者，
```kotlin
SmartToast.emotion()
    .config()
    .iconResource(R.drawable.ic_custom_icon)
    .commit()
    .info("I'm a toast");
```
### 配置icon大小
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
    .config()
    .iconSize(30f)
    .commit()
    .info("I'm a toast");
```
### 配置Icon与消息文本的间距
[回到目录导航](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Java#%E7%9B%AE%E5%BD%95%E5%AF%BC%E8%88%AA)<br/>
```kotlin
SmartToast.emotion()
    .config()
    .marginBetweenIconAndMsg(10f)
    .commit()
    .info("I'm a toast");
```
### 自定义时长
[回到目录导航](#目录导航)<br/>
```java
SmartToast.emotion()
        .config()
        //short toast，也是默认的配置
        .duration(Duration.SHORT)
        .commit()
        .info("custom duration");
```
duration方法的参数必须是Duration对象，有三个内置值：
* `Duration.SHORT`
   2s的toast，也是不配置duration时的默认值
* `Duration.LONG`，3.5s的toast
* `Duration.INDEFINITE` 一直展示，直到被下一个toast覆盖，或主动调用SmartToast.dismiss()方法关闭


此外，可通过`Duration.of`方法，获取任意时长的Duration，单位为毫秒
```java
Duration.of(5000);
```