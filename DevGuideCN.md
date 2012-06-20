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

更多`SBT`的使用请细看[官方文档](https://github.com/harrah/xsbt/wiki)

## 准备开发环境

`HouseMD`使用主要编程语言是[Scala](http://www.scala-lang.org)和[Java](http://www.java.com/), 下面是常用`IDE`准备说明, 若你喜欢的工具不在此列, 我表示很遗憾, 请咨询[Google](http://www.google.com): `scala $your_favorite_ide_or_editor`

### [IntelliJ IDEA](http://www.jetbrains.com/idea/) (推荐首选)

1. [下载](http://www.jetbrains.com/idea/download/)`IDEA`的社区版(免费)
1. 启动`IDEA`, 选择菜单`File` -> `Settings` -> `Plugins` 中搜索并安装`Scala`插件
1. 在`SBT`的命令行下, 执行`gen-idea`, 便会生成`IDEA`的项目文件
1. 在`IDEA`中, 选择菜单`File` -> `Open Project` 打开项目, 马上开始为`HouseMD`贡献你的智慧吧:)

### [Scala-IDE for Eclipse](http://www.scala-ide.org)

1. 不多废话, 请参考[官方文档](http://scala-ide.org/docs/user/gettingstarted.html)安装配置
1. 在`SBT`的命令行下, 执行`eclipse`, 便会生成`Eclipse`的项目文件
1. 在`Eclipse`中打开项目, 马上开始为`HouseMD`贡献你的智慧吧:)

> 注意, 有可能打开项目后你发现`.java`的文件会有编译错误提示, 也许`Scala-IDE`目前对`Scala project`中混合有`.java`文件的支持不是很好, 这个是可以忽略的, 因为只需要用`SBT`进行编译构建就可以了. 

> 如果你知道怎么解决请[邮件](mailto:zhong.lunfu@gmail.com)告诉我, 谢谢

## 贡献什么

原则上, 只要是对`HouseMD`有帮助的都可以, 例如但不限于:

- 解决已有的[Issue](../issues)
- 提交新的[Issue](../issues/new), 功能特性, 改进, 缺陷都可以
- 新增或修订[Wiki](./)页
- 分享`HouseMD`的使用和开发经验技巧, 记得[邮件](mailto:zhong.lunfu@gmail.com)告诉我链接, 我会放到[Wiki Home](./)让更多人知道

## 提交贡献

提交你的贡献之前, 请做到下面几点小小的要求:

1. 请确保你的贡献有相应的[Issue](../issues), 这样方便大家了解贡献的上下文背景, 甚至一同参与讨论
1. 提交中必须含有相应的单元测试代码, 单元测试代码应能清晰的说明且验证你提供了哪些特性上的变化
 - 强烈建议参考`HouseMD`已有的[测试用例](../blob/master/src/test/scala/com/github/zhongl/housemd), 采用`FunSpec`风格能够更容易的清晰表达其意图.
1. 提交之前, 请确保单元测试全部通过

在你的代码提交到你的github上(获取源代码时Fork产生的库)后, 请点击`Pull Request`向我发起请求, 并在提交的表单中清晰描述你的提交目的和变化要点, Github会自动邮件通知我, 随后我会第一时间处理. 更多操作帮助请见[Using Pull Request](https://help.github.com/articles/using-pull-requests).


## 扩展指令的建议

没有比新增一些更酷的指令, 更让人兴奋的啦~

### 用Scala编写

请参考代码:

1. [loaded](../blob/master/src/main/scala/com/github/zhongl/housemd/command/Loaded.scala)
1. [trace](../blob/master/src/main/scala/com/github/zhongl/housemd/command/Trace.scala)

### 用Java编写

请参考代码:

1. [env](../blob/master/src/main/java/com/github/zhongl/housemd/command/Env.java)
1. [inspect](../blob/master/src/main/java/com/github/zhongl/housemd/command/Inspect.java)

新增的指令需在[House](../blob/master/src/main/scala/com/github/zhongl/housemd/house/House.scala)第`55`行中增加以下, 现在方式有点土, 欢迎高手来改进[它](../issues/51).

更多相关疑问请提交[Issue](../issues/new), 我们一起来讨论:)

# 参考资料

1. [BTrace](kenai.com/projects/btrace)
1. [javaagent](http://docs.oracle.com/javase/6/docs/api/java/lang/instrument/package-summary.html)
1. [动态跟踪Java](https://github.com/zhongl/atMonitor/wiki/Dynamic-Tracking-Java-Program)