HouseMD-0.2.0 根据 0.1.0的使用反馈进行了重写。

# 变化

- 采用交互式的命令操作, 更符合"假设 -> 验证"的诊断思维模式, 并加快交互速度;
- 支持命令和参数`tab`自动补全, 改善用户体验;
- 仅保留`loaded`和`trace`两个最有价值的功能;
- `loaded`增加显示类加载器信息的选项
- `trace`支持实时显示调用摘要（方法全限定名， 参数， 类加载器， 调用次数和平均调用耗时）
- `trace`增加调用栈信息输出选项
- 易于编写新命令的扩展

更多请见[Issues](https://github.com/zhongl/HouseMD/issues?milestone=2&state=closed)

[特性截图](http://my.oschina.net/zhongl/blog/61490)

# 背景

请参见[0.1.0的用户指南](https://github.com/zhongl/HouseMD/wiki/UseGuideCN)

# 系统要求

- JDK 6 +

# 安装与运行

## 一个命令行搞定

在`Linux`或`Unix`的系统下, 在要安装`HouseMD`的路径下, 运行:

    > curl -Lk https://raw.github.com/zhongl/HouseMD/master/bin/install | bash

> 若在`Windows`下, 请尝试下载安装

## 下载安装

- 点击[这里](https://github.com/downloads/zhongl/HouseMD/housemd-assembly-0.2.0.jar) download executable jar
- 执行下面命令:

    > java -Xbootclasspath/a:$JAVA_HOME/lib/tools.jar -jar housemd-assembly-x.x.x.jar

> 注意: 在 Mac OSX下, 选项`-Xbootclasspath`是不需要的.

在`Linux`或`Unix`的系统下, 在要安装`HouseMD`的路径下, 运行:

	> curl https://raw.github.com/zhongl/HouseMD/master/bin/install | bash

# 关于使用帮助

首先, 输入:

    > housemd -h

结果会是`HouseMD`的帮助信息, 如下：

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

此时进入`HouseMD`的`Shell`命令行, 在这里键入`help`, 可以查看其支持的内置命令:

    housemd> help

    quit      terminate the process.
    help      display this infomation.
    trace     display or output infomation of method invocaton.
    loaded    display loaded classes information.

在`help`后加上命令的名字, 如`loaded`, 便会显示具体命令的帮助信息:

    housemd> help loaded
    Usage: loaded [OPTIONS] name
        display loaded classes information.
    Options:
        -h, --classloader-hierarchies
            display classloader hierarchies of loaded class.
    Parameters:
        name
            class name without package name.

> 提示： `loaded`和`trace`的参数都支持按`Tab`键自动补全, 前提是你提供了足够有效的前缀信息. 例如, 要自动补全`AAA`, 至少要输入一个`A`后， 按`Tab`键会得到候选列表或直接补全.

# Trace 相关输出定义

## 调用摘要统计

    | 方法全名和参数签名          | 方法所属类的类加载器实例对象                          | 累计调用次数 | 平均调用耗时 |
    TraceTarget.addOne(int)    sun.misc.Launcher$AppClassLoader@1cde100            2           34ms

## 调用细节日志

    | 日期      | 时间    | 耗时   | 线程 | 方法全名           | 参数值 | 返回值或异常
    2012-06-07 14:30:57  67ms    [main] TraceTarget.addOne [0]     1

- 一次调用输出一行
- 每行的分隔符是一个空格

更多信息还请参看源码吧!

# 动手写自己的命令

[Transformer.scala](https://github.com/zhongl/HouseMD/blob/master/src/main/scala/com/github/zhongl/housemd/Transformer.scala)提供了字节码增强骨架代码, 继承它编写自己的命令, 例如：

- 显示指定类的对象属性值
- 显示指定类的对象创建统计

[Trace.scala](https://github.com/zhongl/HouseMD/blob/master/src/main/scala/com/github/zhongl/housemd/Trace.scala)就是一个很好的参考样例!

不妨Fork Me, 向我提交你中意的强大命令, 祝玩的开心!