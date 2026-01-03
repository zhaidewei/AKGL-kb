从 JVM / 设计角度看：

interface 用来分离「使用者关心的能力」和「实现者的具体做法」
换个说法: interface 是 “对外承诺”, class 是 “内部实现”

interface 不能有实例，只能被实现。

```java
Runnable r = new Runnable(); // ❌ 不允许

class MyTask implements Runnable {
    public void run() {
        ...
    }
}
```

自己总结：

把一类方法集合的名字打包，装进一个模版，所有实现这个模版的 class里都要定义这类方法的实现，这就是java的interface

java里一个class可以继承一个父class，但是可以implyment多个interface
