
继承SmartDialog，实现抽象方法createDialog(Activity activity)。适用于：
1. 完全控制所持Dialog的创建，如实现类等
2. 包装项目代码中已存在的各种自定义Dialog，处理生命周期问题
``` java
public class ExampleDialog extends SmartDialog<AlertDialog> {
    /**
     * 必须实现的方法，负责创建内部持有的Dialog。
     *
     * @param activity 创建Dialog所需的activity context
     *
     * @return 
     */
    @NonNull
    @Override
    protected AlertDialog createDialog(Activity activity) {
    
        //要使用该方法传入的activity创建Dialog

        //这里可以保证activity不为null且没有正在finish或已经销毁

        //直接新建Dialog对象，不要做缓存操作，缓存功能已内部处理

        return new AlertDialog.Builder(activity)

                .setMessage("为该库star一下好么")

                .setPositiveButton("好的", new DialogInterface.OnClickListener() {

                    @Override
                    public void onClick(DialogInterface dialog, int which) {

                        SmartToast.showInCenter("谢谢");

                    }

                })
                .create();
    }

    /**
     * 
     * 不是必须重写的方法，默认实现为空，
     * 
     * 该方法会在下一次显示Dialog前调用，进行重置操作，如清除输入框的内容
     * 
     * @param dialog 内部持有的Dialog
     */
    @Override
    protected void resetDialogWhenShowAgain(AlertDialog dialog) {
        super.resetDialogWhenShowAgain(dialog);
    }
}
```
