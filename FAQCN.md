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

假定一段时间是`30` 秒, 从开始时间起, 执行 `trace -t 30 SimpleName.methodName` 的结果实时摘要中, 每行的第三列数字表明了调用的次数. 

> 若不指定`-t`, 则默认为10秒;

> 默认情况下, 每行显示的间隔时间为`1`秒钟;

> 其余列的含义, 请见[使用指南](UserGuideCN-0-2-0).

> 更多选项, 请执行`help trace`

## 我想知道怎么改变`trace`实时摘要的显示间隔时间?

假定要指定的间隔时间为`3`秒,  执行 `trace -i 3 SimpleName.methodName`, 则实时摘要会每隔`3`秒显示一行最新的信息.

> 更多选项, 请执行`help trace`.

## 我指定`-t`为`1000`秒, 为什么时间还未到就结束了, 其中有提示`Ended by overlimit`?

`trace`在设计上为了尽可能减少对正在运行的`java`进程影响, 设定了`-t`和`-l`两个选项来限制一次`trace`的周期. 出现上述情况, 是因为`-l`的默认值`1000`的条件已经达成, 导致`trace`过程自动结束. 若一定要`trace`足够长的时间, 请调整一个合适`-l`选项的值. 

> 强烈建议`trace`的周期越短越好;

> 更多选项, 请执行`help trace`.

## `SimpleName`存在重名, 我想用包名来做过滤, 怎么做?

假定要过滤以`com.example`开头的包名, 则执行 `trace -p com\.example.* SimpleName.methodName`, 其结果会将只会显示以`com.example`开头包名下的`SimpleName`的方法调用信息.

> `-p`的值为正则表达式;

> 更多选项, 请执行`help trace`.

## 我查看方法调用更详细的信息, 怎么做?

执行`trace`命令时, 增加`-d`选项, 如`trace -d SimpleName.methodName`. 之后更详细的信息会输出到一个文件(这文件的路径请通过执行`help trace`, 查看`-d`选项的说明中获知), 其中每行各列的含义说明请见[使用指南](UserGuideCN-0-2-0)