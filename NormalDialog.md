NormalDialog继承SmartDialog，实现了所持Dialog对象的创建及基础功能的配置。<br/>
内容布局留给子类实现。
``` java
public abstract class NormalDialog<D extends NormalDialog> extends SmartDialog<AppCompatDialog>
```
泛型参数D代表属性配置时，链式调用返回的类型，子类继承NormalDialog时，D值为子类本身。
``` java
public class ExampleDialog extends NormalDialog<ExampleDialog>
```
查看父类方法：[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
### 方法列表

* [`public D darkAroundWhenShow(boolean dim)`](#darkAroundWhenShow)
* [`public D windowBackground(@DrawableRes int bgRes)`](#windowBackground)
* [`public D cancelable(boolean b)`](#cancelable)
* [`public D cancelableOnTouchOutside(boolean b)`](#cancelableOnTouchOutside)
* [`public D dialogShowListener(DialogInterface.OnShowListener showListener)`](#dialogShowListener)
* [`public D dialogDismissListener(DialogInterface.OnDismissListener dismissListener)`](#dialogDismissListener)
* [`public D dialogCancelListener(DialogInterface.OnCancelListener cancelListener)`](#dialogCancelListener)

#### darkAroundWhenShow
``` java
    /**
     * dialog显示时背后环境是否变暗
     *
     * @param dim
     * @return this
     */
    public D darkAroundWhenShow(boolean dim)
```
#### windowBackground
``` java
    /**
     * 设置dialog窗口的背景
     *
     * @param bgRes drwable资源id
     * @return this
     */
    public D windowBackground(@DrawableRes int bgRes)
```
#### cancelable
``` java
    /**
     * 按下back键及触碰dialog以外区域，可否隐藏dialog,若为false，
     *
     * 则同时将cancelableOnTouchOutside置为false
     *
     * @param b
     * @return this
     */
    public D cancelable(boolean b)
```
#### cancelableOnTouchOutside
``` java
    /**
     * 在cancelable为true的情况下，触碰dialog以外区域是否可以隐藏dialog
     *
     * @param b
     * @return this
     */
    public D cancelableOnTouchOutside(boolean b)
```
#### dialogShowListener
``` java
    /**
     * 配置dialog 显示时的监听器
     *
     * @param showListener
     * @return this
     */
    public D dialogShowListener(DialogInterface.OnShowListener showListener)
```
#### dialogDismissListener
``` java
    /**
     * 配置dialog隐藏时的监听器
     *
     * @param dismissListener
     * @return this
     */
    public D dialogDismissListener(DialogInterface.OnDismissListener dismissListener)
```
#### dialogCancelListener
``` java
    /**
     * dialog cancel时的监听器，包括按back键、触碰dialog以外区域、
     * 
     * 调用cancel方法
     * 
     * @param cancelListener
     * 
     * @return this
     */
    public D dialogCancelListener(DialogInterface.OnCancelListener cancelListener)
```