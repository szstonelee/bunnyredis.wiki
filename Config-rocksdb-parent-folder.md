# BunnyRedis的系统参数: rocksdb-parent-folder

## rocksdb-parent-folder的作用

指定当前bunny-redis的RocksDB的工作父目录。缺省是：/tmp/bunny_rocksdb

## 为什么是父目录

因为每个bunny-redis进程都被分配了唯一的一个node id，范围是[1--255]。这个node id是动态的，你不用理会，系统会保证它唯一。

但是：如果你在同一机器上，如果启动两个bunny-redis，同时是用了同一个rocksdb-parent-folder值，这不会导致冲突，因为每个bunny-redis会在父目录下创建一个子目录，子目录名就是这个动态的node id。

## 子目录会被被删除

当bunny-redis启动时，它会删干净这个子目录，因为过去的旧数据没有任何用。

为什么？看下面的解释。

## 不要备份子目录下的RocksDB数据

备份这个RocksDB目录下的数据没有任何意义，因为只有部分value存在RocksDB工作目录里，很多热数据，只存在bunny-redis的内存里。

真正所有的数据，其实是被Kafka的log保存的。

所以，如果你真想备份整个数据，请备份Kafka的Log。

我个人认为是没有必要备份Kafka Log，因为Kafka broker可以搭建多机集群，你的数据其实已经是多个副本。只要Kafka不全死，你的数据就一直在那里。

## 操作：设置rocksdb-parent-folder

下面假设我们在一个特别的目录/MyNewDisk下，放入RocksDB数据，因为可以将一个新的SSD盘mount到这个目录名。

### 方法一：启动带参数

```
bunny-redis --rocksdb-parent-folder /MyNewDisk
```

注意：目录名不能在尾部再加一个'/'，比如: ```/MyNewDisk```，这会导致bunny-redis启动报错

### 方法二：修改配置文件

方法和其他参数类似。

### 运行中动态实时修改

不可以。你只能用上面两种方法。

## 问题：是否可以配置rocksdb-parent-folder到云盘或网络盘

答案是可以。

但是，我的经验，云盘很不稳定，因为RocksDB有大量的磁盘读写，会导致云盘死掉，从而整个bunny-redis死掉。

所以云盘不建议。

至于网络磁盘，我没有试过，但是网络磁盘会带入网络时延，我觉得不划算。

所以推荐：使用本地SSD磁盘。