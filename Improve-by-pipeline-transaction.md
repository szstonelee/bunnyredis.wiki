# 通过Pipeline和Transaction提高BunnyRedis的Throughput

## Pipeline和Transaction对于读写不同的帮助原理

我们知道，[在Redis里，可以通过Pipeline提高throughput](https://redis.io/topics/pipelining)，相当原来只处理一个动作或命令（single operation），现在集合成一批动作（batch operations），从而节省服务器调度的时间，以及网络通信的成本（Round Trip少了，同时大包比小包对于TCP/IP更有效）。

对于BunnyRedis，可以用Pipeline加速读read，但对于write不可以。为什么？

因为读，BunnyRedis和Redis的处理方式一样，也是批处理。但如果涉及写write，由于写是需要Kafka来集群通信的，所以效果不大。

对于写write，有另外一个工具，可以提高BunnyRedis的throughtput，就是[Redis Transaction](https://redis.io/topics/transactions)。这个Transaction，在BunnyRedis，相当于将动作打包（即多个operation编程一条Kafka log message），中间不可以被其他写动作插入，这样的效果，就和Pipeline对于读是一样的。

## 测试工具

由于ycsb不支持
