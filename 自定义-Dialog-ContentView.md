如果只是想自定义内容布局，可以继承NormalDialog，实现provideContentView方法、重写initView方法。<br/>

查看父类方法：[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)

``` java
public class CustomContentViewDialog extends NormalDialog<CustomContentViewDialog> {

    /**
     * 提供Dialog的布局文件
     *
     * @return 布局资源
     *
     */
    @Override
    protected int provideContentLayout() {
        return R.layout.custom_content_view_dialog;
    }

    /**
     * 初始化布局
     * 
     * @param dialog 所持Dialog对象
     * 
     * @param contentView 根布局，inflate from provideContentLayout()
     *
     */
    @Override
    protected void initView(AppCompatDialog dialog, View contentView) {
        super.initView(dialog, contentView);
        
        //初始化代码
        
    }
    
}
```