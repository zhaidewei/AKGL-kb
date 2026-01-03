
需要数据类型T，需要一个Environment，需要Transformation，想象成Spark里的DataFrame

传送带模型


DataStream 是不可变的。这意味着：每次对 DataStream 进行转换操作（如 map、filter），都会产生一个新的 DataStream 对象，原来的 DataStream 保持不变。
