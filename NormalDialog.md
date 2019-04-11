NormalDialog继承SmartDialog，实现了所持Dialog对象的创建及基础功能的配置。内容布局留给子类实现。
### 方法列表
* [`public D darkAroundWhenShow(boolean dim)`]
* [`public D windowBackground(@DrawableRes int bgRes)`]
* [`public D cancelable(boolean b)`]
* [`public D cancelableOnTouchOutside(boolean b)`]
* [`public D dialogShowListener(DialogInterface.OnShowListener showListener)`]
* [`public D dialogDismissListener(DialogInterface.OnDismissListener dismissListener)`]
* [`public D dialogCancelListener(DialogInterface.OnCancelListener cancelListener)`]
