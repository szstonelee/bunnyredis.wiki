Tip: 监控Zookeeper状态，启用4 letter word command in zookeeper 

修改config/zookeeper.properties，加入```4lw.commands.whitelist=*```。关闭Kafka，再关闭Zookeeper，再次启动让Zookeeper生效4 letter word command。

几个比较常用的Zookeeper的4 letter command示例如下：
```
echo ruok | nc localhost 2181
echo conf | nc localhost 2181
echo stat | nc localhost 2181
echo mntr | nc localhost 2181
```

参考ZooKeeper Commands: The Four Letter Words：https://zookeeper.apache.org/doc/r3.4.8/zookeeperAdmin.html

注意：不要用具有写数据的4 letter command，平时为了安全考虑，应该禁用4 letter command。
