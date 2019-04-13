### 代码示例
``` java
    private LoadingDialog mLargeLoadingDialog;

    private void onShowLargeLoading() {
        if (mLargeLoadingDialog == null) {
            mLargeLoadingDialog = new LoadingDialog()
                    .large()
                    .withMsg(true)
                    .message("正在加载");
        }
        mLargeLoadingDialog.showInActivity(this);
    }
```
LoadingDialog继承链：NormalDialog，SmartDialog。
``` java
public class LoadingDialog extends NormalDialog<LoadingDialog>
```
查看父类方法：[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)。
### 方法列表
* [`public LoadingDialog message(CharSequence msg)`](#message-msg)
* [`public LoadingDialog message(@StringRes int msgRes)`](#message-msgRes)
* [`public LoadingDialog withMsg(boolean with)`](#withMsg)
* [`public LoadingDialog large()`](#large)
* [`public LoadingDialog middle()`](#middle)
* [`public LoadingDialog small()`](#small)

#### message-msg
``` java
    /**
     * 设置加载提示
     * 
     * @param msg 提示文本 CharSequence
     *            
     * @return this
     */
    public LoadingDialog message(CharSequence msg)
```
#### message-msgRes
``` java
    /**
     * 设置加载提示
     *
     * @param msgRes 提示文本 StringRes
     *
     * @return this
     */
    public LoadingDialog message(@StringRes int msgRes)
```
#### withMsg
``` java
    /**
     * Large、Middle模式时是否显示加载提示文本，默认显示
     * 
     * @param with true 显示
     *             
     *             false 不显示
     * 
     * @return this
     */
    public LoadingDialog withMsg(boolean with)
```
#### large
``` java
    /**
     * 设置loading窗大小
     *
     * @return this
     */
    public LoadingDialog large()
```
#### middle
``` java
    /**
     * 设置loading窗大小
     *
     * @return this
     */
    public LoadingDialog middle() 
```
#### small
``` java
    /**
     * 设置loading窗大小，small模式强制不显示加载提示文本
     *
     * @return this
     */
    public LoadingDialog small()
```