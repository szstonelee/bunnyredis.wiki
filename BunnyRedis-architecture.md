# BunnyRedis的架构

## 图示

BunnyRedis是基于Redis源码改造，但由于涉及集群和磁盘，所以要复杂一些。下图是基本结构

```
                             ** Your Redis Clients **

****************************                          ****************************            
* BunnyRedis 1 (local SSD) *           。。。          * BunnyRedis n (local SSD) *
****************************                          ****************************

                                   *************
                                   *   Kafka   *
                                   *************
```

## BunnyRedis是集群的（cluster）

BunnyRedis，可以任意多个。

你也可以随时启停。只要不影响访问它的Redis Clients。

启动很简单，在一台机器上，配置好Kafka的Zookeeper参数。

停止也很简单，随时ctrl-c，或者kill。不会有数据丢失的风险。

## BunnyRedis依赖Kafka

BunnyRedis启动时，必须找到Kakka对应的Zookeeper参数，缺省是：```--zk 127.0.0.1:2181```。即假设Kafka是安装在本地。

BunnyRedis将Log（只有write，不含read）存在Kafka里，并通过Kafka来形成集群。

## BunnyRedis需要本地磁盘

BunnyRedis用RocksDB库访问磁盘并存储数据。

建议用SSD，因为HDD太慢不适合BunnyRedis所需要的速度。如果Kafka安装在其他机器上，Kafka使用HDD是个省钱同时不牺牲性能的好的解决方案。

可以用网络或云盘来虚拟化，让RocksDB以为这些盘是本地磁盘。但这会增加网络开销（同时带来latency的增大）。而且，我自己的个人体验，云盘有时会被写死。所以不推荐网络盘，还是本地SSD盘最好。SSD也不需要特别高端的，除非你的应用有大量写或者读盘概率很高，常规SSD就足够了，因为BunnyRedis像Redis一样，大部分读取都是基于内存，速度足够快了。