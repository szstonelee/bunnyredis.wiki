# BunnyRedis架构二：Kafka broker多台集群

## 图示

```                             
*****************************                          *****************************            
* bunny-redis 1 (local SSD) *           。。。          * bunny-redis n (local SSD) *
*****************************                          *****************************

              ********************        ********************
              *  Kafka broker 1  *        *  Kafka broker 2  *
              ********************        ********************

                            **********************
                            * Zookeeper only one *
                            **********************
```

## 说明

我们不仅希望bunny-redis是多机集群，也希望Kafka broker也是多机集群，而只让Zookeeper是单进程。

bunny-redis的集群，上一页应有了说明，请参考：[bunny-redis集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-bunnyredis-cluster)

这里，我们针对有一定负载的的Kafka broker进行多机集群。这样，即使一个Kafka broker死了，只要有一台Kafka broker活着，整个系统还是正常工作，这就进一步提高哦了High Availability。

但Kafka broker配置成集群，并不简单。关于Kafka broker集群的安装，请参考：[Kafka broker集群安装](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)

## 几个提示

1. Kafka broker不用奇数，最少两台就可以形成一个Kafka broker多机集群。建议最高到三台足矣。

2. bunny-redis可以和Kafka broker运行在同一机器上，好处是降低机器成本，坏处是可能互相影响。特别是bunny-redis，它可能会有大量的读写盘操作。 

3. Kafka broker集群，只要能剩下一个在工作，整个集群就是正常的。

4. Zookeeper一般负载不大，所以一般一个足够了。对于99%的应用，这个架构足够应付。

5. Zookeeper可以和任何一台机器安装在一起。也可以单独安装在一台机器上。安装在单独一台机器上，一般而言，可靠性会更高一点（仅一点）。

6. 不建议随意向Kafka broker加入和减少一个broker，理论上可以这么操作，但是实际配置复杂，很容易出错。

7. bunny-redis需要SSD磁盘。如果Kafka broker在其他机器上，用HDD是一个省钱但性能没有太大下降的好的解决方案。当然你不缺钱就都用SSD。

## Trade off分析

1. 优点：可靠性High Availability得到进一步提升，而且是针对有一定负载的Kafka broker。

2. 缺点：Kafka broker多机集群配置有点复杂。从性能而言，单Kafka broker的性能应该是最高的，但和多机集群比起来，差别并不太大。

## 下一步

如果你追求完美，希望整个系统无单点故障（SPOF -- Single Point of Failure），那么，你可以考虑让Zookeeper也成为多机集群

详细请参考：[系统架构选择三：Zookeeper也是多机集群](https://github.com/szstonelee/bunnyredis/wiki/Architecture-zookeeper-cluster)