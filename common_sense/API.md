怎么理解 “DataStream API”里的API?

在我的传统理解里，API的呼叫者和使用者是分离的，在Flink 这个context下，使用API这个词有些冲突。

补充一个理解，把API看作是方法的集合。

Flink允许你定义一个datastream class的object，它自带的methods的集合就是一个API

```java

DataStream<String> text = env.fromElements("hello world", "hello flink");

        // API调用：flatMap转换
        DataStream<String> words = text.flatMap(new FlatMapFunction<String, String>() {
            public void flatMap(String value, Collector<String> out) {
                for (String word : value.split(" ")) {
                    out.collect(word);
```
