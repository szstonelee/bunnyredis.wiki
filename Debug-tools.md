
## 检查那个Kafka broker是Leader and replacation factor

```
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic redisStreamWrite
```

如果Leader是None，这说明Kafka整个集群出了问题. Isr是当前Kafka broker集群有效的node（注意：刚启动的Kafka broker可能需要时间同步数据才能加入到集群，请耐心等待一点时间）

如果你的kafka broker不只一个，比如有3个正在运行，那么你应该看到输出中```ReplicationFactor: 3```。否则，请用下面的在线修改调整。

## 在线修改redisStreamWrite的replication factor

如果你启动bunny-redis，它提示失败信息如下

```
Kafka cluster(broker) have more than 1 nodes but topic redisStreamWrite replication factor = 1 is too low! Please reference the WIKI (check github.com/szstonelee/bunnyredis/wiki/Debug-tools) to increase the replication factor of redisStreamWrite.
```

这时，你需要做下面的操作才能让bunny-redis重新跑起来

创建一个全新的空文件名：increase-replication-factor.json

在文件里加入下面的内容，假设你有3台Kafka Brokder，broker id分别是1，2，3，

```
{"version":1,
  "partitions":[
     {"topic":"redisStreamWrite","partition":0,"replicas":[1,2,3]}
]}
```

存盘后执行下面的命令，注意：这几个Kafka broker必须都活着在线，否则会执行失败
```
bin/kafka-reassign-partitions.sh --zookeeper localhost:2181 --reassignment-json-file increase-replication-factor.json --execute
```

然后做检查check
```
bin/kafka-topics.sh --zookeeper localhost:2181 --topic redisStreamWrite --describe
```

如果你看到输出中ReplicationFactor是3，且Isr是三个，那么说明你整个操作是正确的。

如果你的bunny-redis之前执行失败，再次启动bunn-redis就可以看到其正常运行

你也可以清除所有Kafka数据的基础上，让replication factor改为大于1的值，请参考下面的说明

### 在线清除所有的数据（无需重装Kafka系统）

如果你想清除所有bunny-redis的运行的数据（但不用重装Zookeeper和Kafka broker，如果它们的配置是正确的话），请做如下操作

首先停止所有的bunny-redis，这样不会有新数据进入到系统，然后让整个Kafka系统都运行正常，即所有的Kafka broker都在正常运行。

然后执行下面的命令
```
bin/kafka-topics.sh --zookeeper localhost:2181 --delete --topic redisStreamWrite
```

接着你需要根据你的Kafka broker的数量决定：

如果你只有一台Kafka broker，请设置replication-factor为1，执行
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic redisStreamWrite
```

如果你有三台Kafka brooker，请设置replication-factor为3，执行
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 --topic redisStreamWrite
```

然后check
```
bin/kafka-topics.sh --zookeeper localhost:2181 --topic redisStreamWrite --describe
```

最后，启动你所有的bunny-redis

## check Kafka Controller

use cli_mt, then
```
get /controller
```

## 在线修改Kafka Retetion Policy

### 在线修改磁盘容量

正在运行的Kafka broker，你可以修改它的Retention Policy，
比如：Kafka缺省是按时间清除log，而BunnyRedis推荐的是用磁盘容量，可以在Kafka运行中在线修改，如下
```
bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --alter --topic redisStreamWrite --config retention.bytes=<你计算后的可用磁盘字节>
```

改完请check
```
bin/kafka-topics.sh --zookeeper localhost:2181 --topic redisStreamWrite --describe
```

### 在线修改cleanup.policy

正常情况下，你不应该用cleanup.policy=compact，只有你磁盘不够，同时想启用compact，才用下面的命令
同时注意：cleanup.policy=compact对BunnyRedis有很多限制，很多命令和数据结构将不可用，详细参考
```
bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --alter --topic redisStreamWrite --config cleanup.policy=compact
```

