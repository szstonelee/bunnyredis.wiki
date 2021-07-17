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

首先，在一台机器上搭建一个Kafka，只有一个Kafka broker进程，以及对应的Zookeeper进程。

然后，在其他机器上，启动bunny-redis进程任意多个。可以每个机器启动不只一个bunny-redis，但建议只启动一个。

相关的说明和测试：

[Kafka的搭建（含Zoookeeper）](https://github.com/szstonelee/bunnyredis/wiki/Install-Kafka)

[bunny-redis集群的搭建](https://github.com/szstonelee/bunnyredis/wiki/Install-bunnyredis)

## 仅bunny-redis多机集群的好处和缺点

1. 好处：简单，没有什么配置。bunny-redis只要简单的运行一个命令，即增加一个bunny-redis到集群。从集群退出一个bunny-redis，只要ctrl-c

2. 坏处：bunny-redis是High Availability了，但是Kafka不是。即如果Kafka死了，整个系统也就不能工作了。但是：Kafka相当成熟。所以，对于大部分的小型应用或者不最求最完美解决方案的，这个架构足够哦了。