# Skin-扩展支持的属性
Skin默认提供了`textColor`,`background`,`src`三个属性的支持，通常这三个属性已经满足了大部分换肤需求，当然你也可以扩展自己的属性支持；Skin支持的属性由`SkinAttrSupport`类管理。
**## 创建额外的属性支持**
1. 实现`SkinAttr`子类
   通过实现`SkinAttr.apply(View)`抽象方法处理自定义属性。
2. 配置实现类
   调用`SkinAttrSupport.addSupportAttr(String attrName, SkinAttr skinAttr)`方法即可添加自定义属性。
   同样`SkinAttrSupport.removeSupport(String attrName)`即可移除支持的属性。