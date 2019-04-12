继承NormalDialog自定义内容布局后，你可能想动态配置属性值，和父类的属性配置方法一起进行链式调用。<br/>
假设你布局上有个ImageView来展示图标，需要动态设置。
``` java
public class CustomPropertyDialog extends NormalDialog<CustomPropertyDialog> {

    ...

    //保存属性值的变量

    @DrawableRes
    protected int mIconRes;

    //设置属性值的View

    protected ImageView mIconImgv;

    /**
     * 定义属性方法
     * 
     * @param iconRes
     * 
     * @return this
     */
    public CustomPropertyDialog icon(@DrawableRes int iconRes) {

        //保存属性值
        
        mIconRes = iconRes;
        
        //设置属性值
        
        applyIcon();
        
        return this;
    }
    
    /**
     * 定义应用属性值的方法，不公开
     */
    protected void applyIcon() {
        
        //如果mNestedDialog为null，表示尚未创建所持dialog，什么都不做
        
        //不为null，则实时生效

        if (mNestedDialog != null) {

            mIconImgv.setImageResource(mIconRes);

        }
    }

    /**
     * 重写initView方法，需先调用父类方法
     * 
     * @param dialog
     * 
     * @param contentView
     */
    @Override
    protected void initView(AppCompatDialog dialog, View contentView) {
        super.initView(dialog, contentView);
        
        //initView方法里保存需要动态修改数据的View
        
        mIconImgv = contentView.findViewById(R.id.icon_imgv);
    }

    /**
     * 重写applySetting方法，需先调用父类方法
     *
     * @param dialog
     */
    @Override
    protected void applySetting(AppCompatDialog dialog) {
        super.applySetting(dialog);

        //在applySetting里调用一下属性生效的方法。
    
        applyIcon();
    }

    ...

}
```
如果你实现的也是个抽象基类，将返回值置为泛型参数D就可以了
``` java
public class CustomPropertyDialog<D extends SmartDialog> extends NormalDialog<D> {

    ...

    //保存属性值的变量

    @DrawableRes
    protected int mIconRes;

    //设置属性值的View

    protected ImageView mIconImgv;

    /**
     * 定义属性方法
     * 
     * @param iconRes
     * 
     * @return this
     */
    public D icon(@DrawableRes int iconRes) {

        //保存属性值
        
        mIconRes = iconRes;
        
        //设置属性值
        
        applyIcon();
        
        return (D)this;
    }
    
    /**
     * 定义应用属性值的方法,不公开
     */
    protected void applyIcon() {
        
        //如果mNestedDialog为null，表示尚未创建所持dialog，什么都不做
        
        //不为null，则实时生效

        if (mNestedDialog != null) {

            mIconImgv.setImageResource(mIconRes);

        }
    }

    /**
     * 重写initView方法，需先调用父类方法
     * 
     * @param dialog
     * 
     * @param contentView
     */
    @Override
    protected void initView(AppCompatDialog dialog, View contentView) {
        super.initView(dialog, contentView);
        
        //initView方法里保存需要动态修改数据的View
        
        mIconImgv = contentView.findViewById(R.id.icon_imgv);
    }

    /**
     * 重写applySetting方法，需先调用父类方法
     *
     * @param dialog
     */
    @Override
    protected void applySetting(AppCompatDialog dialog) {
        super.applySetting(dialog);

        //在applySetting里调用一下属性生效的方法。
    
        applyIcon();
    }

    ...

}
```