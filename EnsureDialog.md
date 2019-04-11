EnsureDialog继承了MessageDialog、NormalDialog、SmartDialog。代表消息提示Dialog，具有确认和取消按钮。
``` java
public class EnsureDialog extends MessageDialog<EnsureDialog>
```
查看父类方法：[MessageDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/MessageDialog)，[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
### 方法列表
* [`public EnsureDialog cancelBtn(CharSequence label)`]
* [`public EnsureDialog cancelBtn(CharSequence label, DialogBtnClickListener clickListener)`]
* [`public EnsureDialog cancelBtn(CharSequence label, int color)`]
* [`public EnsureDialog cancelBtnTextStyle(int color, float textSizeSp, boolean bold)`]
