继承NormalDialog，重写provideDialogStyle方法。<br/>

查看父类方法：[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)

``` java
public class CustomStyleDialog extends NormalDialog<CustomStyleDialog> {

     ...

    /**
     * 提供dialog style
     *
     * @return style 资源
     * 
     */
    @Override
    protected int provideDialogStyle() {
        
        return R.style.custom_style;
        
    }

     ...
}
```