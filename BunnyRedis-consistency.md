# BunnyRedis的一致性Consistency

## 预备知识一：BunnyRedis准备解决Redis的一致性什么问题

请参考: [Redis一致性Consistency问题](https://github.com/szstonelee/bunnyredis/wiki/Why-redis-consistency-problem)

## 预备知识二：一致性模型

请参考：[Jepson Consistency Models](http://jepsen.io/consistency)

一致性Model: ![Alt Text](https://jepsen.io/consistency/models/map.svg)

## 一致性图的说明

这个图中有左右两大部分，左边是从Transaction角度（注意：不是Redis的Transaction）来看待一致性，即当有并发存在，且Transaction中间结果（或者准确而言，这个transaction operation所涉及的多个objects）可能产生互相干扰时，数据库系统针对这个多objects中间态能提供哪些一致性保证。

右图则不考虑并发中间结果的互相干扰（或者更准确而言，我们的所有操作都是单一Object，Redis的Transaction理论上也是单一Object，或者叫serialization更准确），只考虑顺序和相关逻辑的一致性保证。

由于BunnyRedis和Redis一样，是K/V系统，每个操作都是原子性Atomic的，所以，我们不存在左图的可能。所以，我们只需要讨论右图的一致性问题。

## Read Your Writes

**BunnyRedis支持Read Your Writes。**

如果第一个Redis Client向连接的一个bunny-redis发出了一个针对key的Write请求，然后它马上发出一个针对这个key的Read请求，而且只要这两个操作之间没有其他Redis Client修改这个key，那么BunnyRedis将保证第一个Redis Client能看到它刚修改的值。

## Monotonic Writes

**BunnyRedis支持Monotonic Writes。**

如果第一个Redis Client向它连接的bunny-redis发出前后两个Write，w1和w2，则系统中所有的Redis Client（包括第一个Redis Client）看到的结果顺序都是：w1，然后w2。如果中间这个key（或两个key)没有被其他Redis Client修改，同时其他Redis Client一直监视这两个key（或同一个key）。

即任何一个Redis Client不可能先看到w2，然后再看到w1。

所有的Redis Client，既包括连在和第一个Redis Client同一个bunny-redis的客户，也包括连接整个集群里其他bunny-redis的客户。

## Monotonic Reads

**BunnyRedis支持Monotonic Reads。**

举个例子会更容易理解：

如果某个Redis Client发起r1前，key(abc)=111，然后Redis Client发出r1，而r1到达bunny-redis时，正好key(abc)被修改成值222，即r1和key(abc)=222状态是相关的。如果未来Redis Client再发出r2而且这个r2是针对Key(abc)而去的，那么r2肯定看不到key(abc)=111这个值。我们假设这个过程中，再没有其他针对key(abc)的修改，而且Redis Client是同一个Session（在BunnyRedis里，必须维持同一个bunny-redis连接才算同一session）

注意：在分布式系统里，Monotonic Reads可能会更复杂。我们来看一个复杂的session案例。
```
如果Client维持一个session（实现方式就是Client维持一个unique id，然后连入服务器时报上这个id），
Client连入集群的服务器1，然后再切换到服务器2，它用同一个session，
那么集群会认为这个Client是同一个，不管是服务器1，还是服务器2。

那么Monotonic Reads的表现应该如下：

如果有write针对key(abc)写入值222，然后Client发出一个r1请求，读到key(abc)=222，
这时，Client可以切换到集群另外一个服务器，然后维持自己的session，
然后，Client发出请求r2，这时，Client应该保证能看到key(abc)=222。
```

但在BunnyRedis中，如果Redis Client断开到一个bunny-redis的连接，然后连入另外一个bunny-redis，它不会被认作同一个session，因为BunnyRediss系统没有任何id去标识这个客户，或者说，BunnyRedis标识这个Client的session就是这个TCP连接。

所以，BunnyRedis支持Monotonic Reads，但不是那种服务器可变，session不变的Monotonic Reads，因为BunnyRedis中，一个Redis Client只要切换服务器，那么session就变了，即对于BunnyRedis分布式系统而言，它不是同一个Client。

## Writes Follow Reads

**BunnyRedis支持Write Follow Reads。**

一个Redis Client做了一个读read，这个read是和某一个w1相关的。未来，这个Redis Client做了一个w2，那么系统保证：对于这个Redis Client，它只能看到w1，然后w2。

这个和Monotonic Writes不同的地方是：

1. Write Follow Reads里的w1，可能是其他Client发出的
2. Write Follow Reads这个保证，只针对自己这个发出read的client

## PRAM

PRAM主要是针对Memory Order的，所以不做进一步讨论。

**BunnyRedis支持PRAM。**

## Causal

**BunnyRedis支持Causal。**

举个例子：

Redis Client A提了个问题：你吃过午饭了吗？

Redis Client B读到这个问题，然后回答：我吃了。

Redis Client C也读到这个问题，然后回答：俺未食。

那么，对于Redis Client A, B, C，它们只能看到这样的顺序：

要么是："你吃过午饭了吗？“ -> "我吃了"

要么是："你吃过午饭了吗？" -> "俺未食”

绝对不会出现这样的顺序："我吃了” -> "你吃过午饭了" 或者 "俺未食" -> "你吃过午饭了"

**更进一步，BunnyRedis支持Convergent Causal**

即最终，对于Redis Client A, B, C，大家看到的要么是：

"你吃过午饭了吗？“ -> "我吃了"，或者，"你吃过午饭了吗？" -> "俺未食”

而不可能出现：

有的Client最终看到："你吃过午饭了吗？“ -> "我吃了"

有的Client最终看到："你吃过午饭了吗？" -> "俺未食”

即Eventually Consistency

## Sequential

**BunnyRedis支持Sequential。**

这个顺序保证可以如下表述：

1. 如果一个Client的Write动作是顺序的，那么这些顺序Write动作，在整个集群的Write里也是顺序的
2. 所有Client看到的所有Write动作，都是一模一样的顺序

## Linearizable

**BunnyRedis不支持Linearizable**

对于Linearizability的分析，可以参考我之前的一个帖子：[ZK是强一致的吗？](https://www.zhihu.com/question/455703356/answer/1847949827)。

虽然上面的帖子分析的是Zookeeper和etcd，但是也适用这里。





