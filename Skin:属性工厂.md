# 属性工厂`SkinAttrFactory`
  `SkinAttrFactory`描述了如何解析控件属性，其中处理了控件的style属性和引用属性；顺带说一句，Skin只支持引用属性，不支持属性值形式。
  例如：支持`android:background="@drawable/login_bg"`，但是不支持`android:background="#FFFFFF"`。

Skin提供了两种属性工厂：`PrefixSkinAttrFactory`前缀属性工厂 和 `NamespaceSkinAttrFactory`命名空间属性工厂。

## PrefixSkinAttrFactory
  PrefixSkinAttrFactory解析属性的规则是将包含有特定前缀的属性名字解析出来，这样要求的是项目中需要将所有需要用于换肤的资源都以固定的前缀开始命名，这样做的好处也显而易见，这样无需更改任何布局便可实现换肤,这种方式对已具规模的工程实现换肤是比较有用的，缺点就是效率不如`NamespaceSkinAttrFactory`。

例如：以skin前缀开头

```
<color name="skin_sample_button_1_bg_color">#323151</color>
<color name="skin_sample_button_1_bg_color_red">#FF0000</color>
<color name="skin_sample_button_1_bg_color_blue">#0000FF</color>
```
## NamespaceSkinAttrFactory
   NamespaceSkinAttrFactory会处理在布局文件中增加了`http://schemas.android.com/android/skin`命名空间，并且添加了`skin:enable="true"`的控件，而没有设置的将被忽略，这样做的好处就是效率更高，只会解析添加了属性的控件，缺点就是需要单独设置属性，这样在对已具规模的工程实现换肤时会产生比较繁琐的工作。
使用举例：login.xml
```
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout 
    ...
    xmlns:skin="http://schemas.android.com/android/skin"
    ...>
    <TextView
      ...
      skin:enable="true"
      ...
    />
</FrameLayout>
```

Skin默认使用`NamespaceSkinAttrFactory`，但你可以调用`SkinManager.setSkinAttrFactory(SkinAttrFactory)`方法更改属性解析工厂。