# 如果需要修改Kafka的配置

## 配置文件位置

Kafka目录下的config/server.properties

## broker id

如果Kafka集群不只一台，需要修改broker.id。请给集群里的每一个Kafka一个唯一数字ID。

如果只有一台，不用修改此值。

## replaction factor

如果你是三台机器做Kafka集群，请修改下面的值等于3

offsets.topic.replication.factor
transaction.state.log.replication.facto
transaction.state.log.min.isr

## log folder

如果需要，修改kafka的配置文件下的log目录定义（缺省是：log.dirs=/tmp/kafka-logs）
```
vi config/server.properties
```
然后找到log.dirs=/tmp/kafka-logs，修改成你想要的目录名

NOTE: kafka目录里不允许有lost+found子目录，如果有，请删除之

