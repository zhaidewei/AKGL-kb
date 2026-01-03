
是一个java的interface

Serializable 的作用是：让一个 Java 对象“能被打包成字节，再还原回来”。

对象 = 内存里的“活物”
Serializable = 允许你把它拍照存档（写成字节流），之后还能复活（从字节流还原）

JVM 在背后做了什么（核心机制）
当你序列化一个对象时：
JVM 遍历对象的 字段
把字段值写成 字节流
如果字段本身也是对象：

必须 也实现 Serializable
否则失败
反序列化时：

JVM 从字节流中
不走构造函数
直接在内存中“重建”对象结构
这一点非常重要（后面会用到）。

对象要不要离开 JVM 内存？

1️⃣ 网络传输
RPC（早期 Java RMI）
Spark / Flink 任务下发
分布式系统中对象在进程间传输

2️⃣ 持久化
对象写入文件
对象存到缓存（Redis / 本地磁盘）
Session 持久化（Tomcat）

The serialization interface has no methods or fields and serves only to identify the semantics of being serializable.

During deserialization, the fields of non-serializable classes will be initialized using the public or protected no-arg constructor of the class. A no-arg constructor must be accessible to the subclass that is serializable. The fields of serializable subclasses will be restored from the stream.
