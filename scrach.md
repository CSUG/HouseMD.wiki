## 开发指南

### 使用`SBT`构建打包

1. [Foke](https://github.com/zhongl/HouseMD/fork)我的源码库
1. 克隆源代码库至本地
1. 执行`./sbt`, 进入[SBT](https://github.com/harrah/xsbt/wiki)命令行
1. 执行`assembly`

> 注意, 第一次执行`./sbt`, 此脚本会自动下载`SBT`, 并启动它. 此后有一段较长时间的初始化, 以及下载依赖包的过程, 期间可能会因为`GFW`原因导致一些依赖无法下载, 请为`SBT`设置[HTTP代理](https://github.com/harrah/xsbt/wiki/Setup-Notes).

### 运行测试

在`SBT`命令下, 执行`test`之后, 便会启动单元测试, 它们覆盖了所有`HouseMD`的特性, 在后续的开发中, 请多多参考它们, 编写好自己的单元测试.

另外, 源码根目录下有个名为`acceptence-test`的目录, 这里仅有一个用`Java`编写的测试范例, 目前用于人肉测试(期待牛人自动化这一个过程), 大致的步骤是:

1. 编译, `javac TraceTarget.java`;
1. 运行, `java TraceTarget`;
1. 通过`jps`或`ps`得到`PID`, 启动`HouseMD`执行各种测试用例.

### 结构

### 对于Scala程序员

### 对于Java程序员

# 参考资料

1. [BTrace](kenai.com/projects/btrace)
1. [javaagent](http://docs.oracle.com/javase/6/docs/api/java/lang/instrument/package-summary.html)
1. [动态跟踪Java](https://github.com/zhongl/atMonitor/wiki/Dynamic-Tracking-Java-Program)