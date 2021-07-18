# 和Redis对于写Write的性能对比

## trade off

BunnyRedis为了实现强一致，是牺牲了写作为代价。不像Redis直接操作内存，BunnyRedis需要在整个集群里作强同步（依赖Kafka），因此有大量的消耗在同步和集群通信上。

不过，一般情况下，写在整个互联网应用中比例相对较小（一般认为低于10%）。所以希望这个trade off是值得的。

但带来一个好处是：bunny-redis集群是master-master模式，即任何一个node都可以随意读写，不受约束，同时数据针对写是强一致的。

## 测试环境

基于Zookeeper和Kafka broker都是三个节点的集群，同时bunny-redis也是三节点集群。Kafka和bunny-redis都装在同一机器上。client均连接本地ip，避免round trip的影响。

测试是用的ycsb的标准数据，Key是Hash类型，每个Hash有10个field，每个value是1000字节，在Server端用ziplist数据结果存储，每次修改都改整个key。

集群的搭建，请参考：

[如何安装Zookeeper集群](https://github.com/szstonelee/bunnyredis/wiki/Zookeeper-cluster)

[如何安装Kafka broder集群](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)

机器配置：内存7.6G，2vCPU(Intel Cascade Lake 3.0GHz), CentOS(7 or 8)，本地双SSD，每个SSD 50G（实际使用，一个SSD存Kafka Log，一个存RocksDB数据）。网络是千兆网卡，云服务划分成一个本地网段。

同时，用ycsb只测试write（update，无读read，而且只基于内存），[请参考ycsb的安装和相关说明](https://github.com/szstonelee/bunnyredis/wiki/Install-ycsb)

基于内存是因为大部分的Redis write命令不会涉及读盘，比如set命令。但是，如果使用append这样的命令，如果全部涉及读盘（但实际涉及热数据，这种概率并不高），性能降低可以想象是指数级的。

## BunnyRedis的write的Benchmark数据

### 单机write

| 线程数(客户端并发数) | Throughput(key) | Throughput(if field) | P95(us) for key | P99(us) for key |
| -- | -- | -- | -- | -- |
| 1 | 1133 | 11330 | 1330 | 1514 |
| 2 | 1829 | 18290 | 1520 | 1829 |
| 4 | 2024 | 20240 | 2769 | 3231 |
| 8 | 4515 | 45150 | 2471 | 2863 |
| 16 | 11286 | 112860 | 1772 | 2613 |
| 32 | 20885 | 208850 | 2121 | 3287 |
| 64 | 33134 | 331340 | 2937 | 4891 |
| 128 | 38417 | 384170 | 4959 | 10911 |

### 双机同时write

作为一个有趣的实验，在两台机器上同时write，看结果如何

| 一机线程数<br>(客户端并发数) | 两台之和<br>Throughput(key) | 两台之和<br>Throughput(if field) | 最糟那台<br>P95(us) for key | 最糟那台<br>P99(us) for key |
| -- | -- | -- | -- | -- |
| 4 | 2556 | 25560 | 4085 | 4519 |
| 8 | 7640 | 76400 | 3035 | 3619 |
| 16 | 17742 | 177420 | 2305 | 2781 |
| 32 | 31702 | 317020 | 2471 | 2963 |
| 64 | 53566 | 535660 | 2861 | 3447 |

NOTE: 线程128，ycsb会timeout，因为latency超过ycsb的Jedis的timeout限定（如果会修改源码，就可以测试，可惜我不会）

从上面两个数据结果对比看，BunnyRedis对于write，多机性能更好（但不是double，增加20%-100%），这是个好事，说明，集群对于write也是有帮助(一定程度的scale-out)，至于瓶颈，最后应该是Kafka的最大吞吐量，可惜我测不出来。

## Real Redis的数据及对比

| 线程数(客户端并发数) | Throughput(key) | Throughput(if field) | P95(us) for key | P99(us) for key |
| -- | -- | -- | -- | -- |
| 1 | 38310 | 38310 | 30 | 35 |
| 2 | 96525 | 965250 | 28 | 41 |
| 4 | 109565 | 1095650 | 53 | 74 |
| 8 | 118329 | 1183290 | 100 | 285 |
| 16 | 121669 | 1216690 | 224 | 1051 |
| 32 | 125219 | 1252190 | 821 | 1314 |
| 64 | 121477 | 1214770 | 1434 | 2335 |
| 128 | 125156 | 1251560 | 2665 | 5779 |

分析：

1. Real Redis只要达到2个线程以上，基本接近，然后（16线程后）较稳定地定在最大值120K。Real Redis多连接和单连接比，提升倍数到3倍，而BunnyRedis这个倍数是30多倍，即BunnyRedis更希望多连接（不过这也更符合集群的应用）
2. BunnyRedis和Real Redis相比，如果是单机，BunnyRedis只能到其30%左右，而双机，BunnyRedis不到其50%。即Real Redis在write上，是BunnyRedis的2倍或3倍的优势。这是BunnyRedis形成集群的牺牲。（但注意：下面有一个优化，可以让BunnyRedis没有差这么多，大家达到几乎同一个数量级）
3. 从Latency看，Real Redis可以很容易达到小于1ms，因为只有本地的连接（即使用网络，也很容易达到这个指标，网络不过增加200us的round trip）。而BunnyRedis普遍超过1ms，因为BunnyRedis需要和Kafka通信（尽管Kafka其中一个node是安装在本地，但集群Kafka之间需要大量的网络通信）
4. 但是不管如何，对于write，BunnyRedis不可能做到像read那样简单scale-out。首先，2台机器相对于1台机器，不是倍数的增加；其次，write有一个最高瓶颈，就是Kafka最后的吞吐量，不过从上面的测试室可以估计，这个吞吐量不低。

## 提高BunnyRedis的Write Throughput的技巧

有没有办法提高，有！

参考：[用Pipeline和Transaction提高读写](https://github.com/szstonelee/bunnyredis/wiki/Improve-by-pipeline-transaction)

你会发现，用了Pipeline和Transaction的优化工具，BunnyRedis的表现，对于写Write，也是和Redis一个等级。