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
                        //...
                        break;

                    case CUSTOM_TOAST_TWO:
                        //...
                        break;
                }
                return toast;
            }

            @Override
            public int[] toastTags() {
                return new int[]{
                        CUSTOM_TOAST_ONE, CUSTOM_TOAST_TWO
                };
            }
        });
```



