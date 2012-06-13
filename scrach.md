FAQ

## `SimpleName`是指什么？
指`Class.getName()`结果中除去包名的部分, 例如`java.lang.String`的`SimpleName`是`String`. 

## 怎么知道一个类的来源文件路径？

执行 `loaded SimpleName` 的结果中 `->` 右侧的路径就是此类加载的来源.

## `loaded`命令支持`SimpleName`自动提示或补全吗？

支持， 键入