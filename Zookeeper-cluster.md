# 如何配置Zookeeper作为集群（replicated mode）

配至文件位置：config/zookeeper.properties

在生产环境中中，我们考虑Zookeeper也作为cluster，这样可以使系统更健壮，即提高了Zookeeper的HA。

注意：和kafka以及bunny-redis的数量不一样，如果Zookeeper作为cluster（replicated mode），那么Zookeeper必须至少3个进程（建议分布到三个独立机器上，否则HA的意义不大）

需要修改config/zookeeper.properties，加入下面的参数（我们以三台机器为例）

```
initLimit=5
syncLimit=2
server.1=<Zookeeper1 ip address>:2888:3888
server.2=<Zookeeper2 ip address>:2888:3888
server.3=<Zookeeper3 ip address>:2888:3888
```

一般而言，三台机器的config/zookeeper.properties应该一模一样。作为一个选择：你可以将这个文件放在一个公共目录里，然后启动Zookeeper时，带入这个公共配置文件路径。

同时注意：需要先启动整个Zookeeper集群成功后，再启动Kafka集群。