
## 检查那个Kafka broker是Leader and replacation factor

```
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic redisStreamWrite
```

如果Leader是None，这说明Kafka整个集群出了问题


## 在线修改redisStreamWrite的replication factor

create a file name increase-replication-factor.json, add the following content
假设你有3台Kafka Brokder，broker id分别是1，2，3，注意：这几个broker必须都活着在线
```
{"version":1,
  "partitions":[
     {"topic":"redisStreamWrite","partition":0,"replicas":[1,2,3]}
]}
```

存盘后执行
```
bin/kafka-reassign-partitions.sh --zookeeper localhost:2181 --reassignment-json-file increase-replication-factor.json --execute
```

最后check
```
bin/kafka-topics.sh --zookeeper localhost:2181 --topic redisStreamWrite --describe
```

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

### 在线清除所有的数据（Kafka）

如果你想清除所有的在线运行的数据，请做如下操作

首先停止所有的bunny-redis，这样不会有新数据进入到系统，然后让整个Kafka系统都运行正常

最后执行下面的命令
```
bin/kafka-topics.sh --zookeeper localhost:2181 --delete --topic redisStreamWrite
```

你只有一台Kafka broker，执行
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic redisStreamWrite
```

如果你有三台Kafka brooker，执行
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 3 --topic redisStreamWrite
```

然后check
```
bin/kafka-topics.sh --zookeeper localhost:2181 --topic redisStreamWrite --describe
```

最后，启动你所有的bunny-redis