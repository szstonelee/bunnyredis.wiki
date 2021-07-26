# 如何配置多个Kafka Broker

## 前言和提醒

我们配置Kafka的broker也是多个（集群），这样，系统会更健壮。

如果你是全新安装一个系统，那么首先要清理过去的所有旧数据，只要有旧数据存在，就可能导致整个系统出现怪异的想象。请参考[这个帮助，全部清除所有的旧数据，包括Kafka, Zookeeper](https://github.com/szstonelee/bunnyredis/wiki/Brand-new-kafka)

**而且，一旦你搭建系统由于配置错误，导致集群无法运行或者bunny-redis出现怪现象，能解决的办法就是用上面的删除旧数据，然后重新安装整个Kafka集群系统。发现错误，希望修改配置参数成为正确的参数，然后重新启动整个系统，这个办法绝大部分时候是不可以的（不要心存侥幸，我已经吃过很多亏了，血淋淋的），必须删除旧系统，重新安装。**

其次，你首先必须确定你的Zookeeper是否也是集群，如果Zookeeper是集群，请先[安装Zookeeper集群](https://github.com/szstonelee/bunnyredis/wiki/Zookeeper-cluster)，并测试通过。

而且，Kafka多机集群配置相当复杂，任何一个参数搞错了，整个系统都会工作不起来，或者状况非常奇怪。

所以，如果你经验不足，建议你先自己搭建一个仿真环境，勤练手，解决和熟悉了各种配置错误的问题后，有足够信心，再在生产环境里搭建真正的多机Kafka集群系统。

## 预备知识

你先要了解单机Kafka broker的基本配置，参考[kafka的配置](https://github.com/szstonelee/bunnyredis/wiki/How-config-kafka)

## 所需的配置文件位置

```
配至文件位置：config/server.properties
```

所需要修改，共有下面几个地方

## broker id

你必须给每个Kafka broker一个唯一的数字，一般从1开始比较好（以区分缺省的0）

## advertised.listeners

请去掉注释，并根据每个broker所在机器的IP，修改如下：

假设当前broker运行机器的IP地址是：192.168.0.22

```
advertised.listeners=PLAINTEXT://192.168.0.22:9092
```

## 配置文件里的replaction factor

如果你是三台机器做Kafka集群，请一定修改这个值（注意：只有全新系统修改才有效，否则请重新安装整个系统）

```
offsets.topic.replication.factor=3
transaction.state.log.replication.facto=3
transaction.state.log.min.isr=3
```

## zookeeper.connect

请修改成如下：

### 如果Zookeeper只有一台

假设是192.168.0.11

```
zookeeper.connect=192.168.0.11:2181
```

### 如果Zookeeper是集群

假设是三台，IP分别是：192.168.0.11, 192.168.0.22, 192.168.33

```
zookeeper.connect=192.168.0.11:2181,192.168.0.22:2181,192.168.0.33:2181
```

### 最后，需要在线修改redisStreamWrite的replication factor为3，而不是缺省值1

这个不是靠修改配置文件里的就能简单做到的，有点复杂。

有两个办法，任选其一：

第一个办法较复杂，它是在你已运行至少一次bunny-redis进程（第一次运行的bunny-redis，会在Kafka里创建一个Topic，名字为redisStreamWrite，同时replication factor=1）

必须先启动整个系统（所有的机器和进程都运行起来，包括至少一个bunny-redis需要运行，参考下面的测试里面描述的步骤），然后参考这里：[在线修改redisStreamWrite的replication factor](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)

第二个办法较简单，前提是你的所有数据都是从零开始，你需要先停止bunny-redis进程，然后让Kafka系统正常运行，即所有Kafka进程（含Zookeeper进程）都在正常运行，然后，手工创建一个replication factor=3的Kafka Topic: redisStreamWrite（之前先删除redisStreamWrite这个topic）

详细请参考：[在线清除所有的数据（无需重装Kafka系统）](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)

## 测试

### 启动Zookeeper和Kafka broker且无报错

首先启动Zookeeper，如果Zookeeper是集群，必须全部启动，而且早于Kafka broker的启动，启动Zookeeper的命令是

```
bin/zookeeper-server-start.sh config/zookeeper.properties
```

注意：如果Zookeeper是集群三台，启动第一个Zookeeper会有很多warning出现，这是正常的，因为Zookeeper必须有两台以上才能正常工作。如果你有是三台Zookeeper组成集群，当第二个Zookeeper启动后，warning将消失。

然后，启动所有机器上的Kafka broker，命令如下

```
bin/kafka-server-start.sh config/server.properties
```

如果没有报错，那么第一步过了。

### 用工具check Kafka broker cluster状态

```
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic redisStreamWrite
```

详细参考：[相关调试工具](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)

### 测试第一个bunny-redis

然后在一台机器上启动bunny-redis

假设bunny-redis连接的Zookeeper地址是192.168.0.11（如果Zookeeper是多台，那么任意一个IP均可）

```
./bunny-redis --bind 0.0.0.0 --zk 192.168.0.11:2181
```

然后启动redis-cli，连入这个bunny-redis，执行
```
set abc 666
```

关闭这个bunny-redis，再重新启动这个bunny-redis，这时，你用redis-cli查看

```
get abc
```

你应该能够看到过去设置的数据666

### 测试多个bunny-redis

在其他机器上重新启动多个bunny-redis，做上面类似的动作（可以省略set abc 666），你应该看到过去的所有数据或者最新set的数据，而且每个redis-cli连入不同的bunny-redis，看到的数据应该完全一致

### 暂停多个Kafka broker，只剩一个

注意：启停Kafka broker前，确定你做了上面的**在线修改redisStreamWrite的replication factor**

用ctrl-c，关闭多个Kafka broker，最后只留一个，这个操作的同时，保持已经运行的多个bunny-redis继续运行。

用redis-cli连入多个bunny-redis，会发现数据仍在，而且你继续set，没有任何问题

同时，你可以任意启停bunny-redis，然后用redis-cli连入，查找刚才写过的数据，你会发现所有数据都没有丢失。

也就是说：

* 对于Kafka broker，可以任意启停，增减，只要有一台活着，整个系统就能工作
* 对于bunny-redis，也是一样，可以任意启停，增减，只要有一个Kafka broker活着，就能工作
* 对于Zookeeper集群，只要多数活着，整个系统就可以正常工作

这样，你就有一个真正的distributed system，而且数据是一致的。