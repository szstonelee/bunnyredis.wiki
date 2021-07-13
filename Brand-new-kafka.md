# 如何在安装过的机器上重新安装一个全新的集群

## 提醒：过去所有数据将丢失

由于BunnyRedis依赖Kafka（含Zookeeper），所以一旦机器安装过BunnyRedis，那么即使你重新下载和安装，也会有旧数据扰乱整个新的系统。

这时，你必须彻底地、完整地、一丝不留地清理Zookeeper和Kafka。只清除Zookeeper或只清除Kafka是不行的，因为它们共享了很多数据，而这些旧数据，会影响新的BunnyRedis系统的安全运行。

**记住：在安装过BunnyRedis的机器上（甚至都没有运行过）重新安装一个全新的BunnyRedis系统，所有的数据都都必须删除，这即包括Kafka的数据，也包括Zookeeper的数据**

注意：下面的安装将会清除所有的数据，一个不留，所以操作前请慎重决定：

**只有你不再需要老数据的情况下，才能做如下的操作**

下面的帮助是基于集群中node数大于1的情况，如果集群中node数为1，做法类似

注：如果你的Kafka系统没有问题，不想花时间重装，只是想清理过去bunny-redis写的旧数据，那么你可以用[相关调试工具](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)里的“在线清除所有的数据（无需重装Kafka系统）”。

## 第一步：停止所有的负载

确认你没有负载，在所有的机器上执行```sudo ps -all```，如果没有Java和bunny-redis进程，即可确定无负载。

如果不能停止所有的服务，那么即使你重新安装，某个正在运行的旧负载可能会扰乱整个全新安装。

依次停止所有的服务，如下

1. 所有的bunny-redis
2. 所有的kafka
3. 所有的zookeeper

方法很简单：ctrl-c，或者kill

## 清除Kafka数据

首先你要确定你的kafka的工作目录在哪里，可以查看config/server.properties里，找到log.dirs，就能知道Kafka的工作目录，缺省是：/tmp/kafka-logs

然后执行下面的命令（删除这个目录下的所有文件，再次提醒，所有老系统的数据将全部丢失）
```
cd /tmp/kafka-logs
rm * -rf
```

## 清除Zookeeper数据

你还是要确定Zookeeper的工作目录在那里，可以查看config/zookeeper.properties，找到dataDir，就能知道Zookeeper的工作目录，缺省是：/tmp/zookeeper

然后执行下面的命令
```
cd /tmp/zookeeper
rm * -rf
```

## 清除执行目录的logs子目录下的所有文件

我们下载Kafka的目录，假设是：kafka_2.13-2.7.1

执行下面的命令
```
cd kafka_2.13-2.7.1
cd logs
rm * -rf
```

注意：logs目录下的内容必须清除，否则运行中会有无数个warning

## 在集群的所有机器上执行上面三个目录的清除命令

是的，必须所有准备重用的机器上的上面三个目录的文件要清除，漏掉一个，可能就会让旧数据进入新系统，或者直接导致新系统整体失败。

如果万一错了，没有关系，从头再来

## 最后，重新安装软件

对于单个机器形成的集群，[直接安装](https://github.com/szstonelee/bunnyredis/wiki/Install-kafka)

对于多个机器形成的集群，[参考集群安装](https://github.com/szstonelee/bunnyredis/wiki/Zookeeper-cluster)

