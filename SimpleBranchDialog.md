SimpleBranchDialog继承了TitleBranchDialog、SmartDialog，实现了确定和取消按钮基类。
``` java
public abstract class SimpleBranchDialog<D extends SmartDialog> extends TitleBranchDialog<D>
```
查看父类方法：[TitleBranchDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/TitleBranchDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)。
### 方法列表
* [`public D confirmBtn(CharSequence label)`](#confirmBtn-label)
* [`public D confirmBtn(CharSequence label, DialogBtnClickListener clickListener)`](#confirmBtn-label-clickListener)
* [`public D confirmBtn(CharSequence label, int color)`](#confirmBtn-label-color)
* [`public D confirmBtn(CharSequence label, int color,DialogBtnClickListener clickListener)`](#confirmBtn-label-color-clickListener)
* [`public D confirmBtnTextStyle(int color, float textSizeSp, boolean bold)`](#confirmBtnTextStyle)
* [`public D cancelBtn(CharSequence label)`](#cancelBtn-label)
* [`public D cancelBtn(CharSequence label, DialogBtnClickListener clickListener)`](#cancelBtn-label-clickListener)
* [`public D cancelBtn(CharSequence label, int color)`](#cancelBtn-label-color)
* [`public D cancelBtn(CharSequence label, int color, DialogBtnClickListener clickListener)`](#cancelBtn-label-color-clickListener)
* [`public D cancelBtnTextStyle(int color, float textSizeSp, boolean bold)`](#cancelBtnTextStyle)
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
#### cancelBtn-label
``` java
    /**
     * 设置取消按钮的label
     * 
     * @param label
     * 
     * @return 返回this
     */
    public D cancelBtn(CharSequence label)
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
     * @return 返回this
     */
    public D cancelBtn(CharSequence label, DialogBtnClickListener listener)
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
     * @return 返回this
     */
    public D cancelBtn(CharSequence label, int color)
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
     * @return 返回this
     */
    public D cancelBtn(CharSequence label, int color, DialogBtnClickListener clickListener) 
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
     * @return 返回this
     */
    public D cancelBtnTextStyle(int color, float textSizeSp, boolean bold)
```