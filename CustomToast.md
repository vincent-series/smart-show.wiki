#### 第一步,新建一个类，类名不限，并用`@ToastDefinition`标注，
通过alias参数指定一个别名，用来唯一标识该Toast，alias的命名规则与普通变量命名规则一致。
```kotlin
@ToastDefinition(alias = "sample")
class SampleToast {

}
```
#### 第二步，定义一个config类，继承`DefaultToastConfig`
```kotlin
@ToastConfig
//此处的alias的值应与`@ToastDefinition`处指定的值一致。
class Config : DefaultToastConfig(alias = "sample")
```
config用来存储渲染Toast所需的数据信息，DefaultToastConfig已定义了message变量，如果还需要如外的数据信息，可定义在子类中,需要哪些如外的数据信息取决于你的Toast布局实现。
```kotlin
@ToastConfig
class Config : DefaultToastConfig(alias = "sample"){
    var iconResource: Int = R.drawable.sample_icon
}
```
注意：变量必须为var类型，且访问权限为public，无需为其定义任何setter/getter方法
#### 第三步，定义一个方法，方法名不限，用@ToastView标注
```kotlin
@CustomToast(alias = "sample")
class SampleToast {
    @ToastView
    fun provideToastView(cachedView: View?, config: Config): View {
      //provideToastView返回自定义Toast的布局
      //由于复用机制，只有cachedView为null的情况下，才需要重新创建一个新的View
      val toastView = cachedView?: layoutInflater.inflate(R.layout.sample_toast,null)

      //配置toastView，如设置所显示的message

      TextView msgView = rootView.findViewById(R.id.sample_toast_msg_view);

      //设置msg

      msgView.setText(config.mMsg);
        
      ...

      //返回toastView
      return rootView;
    }
}
```
注意：被`@ToastView`修饰的方法返回值必须为View，行参列表必须为`(View?,Config)`，其中Config类为`@ToastConfig`所标注的类
#### 第四步，点击Android Studio绿色锤子，编译一下，框架会帮你生成必要的代码。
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