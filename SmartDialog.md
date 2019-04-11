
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
     * @param activity
     * @return 成功显示 true，未显示 false
     */
    public boolean showInActivity(Activity activity)
</code></pre>

