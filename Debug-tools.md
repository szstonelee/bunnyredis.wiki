
## 检查那个Kafka broker是Leader and replacation factor

```
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic redisStreamWrite
```

如果Leader是None，这说明Kafka整个集群出了问题. Isr是当前Kafka broker集群有效的node（注意：刚启动的Kafka broker可能需要时间同步数据才能加入到集群，请耐心等待一点时间）。如果任何显示不对，很可能是你整个集群系统的参数哪个地方犯了错误，请根据本wiki里的教程仔细检查，并且很可能需要删除旧数据下，重新安装整个集群系统。

如果你的kafka broker不只一个，比如有3个正在运行，那么你应该看到输出中```ReplicationFactor: 3```。否则，如果是缺省值1，请用下面的在线修改调整。

## 在线修改redisStreamWrite的replication factor

如果你启动bunny-redis，它提示失败信息如下

```
Kafka cluster(broker) have more than 1 nodes but topic redisStreamWrite replication factor = 1 is too low! Please reference the WIKI (check github.com/szstonelee/bunnyredis/wiki/Debug-tools) to increase the replication factor of redisStreamWrite.
```
NOTE: 如果Kafka在做broker做完全同步（一般是整个broker重建），也可能出现这个错误，但你用上面的工具检查发现replication factor并不是1。这是正常的，请等待broker同步完成。具体可参考下面的【多机集群Kafka数据恢复一个节点的挽救方案】。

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

## 在线清除所有的数据（无需重装Kafka系统）

如果你想清除所有bunny-redis的运行的数据（但不用重装Zookeeper和Kafka broker，如果它们的配置是正确的话），请做如下操作

首先停止所有的bunny-redis，这样不会有新数据进入到系统，然后让整个Kafka系统都运行正常，即所有的Kafka broker都在正常运行。

然后执行下面的命令
```
bin/kafka-topics.sh --zookeeper localhost:2181 --delete --topic redisStreamWrite
```
NOTE: kafka必须设置delete.topic.enable为ture，才能有效，缺省是true

接着你需要根据你的Kafka broker的数量决定：

如果你只有一台Kafka broker，请设置replication-factor为1，执行
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic redisStreamWrite
```

如果你有三台Kafka brooker，请设置replication-factor为3，执行（请务必让所有的broker都运行起来）
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 --topic redisStreamWrite
```

然后check
```
bin/kafka-topics.sh --zookeeper localhost:2181 --topic redisStreamWrite --describe
```

最后，启动你所有的bunny-redis

## 检查Kafka Controller

cli_mt是编译Zookeeper C Client后得到的一个工具，请参考：

