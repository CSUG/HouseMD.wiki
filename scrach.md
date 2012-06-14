# 简介

`HouseMD` 是一款非常敏捷的`Java`进程运行时的诊断调式命令行工具, 它具备安全易用高效的特点, 让它非常适合在要求严格的线上(生产)环境中使用. 

## 特性

- 交互式命令行
 - 支持`Tab`自动补全或候选列表
 - 支持命令历史;
- 查看加载类
 - 支持跟踪文件来源路径
 - 支持跟踪类加载器层次
- 跟踪方法
 - 支持类短名字(`SimpleName`)和方法名(可选)限定跟踪目标
 - 支持根据抽象类或借口来限定其实现类的跟踪目标
 - 支持实时显示跟踪目标的摘要统计
 - 支持输出跟踪目标调用日志文件输出
 - 支持输出跟踪目标调用栈文件输出


# 背景

分析`Java`程序问题的手段有很多, 从屌丝`System.out.print`, 到高富帅`YJP`, 再到神器`BTrace`.用好它们都能切实的解决问题. 

那么为什么会需要`HouseMD`呢? 主要是上述手段在用于高负载的服务器端`Java`程序诊断中, 都会有些弊端.

## 日志输出

`System.out.print`也好, 使用`logging`的`lib`也好, 这类日志输出的问题在于:

- 输出日志的点覆盖不全, 一旦变化, 则需要修改代码 -> 编译 -> 部署 -> 重启;
- 输出日志的过多带来的资源消耗在高负载场景下是很可观的, 同时造成分析的成本也高.

## Profiler

像`YJP`这类的`Profiler`功能强大, 界面华丽, 在单机开发环境中非常好用, 可惜:

- 服务器一般没有`GUI`, 不能再服务器上用;
- 服务器所在的环境, 可能要通过跳板机, 远程的方式也行不通;
- 要求`Java`程序启动时配置`javaagent`;
- 它带来的资源消耗也是不容忽视的;
- 用好它不容易, 学习成本有点高.

## BTrace

非常强大, 非常灵活, 只是:

- 引入的增强字节码, 在`JVM`退出前会始终存在;
- 对一些基于容器的应用支持不够好, 容易出现`ClassNotFoundException`;
- 很多看似强大的功能, 其实使用场景很少;
- 每当要改变跟踪对象的时候, 需要修改脚本, 很麻烦且易错.

因此, 针对上面的这些问题, 可以大致归纳出适用于 **高负载服务器端Java程序** 诊断工具的特性要求有:

- 命令行接口, 能够方便在服务器环境中运行;
- 支持常用诊断调式手段, 能够在其中快速来回切换;
- 容易定位跟踪目标, 且不易出错;
- 弱侵入, 目标`Java`程序无需任何修改, 不用重新部署或重启;
- 有效控制给目标进程带来的资源消耗;
- 不遗留任何"代码垃圾"等后遗症.

# 与`BTrace` 相比

- 仅一个`jar`包, 零依赖, 部署简单, 使用简单
- 

# 安装

# 使用

## show 

## loaded

## trace

# 参与贡献

## 对于Scala程序员

## 对于Java程序员

# 参考

1. [YJP](http://www.yourkit.com/)
1. [BTrace](kenai.com/projects/btrace)
1. [jps](http://docs.oracle.com/javase/1.5.0/docs/tooldocs/share/jps.html)
1. [javaagent](http://docs.oracle.com/javase/6/docs/api/java/lang/instrument/package-summary.html)
1. [基于AOP的日志调试](http://www.tbdata.org/archives/492)
1. [动态跟踪Java](https://github.com/zhongl/atMonitor/wiki/Dynamic-Tracking-Java-Program)
