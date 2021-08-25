# BunnyRedis的架构

## BunnyRedis解决的问题

请参考[Why BunnyRedis: 为什么开发BunnyRedis](https://github.com/szstonelee/bunnyredis/wiki/Why-redis-limited-to-mem)

## 图示

BunnyRedis是基于Redis源码改造，但由于涉及集群和磁盘，所以要复杂一些。下图是基本结构

```
                             ** Your Redis Clients **

*****************************                          *****************************            
* bunny-redis 1 (local SSD) *           。。。          * bunny-redis n (local SSD) *
*****************************                          *****************************

                              **********************
                              *  Kafka (Zookeeper) *
                              **********************
```

BunnyRedis大的方面可以分两层：

1. 第一层：bunny-redis集群。它兼容Redis协议，因此你原来的Redis client不用发生任何改变
2. 第二层：Kafka。可以单机，也可以多机集群。如果细分，Kafka可再分两层。Kafka broker和内部Zookeeper

## 一致性原理 Half Master/Master

在[Redis的一致性问题](https://github.com/szstonelee/bunnyredis/wiki/Why-redis-consistency-problem)分析里，有详细的是说明，这里只是重复一个引用。

```
即你的整个集群cluster系统里，必须至少有一个组件（一般是底层组件）不采用master/master模式，
从而保证一致性。

但是其他依赖这个底层集群组件的上层集群组件，可以用master/master模式，
从而可以达到整个系统的强一致，同时获得master/master的好处。
```

## bunny-redis是多机集群的（cluster）

bunny-redis服务进程，可以有任意多个，并且任意启停。

启动很简单，在一台机器上，带上正确的Kafka的Zookeeper参数。具体请参考：[如何启动bunny-redis](https://github.com/szstonelee/bunnyredis/wiki/BunnyRedis-startup)

停止也很简单，随时ctrl-c，或者kill。不会有数据丢失的风险。因为历史write数据都在Kakfa的log里面。但停止bunny-redis可能会影响对应的Redis client。但可以用Envoy Proxy来实现基于客户端的自动故障转移，即Client Auto Failover。

## bunny-redis依赖Kafka(Zookeeper)

bunny-redis启动时，必须找到Kakka对应的Zookeeper参数，

BunnyRedis将Log（只有write，不含read）存在Kafka里，并通过Kafka让bunny-redis形成集群。

## bunny-redis需要本地磁盘

BunnyRedis用RocksDB库访问磁盘并存储数据。

建议对bunny-redis用SSD，因为HDD太慢不适合BunnyRedis所需要的速度。

如果Kafka安装在其他机器上，Kafka使用HDD是个省钱同时不牺牲太大性能的好的解决方案。

可以用网络或云盘来虚拟化，让RocksDB以为这些盘是本地磁盘。但这会增加网络开销（同时带来latency的增大）。而且，我自己的个人体验，云盘有时会被写死（应该是云盘的性能和稳定性比不上本地磁盘）。

所以不推荐网络盘，还是本地SSD盘最好。SSD也不需要特别高端的，除非你的应用有大量写或者读盘概率很高，常规SSD就足够了，因为BunnyRedis像Redis一样，大部分读取都是基于内存，速度足够快了。

## bunny-redis只存value在磁盘

bunny-redis的key都在内存，如果内存装得下，那么对应的value都在内存。

但如果内存使用超过一定的限度（请参考：[BunnRedis里的bunnymem](https://github.com/szstonelee/bunnyredis/wiki/Config-bunnymem)），那么根据LRU算法，将老的value存入磁盘，以腾出内存空间。未来，万一需要读写这个key对应的value，会再次从磁盘读出。

所以，BunnyRedis有一个假定：就是你的dataset的所有的key应该被bunny-redis的内存完全容纳。

由于一般key都较小，比如key是平均100个字节，那么1G的内存可存放10个Million的Key。1TB的内存，可以容纳10个G的key。

如果你进一步用Hash的方式存放field，并且Hash是用ziplist数据结构，将可以存放的更多的键值（准确地说是field）。假设ziplist的设置是一个Hash key可以存放10个field，相当于又增加了10倍的field容量。详细可参考：[BunnyRedis里的ziplist](https://github.com/szstonelee/bunnyredis/wiki/Config-ziplist)

注意：

BunnyRedis，只对两种数据结构存盘，一个是string（也含Geo，Bitmap，HyperLogLog，因为它们的内部数据结构都是string），一个是Hash。

Hash存盘策略又细分两种，一种是上面的ziplist，另外一种是大Hash。具体可以参考[BunnyRedis中Hash的存盘策略](https://github.com/szstonelee/bunnyredis/wiki/Hash-storage)

其他数据结构，如String是数字，List，Set，Sorted Set(Zset)，Stream，bunny-redis不存盘。但是：整个相关的log会存储在Kafka里，所以这些数据结构所对应的数据，即使全部bunny-redis掉电，也不会丢失。

而且，一般而言，List，Sorted Set，Stream，都应该说是操作很频繁的数据结构，存盘对于性能的影响太大。对于足够旧的数据，建议你主动删除。

## BunnyRedis的性能

BunnyRedis，通过value存放在磁盘，可以让你的dataset的大小，远远超过内存的限制。假设value和key的大小比是10:1，那么实际你的dataset可以超过内存的容量的10倍。

对于常规的应用，数据有热冷之分。如果经常访问的数据可以被内存容纳，那么实际我们的访问大部分还是发生在内存，这时，BunnyRedis的性能和Redis几乎相当。就是一台机器，read的throughput是百Kps，而对应的P99 latency少于1ms。而且因为BunnyRedis是集群的，如果你假设10台机器到集群，那么相应地，读的throughput也扩大十倍，而且latency没有变化，这就是比较好的scale out。

详细可参考：[性能评测](https://github.com/szstonelee/bunnyredis/wiki/One-node-benchmark)

但是，这是有代价的（trade off）。相比Redis，写的throughput和latency都有不足。可参考[和Redis写的性能对比](https://github.com/szstonelee/bunnyredis/wiki/Compare-write)。但由于常规应用读多写少，这种场景下，BunnyRedis是比较适合的。

## BunnyRedis的三种集群模式

BunnyRedis可以灵活地组建不同模式的集群，最少一台机器即可运行这个系统。

请参考：
1. [仅有bunny-redis是多个集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-bunnyredis-cluster)
2. [Kafka broker也是多个集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-kafka-broker-cluster)
3. [Zookeeper最后也是多个集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-zookeeper-cluster)

## BunnyRedis支持的其他架构模式

1. [异地多活和多机房](https://github.com/szstonelee/bunnyredis/wiki/Architecture-geo)
2. [对接异构数据库]((https://github.com/szstonelee/bunnyredis/wiki/Architecture-other-db)
3. [负载平衡和自动恢复](https://github.com/szstonelee/bunnyredis/wiki/Architecture-balance-failover)