[编译源代码](https://github.com/szstonelee/bunnyredis/wiki/Build-from-source)

以及

[官方帮助](https://hub.fastgit.org/apache/zookeeper/tree/master/zookeeper-client/zookeeper-client-c)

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

## 如何查最近执行的倒数几条redis command

起因：我在公网测时，睡过一晚，第二天一早发现昨天的数据都消失了，不确定是服务器你bug，还是被人攻击（因为为了方便自己调试，服务器的6379端口是向全世界开放的），所以，需要检查最后执行的redis command命令。NOTE: 攻击者是为了挖矿，可以查看他/她加入了一些key，里面的内容关键字：oracle.zzhreceive.top，你搜索一下，就能获得很多信息。不过还好黑客没有得逞（因为BunnyRedis禁止了写rdb/aof，黑客是利用备份，想写系统文件，比如.ssh/authorized_keys）。不过，开放到公网的机器还是要小心，毕竟不是只有6379 Redis服务，如果有WEB 80等，更容易中枪。

因为所有的write命令都保存在Kafka log里，所以只需要查Kafka最后几条日志即可，具体方法如下：

首先检查Kafka中的offset最后数字是哪里
```
bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic redisStreamWrite
```

输出结果如下：
```
redisStreamWrite:0:12445169
```

我们就知道，最后一条Kafka log entry的offset是12445168

然后，我们再执行查看

```
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic redisStreamWrite --partition 0 --offset 12445168
```

输出结果是：
```
flushall
```

这就证明，机器昨天确实被攻击了。不过这不要紧，因为我是在做测试。对于真正的生产环境，有一下几个办法解决：

1. 整个BunnyRedis系统在内网。这不光包括bunny-redis，也包括Kafak broker， Zookeeper
2. 加装防火墙，用防火墙保证外部通过公网IP访问内网是安全的。不过注意：防火墙的策略要正确，因为BunnyRedis内不能组件是要通信的
3. 用Redis最新的安全策略。因为BunnyRedis是基于Redis 6.2.2版本，所以，也可以使用redis新增的安全策略ACL和SSL。

## 如何从Kafka删除一批记录

编辑一个下面的文件，并存盘为文件名delete-records.json
```
{
    "partitions": [
        {
            "topic": "redisStreamWrite",
            "partition": 0,
            "offset": 2
        }
    ],
    "version": 1
}
```

然后执行
```
bin/kafka-delete-records.sh --bootstrap-server localhost:9092 --offset-json-file delete-records.json
```

将保留offset从2开始的所有记录，即记录record的offset从0到2（不含2，即[0,2)）将全部删除

注意：Kafka当前只支持从头部删除一批记录，因此，上面那个黑客攻击，想消除最后的flushall命令，是没有办法解决的。

但这有什么用呢？

唯一的用处是：解决Kafka log目录的磁盘。如果你的Kafka Log占磁盘快满了，而且你愿意牺牲前面的数据的话，可以用这个方法来解决。

## 如果kafka删除一批数据，导致新的bunny-redis无法启动， check_or_set_offset() failed

有两种情况会导致这种情况发生

1. 如上面的手工删除Kafka一批记录
2. 你的Kafka配置中，导致Kafka自动删除过期的数据（一般应该是磁盘满，但如果配置错误，可能是7天以上的数据都会被删除）

这时，如果你启动新的bunyy-redis，会无法启动，bunny-redis给出下面的错误信息提示：

```
check_or_set_offset() failed for not same offset, znode = /bunnyredis/offset, zk_server = 127.0.0.1:2181, offset = 2, saved_offset = 0
```

这是因为：BunnyRedis是一个强一致系统，如果其他的bunny-redis含有头部两个记录的数据，而新启动的bunny-redis没有，那么bunny-redis会监测到这个冲突，从而拒绝启动，保证整个系统的强一致（算是一个warning）。

那么如何解决这个问题？

方法是，你必须手工修改BunnyRedis的meta data，让系统强一致。即你必须手工确认，确实丢失了一批数据。这个meta data，存储在Zookeeper中，你必须用Zookeeper的一个工具，cli_mt，来手工设置新的meta data。

首先停止所有的正在运行的bunny-redis进程，如果不停止，那么正在运行的bunny-redis会和后面新启动的bunny-redis的数据不一致。

然后，用cli_mt工具（本文上面有帮助），连入Zookeeper，如下
```
cli_mt 127.0.0.1:2181
```

在cli_mt，输入下面的命令
```
ls /bunnyredis/offset
```
如果返回信息里有rc = 0，那么说明OK，然后删除这个meta data，在cli_mt里执行
```
delete /bunnyredis/offset
```
如果返回信息里有rc = 0，说明成功，如果你不确认，可以再次执行
```
ls /bunnyredis/offset
```
这时，返回的信息是rc = -101，表示NOT FOUND
然后重启bunny-redis，这时，你可以看到bunny-redis可以启动成功，并且有如下的信息在bunny-redis的log信息里出现
```
Kafka log offset range is [2, 12445169), total need resume = 12445167
```
这个2就表示bunny-redis从offset = 2开始读Kafka record

再启动其他被停止的bunny-redis，整个系统又开始工作，而且数据现在和未来都是强一致，唯一的损失是历史的头2条记录。

## 如何查阅磁盘存储情况

我们知道，BunnyRedis是只将String，以及Hash存盘。而且Hash还根据其内部数据结构，要么按ziplist存盘，要么只有16个最大的纯hash存盘。具体参考这里：[如何配置参数：ziplist](https://github.com/szstonelee/bunnyredis/wiki/Config-ziplist)

所以，需要一个工具，实时观测当前dataset的存盘情况，包括：

有多少String key在当前数据集里，其中有多少存盘。

有多少Ziplist hash，其中有多少存盘。

如果有16个大Hash存盘，它们是哪16个key，并且有多少比例的field存盘。

方法是：用redis-cli连入对应的bunny-redis，然后执行下面两个命令(或之一)
```
debugevict reportkey
debugevict reporthash
```

注意：这个命令会对整个数据集进行全扫描，所以如果数据集很大的话（比如：几百G），可能需要秒级时间。所以建议只有系统不忙的时候进行这个操作。

## 多机集群Kafka数据恢复一个节点的挽救方案

如果多机集群下，Kafka系统都能正常运行，但突然有一个Kafka broker异常，怎么启动都不起来，可以尝试用Kafka broker同步（replication）的方式拯救这个Kafka broker。

方法很简单：

首先确保这个Kafka broker的配置文件正确（config/server.properties）。

然后，在这个broker的存盘目录，即这个配置文件里的```log.dirs=```

将这个目录下的所有文件彻底清除干净，比如```rf * -rf```

重启启动这个Kafka broker。

顺利的话，你将看到这个broker在同步，如果用
```
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic redisStreamWrite
```
开始时，isr是没有这个节点，等同步完成，将可以看到这个节点。

NOTE: 同步时，对于新启动的bunny-redis节点可能会有影响，可能出现下面的错误信息
```
Kafka cluster(broker) have more than 1 nodes but topic redisStreamWrite replication factor = 1 is too low! 
```
但你用上面的工具查看时，可以发现replication factor并不是1。这个不是bug，只要耐心等待Kafka broker同步完成，即isr列表里出现了这个node，即说明Kafka broker同步完成，然后再次尝试启动bunny-redis进程，就会发现问题解决。

## Kafka集群中所有节点都磁盘满的一个挽救方案

如果Kafka集群里所有节点都磁盘满（原因是你配置错误，请参考wiki文档里关于磁盘的配置参数）。

这时，我们希望能挽救一批数据，可以尝试用下面的方法解决。

在Kafka的工作数据目录（config/server.properties里的log.dirs=描述），进入这个目录，可以看到有一个子目录，叫redisStreamWrite-0。

然后进入这个目录，ls可以看到很多文件，但它们有一个特殊的规律，就是：

每个segment文件，都有三个后缀名，分别是：.log, .timeindex, .index（可能还有其他类型的文件，但不是我们的重点）

然后对log文件进行排序，找到最小那个数字名字的log文件，并删除对应的这三个后缀名文件

再尝试启动这个broker节点

如果这个broker节点可以启动成功，那么再用上面"多机集群Kafka数据恢复一个节点的挽救方案"的那个操作方法，恢复其他节点。


