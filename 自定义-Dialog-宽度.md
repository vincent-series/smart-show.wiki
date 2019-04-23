继承NormalDialog，重写provideDialogWidth方法。<br/>

provideDialogWidth()的默认实现是屏幕宽度减去70dp，也就是距离两端各35dp,但最大不超过290dp,防止在平板等大设备上宽度过大。

查看父类方法：[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)

``` java
public class CustomWidthDialog extends NormalDialog<CustomWidthDialog> {

     ...

    /**
     * 提供dialog的宽度
     * 
     * @return
     */
    @Override
    protected int provideDialogWidth() {
        
        return Utils.dpToPx(200);
        
    }

     ...
}
```