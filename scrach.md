## 获取源码

1. [Foke](https://github.com/zhongl/HouseMD/fork)我的源码库
1. Fork 成功后, 从自己的库中克隆都本地(注意替换`$yourname`), `git clone https://github.com/$yourname/HouseMD.git housemd`

## 目录结构

- `src`              源代码目录(含单元测试代码)
- `acceptance-test`  验收测试代码目录
- `bin`              安装和运行脚本目录
- `project`          `SBT`构建脚本和插件配置目录
- `sbt`              `SBT`启动脚本

## 使用`SBT`

执行`./sbt`, 进入[SBT](https://github.com/harrah/xsbt/wiki)命令行.

> 注意, 第一次执行`./sbt`, 此脚本会自动下载`SBT`, 并启动它. 此后有一段较长时间的初始化, 以及下载依赖包的过程, 期间可能会因为`GFW`原因导致一些依赖无法下载, 请在`sbt`脚本文件中配置HTTP代理.

下面的命令全部是在进入`SBT`命令行之后执行的:

`> compile`

> 编译源码

`> test`

> 执行测试用例

`> assembly`

> 打包 

## 准备开发环境

`HouseMD`使用主要编程语言是[Scala](http://www.scala-lang.org)和[Java](http://www.java.com/), 下面是常用`IDE`准备说明, 若你喜欢的工具不在此列, 我表示很遗憾, 请咨询[Google](http://www.google.com): `scala $your_favorite_ide_or_editor`

### [IntelliJ IDEA](http://www.jetbrains.com/idea/) (推荐首选)

1. [下载]()`IDEA`的社区版(免费)
1. 启动`IDEA`, 选择菜单`File` -> `Settings` -> `Plugins` 中搜索并安装`Scala`插件
1. 在`SBT`的命令行下, 执行`gen-idea`, 便会生成`IDEA`的项目文件
1. 在`IDEA`中, 选择菜单`File` -> `Open Project` 打开项目, 既可开始为`HouseMD`贡献你的智慧了:)

### [eclipse](http://www.eclipse.org)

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