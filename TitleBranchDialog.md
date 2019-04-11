TitleBranchDialog简介继承了SmartDialog,实现了具有文本标题的Dialog。
``` java
public abstract class TitleBranchDialog<D extends SmartDialog> extends BranchDialog<D> 
```
查看父类方法：[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/TitleBranchDialog)
### 方法列表
* [`public D title(CharSequence title)`](#title)
* [`public D titleStyle(int color, float textSizeSp, boolean bold)`](#titleStyle)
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