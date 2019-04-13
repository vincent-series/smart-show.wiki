### 示例代码
``` java
    private ClickListDialog mClickListDialog;

    private void onShowClickListDialog() {
        if (mClickListDialog == null) {
            mClickListDialog = new ClickListDialog()
                  .itemCenter(true)
                  .items(new String[]{
                            "回复",
                            "转发",
                            "私信回复",
                            "复制",
                            "举报"
                  })
                  .itemClickListener(new ClickListDialog.OnItemClickListener() {
                      @Override
                      public void onItemClick(ClickListDialog dialog, int position, Object data) {
                            dialog.dismiss();
                            SmartToast.show(data.toString());
                      }
                  });
        }

        mClickListDialog.showInActivity(this);
    }
```
ClickListDialog继承链：TitleBranchDialog、NormalDialog、SmartDialog。实现了列表dialog，并且可设置列表条目点击监听器。
``` java
public class ClickListDialog extends TitleBranchDialog<ClickListDialog>
```
查看父类方法：[TitleBranchDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/TitleBranchDialog)，[NormalDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/NormalDialog)，[SmartDialog](https://github.com/the-pig-of-jungle/smart-show/wiki/SmartDialog)
### 方法列表
* [public ClickListDialog items(List items)](#items-list)
* [public ClickListDialog items(Object[] items)](#items-array)
* [public ClickListDialog itemCenter(boolean itemCenter)](#itemCenter)
* [public ClickListDialog itemClickListener(OnItemClickListener itemClickListener)](#itemClickListener)

#### items-list
``` java
    /**
     * 设置列表条目
     * 
     * @param items List集合，集合元素可以是Charsequence、String
     *              
     *              或实现了StringItem接口的任意对象
     * 
     * @return this
     */
    public ClickListDialog items(List items) 
```
##### StringItem接口
``` java
public interface StringItem {
    /**
     * 返回列表显示时，该条目应展示的字符串
     * 
     * @return 
     */
    String getString();
}
```
#### items-array
``` java
    /**
     * 设置列表条目
     * 
     * @param items 数组，元素可以是CharSequence、String
     *              
     *              或实现了StringItem接口的任意对象
     * @return this
     */
    public ClickListDialog items(Object[] items) 
```
#### itemCenter
``` java
    /**
     * 列表条目是否居中，默认居中
     * 
     * @param itemCenter true 居中
     *                   false 居左
     * 
     * @return this
     */
    public ClickListDialog itemCenter(boolean itemCenter)
```
#### itemClickListener
``` java
    /**
     * 设置条目点击监听器，若没有设置，默认效果dialog消失
     * 
     * @param itemClickListener 监听器，null值执行默认效果
     *                          
     * @return this
     */
    public ClickListDialog itemClickListener(OnItemClickListener itemClickListener)
```