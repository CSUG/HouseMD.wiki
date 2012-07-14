`HouseMD` 是一款非常敏捷的`Java`进程运行时的诊断调式命令行工具, 它具备安全易用高效的特点, 让它非常适合在要求严格的线上(生产)环境中使用. 

## 特性

- 交互式命令行
 - 支持`Tab`自动补全或候选列表提示
 - 支持命令历史
- 查看加载类
 - 支持跟踪文件来源路径
 - 支持跟踪类加载器层次
- 跟踪方法 
 - 支持类短名字(`SimpleName`)和方法名(可选)限定跟踪目标
 - 支持根据抽象类或接口来限定其实现类的跟踪目标
 - 支持实时显示跟踪目标的摘要统计
 - 支持输出跟踪目标调用日志文件输出
 - 支持输出跟踪目标调用栈文件输出
- 查看环境变量
- 查看对象属性值

## 为什么要有`HouseMD`

[点击这里查看](why-housemd)

## 与`BTrace` 相比

- 仅一个`jar`包, 部署简单, 使用简单
- 无需编写脚本, 借助指令完成常见诊断操作, 且切换快速高效
- 借助命令行提示, 能够快速准确定位要跟踪的目标
- 支持查看加载类的信息, 这在容器的应用诊断场景非常有用 
- 通过跟踪限时和限次数的机制, 来控制给跟踪过程带来的消耗
- 自动检测并解决容器应用中类加载的问题
- 自身源码精简短小, 易于阅读掌握, 易于定制扩展 

## 安装

### 快速安装

在`Linux`或`Unix`的系统下, 在要安装`HouseMD`的路径下(建议将该路径加入系统PATH变量), 运行:

```
> curl -Lk https://raw.github.com/zhongl/HouseMD/master/bin/install | bash
```

