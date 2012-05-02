HouseMD是用于收集Java程序运行时信息的工具, 它可以帮助诊断问题或异常.

# 背景

分析Java程序问题的手段有很多, 从屌丝`System.out.print`, 到高富帅`YJP`, 再到神器`BTrace`.用好它们都能切实的解决问题. 

那么为什么会需要`HouseMD`呢? 主要是上述手段在用于高负载的服务器端`Java`程序诊断中, 都会有些弊端.

## 日志输出

`System.out.print`也好, 使用`logging`的`lib`也好, 这类日志输出的问题在于:

- 输出日志的点覆盖不全, 一旦变化, 则需要修改代码 -> 编译 -> 部署 -> 重启;
- 输出日志的过多带来的资源消耗在高负载场景下是很客观的, 同时造成分析的成本也高.

## Profiler

像`YJP`这类的`Profiler`功能强大, 界面华丽, 在单机开发环境中非常好用, 可惜:

- 服务器一般没有`GUI`, 不能再服务器上用;
- 服务器所在的环境, 可能要通过跳板机, 远程的方式也行不通;
- 要求`Java`程序启动时配置`javaagent`;
- 它带来的资源消耗也是不容忽视的.

## Btrace

非常强大, 非常灵活, 只是:

- 跟踪方法调用结束时, 抛异常的情况下, 可能会跟丢;
- 引入的增强字节码, 在`JVM`退出前会始终存在;
- 对于只要求打印个调用日志而言, 有点牛刀杀鸡的感觉. 

因此, 针对上面的这些问题, 可以大致归纳出适用于 **高负载服务器端Java程序** 诊断工具的特性要求有:

- 命令行接口, 能够方便在服务器环境中运行;
- 弱侵入, 目标`Java`程序无需任何修改, 不用重新部署或重启
- 有效控制给目标进程带来的资源消耗
- 不遗留任何"代码垃圾"等后遗症

# 特性

HouseMD满足上面提到的特性要求, 同时目前支持输出的Java程序运行时信息有:

- 进程相关
	- pid
 	- 运行的参数
  	- 启动时间
   	- 运行多久
- 环境相关
	- 环境变量(`System.getenv`)
 	- 系统属性(`System.getProperties`)
- 加载的类
	- 类名
 	- 类的来源路径
- 方法调用
	- 调用开始时间
 	- 调用耗时
  	- 调用线程名
    - 调用方法全名, 包名.类名.方法名
    - 调用参数
    - 调用返回或异常

上述信息会输出到一个文本文件中, 其内容部分样例如下:

	#Diagnosis report
	> created at Mon Apr 30 16:37:23 CST 2012

	##Summary
	
	        name = 2097@local
	        arguments = []
	        starTime = Mon Apr 30 16:37:18 CST 2012
	        upTime = 0 hours 0 minutes 0 seconds
	
	##Enviroment
	
	        SHELL = /bin/bash
	        GNOME_KEYRING_PID = 1276
	        ... 
	
	##Properties
	
	        java.io.tmpdir = /tmp
	        line.separator =
	
	        path.separator = :
	        sun.management.compiler = HotSpot Tiered Compilers
	        ...
	
	##Loaded classes: .*TraceTarget.*
	
	        TraceTarget -> file:/path/to/TraceTarget.class
	
	##Traces: .*TraceTarget.*
	
	        2012-04-30 16:37:28 0ms main TraceTarget.addOne 0 1
	        2012-04-30 16:37:28 0ms main TraceTarget.addOne 0 1
	        2012-04-30 16:37:29 0ms main TraceTarget.addOne 0 1
	        2012-04-30 16:37:29 0ms main TraceTarget.addOne 0 1
	        2012-04-30 16:37:30 0ms main TraceTarget.addOne 0 1
	        2012-04-30 16:37:30 0ms main TraceTarget.addOne 0 1

	Diagnosing ended by Timeout(3)


接下来, 就介绍如何把它用起来.

# 系统要求

- Java 6 +

# 安装与运行

## 一个命令行搞定

在`Linux`或`Unix`的系统下, 在要安装`HouseMD`的路径下, 运行:

	> curl https://raw.github.com/zhongl/HouseMD/master/bin/install | bash

等待一会儿, 此路径下会有一个名为`house`可执行的`shell`脚本和一个`jar`包, 运行:

	> house
	
出现`house`的命令行帮助信息, 则就说明安装成功!

若是其它内容,或是在`Windows`下, 请尝试下载安装

## 下载安装

手动安装也很简单, 点击[这里](https://github.com/downloads/zhongl/HouseMD/house-assembly-0.1.0.jar)下载可执行的`jar`文件, 运行它的话,就在命令行中执行:

	> java -jar house-assembly-0.1.0.jar

## 从源码中安装

通过源码安装之前, 请确保你安装了[git](http://www.git-scm.com/), 然后在命令行以此执行下面的命令

1. `git clone git@github.com:zhongl/HouseMD.git`
1. `./sbt assembly`

注意, 编译的过程一些外部依赖会被自动下载, 有可能网络不可访问而导致编译失败, 此需要需要一些走代理, 这里"内幕太恐怖, 不细说"!

# 使用

## 应用案例

	> house 1234 .*TraceTarget.*

> 跟踪进程ID为1234的Java程序, 输出类名含`TraceTarget`所有方法的调用信息

	> house -t 10 1234 .*TraceTarget.*
		
> 跟踪过程持续最多10秒, 超过10秒会自动结束, 默认是60秒

	> house -c 100 1234 .*TraceTarget.*

> 当被跟踪的方法调用超过100次的时候, 结束跟踪过程, 默认是1000. 

> -c和-t选项的目的是是为了控制跟踪造成的资源消耗, 这二者任意一个条件满足都会结束整个跟踪过程.

	> house -l .*TraceTarget 1234 .*TraceTarget.*
	
> 仅输出已TraceTarget结尾的类的加载信息

	> house -o /path/to/report.log 1234 .*TraceTarget.*

> 让诊断输出到文件/path/to/report.log(这里请使用绝对路径), 默认情况下输出到目标进程的启动目录下diagnosis.report文件里.

## 详细说明

在命令行下直接运行, 不输入任何参数, 你会看到输出的帮助信息, 如下:


	Usage: house [options] <pid> <method regex> [more method regex...]
	Options:
	  
	    -l, --loaded            regex pattern for loaded class filter
	                            Default: .+
            -c, --max-probe-count   max probe count for diagnosing last
	                            Default: 1000
	    -o, --output            output file pattern for diagnosis report
	                            Default: /path/to/diagnosis.report
	    -t, --timeout           seconds for diagnosing last
	                            Default: 60


## 方法调用信息的格式

	| 日期     | 时间   | 耗时 | 调用线程名 | 方法全名           | 参数 |返回值或异常
	2012-04-30 16:37:28 0ms    main         TraceTarget.addOne   0      1
	
- 一次调用输出一行
- 每行的分隔符是一个空格

更多信息还请参看源码吧!

# 参考

1. [YJP](http://www.yourkit.com/)
1. [BTrace](kenai.com/projects/btrace)
1. [jps](http://docs.oracle.com/javase/1.5.0/docs/tooldocs/share/jps.html)
1. [javaagent](http://docs.oracle.com/javase/6/docs/api/java/lang/instrument/package-summary.html)
1. [基于AOP的日志调试](http://www.tbdata.org/archives/492)
1. [动态跟踪Java](https://github.com/zhongl/atMonitor/wiki/Dynamic-Tracking-Java-Program)