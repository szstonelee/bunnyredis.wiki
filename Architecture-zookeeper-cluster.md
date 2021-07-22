# BunnyRedis架构三：Zookeeper多台集群

## 图示

```                             
*****************************                          *****************************            
* bunny-redis 1 (local SSD) *           。。。          * bunny-redis n (local SSD) *
*****************************                          *****************************

              ********************        ********************
              *  Kafka broker 1  *        *  Kafka broker 2  *
              ********************        ********************

      ***************         ***************             ***************
      * Zookeeper 1 *         * Zookeeper 2 *             * Zookeeper 3 *
      ***************         ***************             ***************
```

## 说明

你先参考前两个架构的相关资料。

1. [架构一：bunny-redis多机集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-bunnyredis-cluster)
2. [架构二：Kafka broker多机集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-kafka-broker-cluster)

然后再参考：[Zookeeper集群安装](https://github.com/szstonelee/bunnyredis/wiki/Zookeeper-cluster)

这个是在前面Kafka broker多机集群的理解基础上（注意：基本需要全重新安装，不是简单升级），更进一步，让Zookeeper也多机集群，从而没有任何一点是单点故障Single Point of Failure，是集群架构里最高HA。

理论上：你可以只搭建Zookeeper多机集群而让Kafka broker是一台，但这没有什么生产意义，因为负载一般在bunny-redis和Kafka broker上。

Zookeeper形成多机集群，建议奇数个， 即最少3台，而且一般3台足矣。

Zookeeper的集群有效性不同于Kafka broker集群，即如果是3台集群，那么必须至少2台活着而且2台能和其他组件网络通信，整个Zookeeer集群才是有效的。否则，整个BunnyRedis系统就是不能工作的。

## 几个提示

1. 这是最高HA的BunnyRedis多机集群方案，无SPOF -- Single Point of Failure。

2. Kafka broker和Zoookeeper多机集群，理论上都可以运行后再次添加新的或减少旧的node。但这个操作和配置非常复杂，而且很容易出错。不建议这样操作。一般而言，提前配置好三台Kafka broker集群和三台Zookeeper集群足矣（而且最好提前测试通过，因为配置复杂，极其容易导致配置错误，而且配置错误不一定就是简单修正配置参数就能解决系统问题，很多时候，需要重装整个系统）。

3. Zookeeper和Kafka broker建议运行在一台机器上，因为Zookeeper负载不高，单独用机器有点浪费。

4. bunny-redis可以和Kafka broker在一个机器上共存，也可以分开。分开的话，稳定性会更好，因为bunny-redis读写磁盘比较厉害，可能会影响到上面的Kafka broker。

5. bunny-redis请用SSD磁盘。而如果Kafka broker在单独的机器上，用HDD是一个省成本同时性能不会有太大损失的解决方案。当然，如果你有钱，都用SSD是最好的。