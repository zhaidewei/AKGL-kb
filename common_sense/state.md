# state

一个系统在某一时刻，为了决定“下一步行为”，所依赖并持有的、可被读取的历史信息集合。

在某一时刻，系统内部所有会影响未来计算结果的可观察或不可观察数据的完整快照（snapshot）。

如果你 只知道当前输入，不知道过去，

但 系统的输出却会因为过去不同而不同，
→ 那么“过去留下来的东西”就是 state。


```python

# stateless
output = f(input)

# statefull
output = f(input, internal_state)
new_state = g(input, internal_state)
```

## 心智模型

过去对现在计算有影响的东西
