
SmartDialog并不是android.app.Dialog的子类,只是个包装器，内部持有一个Dialog对象。

### 方法列表
* public boolean showInActivity(Activity activity)
* public boolean showInFragment(Fragment fragment)
* public boolean dismiss()
* public boolean isShowing()

#### showInActivity
<pre><code>
    /**
     * 在activity业务场景内显示所持Dialog
     *
     * @param activity
     *
     * @return 成功显示 true，未显示 false
     */
    public boolean showInActivity(Activity activity)
</code></pre>
调用showInActivity方法时，内部会校验actiivty的合法性。activity为null、isFinishing或isDestroyed时，则取消本次操作。所持Dialog的创建采用懒加载模式，如果尚未创建则取消创建，如果已创建则取消显示，避免NullPointException、BadTokenException等异常。最后返回false，表示未能显示。<br/>
activity合法时，若尚未创建所持Dialog，则创建并显示，若已创建，则直接显示。最后返回true表示正常显示。
#### showInFragment
<pre><code>
    /**
     * 在fragment业务场景内显示所持Dialog
     *
     * @param fragment
     *
     * @return 成功显示 true，未显示 false
     */
    public boolean showInFragment(Fragment fragment) 
</code></pre>
与showInActivity基本一致，不过以fragment的生命周期作为是否取消操作的条件，若fragment为null、isRemoving、hidden、detached或removed时，则取消本次操作。
### showInActivity  or  showInFragment
Dialog窗口是依赖Activity窗口而存在的，只要Activity不销毁，Dialog就可以正常显示，为什么会提供showInFragment方法呢？原因如下：<br/>
fragment不可见时，分两类状态：
1. UI彻底与activiyt脱离，detached / removed
2. 隐藏UI，hidden / userVisibleHint为false

处于不可见状态时，在fragment的业务场景内弹出的Dialog此时已经没有了显示的意义。