InputTextDialog继承了SimpleBranchDialog、TitleBranchDialog、NormalDialog，实现了文本输入对话框。
``` java
public class InputTextDialog extends SimpleBranchDialog<InputTextDialog>
```
查看父类方法：[SimpleBranchDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SimpleBranchDialog)，[TitleBranchDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/TitleBranchDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
### 方法列表
* [`public InputTextDialog hint(CharSequence hintMsg)`](#hint)
* [`public InputTextDialog inputAtMost(int num)`](#inputAtMost)
* [`public InputTextDialog inputCountMarkColor(@ColorInt int color)`](#inputCountMarkColor)
* [`public InputTextDialog textOfDefaultFill(CharSequence defaultText)`](#textOfDefaultFill)
* [`public InputTextDialog clearInputPerShow(boolean clear)`](#clearInputPerShow)

#### hint
``` java
    /**
     * 设置hint提示
     * 
     * @param hintMsg hint文本
     *                
     * @return 返回 this
     */
    public InputTextDialog hint(CharSequence hintMsg)
```
#### inputAtMost
``` java
/**
     * 输入文本长度限制
     * 
     * @param num 可输入的最大长度，InputTextDialog.INPUT_NO_LIMIT表示不限长度
     * 
     * @return 返回this
     */
    public InputTextDialog inputAtMost(int num)
```
#### inputCountMarkColor
``` java
/**
     * 标识输入长度的数字颜色
     * 
     * @param color 
     * 
     * @return 返回this
     */
    public InputTextDialog inputCountMarkColor(@ColorInt int color)
```
#### textOfDefaultFill
``` java 
    /**
     * 默认填充的文本
     * 
     * @param defaultText
     * 
     * @return 返回this
     */
    public InputTextDialog textOfDefaultFill(CharSequence defaultText)
```
#### clearInputPerShow
``` java
    /**
     * 再次显示时，是否清空输入
     * 
     * @param clear true 清空，若指定了默认文本，则用默认文本填充
     *
     *              false 不清空
     * @return 返回this
     */
    public InputTextDialog clearInputPerShow(boolean clear)
```