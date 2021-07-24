# 三机（集群）性能测试

## 如果你想了解如何安装集群

集群的搭建，请参考：

[如何安装Zookeeper集群](https://github.com/szstonelee/bunnyredis/wiki/Zookeeper-cluster)

[如何安装Kafka broder集群](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)

## 测试环境说明

本测试，是基于Zookeeper三机集群，Kafka broker也是三机集群，bunny-redis也是启动了三个。Zookeeper、Kafka broker、bunny-redis安装在同一机器上。网络是一个网段（云服务商自动划分，所以中间有多少个hop，我无从知道，但我让三个机器都在一个Zone），网卡是千兆网卡。

机器配置：内存7.6G，2vCPU(Intel Cascade Lake 3.0GHz), CentOS(7 or 8)，本地双SSD，每个SSD 50G（实际使用，一个SSD存Kafka Log，一个存RocksDB数据）

## 请先参考单机测试报告

[单机测试报告](https://github.com/szstonelee/bunnyredis/wiki/One-node-benchmark)

## 只读的测试

如果是只读测试，每个机器的测试数据基本一致，和单机没有区分，因为从原理而言，根本就用不到集群。

这也是BunnyRedis集群的好处（即使Zookeeper甚至Kafka broker只有一台），就是对读进行了scale out。假设是10%-20%的访问落在磁盘上，我们一台机器的Throughput可以到30K(对应field是300K)，那么三台机器同时开工，就是30*3=90K。这也是集群的好处，对于read是scale out。

## 我们下面的测试是引入写，但测试读

我们针对集群做个特别的测试，就是在两台机器上，同时写，然后在一台机器测试读，看性能到底如何。

## 测试结果

从结果看（数据不列了，因为相比以前的测试环境发生了改变），如果是最高值看，read的性能下降不到10%。再考虑到这时有写的操作在并发执行，所以其实read的性能下降微乎其微。

但是，由于写可能读盘（我write用的是append命令，涉及读盘），所以，测试中read的抖动变大，因为出现磁盘争夺的概率加大。

总之一句话，最大的瓶颈仍然是磁盘。如果read和write都较少的涉及磁盘，那么集群下的任何一个node的read性能和集群如果是单台没有区别。如果read和wriite绝大部分都发生在内存（热数据为主要读写key），那么集群下的单个node的read和真正的Redis性能相比几乎是一样，但是，因为可以集群，如果我们集群有10台，对于read，我们的性能相比Redis是10倍。

但是，对于write就不同，集群下的write，为了达到数据一致性（consistency），是牺牲了性能的，详细请参考：[write和Redis的对比](https://github.com/szstonelee/bunnyredis/wiki/Compare-write)
