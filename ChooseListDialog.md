### 代码示例
``` java
    private ChooseListDialog mSingleChooseListDialog;

    private void onShowSingleChooseDialog() {
        if (mSingleChooseListDialog == null) {
            mSingleChooseListDialog = new ChooseListDialog()
                    .title("请选择语言")
                    .defaultChoosePos(0)
                    .checkMarkPos(Gravity.LEFT)
                    .checkMarkColorRes(R.color.colorPrimaryDark)
                    .useCubeMarkWhenMultipleChoice(true)
                    .choiceMode(ChooseListDialog.CHOICE_MODE_SINGLE)
                    .keepChosenPosByLast(true)
                    .items(new String[]{
                            "Java",
                            "Kotlin",
                            "C",
                            "C++",
                            "C#",
                            "Html"
                    })
                    .confirmBtn("确定", new DialogBtnClickListener() {
                        @Override
                        public void onBtnClick(SmartDialog dialog, int which, Object data) {
                            dialog.dismiss();
                            ChooseResult chooseResult = (ChooseResult) data;
                            String showMsg = "pos:" + Arrays.toString(chooseResult.getChoosePositions())
                                    + "\n\n"
                                    + "items:" + Arrays.toString(chooseResult.getChooseItems());
                            SmartToast.show(showMsg);
                        }
                    });
        }
        mSingleChooseListDialog.showInActivity(this);
    }
```
ChooseListDialog继承链：SimpleBranchDialog、NormalDialog、SmartDialog。实现了一个可单选、多选的列表dialog。
``` java
public class ChooseListDialog extends SimpleBranchDialog<ChooseListDialog>
```
查看父类方法：[SimpleBranchDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SimpleBranchDialog)，[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)。
### 方法列表
* [`public ChooseListDialog items(List items)`](#items-list)
* [`public ChooseListDialog items(Object[] items)`](#items-array)
* [`public ChooseListDialog choiceMode(int choiceMode)`](#choiceMode)
* [`public ChooseListDialog checkMarkPos(int pos)`](#checkMarkPos)
* [`public ChooseListDialog checkMarkColor(int color)`](#checkMarkColor)
* [`public ChooseListDialog checkMarkColorRes(int colorRes)`](#checkMarkColorRes)
* [`public ChooseListDialog defaultChoosePos(int... choosePos)`](#defaultChoosePos)
* [`public ChooseListDialog keepChosenPosByLast(boolean keep)`](#keepChosenPosByLast)
* [`public ChooseListDialog useCubeMarkWhenMultipleChoice(boolean useCube)`](#useCubeMarkWhenMultipleChoice)

#### items-list
``` java
    /**
     * 设置列表条目
     * 
     * @param items List集合，集合元素可以是Charsequence、String
     *              
     *              或实现了StringItem接口的任意对象
     * 
     * @return this
     */
    public ChooseListDialog items(List items) 
```
##### StringItem接口
``` java
public interface StringItem {
    /**
     * 返回列表显示时，该条目应展示的字符串
     * 
     * @return 
     */
    String getString();
}
```
#### items-array
``` java
    /**
     * 设置列表条目
     * 
     * @param items 数组，元素可以是CharSequence、String
     *              
     *              或实现了StringItem接口的任意对象
     * @return this
     */
    public ChooseListDialog items(Object[] items) 
```
#### choiceMode 
``` java
    /**
     * 设置选中模式
     * 
     * @param choiceMode ChooseListDialog.CHOICE_MODE_SINGLE 单选
     *
     *                   ChooseListDialog.CHOICE_MODE_MULTIPLE 多选
     * 
     * @return this
     */
    public ChooseListDialog choiceMode(int choiceMode)
```
#### checkMarkPos
``` java
    /**
     * 选中标记的位置，默认居左
     *
     * @param pos Gravity.LEFT 居左
     *
     *            Gravity.RIGHT 居右
     *
     * @return this
     */
    public ChooseListDialog checkMarkPos(int pos)
```
#### checkMarkColor
``` java
    /**
     * 选中标记的主题色，默认colorPrimary
     * 
     * @param color 主题色 colorInt
     * 
     * @return this
     */
    public ChooseListDialog checkMarkColor(int color)
```
#### checkMarkColorRes
``` java
    /**
     * 设置选中标记的主题色，默认colorPrimary
     * 
     * @param colorRes 主题色 colorRes
     *                 
     * @return this
     */
    public ChooseListDialog checkMarkColorRes(int colorRes)
```
#### defaultChoosePos
``` java
    /**
     * 默认选中项
     *
     * @param choosePos 可变参数，可以为0到多个int值，逗号隔开；
     *
     *                  也可以是int数组
     *
     * @return this
     */
    public ChooseListDialog defaultChoosePos(int... choosePos)
```
#### keepChosenPosByLast
``` java
    /**
     * 再次显示时，是否保留上次的选中结果
     * 
     * @param keep true 保留
     *             
     *             false 不保留，如果设置了默认选中项，则恢复为默认选中
     * 
     * @return this
     */
    public ChooseListDialog keepChosenPosByLast(boolean keep)
```
#### useCubeMarkWhenMultipleChoice
``` java
    /**
     * 多选模式时，选中标记是否使用方形标记，模式为圆形标记
     * 
     * @param useCube true 使用方形标记
     *
     *                false 同单选一致，使用圆形标记
     * 
     * @return
     */
    public ChooseListDialog useCubeMarkWhenMultipleChoice(boolean useCube)
```