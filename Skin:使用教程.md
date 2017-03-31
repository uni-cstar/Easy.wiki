# 快速使用
 1. 在Application.onCreate方法中调用`SkinManager.getInstance().init(this);`进行初始化，其实在Application中进行初始化并不是必须的，你可以选择在任何恰当的时候进行初始化。
 2. 让你的Activity继承`BaseSkinActivity`，如果原来你已经继承了自己的Activity，那你可以仿照`BaseSkinActivity`中使用`SkinDelegate`即可。
 3. 切换皮肤
    * 调用`SkinManager.getInstance().changeSkin(String suffix)`进行皮肤切换，前提是程序的皮肤是通过属性名字的后缀做区别。
    * 调用`SkinManager.getInstance().loadSkin(String Path, SkinLoadListener listener)`进行皮肤切换。
    第一个参数为皮肤文件所在路径，第二个可以进行回调监听。
    * 调用`SkinManager.getInstance().restoreDefaultSkin()`移除已经加载的皮肤样式。

更多请见Skin的属性工厂和扩展属性等介绍。