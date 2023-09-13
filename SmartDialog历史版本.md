* 4.1.3
  
  输入对话框显示时，自动弹起软键盘
* 4.1.3
  
  重命名一些内置dialog的alias及properties<br/>
  ClickedListDialog取消列表项是否居中的可配置项，强制居中<br/>
  ClickedListDialog、ChosenListDialog优化adapter，避免不必要的刷新<br/>
  为java用户提供如外的一些便利api
* 4.1.2

  修复chooselist当列表项较多遮挡确定和取消按钮问题
* 4.1.1

  升级common lib
  重构部分代码
* 4.1.0

  api重构，对java用户更友好
* 4.0.7

  解决与其他库InitializationProvider的冲突
* 4.0.6

  部分设备，如红米k50Pro，无法通过代码清除dialog的dim flog，导致loading dialog无法取消黑色蒙层背景。
* 4.0.5

  升级common lib。
* 4.0.4

  input number dialog，数量无单位时，隐藏圆括号
* 4.0.3

  去除ChooseListDialog中iconStyle的配置<br/>
  增加InputNumberDialog中的titleStyle配置<br/>
* 4.0.2

  重命名一些类名
* 4.0.1

  优化一些常量的命名
* 4.0.0

  首次发布到MavenCentral<br/>
  使用kotlin重构<br/>
  使用LiveData + ViewModel解决因生命周期问题导致的BadToken，nullPointer等问题<br/>

### 更多历史版本
4.0.0之前的历史版本发布在`jitpack.io`，可在github的release列表查看，[查看release列表](https://github.com/vincent-series/smart-show/releases)。