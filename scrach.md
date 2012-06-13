FAQ

## `SimpleName`是指什么?
指`Class.getName()`结果中除去包名的部分, 例如`java.lang.String`的`SimpleName`是`String`. 

## 我想知道一个类的来源文件路径?

执行 `loaded SimpleName` 的结果中 `->` 右侧的路径就是此类加载的来源.

## `loaded`命令支持`SimpleName`自动提示或补全吗?

支持, 键入你期望提示的`SimpleName`的首字母, 再键入`Tab`则会罗列全部`SimpleName`的候选列表. 

若列表过长则会显示列表的总数, 并询问你是否要查看, 键入`y`查看, 键入`n`取消.

若列表只有一个时, `SimpleName`会自动补全.

## 我想知道一个类是被哪些类加载器加载过?

执行 `loaded -h SimpleName` 的结果中, 从第二行显示的是第一行类的类加载器, 第二行之后的每一行显示的是上一行的父类加载器.

## 我想知道一个方法在一段时间内是否被调用过?

假定一段时间是`n` 秒, 从开始时间起, 执行 `trace -t n SimpleName.methodName` 的结果中, 每行的第三列数字表明了调用的次数. 

默认情况下, 每行显示的间隔时间为`1`秒钟.

其余列的含义, 请见[使用指南][UserGuide-0-2-0]