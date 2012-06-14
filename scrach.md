
***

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
- 查看环境变量和属性(`Comming soon`)

## 为什么要有`HouseMD`

[点击这里查看](why_housemd)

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
