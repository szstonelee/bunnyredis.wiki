# BunnyRedis架构五：融合其他异构数据库

## 前言

我们用BunnyRedis，有时希望，数据不是只封闭在这个集群系统内，也能和其他数据库系统对接。

Redis在这方面做得并不好。

比如：很多时候，我们将Redis作为一个Cache（因为它快），同时将真正的数据放在一些关系数据库（因为它慢、但它有ACID保障），如MySQL。因此，我们的程序App需要有两个连接，一个连接到Redis，一个连接到MySQL。当读时，我们先到Redis里去读，读不到，我们再到MySQL去读，然后将读到的数据再写到Redis里，以方便下次能直接从Redis直接读取。写的时候，我们不仅要更新MySQL，同时，我们也必须更新Redis里的数据。

这有几个缺点：

1. Redis Client App复杂，必须支持两边的读写，要用到两个数据库客户端库
2. 当有并发时，会出现不一致。详细可参考下面这个图
3. 当写入一个数据库后但写入另外一个数据库前，Redis Client App发生crash，我们会在另外一个数据库里丢失数据

注：下图中国地区可能看，解决办法是：sudo vi /etc/hosts add a line of: 199.232.68.133 raw.githubusercontent.com

<img src="https://github.com/szstonelee/redisoo/raw/master/doc/inconsistency.jpg" width=800>

于是，我早期针对这个问题，还特意开发了一个工具，[Redisoo](https://github.com/szstonelee/redisoo)，去解决这个问题。不过这个工具只是一个基本模型，要成为一个完整的解决方案还有很多事要做。

BunnyRedis也面对同样的需求，而且很多时候，我们也希望能导出/导入（Export/Import）其他数据源的数据，以便实现更多的功能。

比如：

1. 你希望BunnyRedis的数据能导出到自己的数据仓库或大数据系统，以便做分析
2. 你希望BunnyRedis和自己的ElasticSearch系统对接，以便提供更强大的几乎实时的搜索特性

业内有两个工具，都是有名的黏合工具（glue tool）

1. Python，它可以很容易和其他语言对接
2. Kafka，它很适合作为众多异构数据库的中心黏合点

幸运的是，BunnyRedis是基于Kafka的，所以，我们也能很容易地实现和其他异构数据库的对接

## 图示

```
                        ****************
                        *  BunnyRedis  *   
                        **************** 


***************************           **************************************
*  Kafka Connect cluster  *     or    * Your App with Kafka Stream library *
***************************           **************************************


      ***********         ******************          *****************
      *  MySQL  *         * Your data file *          * ElasticSearch *
      ***********         ******************          *****************
```

## 相关帮助

细节我不再描述，大家可以参考Kafka的官网文档

* [Kafka Connect](https://kafka.apache.org/documentation/#connect)

* [Kafka Stream](https://kafka.apache.org/28/documentation/streams/)

BunnyRedis的编码，请参考：

源文件：src/streamwrite.c

里面的四个函数：
* marshall_for_no_exec()
* marshall_for_exec()
* parse_msg_for_no_exec()
* parse_msg_for_exec()

## 特别说明

1. 对于数值的编码，BunnyRedis像Redis一样，采用Small Endian

2. 理论上，你可以用Kafka Connect和Kafka Stream向BunnyRedis注入(Import)数据。但还有一个方法是直接向bunny-redis写入数据，用的是Redis的常规命令。即你有两个Import通道，一个可以从Kafka直接注入，一个则通过bunny-redis用Redis命令注入。我个人更倾向bunny-redis注入，因为不用考虑编码问题，以及下面的安全性问题

3. 注入Redis的命令不能有被BunnyRedis禁止的，否则将破坏数据一致性。BunnyRedis对于不通过bunny-redis注入数据（即用Kafka Connect和Kafka Stream）是不做任何检查的。详细可参考[哪些Redis命令不可以用于BunnyRedis](https://github.com/szstonelee/bunnyredis/wiki/Redis-commands)