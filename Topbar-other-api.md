### 当前是否有Topbar在显示
``` java
SmartTopbar.isShowing();
```
### 隐藏当前正在显示的Topbar
``` java
SmartTopbar.dismiss();
```
### 监听显示和隐藏
将Activity实现ITopbarShowCallback接口，然后重写方法即可。在SmartTopbar显示时，会自动检测当前activity是否实现该接口，是则进行回调。
``` java
public class SnackbarActivity extends BaseActivity implements ITopbarShowCallback {

        @Override
        protected int contentLayout() {
    
           return R.layout.activity_smart_show;
        
        }
    
        @Override
        public void onShown(Topbar tb) {
            
        }
    
        @Override
        public void onDismissed(Topbar tb, int event) {
    
        }
        
}
```