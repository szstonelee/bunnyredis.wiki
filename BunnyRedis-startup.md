# bunny-redis的启动和相关错误信息的解决办法

## 启动bunny-redis很简单

如果想下载和安装BunnyRedis，请选择[下载和安装BunnyRedis帮助信息](https://github.com/szstonelee/bunnyredis/wiki/Install-bunnyredis)

当你获得了bunny-redis执行文件，只要键入

```
./bunny-redis
```

这时，bunny-redis默认整个集群的Zookeeper(包含在Kafka里，是Kafka系统的依赖)在127.0.0.1:2181。如果不是，或者你的Zookeeper集群中的这个node崩溃了，你可以指定Zookeeper。比如：下例中，Zookeeper在机器192.168.0.22上（假设你的bunny-redis准备运行在192.168.0.11上），那么键入

```
./bunny-redis --zk 192.168.0.22:2181
```

注意：此时bunny-redis缺省是只对本机开放连接，这和Redis一样。

如果你希望其他机器的Redis client也能连入这个bunny-redis，请输入
```
./bunny-redis --bind 0.0.0.0
```

还有几个重要的可能用到的参数如下，请参考它们的说明：

[bunnymem](https://github.com/szstonelee/bunnyredis/wiki/Config-bunnymem)
[rocksdb-parent-folder](https://github.com/szstonelee/bunnyredis/wiki/Config-rocksdb-parent-folder)
[ziplist](https://github.com/szstonelee/bunnyredis/wiki/Config-ziplist)

最后，建议你将这些参数编辑并保存成一个配置文件，和Redis类似，比如copy and edit在GitHub根目录下的br-conf文件到bunny-redis的执行目录，然后这样启动

```
./bunny-redis br-conf
```

br-conf和Redis的配置文件大部分一样，但有些地方不同，详细可参考GitHub根目录下的br-conf模板文件

## 启动不起来的几个错误信息

bunny-redis启动时，会有几种情况拒绝启动（避免未来的错误），并输出一些信息如下，你可以根据这些信息进行调整，然后再次启动

### Zookeeper参数不对或者Zookeeper连接不上

你可以在启动窗口欧看到Zookeeper的错误信息，请调整你的Zookeeper参数。一般Zookeeper安装后（含在Kafka安装包里）的默认端口是2181。

### Kafka broker连接不对

你可以看到Kafka的一些错误信息，请检查你的Kafka配置。一般而言，只有多台Kafka集群的配置出错才会导致这个问题。

可参考：[Kafak集群配置](https://github.com/szstonelee/bunnyredis/wiki/Kafak-broker-cluster)

### THP

如果你机器操作系统的THP没有关闭，那么bunny-redis拒绝启动，给出下面的错误信息
```
Please disable THP for BunnyRedis! Tip: sudo echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

简单执行提示里的下面的命令即可
```
sudo echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

更进一步，让机器重启后也能自动取消THP，参考[防止OOM](https://github.com/szstonelee/bunnyredis/wiki/Prevent-oom)里的相关章节。

### check_or_set_offset() failed

如果bunny-redis拒绝启动，给出下面的错误信息
```
check_or_set_offset() failed for not same offset, znode = /bunnyredis/offset, zk_server = 127.0.0.1:2181, offset = 0, saved_offset = 2
```
注意：offset和saved_offset是我机器上的情况，各个机器可能不同，但是共同特征是它们不相等。

这是由于Kafka Log被清除了一些，最大可能是你设置Kafka的Log retention不对或者确实Kafka硬盘满了，被Kafka自动删除了一些Log，请参考：[如何配置Kafka](https://github.com/szstonelee/bunnyredis/wiki/How-config-kafka)，导致当前运行的bunny-redis和准备新启动的bunny-redis数据不一致。

请参考[调试工具](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)里的相关章节进行解决。

### replication factor = 1 is too low

这种情况，只有发生在Kafka broker是多机集群，新装系统，第一个bunny-redis运行成功，然后运行下一个时，才会出现这个错误信息。

原因是：第一个bunny-redis启动时建立了Kafka topic redisStreamWrite，但这时缺省replication factor是1。但是第二个bunny-redis启动发现整个系统不只一个broker，于是就报错。

解决方法很简单，[在线修改redisStreamWrite的replication factor](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)

## Startup Resume

当bunny-redis启动后，它会连入Kafka broker（自动通过Zookeeper获得，即上面的--zk），然后它需要恢复所有的write，以使新启动的bunny-redis和其他的bunny-redis有一样的数据。

这个过程可能比较长，视乎你的Kafka log存的有多少以及本地RocksDB的磁盘占用有多大（因为这两个是最耗时间的），可能运行几分钟或几十分钟均有可能。

在Startup Resume过程中，你可以用redis-cli连入bunny-redis，但你不能执行任何命令

恢复过程中，因为要大量写盘，有时整个OS可能会有停滞的感觉，或者你在启动窗口看到处理log的进度时间很长（50K个log记录一次输出，一般是几秒时间，但也可能有几分钟）。这些都是正常的，请耐心等待。

## OOM -- bunny-redis被kill了

如果resume了一段时间，你发现bunny-redis被OS杀掉了(Kill)，一般而言，这是内存不够的原因。

解决办法有两个：

1. 调整bunnymem参数，具体可参考[如何防止OOM](https://github.com/szstonelee/bunnyredis/wiki/Prevent-OOM)
2. 加大你机器的内存，或者考虑将同机的Kafka（含Zookeeper）迁出去放到一个单独的机器上，这样可以为bunny-redis省出内存