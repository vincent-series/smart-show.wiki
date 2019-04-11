MessageDialo间接继承了NormalDialog，SmartDialog，实现了具有标题和只有确定按钮的消息提示Dialog基类，并且支持确定按钮倒计时确认。
``` java
public abstract class MessageDialog<D extends SmartDialog> extends BranchDialog<D>
```
查看父类方法：[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
### 方法列表
* [`public D title(CharSequence title)`](#title)
* [`public D titleStyle(int color, float textSizeSp, boolean bold)`](#titleStyle)
* [`public D message(CharSequence msg)`](#message)
* [`public D messageStyle(int color, float textSizeSp, boolean bold)`](#messageStyle)
* [`public D confirmBtn(CharSequence label)`](#confirmBtn-label)
* [`public D confirmBtn(CharSequence label, DialogBtnClickListener clickListener)`](#confirmBtn-label-clickListener)
* [`public D confirmBtn(CharSequence label, int color)`](#confirmBtn-label-color)
* [`public D confirmBtn(CharSequence label, int color,DialogBtnClickListener clickListener)`](#confirmBtn-label-color-clickListener)
* [`public D confirmBtnTextStyle(int color, float textSizeSp, boolean bold)`](#confirmBtnTextStyle)
* [`public D secondsDelayConfirm(int seconds)`](#secondsDelayConfirm)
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
#### confirmBtn-label

``` java
    /**
     * 设置确认按钮的label
     * 
     * @param label
     * 
     * @return 返回this
     */
    public D confirmBtn(CharSequence label)
```
#### confirmBtn-label-clickListener
``` java
    /**
     * 设置确认按钮的label、点击事件
     * 
     * @param label
     * 
     * @param clickListener 监听器
     *                      
     * @return 返回this
     */
    public D confirmBtn(CharSequence label, DialogBtnClickListener clickListener)
```
#### confirmBtn-label-color
``` java
    /**
     * 设置确认按钮的label、字体颜色
     * 
     * @param label
     * 
     * @param color 字体颜色
     *              
     * @return 返回this
     */
    public D confirmBtn(CharSequence label, int color)
```
#### confirmBtn-label-color-clickListener
``` java
    /**
     * 设置确认按钮的label、字体颜色、监听器
     * 
     * @param label
     * 
     * @param color 字体颜色
     *              
     * @param clickListener 监听器
     *                      
     * @return
     */
    public D confirmBtn(CharSequence label, int color, DialogBtnClickListener listener)
```
#### confirmBtnTextStyle
``` java
    /**
     * 设置确认按钮的文本风格
     * 
     * @param color 字体颜色
     * 
     * @param textSizeSp 字体大小
     * 
     * @param bold 是否加粗
     * 
     * @return 返回this
     */
    public D confirmBtnTextStyle(int color, float textSizeSp, boolean bold)
```
#### secondsDelayConfirm
``` java
    /**
     * 确认按钮禁用，倒计时若干秒后启用
     * 
     * @param seconds 倒计时秒数
     *                
     * @return 返回this
     */
    public D secondsDelayConfirm(int seconds)
```