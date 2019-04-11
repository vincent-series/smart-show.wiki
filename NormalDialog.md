NormalDialog继承SmartDialog，实现了所持Dialog对象的创建及基础功能的配置。内容布局留给子类实现。
``` java
public abstract class NormalDialog<D extends NormalDialog>

        extends SmartDialog<AppCompatDialog>
```
泛型参数D代表属性配置时，链式调用返回的类型，子类继承NormalDialog时，D值为子类本身。如：
``` java
public class ExampleDialog extends NormalDialog<ExampleDialog>
```
### 方法列表
* [`public D darkAroundWhenShow(boolean dim)`]
* [`public D windowBackground(@DrawableRes int bgRes)`]
* [`public D cancelable(boolean b)`]
* [`public D cancelableOnTouchOutside(boolean b)`]
* [`public D dialogShowListener(DialogInterface.OnShowListener showListener)`]
* [`public D dialogDismissListener(DialogInterface.OnDismissListener dismissListener)`]
* [`public D dialogCancelListener(DialogInterface.OnCancelListener cancelListener)`]
