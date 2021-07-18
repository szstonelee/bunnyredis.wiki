# 如何配置Zookeeper作为多机集群

如果你只是安装Kafka Broker到多个机器，而Zookeeper只安装一个机器一个进程，那么你可以直接跳转到[如何安装多个Kafka Broker集群](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)。

## 前言和提醒

在生产环境中中，我们考虑Zookeeper也作为多机cluster，这样可以使系统更健壮，即提高了Zookeeper的HA。

注意：和kafka broker以及bunny-redis的集群里机器数量不一样，如果Zookeeper作为多机集群cluster，那么Zookeeper必须至少3个进程（建议分布到三个独立机器上，否则HA的意义不大），而且建议Zookeeper集群的数量是奇数（如3、5，一般而言3足够了，因为Zookeeper负载很低）

安装一个全新的Zookeeper进程，必须将所有的负载全部关闭，同时清除旧的所有数据文件，否则会发生难以琢磨的错误（也许系统可以运行，但数据就是错的，或者BunnyRedis没有按想象中的那样工作）

如果你新建的集群中，只要有一台曾经安装和运行过BunnyRedis。那么你首先必须做全清理工作，请参考这个帮助，[全部清除所有的旧数据，包括Kafka, Zookeeper](https://github.com/szstonelee/bunnyredis/wiki/Brand-new-kafka)

## 所需的配置文件位置

我们下载的Kafka包里，已经包含了Zookeeper，配置文件也同一在安装目录里，所以，不需要再安装Zookeeper，也不需要修改Zookeeper的标准配置文件conf/zoo.cfg

```
Zookeeper的配置文件位置：config/zookeeper.properties
```

## Zookeeper集群中的每个Zookeeper的配置文件都必须修改

我们以三台机器为例，对应机器的ip是192.168.0.11，22，33

需要修改config/zookeeper.properties，加入下面的参数

对于node 192.168.0.11
```
tickTime=2000
initLimit=5
syncLimit=2
server.1=0.0.0.0:2888:3888
server.2=192.168.0.22:2888:3888
server.3=192.168.0.33:2888:3888
```

对于node 192.168.0.22
```
tickTime=2000
initLimit=5
syncLimit=2
server.1=192.168.0.11:2888:3888
server.2=0.0.0.0:2888:3888
server.3=192.168.0.33:2888:3888
```

对于node 192.168.0.33
```
tickTime=2000
initLimit=5
syncLimit=2
server.1=192.168.0.11:2888:3888
server.2=192.168.0.22:2888:3888
server.3=0.0.0.0:2888:3888
```

**注意：对于本机，其IP地址必须是0.0.0.0，如果写成具体的IP，整个Zookeeper将工作不正常**

## myid文件

然后，必须添加一个myid文件，文件的目录位置是上面zookeeper.properties里的dataDir所指定的目录，缺省是/tmp/zookeeper

在myid文件里，只需键入一行，就是这个Zookeeper node的自定义的唯一的id值，是整数，范围：1-255。

假设我们在192.168.0.11机器上，编辑myid文件（在目录/tmp/zookeeper下），键入
```
1
```

存盘后，我们就确定了这个Zookeeper node的id值是1。

接着，我们再到其他机器上，做上面同样的事情，唯一不同的就是myid文件里的id值不同且唯一。

## 首次配置，建议enable 4 letter commmand to zookeeper

首次启动，建议[enable 4 letter command to zookeeper](https://github.com/szstonelee/bunnyredis/wiki/How-add-4-letter-command-to-zookeeper)，方便下面的测试。

如果测试没有问题，那么可以再去掉这个开关（需要重启整个集群）

## 启动多机集群Zookeeper

然后，在每个Zookeeper集群的所有的node上启动Zookeeper
```
bin/zookeeper-server-start.sh config/zookeeper.properties
```

## 测试Zookeeper集群是否正常工作

如果你已让[Zookeeper的4 letter command起效](https://github.com/szstonelee/bunnyredis/wiki/How-add-4-letter-command-to-zookeeper)，那么你可以输入下面的命令进行Zookeeper的检查
```
echo ruok | nc localhost 2181
```

将会看到结果iamok。

然后，再查看当前Zookeeper的身份是leader还是follower，用下面的命令
```
echo stat | nc localhost 2181
```

如果是leader，你用下面的命令

```
lsof -i -P -n | grep LISTEN
```

将会看到Zookeeper监听在三个端口，分别是：2181，2888， 3888

而如果是follower，将只看到两个端口：2181，3888

然后，任意关闭一个Zookeeper进程（ctrl-c），可以是leader（而且最好是leader）

然后检查剩下的两个Zookeeper进程，发现
```
echo ruok | nc localhost 2181
```
仍然能返回正确的iamok

同时，用
```
echo stat | nc localhost 2181
```
发现leader仍然存在（切换了，如果关的是leader进程）

同时注意：需要先启动整个Zookeeper集群成功后，再启动Kafka集群。

## 再配置相关的Kafka broker集群

请参考这里：[如何安装多个Kafka Broker集群](https://github.com/szstonelee/bunnyredis/wiki/Kafka-broker-cluster)。