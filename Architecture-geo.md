# BunnyRedis架构四：异地多活(多机房)

## 前言

对于大的公司或者追求HA极致的有志人士，是不满足于系统仅仅是集群多机器，而希望跨越地理的健壮性。

由于BunnyRedis用到了Kafka，所以，我们可以充分利用Kafka的Log特性去实现异地多活或者多机房。

首先，我们要了解多地域系统的一些挑战。

我们知道，网络是通过电子信息的传递而交换信息的，电子最高速度不可能超过光速，即30万公里/秒，所以，一个电子，从北京发送到深圳，直线最短距离也超过2千公里，简单算一下，Round Trip也超过10个毫秒(ms)，而实际上，这中间需要经过多个中转设备（hop，一般是大型路由器和光设备），每个设备都可能滞留电子一段时间。所以，一般估计，这么远的区域，延时Latency是几百个ms。

而且，因为设备多，同时这些设备是被整个中国所共享，就像你节日走的高速公路，当网路繁忙时，会出现堵塞，甚至故障。所以，对于跨地域的网络，你要有Latency时延可能过秒，甚至经常中断的心理准备。

这就给异地集群带来挑战，因为通信不能保障，何来集群的稳定可靠性。

在[Kafka is Database](https://github.com/szstonelee/bunnyredis/wiki/Kafka-is-database)一文中，我们看到Log非常适合分布式设计，而且Log也非常适合远距离传输。这是因为，Log是不改的，所以，接受方无需担心收到数据的变动；Log是顺序的，这对于时断时通的网络的忍耐度是非常高的。

但是，我们不能简单地把一个集群布置成为跨区域的两个机房，因为Kafka broker和Zookeeper的算法，都需要本集群的所有机器或大部分机器快速确认数据，这样Leader(master)才能继续前进处理新的请求，这对于网络时延Latency是有很高要求的。

所以，我们的做法是，在不同区域的两个机房，分别布置一个集群。如果以上面的北京、深圳为例，我们在北京的机房布置一个集群，在深圳同样部署一个集群，它们之间是不直接通信并共享数据的。

然后，我们做一个中间程序，它负责从北京读取数据（consume data），然后再复制到深圳（produce data），通过这个第三方进程，做个单向的复制，来实现异地多活。

我们不采用双向的复制，是为了保证数据的一致性。因为这个中间程序的数据复制，是异步的，所以，理论上仍存在丢失数据的可能（比如：北京机房停电，但最后几秒的数据还没有来得及传输到深圳机房）。

同时，北京机房的集群正常时候是活跃的，即可以接收Redis client的读写，而深圳机房的集群，正常时候是不可以写的，只可以读。这是为了保证数据的一致性，否则，如果同样一个key，在北京、深圳都写入，又由于异步的原因，我们无法保证数据的一致性。当发现北京出现重大故障时，我们人工/自动切换到深圳的集群，让其可以读写，这样，就保证了异地多活。

我们还希望，这个中间程序，是集群的。即可以在几个机器上跑。任何一个机器的中间程序的crash，都不会影响垮地域的两个集群的数据同步。

幸运的是，BunnyRedis是基于Kafka的。针对上面的实现，我们不用开发一行代码，只要用到Kafka的一个工具，[Kafka MirrorMaker](https://kafka.apache.org/documentation.html#basic_ops_mirror_maker)

## 架构图示

```
                                     ** Your Redis Clients **   
                            /                                      \  
                          / (读写)                                   \  (只读或不读)
                        /                                             \
                      /                                                \ 
  *************************                          | MirrorMaker |   **************************
  *  BunnyRedis(Beijing)  *   -> Replicate(consume)                    *  BunnyRedis(Shenzhen)  *
  *************************                          | MirrorMaker |   **************************
  
  ```

## 操作方法

### 在深圳架设一个BunnyRedis集群，但不要先启动bunny-redis进程

假设，我们已经在北京假设了一个三节点的BunnyRedis集群，而且正在运作。北京三节点的IP分别是：192.168.0.11，192.168.0.22，192.168.0.33

然后，我们在深圳也架设一个独立的三节点BunnyRedis集群，深圳三节点BunnyRedis的IP是：192.168.100.6, 192.168.100.7, 192.168.100.8，架设方法见[Kafka多机集群](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)，但注意：我们先不在深圳启用bunny-redis进程，也就是说，你用下面的命令在深圳检查redisStreamWrite这个Kafka topic，应该是不存在（报错）
```
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic redisStreamWrite
```

然后保证北京和上海的机房可以正常通信

## 修改MirrorMaker的配置文件

MirrorMaker只能部署在深圳，配置文件位于Kafka目录下的config/connect-mirror-maker.properties

请参考[Kafak关于MirrorMaker配置的官方文档](https://kafka.apache.org/documentation/#georeplication)，再针对上面这个北京、深圳这个具体案例，参考下面对于config/connect-mirror-maker.properties的定制修改

```
# Kafka文档里是A,B，我们这里用bj代表北京，sz代表深圳
clusters = bj, sz

# 这是MirrorMaker连接两个集群的Kafka broker地址，对于bj，是consume，对于sz，是produce
bj.bootstrap.servers = 192.168.0.11:9092, 192.168.0.22:9092, 192.168.0.33:9092
sz.bootstrap.servers = 192.168.100.6:9092, 192.168.100.7:9092, 192.168.100.8:9092

# 只能一个单向，即bj->sz，禁止sz->bj
bj->sz.enabled = true
# 只需要复制一个topic，就是redisStreamWrite
bj->sz.topics = redisStreamWrite

# 我们不需要复制北京的consume group
bj->sz.groups.exclude = .*
# 我们也不需要复制北京的其他meta data，如topic config等
bj->sz.refresh.topics.enabled = false
bj->sz.refresh.groups.enabled = false
bj->sz.sync.topic.configs.enabled = false
bj->sz.sync.topic.acls.enabled = false
bj->sz.emit.heartbeats.enabled = false
bj->sz.emit.checkpoints.enabled = false
bj->sz.sync.group.offsets.enabled = false

# 这将使被复制的redisStreamWrtie在深圳的集群里形成三个副本，提高HA，也是上面要求，先不要在深圳运行bunny-redis进程（否则会提前生成redisStreamWrite topic）
replication.factor=3

checkpoints.topic.replication.factor=3
heartbeats.topic.replication.factor=3
offset-syncs.topic.replication.factor=3

offset.storage.replication.factor=3
status.storage.replication.factor=3
config.storage.replication.factor=3

# 由于上面不复制北京除topic name=redisStreamWrite以外的其他meta data，所以，我们要指定深圳端（producer端）的压缩算法。BunnyRedis内部全部采用lz4算法
sz.producer.compression.type=lz4
```

## 修改MirrorMaker的源代码

由于MirrorMaker缺省在remote端（producer端，或深圳）形成的Kafka topic是bj.redisStreamWrite，这将使bunny-redis找不到对应的topic（深圳的bunny-redis进程反而会在深圳的Kafka集群里，自动生成一个空数据的全新的redisStreamWrite topic，导致复制失败）

所以，我们必须修改MirrorMaker源码，改变这个设置。放心，这个修改是官方文档里许可的，没有风险。

方法如下：

1. 下载Kafka 2.7版本的源码
```
git clone -b 2.7 https://hub.fastgit.org/apache/kafka.git
cd kafka
```

2. 找到源文件DefaultReplicationPolicy.java
```
find . -name DefaultReplicationPolicy.java
```
我的搜索结果是：./connect/mirror-client/src/main/java/org/apache/kafka/connect/mirror/DefaultReplicationPolicy.java

3. 编辑这个文件，找到方法：formatRemoteTopic(String sourceClusterAlias, String topic)
原始代码如下：
```
    @Override
    public String formatRemoteTopic(String sourceClusterAlias, String topic) {
        return sourceClusterAlias + separator + topic;
    }
```
请修改成
```
    @Override
    public String formatRemoteTopic(String sourceClusterAlias, String topic) {
        return topic;
    }
```

3. 编译
参考https://hub.fastgit.org/apache/kafka，具体如下
```
./gradlew jar
```
注意：编译需要相当长的时间（十来分钟、甚至几十分钟）

## 运行和检查
可以在多个机器上，运行上面修改源码和编译通过的Kafka MirrorMaker（注意：配置文件config/connect-mirror-maker.properties仔细检查）

运行命令：
```
./bin/connect-mirror-maker.sh config/connect-mirror-maker.properties --clusters sz
```

这些MirrorMaker进程可以任意启停，全停也无问题，因为是复制。而且它们一起形成一个MirroMakerr集群，加强了HA。

检查1：在深圳端看redisStreamWriite topic是否生成，并且replication factor是否正常
```
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic redisStreamWrite
```
当MirrorMaker正常开始运行并获得北京的topic信息，它会在深圳的Kafka集群里创建redisStreamWrite这个topic，这是，不像上面的检查，不会报错

检查2：检查深圳Kafka的数据是否已经形成而且一直变动
```
bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic redisStreamWrite
```
如果北京的集群正常运作，不停有写，在深圳这边应该用上面的命令看到offset在不停变化，而且recodd总数（offset的差值）应该差不多

注意：北京、深圳的Kafak是两个不同的集群，所以其offset的起点可能不同。比如：北京的Kafka曾经发生了Log删除（由于磁盘不够或者配置错误，如用缺省配置7天自动删除），那么北京的offset的起始值，可能不是0。但深圳的offset起始值开始时应该是0

检查3：通过bunny-redis进行最后的检查

最后，在深圳启动bunny-redis集群，用redis-cli检查数据。

## 加密实现

如果在北京和深圳之间，通过MirroMaker走加密的数据，比如SSL，也是可行的。

具体参考官网文档：https://kafka.apache.org/27/documentation.html#georeplication

## 注意事项

1. 我自己的体验，MirroMaker开始复制一个较大数据的集群时，经常被kill。可能还有其他优化参数需要调整，但我只是简单多启动几次MirrorMaker进程，随着大部分数据的复制成功，MirrorMaker开始进入稳定状态

2. bunny-redis集群并不保障只读不写。上面的案例中，深圳的bunny-redis集群是standby的，即作为后备，只有北京的出了问题，才启用。但bunny-redis并不能禁止写。所以，你自己的Redis clients要做相应的调整。比如：通过Service Discovery，故障前，Redis clients只看到北京的bunny-redis集群，发生故障后，才能看到深圳的bunny-redis集群。

3. 深圳的BunnyRedis集群是冗余的。某种程度额而言，这是一种浪费。如果你不想浪费，有两个办法：其一，是让Redis client只读深圳的BunnyRedis，这是你自己的程序的逻辑保证；其二，就是，通过key的划分，让深圳的可写的key不会出现在北京的集群上，即某种程度的shard，这也是你程序的逻辑保证

4. 可不可以在地理位置很近的两个机房布置一个BunnyRedis集群？比如类似AWS的Zone的多机房。这是可以的，但对提升HA意义不大，关键是Zookeeper集群是quorom，即三个Zookeeper集群节点，两个在北京一号机房，一个在北京二号机房，如果发生故障在北京一号机房，那么BunnyRedis还是会停止写入（读永远保证）。只有故障发生在北京二号机房，才能避免这个灾难。所以，近地理的双机房，是非常有限地提升了HA，而不是全面保证HA。所以，我个人不建议这样部署，还是在北京一号机房和北京二号机房部署两个BunnyRedis集群，再通过Kafka MirrorMaker来做Replication，从而提高HA。