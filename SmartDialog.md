
***
SmartDialog并不是android.app.Dialog的子类,只是个包装器，它内部持有一个真正的Dialog，用来显示。
SmartDialog负责处理当Activity、Fragment生命周期异常时，取消显示所持Dialog(采用懒加载模式，若尚未创建则取消创建)。