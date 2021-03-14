### 第一步,新建一个类，并用@CustomToast标注，
通过alias参数指定一个别名，用来唯一标识该Toast。
```java
@CustomToast(alias = "sample")
public class SampleToast {

}
```
### 第二步，定义一个方法，方法名不限，用@ToastView标注
@ToastView标注的方法用于返回自定义Toast所需的View。<br/>
注意两点：<br/>①rootView存在复用机制，为null则重新创建，否则复用之。
         <br/>②该方法参数个数和类型固定，即（View，LayoutInflater，BaseToastConfig）
```java
@CustomToast(alias = "sample")
public class SampleToast {

    @ToastView
    public View provideToastView(View rootView, LayoutInflater inflater, BaseToastConfig config) {

        //rootView为自定义Toast的View，由于复用机制，只有为null的情况下，才需要重新创建一个新的View

        if (rootView == null) {
            rootView = inflater.inflate(R.layout.sample_toast_layout, null);
        }

        //配置ToastView，如设置所显示的message，BaseToastConfig里可获取要显示的message

        TextView msgView = rootView.findViewById(R.id.sample_toast_msg_view);

        //设置msg

        msgView.setText(config.mMsg);
        
        ...

        //返回rootView
        return rootView;
    }
}
```java

### 第三步（非必须），定义内部类Config，用于自定义构建ToastView时所需的参数
@ToastView标记的方法，框架会将配置信息作为第三个参数传入，默认类型为BaseToastConfig，其包含信息如下：
```java
public class BaseToastConfig {
    //要显示的message
    public CharSequence mMsg = "";
    public int mDuration = Toast.LENGTH_SHORT;
    public int mGravity;
    public int mXOffset;
    public int mYOffset;
    //退出当前页面时是否隐藏当前正在显示的Toast
    public boolean mCancelOnActivityExit;
}
```
上述参数，除了mMsg以外，框架会自动配置其值，你只需配置mMsg。如果你的自定义Toast需要配置如外的参数，
可自定义Config内部类，继承BaseToastConfig，并用@ToastConfig标记
```java
@CustomToast(alias = "sample")
public class SampleToast {

    @ToastConfig(withPrefix_m = true)
    public static class Config {
        //定义一个icon参数，int类型
        @DrawableRes
        public int mIcon;
    }


    @ToastView
    public View provideToastView(View rootView, LayoutInflater inflater, BaseToastConfig config) {

        //rootView为自定义Toast的View，由于复用机制，需要先判断其是否为null，为null的情况下，加载一个新的View

        if (rootView == null) {
            rootView = inflater.inflate(R.layout.sample_toast_layout, null);
        }

        //配置ToastView，如设置所显示的message，BaseToastConfig里可获取要显示的message

        TextView msgView = rootView.findViewById(R.id.sample_toast_msg_view);

        //设置msg

        msgView.setText(config.mMsg);

        ...

        //返回rootView
        return rootView;
    }
}

```