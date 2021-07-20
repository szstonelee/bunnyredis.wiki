# BunnyRedis要解决Redis的高可用HA问题

## Redis的高可用High Availability的解决方案

Redis解决高可用High Availability的方案是很经典的master/slave方案。

即一个集群里，只有一个master，然后master复制自己的数据给一个或多个slave。这样，万一master死掉了，由于slave有同样一份数据，因此让slave可以升级为master从而接替关键的死者。

master和slave的区分在于哪个node接受写Write。能接受客户发出的写Write请求的node，就是master，而slave的数据变更，全部来自master的同步数据。

这是当前很多主流数据库的解决方案，比如：MySQL。

至于Redis的cluster，如果你细看，其核心还是master/slave。即数据先分片（shard），对于每一个分片，还是一主多从，即master/slave的传统方案。只是cluster要处理更多的问题：如果shard会发生改变，有一个更复杂的rebalance问题要解决。

master和slave可以解决High Availability问题。当master死掉了，通过手工操作，或者自动Failover（比如：监测一个node的死活，health check），让slave提升自己来代替master，从而让整个集群继续工作。

## master/slave的缺陷

master/slave的问题在于：只有一个master能接受写write。这会让客户端App变复杂。

你的客户端应用必须能区分哪个是master，哪个是slave，然后针对服务器的不同角色做不同的read/write处理。

同时，客户端App还需要知道所对应的服务器的角色变化，比如：slave提升为master，来调整自己的read/write策略。

我们采用集群还有一个目的，就是希望增加机器，能提升整个集群的性能。比如：如果一台机器能每秒一百万次请求，我们希望增加一台机器到这个集群，整个集群的处理能力能翻倍douoble，到二百万每秒。这个被称之为scale-out。

但是：master/slave方式对于read可以很好地scale-out，但对于write，却不能做到。

至于Redis为什么只能一主多从，这涉及一个consistency问题，我会在下一页：Redis Consistency Problem，来分析这个问题。

## BunnyRedis的解决方案

BunnyRedis的解决方案是：master/master模式。

即集群中的任何一个bunny-redis，都是master，都可读可写。但这需要解决master/slave的那个consistency问题。这个我们在下一页会有详细解释。

如果我们在解决consistency的前提下，能够提供master/master模式，带来的好处是显而易见的。

首先，对于客户端，降低了复杂度。它可以自由地向任何一个服务器node发出read/write。

其次，我们不仅scale out了read，我们还scale out了wite。

## 集群管理的方便性

因为集群有多个，所以，服务器如何加入这个集群，如何退出集群，以及服务器角色如何改变（比如从slave提升为master），就是一个管理问题。

Redis这方面也存在问题，就是太过于复杂。特别是cluster的解决方案，那些文档涉及的配置和管理相当复杂，而且用户的客户端App也必须针对这个管理进行动态调整，所以同时增加了客户端程序的复杂度。如果你去查看，很多Redis的client库不支持cluster的API。

而BunnyRedis力求简化这个操作，加入一个新的机器到集群，就是简单地启动一个进程。而从集群退出一个机器，就是简单的ctrl-c或kill。

而对于BunnyRedis集群，原来的Redis client根本就不用调用Cluster API。因为对于这些Client，它们只看到一个standalone的兼容Redis协议的服务器，眼里无Cluster，但实际系统确是Cluster。这样的透明，对于Redis client而言，要轻松很多。

