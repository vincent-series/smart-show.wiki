[返回](https://github.com/vincent-series/smart-show#api)
## 内置Toast
* [Classic Toast](https://github.com/vincent-series/smart-show/wiki/classic-toast-api-for-Kotlin)<br/>
  位置：支持底部、中央、顶部显示<br/>
  布局：默认没有icon，可设置icon并指定icon位置（文本左侧或右侧）<br/>
  用途：常规Toast<br/>
  

|默认背景|设置背景、图标<br/>图标位于左侧|设置背景、图标<br/>图标位于右侧|
|:------:|:-------:|:--------:|
| <img src="https://raw.githubusercontent.com/vincent-series/smart-show/master/images/classic_toast_normal.jpg"> | <img src="https://raw.githubusercontent.com/vincent-series/smart-show/master/images/classic_toast_success.jpg"> |<img src="https://raw.githubusercontent.com/vincent-series/smart-show/master/images/classic_toast_error.jpg">|
* [Emotion Toast](https://github.com/vincent-series/smart-show/wiki/emotion-toast-api-for-Kotlin)<br/>
  位置：始终居中显示<br/>
  布局：固定布局——icon + message，icon在上，message在下<br/>
  用途：带有情感色彩的Toast，如成功、失败、警告、禁止等等

|信息|成功|错误|
|:------:|:-------:|:--------:|
| <img src="https://raw.githubusercontent.com/vincent-series/smart-show/master/images/emotion_toast_success.jpg"> | <img src="https://raw.githubusercontent.com/vincent-series/smart-show/master/images/emotion_toast_warning.jpg">|<img src="https://raw.githubusercontent.com/vincent-series/smart-show/master/images/emotion_toast_forbid.jpg">|


## 自定义Toast
* 自定义布局
定义一个类，用`@CustomizedToast`注解修饰，并实现`SimpleToastDefinition`接口
```kotlin
@CustomizedToast(alias = "sample")
class SampleToast : SimpleToastDefinition {
    override fun toastView(inflater: LayoutInflater): ViewBinding =
        SampleToastLayoutBinding.inflate(inflater)

    override fun applyConfig(viewBinding: ViewBinding, config: ToastConfig) {
        (viewBinding as SmartShowClassicToastBinding).apply {
            smartToastMessage.text = config.message
        }
    }
}
```
`fun toastView(inflater: LayoutInflater): ViewBinding`返回自定义的布局，ViewBinding类型，module的build.gradle文件
