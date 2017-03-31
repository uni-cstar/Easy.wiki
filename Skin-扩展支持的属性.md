# Skin-扩展支持的属性
Skin默认提供了`textColor`,`background`,`src`三个属性的支持。你也可以扩展自己的属性支持。
1. 创建实现`SkinAttr`类
2. 添加实现类
   调用`SkinAttrSupport.addSupportAttr(String attrName, SkinAttr skinAttr)`方法即可添加自定义属性。