ChooseListDialog继承链：SimpleBranchDialog、NormalDialog、SmartDialog。实现了一个可单选、多选的列表dialog。
``` java
public class ChooseListDialog extends SimpleBranchDialog<ChooseListDialog>
```
查看父类方法：[SimpleBranchDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SimpleBranchDialog)，[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)。
### 方法列表
* [`public ChooseListDialog items(List items)`]
* [`public ChooseListDialog items(Object[] items)`]
* [`public ChooseListDialog choiceMode(int choiceMode)`]
* [`public ChooseListDialog checkMarkPos(int pos)`]
* [`public ChooseListDialog checkMarkColor(int color)`]
* [`public ChooseListDialog checkMarkColorRes(int colorRes)`]
* [`public ChooseListDialog defaultChoosePos(int... choosePos)`]
* [`public ChooseListDialog keepChosenPosByLast(boolean keep)`]
* [`public ChooseListDialog useCubeMarkWhenMultipleChoice(boolean useCube)`]






