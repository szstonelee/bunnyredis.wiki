Welcome to the BunnyRedis Wiki!

BunnyRedis简单说，是什么？

```
BunnyRedis is based on Redis and Kafka. It is a distributed Redis with storage and consistency.
```

简而言之，BunnyRedis是在Redis的源码上改的，并用到了Kafka，它主要为了下面几个目的：

1. Distributed: 即可以多台运行，这样，万一性能不够，可以scale-out，同时提高了HA -- High Availability
2. Storage: 支持磁盘存储，使得你可用的dataset超越内存的限制。可以有超过内存十倍或百倍的数据
3. Consistency: 它是强一致，即集群里的各个机器的数据都是完全一样的，即使你同时向几个bunny-redis node发出write的命令
4. Compatibility: 绝大部分Redis的数据结构(String,Hahs,List,Set,ZSet,Stream)都得以保留，并且主要的命令都是可以使用(包括Pipeline和Transaction)，如果访问是热数据的话（典型互联网访问模型），性能和Redis基本一样
5. Cost: 首先是磁盘替代内存，节省了大量的费用；其次是不用master/slave模式，从而浪费一半的机器，bunny-redis是multi-master模式；最后是不用云存储，从而节省后端的机器开销和相应的网络开销
6. Simplicity: 启停服务非常简单，运行执行文件或者ctrl-c(kill)进程即可。但毕竟是分布式系统，所以你需要熟悉后端Kafka的搭建，但一般而言，Kafka系统搭建成功，就很稳定以及很少改动。这时可以任意scale-out前面的bunny-redis
7. Multi-Pattern: 你可以用最少一台机器就搭建整个系统，也可以让一台机器作为Kafka后端，然后启动无数个前端bunny-redis进程，最后，想达到最高的HA，可以多台机器搭建Kafka集群（含Zookeeper集群），即没有任何一个点是单点故障（Single Point of Failure）
8. Extensibility: 你可以附加Envoy Proxy实现整个服务的自动故障监测和自动故障转移。同时用TwemProxy实现分片（shard）集群，即多个BunnyRedis集群统一对外服务

根据你的需要，请访问下面的连接，或者点击右边的Wiki目录菜单

# [Why BunnyRedis: 为什么要开发BunnyRedis](https://github.com/szstonelee/bunnyredis/wiki/Why-bunnyredis)
# [Quick Start: 快速下载和运行BunnyRedis](https://github.com/szstonelee/bunnyredis/wiki/Quick-start)
# [Performance: 性能测试和对比](https://github.com/szstonelee/bunnyredis/wiki/One-node-benchmark)
# [Manual: 操作手册](https://github.com/szstonelee/bunnyredis/wiki/How-config-kafka)
# [如何优化BunnyRedis的运行](https://github.com/szstonelee/bunnyredis/wiki/Prevent-oom)
# [其他相关资料](https://github.com/szstonelee/bunnyredis/wiki/Build-from-source)