# BunnyRedis架构一：仅bunny-redis多台集群

## 图示

```                             
*****************************                          *****************************            
* bunny-redis 1 (local SSD) *           。。。          * bunny-redis n (local SSD) *
*****************************                          *****************************

                            *****************************
                            *  Kafka broker (only one)  *
                            *    Zookeeper (only one)   *
                            *****************************
```

## 说明

上面是一个最简单的模式。

首先，在一台机器上搭建一个Kafka，只有一个Kafka broker进程，以及对应的只有一个Zookeeper进程。

然后，在其他机器上，启动bunny-redis进程任意多个。可以每个机器启动不只一个bunny-redis，但建议只启动一个。

相关的说明和测试：

[Kafka的搭建（含Zoookeeper）](https://github.com/szstonelee/bunnyredis/wiki/Install-Kafka)

[bunny-redis集群的搭建](https://github.com/szstonelee/bunnyredis/wiki/Install-bunnyredis)

如果启动了3个bunny-redis进程，那么整个bunny-redis集群就是三副本。而且每个bunny-redis都是独立工作的。即你的Redis Client应用可以任意选择一个工作，可读可写，没有任何障碍。

虽然三个bunny-redis进程是独立工作的，但它们的数据是一样的，而且是强一致。

你可以随时增加、减少一个集群节点。增加就是在另外一台机器上启动一个bunny-redis进程，减少就是ctrl-c（或kill）一个bunny-redis进程。整个数据完整性不受任何影响（即使所有的bunny-redis都停止工作），启停也不受任何约束。

如果你想更进一步实现客户端的Failover，即如果一个bunny-redis被kill掉了，你希望对应的Redis client可以自动切换到集群中一台活的的bunny-redis node，可以配合用Envoy Proxy解决。晚些时候，我给出这个解决方案。

另外，bunny-redis请用SSD磁盘，这样性能会较好。Kafka如果装载单独的机器上，可以用HDD磁盘。

## 仅bunny-redis多机集群的好处和缺点

1. 好处：简单，没有什么配置。bunny-redis只要简单的运行一个命令，即增加一个bunny-redis到集群。从集群退出一个bunny-redis，只要ctrl-c

2. 坏处：bunny-redis是High Availability了，但是Kafka不是。即如果Kafka死了，整个系统也就不能工作了。但是：Kafka相当成熟。所以，对于大部分的小型应用或者不追求最完美解决方案的，这个架构足够了。

## 下一步

如果你希望加强HA，可以考虑让Kafka broker也成为多机集群，

详细请参考：[系统架构选择二：Kafka broker也是多机集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-kafka-broker-cluster)