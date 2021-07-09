# BunnyRedis环境下如何对Kafka进行配置

## Zookeeper配置

Kafka依赖Zookeeper。在Kafka的安装包里，已经自带了Zookeeper，而且启动Kafka前，必须先启动Zookeeper，那么我们需要配置Zookeeper吗？

好消息是：基本不用。如果需要，请看下面的帮助。

### 配置文件位置

如果要配置，需要修改配置文件config/zookeeper.properties。

### dataDir

最大可能修改参数是dataDir，是Zookeeper在磁盘存放自己data和log的目录，缺省是：/tmp/zookeeper。

我一般不修改，因为Zookeeper写盘很少。

### OS Swap是否开启

Zoookeeper文档里建议OS不开启Swap功能，但这是和bunny-redis的要求冲突的，BunnyRedis希望开启Swap功能。

如果Zookkeeper和bunny-redis运行在同一台机器上，那么请[开启OS Swap。](https://github.com/szstonelee/bunnyredis/wiki/Create-swap)

如果Zookeeperr和bunny-redis运行在不同机器上，那么Zookeeper机器可以关闭OS Swap。

### 单台（Standalone mode）Zookeeper server

这是最简单的Zookeeper模式，整个集群只有Zookeeper一个进程，而Kafka和bunny-redis是多个。

除了上面的dataDir，其他建议不要改变，用缺省值。

这时，系统相对简单，只需要跳到后面的"Kafka配置"的相关操作即可。

### 多台（replicated mode）Zookeeper cluster

你可以像上面那样，只在一台机器上部署Zookeeper，然后几台机器部署Kafka，即几个Kafka进程依赖一个Zookeeper进程形成cluster，但这不是一个好的生产环境的解决方案。既然你已经有多台机器部署cluster，那么最好每台机器上都有Kafka和Zookeeper，让Kafka进程和Zookeeper进程都是多个且一起形成cluster，这样，整个系统会更健壮robust。

[详细参考请点击这里。](https://github.com/szstonelee/bunnyredis/wiki/Zookeeper-cluster)

## Kafka配置

Kafka目录下的config/server.properties

### zookeeper.connect

如果对于Kafka集群，你只使用了一台Zookeeper（standalone mode），那么你只需要修改
```
zookeeper.connect=<Your Zookeeper standalone server ip adresss>:2181
```

如果Zookeeper进程和Kafka一台机器，那么只要用缺省值
```
zookeeper.connect=localhost:2181
```

如果对于Kafka集群，你同时也使用了多台Zookeeper（replicated mode），那么相应地，请修改zookeeper.connect值。

一般而言，当Zookeeper也使用集群replicated mode时，Zookeeper和Kafka进程都在同一机器上，那么只需要简单地
```
zookeeper.connect=localhost:2181
```

### broker id

如果Kafka集群不只一台，需要修改broker.id。请给集群里的每一个Kafka一个唯一数字ID，比如：0，1，2，。。。

如果只有一台，不用修改此值。

### log.dirs

缺省是/tmp/kafka-logs，如果你希望Kafka写log到指定的盘和目录，请修改此值。

NOTE: kafka目录里不允许有lost+found子目录，如果有，请删除之

### Log Retention

这个是定义Kafka如何保留其log数据在磁盘的策略。

涉及两个参数，一个是log.retention.hours，一个是log.retention.bytes，只有一个有效，缺省是log.retention.hours有效，值是168，即7天后，Kafka将删除log。

**这是非常危险的！！！！**

我们知道，BunnyRedis是依靠Kafka存储所有的log的，如果log丢失了，也就意味你的数据丢失了（当然，对于正在运行的机器没有任何影响）。如果新启动的机器，将不可能参加到cluster，因为所有的机器的数据不统一，新加入的机器不能获得所有的log，因此也就不能获得所有的数据。如果全部停止bunny-redis，再全部重启，新的机器可以加入，但是，所有的机器的数据都丢失了被删除log所对应的数据。

所以，强烈建议你修改此值，使log.retention.bytes有效，并使log.retention.bytes接近你可用磁盘的最大容量，如下
```
#log.retention.hours=168
log.retention.bytes=<你Kafka存储硬盘的可用最大容量，注意：不是磁盘的最大容量>
```

比如：Kafka log.dirs在一个专用磁盘，有1000G，那么log.retention.bytes可以设置为999G(999*2^30=1072668082176)，设置成990G可能更安全（因为我不知道Kafka的计算逻辑，而且Kafka检查磁盘容量是一个后台任务，根据log.retention.check.interval.ms这个参数定时检查）。另外，注意：很多磁盘的容量标签并不是真正可用值（比如：1G算1000000000，而不是2的30次方）

而log.segment.bytes参数，就用缺省值1G(1073741824)好了。

### listeners

如果集群是一台机器，不用修改。

如果是多台机器，需要修改掉注释，让其他机器的client（也就是bunny-redis）能够连接过来，有点类似BunnyRedis的bind参数。

```
listeners=PLAINTEXT://:9092
```

### num.partitions

这个不要改变，就是1。

对于常规的Kafka集群，为了load balance，一般设置topic的partition数目超过1，但是，对于BunnyRedis，partion number永远是1。

### replaction factor

如果你是三台机器做Kafka集群，请修改下面的值等于3，否则用缺省值1

```
offsets.topic.replication.factor=3
transaction.state.log.replication.facto=3
transaction.state.log.min.isr=3
```






