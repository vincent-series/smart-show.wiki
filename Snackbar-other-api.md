### 当前是否有Snackbar在显示
``` java
SmartSnackbar.isShowing();
```
### 隐藏当前正在显示的Snackbar
``` java
SmartSnackbar.dismiss();
```
### 监听显示和隐藏
将Activity实现ISnackbarShowCallback接口，然后重写方法即可。在SmartSnackbar显示时，会自动检测当前activity是否实现该接口，是则进行回调。
``` java
public class SnackbarActivity implements ISnackbarShowCallback {

        ...

        @Override
        public void onShown(Snackbar sb) {
            //do something when shown
        }
    
        @Override
        public void onDismissed(Snackbar sb, int event) {
          //do something when dimissed
        }
        
       ...

}
```