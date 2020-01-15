SmartToast支持管理多种Toast，不同的Toast用tag标识。默认情况下，只有一种Toast，样式为系统设备自带的，tag为`ToastTags.TOAST_TAG_SRC`。
### 添加其他Toast
1. 定义若干tag，标识不同Toast，tag值>=0,负值为内部保留值。
``` java
public static final int CUSTOM_TOAST_ONE = 1;
public static final int CUSTOM_TOAST_TWO = 2;
```
2. 配置ToastProvider。
``` java
        SmartToast.setting()
                .toastProvide(new IToastProvider() {
                    @Override
                    public Toast createCustomToast(int toastTag, Context applicationContext) {
                        Toast toast = null;
                        switch (toastTag) {
                            case CUSTOM_TOAST_ONE:
                                //如果只是想在原生Toast基础上修改背景及文字大小的话，可借助SrcToastDecorator工具类
                                toast = SrcToastDecorator.create()
                                        .backgroundColorRes(R.color.colorPrimary)
                                        .textSizeSp(14)
                                        .apply();
                                break;

                            case CUSTOM_TOAST_TWO:
                                //设置自定义View
                                View toastView = LayoutInflater.from(applicationContext).inflate(R.layout.toast_layout,null);
                                toast.setView(toastView);
                                break;
                        }
                        }
                        return toast;
                    }
                });
```
3. 显示特定的Toast
```java
        SmartToast.get(CUSTOM_TOAST_ONE).show("自定义Toast");
```
### 修改默认的Toast
默认情况下，不指定tag时，取用ToastTags.TOAST_TAG_SRC。
```java
        SmartToast.show("toast");
```
等价于：
```java
        SmartToast.get(ToastTags.TOAST_TAG_SRC).show("toast");
```
若想改变默认的tag，可如下配置：
```java
        SmartToast.setting().defaultToastTag(CUSTOM_TOAST_ONE);
```
那么
```java
        SmartToast.show("custom toast one");
```
等价于：
```java
        SmartToast.get(CUSTOM_TOAST_ONE).show("custom toast one");
```

### 使用SrcToastDecorator工具类，修改原生Toast的背景及文本风格
SrcToastDecorator可在原生Toast的基础上进行改造。

1. 修改背景颜色
```java
        SrcToastDecorator.create()
                .backgroundColor(Color.BLUE);
        
        //or
        
        SrcToastDecorator.create()
                .backgroundColorRes(R.color.colorPrimary);
```
2. 设置背景图片
```java
        SrcToastDecorator.create()
                .backgroundColorRes(R.drawable.toast_bg);
```
3. 修改文本大小、颜色及加粗
```java
        SrcToastDecorator.create()
                .textSizeSp(14)
                .textBold(true)
                .textColor(Color.WHITE);
        
        //or

        SrcToastDecorator.create()
                .textSizeSp(14)
                .textBold(true)
                .textColorRes(R.color.white);
```
配置完毕，调用apply方法生成Toast
```java
        SrcToastDecorator.create()
                .backgroundColorRes(R.color.colorPrimary)
                .textSizeSp(14)
                .textBold(true)
                .textColor(Color.WHITE)
                .apply();
```