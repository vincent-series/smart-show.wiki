### 代码示例
``` java
    private EnsureDialog mEnsureDialog;

    private void onShowEnsureDialog() {

        if (mEnsureDialog == null) {

            mEnsureDialog = new EnsureDialog()

                    .title("提示")

                    .message("确定不再关注此人？")

                    .confirmBtn("确定", new DialogBtnClickListener() {

                        @Override
                        public void onBtnClick(SmartDialog dialog, int which, Object data) {

                            dialog.dismiss();

                            SmartToast.show("取消成功");

                        }

                    });

        }

        mEnsureDialog.showInActivity(this);

    }
```
EnsureDialog继承链：MessageDialog、NormalDialog、SmartDialog。代表消息提示Dialog，具有确认和取消按钮。
``` java
public class EnsureDialog extends MessageDialog<EnsureDialog>
```
查看父类方法：[MessageDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/MessageDialog)，[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
### 方法列表
* [`public EnsureDialog cancelBtn(CharSequence label)`](#cancelBtn-label)
* [`public EnsureDialog cancelBtn(CharSequence label, DialogBtnClickListener clickListener)`](#cancelBtn-label-clickListener)
* [`public EnsureDialog cancelBtn(CharSequence label, int color)`](#cancelBtn-label-color)
* [`public EnsureDialog cancelBtn(CharSequence label, int color, DialogBtnClickListener clickListener)`](#cancelBtn-label-color-clickListener)
* [`public EnsureDialog cancelBtnTextStyle(int color, float textSizeSp, boolean bold)`](#cancelBtnTextStyle)

#### cancelBtn-label
``` java
    /**
     * 设置取消按钮的label
     * 
     * @param label
     * 
     * @return this
     */
    public EnsureDialog cancelBtn(CharSequence label)
```
#### cancelBtn-label-clickListener
``` java
    /**
     * 设置取消按钮的label、点击事件
     * 
     * @param label
     * 
     * @param clickListener 监听器
     * 
     * @return this
     */
    public EnsureDialog cancelBtn(CharSequence label, DialogBtnClickListener listener)
```
#### cancelBtn-label-color
``` java
    /**
     * 设置取消按钮的label、字体颜色
     * 
     * @param label
     * 
     * @param color 字体颜色
     *              
     * @return this
     */
    public EnsureDialog cancelBtn(CharSequence label, int color)
```
#### cancelBtn-label-color-clickListener
``` java
    /**
     * 设置取消按钮的label、字体颜色、点击事件
     *
     * @param label
     *
     * @param color 字体颜色
     *
     * @param clickListener 监听器
     *
     * @return this
     */
    public EnsureDialog cancelBtn(CharSequence label, int color, DialogBtnClickListener clickListener) 
```
#### cancelBtnTextStyle
``` java
    /**
     * 设置取消按钮的文本风格
     * 
     * @param color 字体颜色
     *              
     * @param textSizeSp 字体大小
     *                   
     * @param bold 是否加粗
     *             
     * @return this
     */
    public EnsureDialog cancelBtnTextStyle(int color, float textSizeSp, boolean bold)
```