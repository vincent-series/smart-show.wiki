### 设置背景颜色
``` java
SmartSnackbar.setting()
        .backgroundColor(Color.BLUE);

//or

SmartSnackbar.setting()
        .backgroundColorRes(R.color.colorPrimary);
```
### 设置消息文本颜色及大小
``` java
SmartSnackbar.setting()
        .msgTextColor(Color.WHITE)
        .msgTextSizeSp(14);

//or

SmartSnackbar.setting()
        .msgTextColorRes(R.color.white)
        .msgTextSizeSp(14);
```
## 设置动作文本颜色及大小
``` java
SmartSnackbar.setting()
        .actionColor(Color.RED)
        .actionSizeSp(14);

//or

SmartSnackbar.setting()
        .actionColorRes(R.color.colorAccent)
        .actionSizeSp(14);
```
### 进一步处理UI
``` java
//对布局进一步处理，callback中会传入布局的根View和显示消息文本的TextView以及动作文本的Button，
                 
//callback中的处理和以上配置方法的处理有冲突时，将覆盖掉以上的配置

SmartSnackbar.setting()
        .processView(new IProcessBarCallback() {
            @Override
            public void processBarView(ViewGroup layout, TextView msgView, Button actionView) {
                 //process code
            }
        });
```
### 设置离开当前activity时，是否立即隐藏正在显示的Topbar，默认false
``` java
//例如,在Activity A上显示了一个Indefinite snackbar，启动Activity B，然后按返回键回到A，原先的snackbar依然存在，设置为true后，在进入B之前就会消失

SmartSnackbar.setting()
        .dismissOnLeave(true);
```