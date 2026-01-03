# State

## 源代码

<https://github.com/apache/flink/blob/master/flink-core-api/src/main/java/org/apache/flink/api/common/state/State.java>

位置 `org.apache.flink.api.common.state`

State 作为父接口，定义了一个释放方法，`void clear();` 其他操作是子类特有的，又它们自己定义。

ValueState：实现，Value和Update这两个方法
ListState
MapState：MapState定义了一些需要实现的字典类方法
ReducingState： 把“状态更新逻辑”交给框架，而不是用户手写
MergingState：和window merge 有关
AggregatingState： 内部抽象，用户一般不直接使用
AppendingState
BroadcastState：State 家族里唯一“非 key 维度”的存在。

## 官方定义

State 是 Flink Runtime 托管的、与算子逻辑绑定的、跨事件存在的数据模型

## 心智模型

ProcessFunction 负责一条一条的处理数据，其本身是无状态的，无记忆的，但是有些处理是需要依赖状态的，比如聚合，去重，会话，窗口等。

所以，ProcessFunction自己负责逻辑，记忆交给State，定时器交给Timer

三者配合，

State 里存的“值”必须能被 Flink 序列化；
State 本身（ValueState / MapState 等）不是你序列化的对象，它们是一些接口

一个值是否适合放在State里：
1 如果作业失败重启，这个值应该回到过去，还是丢掉？
应该回到过去 → State
丢掉也没关系 → 不要用 State

2 如果这个值包含外部副作用（连接、client、线程），
即使“想恢复”，也 不应该是 State
