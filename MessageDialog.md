MessageDialo间接继承了NormalDialog，SmartDialog，实现了只有确定按钮的消息提示Dialog，并且支持确定按钮倒计时确认。
``` java
public abstract class MessageDialog<D extends SmartDialog> extends BranchDialog<D>
```
查看父类方法：[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
### 方法列表
* [`public D title(CharSequence title)`]
* [`public D titleStyle(int color, float textSizeSp, boolean bold)`]
* [`public D message(CharSequence msg)`]
* [`public D messageStyle(int color, float textSizeSp, boolean bold)`]
* [`public D confirmBtn(CharSequence label)`]
* [`public D confirmBtn(CharSequence label, DialogBtnClickListener clickListener)`]
* [`public D confirmBtn(CharSequence label, int color)`]
* [`public D confirmBtn(CharSequence label, int color,DialogBtnClickListener clickListener)`]
* [`public D confirmBtnTextStyle(int color, float textSizeSp, boolean bold)`]
* [`public D secondsDelayConfirm(int seconds)`]
#### title
``` java
    /**
     * 设置title
     * 
     * @param title
     * 
     * @return 返回this
     */
    public D title(CharSequence title)
```
#### titleStyle
``` java
    /**
     * 设置dialog title的风格
     * 
     * @param color 字体颜色
     * 
     * @param textSizeSp 字体大小
     *                   
     * @param bold 是否加粗
     *             
     * @return 返回this
     */
    public D titleStyle(int color, float textSizeSp, boolean bold)
```
#### message
``` java
    /**
     * 设置消息文本
     * 
     * @param msg
     * 
     * @return 返回this
     */
    public D message(CharSequence msg)
```
#### messageStyle
``` java
    /**
     * 设置消息文本风格
     *
     * @param color 字体颜色
     *
     * @param textSizeSp 字体大小
     *
     * @param bold 是否加粗
     *
     * @return 返回this
     */
    public D messageStyle(int color, float textSizeSp, boolean bold)
```