# BunnyRedis环境下如何对Kafka进行配置

## 预备知识

希望你了解BunnyRedis的三种集群模式，分别是：

1. [仅bunny-redis多台集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-bunnyredis-cluster)
2. [Kafka broker多台集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-kafka-broker-cluster)
3. [Zookeeper多台集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-zookeeper-cluster)

## 1. Zookeeper配置

Kafka依赖Zookeeper。在Kafka的安装包里，已经自带了Zookeeper，而且启动Kafka前，必须先启动Zookeeper，那么我们需要配置Zookeeper吗？

好消息是：基本不用。如果需要，请看下面的帮助。

### 1.1 配置文件位置

如果要配置，需要修改配置文件config/zookeeper.properties。

### 1.2 dataDir

最大可能修改参数是dataDir，是Zookeeper在磁盘存放自己data和log的目录，缺省是：/tmp/zookeeper。

我一般不修改，因为Zookeeper写盘很少。

### 1.3 OS Swap是否开启

Zoookeeper文档里建议OS不开启Swap功能，但这是和bunny-redis的要求冲突的，BunnyRedis希望开启Swap功能。

如果Zookkeeper和bunny-redis运行在同一台机器上，那么请[开启OS Swap。](https://github.com/szstonelee/bunnyredis/wiki/Create-swap)

如果Zookeeperr和bunny-redis运行在不同机器上，那么Zookeeper机器可以关闭OS Swap。

### 1.4 单个Zookeeper进程

这是最简单的Zookeeper模式，整个集群只有Zookeeper一个进程，而Kafka和bunny-redis是多个。

除了上面的dataDir，其他建议不要改变，用缺省值。

这时，系统相对简单，只需要跳到后面的"Kafka配置"的相关操作即可。

### 1.5 多台集群Zookeeper

如果你希望BunnyRedis在Kafka broker多台集群的基础上（看本文后面关于Kafka broker的配置），你可以考虑让Zookeeper也是多台集群。

这样，bunny-redis、Kafka broker、Zookeeper，都是多台集群，整个系统会更健壮robust，没有单点故障Single Point of Failure。

请参考：[Zookeeper多机集群配置](https://github.com/szstonelee/bunnyredis/wiki/Zookeeper-cluster)

## 2. Kafka broker配置

### 2.1 Kafka broker配置文件

Kafka目录下的config/server.properties

### 2.2 zookeeper.connect

如果对于Kafka集群，你只使用了一台Zookeeper，那么你只需要修改
```
zookeeper.connect=<Your Zookeeper standalone server ip adresss>:2181
```

如果Zookeeper进程和Kafka一台机器，那么只要用缺省值
```
zookeeper.connect=localhost:2181
```

如果对于Kafka集群，你同时也使用了多台Zookeeper，那么相应地，请修改zookeeper.connect值。

详细请参考：[Kafka broker多机集群](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)

### 2.3 broker id

如果Kafka集群不只一台，需要修改broker.id。请给集群里的每一个Kafka一个唯一数字ID，比如：0，1，2，。。。（建议不用0，以区分缺省值，即单个Kafka broker）

如果只有一台，不用修改此值（保持原来的0）。

### 2.4 log.dirs

缺省是/tmp/kafka-logs，如果你希望Kafka写log到指定的盘和目录，请修改此值。

NOTE: 
1. Kafka工作目录里不允许有lost+found子目录，如果有，请删除之
2. Kafka工作目录不允许有多个Kafka进程共享用，即使用子目录分割也不行

### 2.5 Log Retention

这个是定义Kafka如何保留其log数据在磁盘的策略。

涉及两个参数，一个是log.retention.hours，一个是log.retention.bytes，只有一个有效，缺省是log.retention.hours有效，值是168，即7天后，Kafka将删除log。

**这是非常危险的！！！！**

我们知道，BunnyRedis是依靠Kafka存储所有的log的，如果log丢失了，也就意味你的数据丢失了（当然，对于正在运行的机器没有任何影响）。如果新启动的机器，将不可能参加到cluster，因为所有的机器的数据不统一，新加入的机器不能获得所有的log，因此也就不能获得所有的数据。如果全部停止bunny-redis，再全部重启，新的机器可以加入，但是，所有的机器的数据都丢失了被删除log所对应的数据。

所以，强烈建议你修改此值，使log.retention.bytes有效，并使log.retention.hours无效（设置为-1）。建议log.retention.bytes接近你可用磁盘的最大容量，如下
```
log.retention.hours=-1
log.retention.bytes=<你Kafka存储硬盘的可用最大容量，注意：不是磁盘的最大容量>
```

比如：Kafka log.dirs在一个专用磁盘，有1000G，那么log.retention.bytes可以设置为999G(999*2^30=1072668082176)，设置成990G可能更安全（因为Kafka中，log.segment.bytes还需要用一定额外的容量。我不知道Kafka具体的计算逻辑，而且Kafka检查磁盘容量是一个后台任务，根据log.retention.check.interval.ms这个参数定时检查）。另外，注意：很多磁盘的容量标签并不是真正可用值（比如：1G算1000000000，而不是2的30次方）

而log.segment.bytes参数，就用缺省值1G(1073741824)好了。

提示：[调试调试工具](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)里，有一个方法，可以不停机在线修改

### 2.6 listeners

如果集群是一台机器，不用修改。

如果是多台机器，也不要修改。

### 2.7 advertised.listeners

需要修改成下面的样式：(假设当前这个Kafka broker进程运行的机器的IP地址是：192.168.0.22)

```
advertised.listeners=PLAINTEXT://192.168.0.22:9092
```

如果你不改此值，而用默认值```#advertised.listeners=PLAINTEXT://your.host.name:9092```（NOTE: 有#这个comment符号）

那么，bunny-redis集群只能运行在和这个Kafka broker一个硬件机器上。

所以，强烈要求你修改**advertised.listeners**，加入你的机器的IP地址

### 2.8 num.partitions

这个不要改变，就是1，不管集群是几台机器。

对于常规的Kafka集群，为了load balance，一般设置topic的partition数目超过1，但是，对于BunnyRedis，partion number永远是1。

### 2.9 最后，如果你的Kafka broker是多机集群

在上面的基础之上，你还需要做更复杂的配置，详细参考：

[Kafka broker多机集群](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)






