### 第一步,新建一个类，类名不限，并用`@ToastDefinition`标注，
通过alias参数指定一个别名，用来唯一标识该Toast。
```kotlin
@ToastDefinition(alias = "sample")
public class SampleToast {

}
```
### 第二步，定义一个config类，继承`com.coder.vincent.smart_toast.factory.DefaultToastConfig`
```kotlin
@ToastConfig
class Config : DefaultToastConfig(alias = "Sample")
```
注意：
1. 此处的alias的值应与`@ToastDefinition`处指定的值一致。
2. config用来存储Toast的配置信息，DefaultToastConfig已定义了Toast所需的基本信息(message、dutation、location(gravity、xOffset、yOffset))，
   如果还需要如外的配置信息，可定义在子类中,需要哪些如外的配置信息取决于你的Toast实现。
```kotlin
@ToastConfig
class Config : DefaultToastConfig(alias = "Sample"){
    //在config中定义的数据项必须为var类型
    var iconResource: Int = R.drawable.sample_icon
}
```
### 第二步，定义一个方法，方法名不限，用@ToastView标注
@ToastView标注的方法用于返回自定义Toast所需的View。<br/>
注意两点：<br/>①rootView存在复用机制，为null则重新创建，否则复用之。
         <br/>②该方法的参数个数和类型固定，即（View，LayoutInflater，BaseToastConfig）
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
```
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
上述参数，除了mMsg以外，框架会自动配置其值，你只需配置mMsg。如果你的自定义Toast需要如外的配置参数，
可自定义Config内部类，需继承BaseToastConfig基类，并用@ToastConfig标记。
<br/>注意四点：
<br/>①只需要定义Field即可，无需定义setter或getter方法，框架会自动生成代理类供调用方使用
<br/>②框架只会为public且非static的Field生成代理配置方法
<br/>③当定义了自己的Config类，那么@ToastView标记的方法的第三个参数的类型必须为该类，以便获取自定义的配置参数
<br/>④如果你定义Field时习惯带前缀m，则指定withPrefix_m参数为true，那么生成的代理配置方法会自动去除m前缀，默认值为false
```java
@CustomToast(alias = "sample")
public class SampleToast {

    //自定义的Config类必须继承BaseToastConfig 
    //如果你定义Field时习惯带前缀m，则指定withPrefix_m参数为true，那么生成的代理配置方法会自动去除m前缀，默认值为false
    @ToastConfig(withPrefix_m = true)
    public static class Config extends BaseToastConfig {
        @DrawableRes
        public int mIcon;
    }

    //如果自定义了Config类，那么第三个参数的类型必须为自定义的Config类
    @ToastView
    public static View provideToastView(View rootView, LayoutInflater inflater, Config config) {

        //rootView为自定义Toast的View，由于复用机制，需要先判断其是否为null，为null的情况下，加载一个新的View

        if (rootView == null) {
            rootView = inflater.inflate(R.layout.sample_toast_layout, null);
        }
        

        TextView msgView = rootView.findViewById(R.id.sample_toast_msg_view);

        //设置msg

        msgView.setText(config.mMsg);
        

        ImageView iconView = rootView.findViewById(R.id.sample_toast_icon_view);
        
        //设置自定义参数icon
        
        iconView.setImageResource(config.mIcon);

        ...

        //返回rootView
        return rootView;
    }
}
```
若上面的注意事项存在错误，编译时框架会报错，并给出改正方法，无需过于担心。
### 第四步，点击Android Studio绿色锤子，编译一下，框架会帮你生成必要的代码。
编译过后，通过`VariousToastRetriever`类访问自定义Toast。`VariousToastRetriever`会为所有自定义Toast生成一个与其别名一致的方法以获取该种Toast。
```java
VariousToastRetriever.get()
        //获取别名为sample的Toast
        .sample()
        //调用config方法进行配置
        .config()
        //设置自定义的参数
        .icon(R.drawable.my_sample_icon)
        //提交配置
        .apply()
        //显示该Toast
        .show("sample custom toast");
```