> `HouseMD`目前对`Windows`还不支持([相关Issue](https://github.com/zhongl/HouseMD/issues/36#issuecomment-6333405)), 期待有需要的同志来贡献代码!

### 下载安装

- [点击这里](https://github.com/zhongl/HouseMD/downloads) 下载最新的版本
- 运行命令:

```
> java -Xbootclasspath/a:$JAVA_HOME/lib/tools.jar -jar housemd-assembly-x.x.x.jar -h
```

> 注意: 在 Mac OSX下, 选项`-Xbootclasspath`是不需要的.

> 注意: 在 Windows下, 使用SecureCRT是请确保终端类型是`Linux`, 即菜单Options -> Session Options -> Terminal -> Emulation -> Terminal 的选项是`Linux`. 

## 入门

### 启动

假定你在 **快速安装并将安装路径加入PATH** 之后, 在命令行输入:

    > housemd -h

你会看到`HouseMD`的帮助信息, 如下：

    Usage: housemd [OPTIONS] pid
    	a runtime diagnosis tool of JVM.
    Options:
    	-h, --help
    		show help infomation of this command.
    	-p, --port=[INT]
    		set console local socket server port number.
    		default: 54321
    Parameters:
    	pid
    		id of process to be diagnosing.

真正要用起来, 则需要拿到你要诊断的`java`进程的`ID`（通过`jps`或`ps`）, 假设`pid`是`1234`, 然后执行:

    > housemd 1234

### 帮助

在显示若干行`INFO`信息后, 此时进入`HouseMD`的`Shell`提示符, 键入`help`指令, 可以查看其支持的内置指令:

    housemd> help

    quit       terminate the process.
    help       display this infomation.
    trace      display or output infomation of method invocaton.
    loaded     display loaded classes information.
    env        display system env.
    inspect    display fields of a class.

在`help`后加上指令的名字, 如`loaded`, 便会显示具体指令的帮助信息:

    housemd> help loaded
    Usage: loaded [OPTIONS] name
        display loaded classes information.
    Options:
        -h, --classloader-hierarchies
            display classloader hierarchies of loaded class.
    Parameters:
        name
            class name without package name.

### 退出

1. 键入`quit`指令
1. 键入`Ctrl + D`

### 告诉我们你在用

真诚的感谢每位关注和使用`HouseMD`的朋友, 若`HouseMD`有帮助到你, 那就请来[这儿留名](https://github.com/zhongl/HouseMD/issues/66), 说不定你还能发现你身边的朋友也在使用, 不如和他们一起来分享, 一起来吐槽, 一起来贡献.

### 常见问题解答

[点击这里查看](FAQCN)

## 指令范例

### `loaded`

    housemd> loaded String
    java.lang.String -> /usr/lib/jvm/java-6-sun-1.6.0.26/jre/lib/rt.jar

> 查看类`java.lang.String`的加载路径

    housemd> loaded -h ScalaObject
    scala.ScalaObject -> /home/housemd/housemd.jar
        - com.github.zhongl.housemd.Duck$1@1e859c0
            - sun.misc.Launcher$AppClassLoader@1cde100
                - sun.misc.Launcher$ExtClassLoader@16f0472

> 查看类`scala.ScalaObject`的加载路径和类加载器层次.

> 注意: BootClassLoader由于不是`Java`语言实现, 所以不会显示.

### `trace`

    housemd> trace -t 2 TraceTarget$A.m
    INFO : probe class TraceTarget$A
    TraceTarget$A.m(int, String)    TraceTarget$CL@42719c            0            -ms    [Static Method]
    TraceTarget$A.m(String)         TraceTarget$CL@42719c            2            3ms    TraceTarget$A@401369

    TraceTarget$A.m(int, String)    TraceTarget$CL@42719c            0            -ms    [Static Method]
    TraceTarget$A.m(String)         TraceTarget$CL@42719c            4            1ms    TraceTarget$A@401369

    INFO : Ended by timeout
    INFO : reset class TraceTarget$A

> 跟踪接下来2秒内`TraceTarget$A.m`方法的调用

> 每列的含义依次是: 方法全名(含参数列表), 当前类的加载器对象, 总计调用次数, 平均调用耗时, 调用的自身对象
 
    housemd> trace -l 4 TraceTarget$D+.mD1
    INFO : probe class TraceTarget$D
    TraceTarget$D.mD1(int)    TraceTarget$CL@42719c            2           <1ms    TraceTarget$B@80cac9

    INFO : Ended by overlimit
    INFO : reset class TraceTarget$D

> 跟踪接下来4次抽象类`TraceTarget$D`的`mD1`方法的调用

> 这里可以看到, 这个方法调用的触发对象是其实现类`TraceTarget$B`的实例

    housemd> trace -i 4 TraceTarget$D+
    INFO : probe class TraceTarget$D
    INFO : probe class TraceTarget$B
    TraceTarget$B.mC(String)       TraceTarget$CL@42719c            8           <1ms    TraceTarget$B@80cac9
    TraceTarget$B.mD2(int, int)    TraceTarget$CL@42719c            8           <1ms    TraceTarget$B@80cac9
    TraceTarget$D.mD1(int)         TraceTarget$CL@42719c            8           <1ms    TraceTarget$B@80cac9

    TraceTarget$B.mC(String)       TraceTarget$CL@42719c           16           <1ms    TraceTarget$B@80cac9
    TraceTarget$B.mD2(int, int)    TraceTarget$CL@42719c           16           <1ms    TraceTarget$B@80cac9
    TraceTarget$D.mD1(int)         TraceTarget$CL@42719c           16           <1ms    TraceTarget$B@80cac9

    INFO : Ended by timeout
    INFO : reset class TraceTarget$D
    INFO : reset class TraceTarget$B

> 跟踪抽象类`TraceTarget$D`所有方法的调用, 设定每隔4秒进行一次实时摘要显示, 直至默认结束条件达成

    housemd> trace -d TraceTarget.addOne TraceTarget$A
    ......
    INFO : You can get invocation detail from /tmp/trace/19987@hostname/detail

> 跟踪`TraceTarget.addOne`方法和 `TraceTarget$A`的所有方法的调用, 并输出详细日志到文件

输出的`detail`文件内容:

    2012-06-14 14:38:29 8ms [main] null TraceTarget.addOne [0] 1
    2012-06-14 14:38:29 2ms [main] TraceTarget$A@995a79 TraceTarget$A.m [123] void
    2012-06-14 14:38:30 0ms [main] null TraceTarget.addOne [0] 1
    2012-06-14 14:38:30 0ms [main] TraceTarget$A@995a79 TraceTarget$A.m [123] void

> 日志每行以一个空格分隔, 每列的含义依次是: 日期, 时间戳, 调用耗时, 调用线程名, 调用方法的自身对象, 调用方法全名, 调用方法参数值列表, 返回值(或异常)

    housemd> trace -s TraceTarget.addOne
    ......
    INFO : You can get invocation stack from /tmp/trace/19987@hostname/stack

> 跟踪`TraceTarget.addOne`方法, 并输出其调用栈到文件

输出的stack文件内容:

    TraceTarget.addOne(Integer) call by thread [main]
        TraceTarget.main(TraceTarget.java:42)

### `env`

    housemd> env USER
    USER = housemd

> 查看环境变量`USER`的值

    housemd> env -e T.*
    TERM                = xterm
    TYPESAFE_STACK_HOME = /home/housemd/

> 查看所有以`T`开头的环境变量的值

### `inspect`

    housemd> inspect -l 1 TraceTarget$B.s
    INFO : Probe class TraceTarget$B
    TraceTarget$B.s 123 TraceTarget$B@1687e7c TraceTarget$CL@42719c

    INFO : Ended by overlimit
    INFO : Reset class TraceTarget$B

> 查看`TraceTarget$B`属性名为`s`的值

> 实时显示的行记录每列的含义依次是： 属性全名， 属性值， 自身对象实例 ， 此类的类加载器

更多信息请见[常见问题解答](FAQCN), 或指令帮助

## 历史版本和未来规划

[点击这里查看](../issues/milestones)

## 疑问, 建议, 缺陷

欢迎任何疑问, 建议还有缺陷, 请至[这里](https://github.com/zhongl/HouseMD/issues/new)提交给我.

## 参与贡献

请仔细阅读[开发指南](DevGuideCN).

## 后记

`HouseMD`是基于字节码技术的诊断工具, 因此除了`Java`意外, 任何最终以字节码形式运行于`JVM`之上的语言, `HouseMD`都支持对它们进行诊断, 如`Clojure`(感谢[@Killme2008](http://fnil.net/)提供了它的[使用入门]((http://www.blogjava.net/killme2008/archive/2012/06/15/380822.html))), `scala`, `Groovy`, `JRuby`, `Jython`, `kotlin`等.


感谢使用`HouseMD`, 祝你玩得开心~ :)