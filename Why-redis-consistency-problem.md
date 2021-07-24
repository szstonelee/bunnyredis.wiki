
# BunnyRedis要解决Redis的一致性Consistency问题

## 前言

前面说过，Redis在解决HA问题时，用的是master/slave模式。

master是可以接受客户端的写write，而slave不可以。

而且，master/slave只能有一个为master（slave可以多个）。

为什么Redis不采用master/master模式，这是因为要考虑一致性consistency问题。

## master/master的一致性麻烦

我们来看一个案例，集群如果两台服务器，我们称之为s1和s2，采用master/master模式，即两台机器都接受写，会有什么Consistency问题。

假设有两个客户端c1和c2，c1只连接s1，c2只连接s2，都对一个key(abc)写入值，c1写的值是v1，c2写的值是v2。那么就存在如下的不一致：

```
s1: key(abc)=v1，s2: key(abc)=v2
```

我们给集群服务器做一个优化，让s1修改完自己值v1之后，也向s2写入（即s1向s2发出同步信息），但s2不必做类似的动作。

这时，上面的问题好像解决，但是同样存在一个时机，让s1和s2的数据不一致，如下：

```
如果s1先改成v1，然后向s2发出同步信号，这时，s2的值也变成v1，

但s2刚同步完数据，就收到c2发出的v2，因此s2将key(abc)改为v2，

这时，就又出现了不一致。s1: key(abc)=v1, s2: key(abc)=v2
```

集群服务器再做一个优化，让s1和s2改变任何数据时，都向对方发出同步信息。

这好像能解决上面的问题，但还是会发现不一致的现象，如下：

```
s1先修改了自己的key(abc)=v1，然后发向s2发出同步v1的消息；

恰巧s2也同时这样操作(但针对的是v2)。这时，s1会收到s2的同步信息v2，将值改为v2；

同样地，s2也是如此，先收到c2的v2值，修改为v2，然后才收到s1的同步信息v1，将值改为v1。

这就又不一致了。s1: key(abc)=v2, s2: key(abc)=v1
```

集群服务器再做一个变化，先发同步信息，等有了对方的确认后，再修改自己的键值。

但这还是会出现问题，见下面的案例：
```
s1发出同步信息v1，必须等到s2返回确认信息（即s1通过消息确认s2写了v1），s1才能修改成v1。

但是，如果s2也正好做同样的事，这样s1就会处于这种境界：在等待s2确认v1时，s1收到了s2发的同步信息v2。

s1就不知道该如何进行下一步？

1. 如果s1不修改自己的内存值为v2，然后给s2反馈确认（确认v2的同步），s1和s2会陷入互相死等待从而无法前进；

2. 但如果s1先修改了自己为v2，并且给了s2以确认信息；
接下来，它将收到s2的确认写入v1的信息，s1应该将自己的值改为v1；
问题是，s2也是同样的逻辑，将自己的值改为v2。
```

解决这个缺陷的办法有，如下：
```
任何服务器，在修改自己的键值，和同步其他服务器，必须做成一个atomic，
即只有确认被同步的服务器已经修改了自己的同步值，才能修改自己为此值，而且这中间不可以被打断。

即s1收到s2发来的对key(abc)的同步信息v2，需要暂时缓存起来不处理，等待s2完成对v1的同步，然后自己也写入v1，
即优先做完v1的双机同步后，然后才能接下来处理这缓存（等待）v2的同步。

但这就存在s1和s2都认为自己的同步应该优先，从而陷入互相死等待的可能。

于是，我们还得给这两个冲突的同步排个序，有先有后，对于先到的处理完所有流程后，才能处理下一个。
而且，s1和s2还得达成一个共识（对同时发生的事情进行排序后的双方一致认可）: 哪个atomic同步需要优先处理。

这不仅逻辑复杂，而且效率极其低下。
```

所以，一个简化的方案就是：

不采用master/master方案，而是master/slave方案。

即任何修改（write）只能到一台标志为master的机器上执行，然后由这个master将同步信息发给另外一个slave，这样，就保证了数据一致性。

换言之，如果你看了上面master/master的这么多问题，master/slave本质是针对master/master的一个简化
```
1. 排序order：只在一台指定的机器上计算次序（也就是承认机器有差异，并不平等），
因此对于distribute system就只有一个次序，从而避免了各个自以为是从而发生不一致

2. 共识consensus：用独裁的方式取代互相吵闹达成一致，从而带来集体效率的极大提升
```

但正如我们上一页：Redis的HA问题的分析，master/slave方案有自己的不足：

1. c1和c2必须区分哪个是master，哪个是slave，从而不能自由地对任何服务器发出read/write命令
2. 无法对写write进行横向扩展scale-out，因为只有一个master。

同时，在发生master/slave切换时，仍然存在不一致的可能，见下面的分析

## master/slave在故障切换时，仍然有不一致问题

假设有下面一个场景，我们还是可能发生不一致

```
s1是master，s2是slave。s1收到v1请求，然后通过同步，将s2同步成v1。

这时，发生了网络故障（network partition），s1被隔离出整个集群。
这时，为了让整个集群能继续服务，我们必须提升s2成为master。

然后s2接受到了一个v2的请求，然后写入v2。由于s1此时还被隔离在整个集群之外。所以，s1不可能同步这个v2。

这时，网络恢复了，s1回来了，然后s1就处于一个尴尬的地位：

1. 如果s1还认为自己是master，那么还是会出现上面分析的master/master的不一致问题

2. 如果s1和s2通信，确认自己变成了slave，但它已经漏掉了v2的同步（因为之前的网络隔断），
所以，这时s1是v1，而s2是v2，尽管经过灾难恢复，集群继续保持master/slave模式，但不一致出现了
```

你可能会说，当s1返回集群时，不光确认自己是否降级为slave，同时，让s1必须和s2互相检查一下同步信息的一致性（比如：双方确认总共发生了多少次同步计数），

但问题是：
1. 互相检查的时机如何选择，因为双方的通信是异步的，可能会出现暂时的不等，
2. 如果确实发现了双方同步计数不一致，又改如何处理这个不一致，难道双方将历史的log全部对账一遍吗？

最后，在Distributed System里，对于单一master集群系统，如果某个时刻两个node都认为自己是master（即使这只是一个很短的时间窗口），这个场景叫做**brain split**。在brain split时，如果发生了数据写入，你会发现对于一致性，这是无解的（也就是上面分析的那些master/master问题）。

## master/slave还可能发生数据丢失data loss

我们用多机组成集群，有一个很大的需求，就是希望解决data loss问题。在Redis限于内存里讲到过，因为性能问题，我们无法做到对每个一个write，都做fsync的磁盘处理，我们希望通过内存+网络的多机来化解这个磁盘性能瓶颈。

但是，在master/slave里，存在一个可能，就是master先更新了数据，然后给了客户committed确认，然后再去同步slave。如果恰巧给客户committed答复之后，然后同步slave之间，发生了master crash and die forever（比如：磁盘坏），那么这个committed的data，就是丢失的data。

## BunnyRedis的解决之道

BunnyRedis的组件bunny-redis，采用了master/master模式，它是如何解决这个consistency问题的？

这是由于BunnyRedis启用了Kafka，而Kafka，并不是master/master模式。

Kafka broker集群，在任何时间只有一个leader（你可以认为就是master的别称），而且所有被committed的data，必须在所有的Kafka broker里存在，才能被确认成committed。

我称之为**Half Master/Master**模式。

```
即你的整个集群cluster系统里，必须至少有一个组件（一般是底层组件）不采用master/master模式，
从而保证一致性。

但是其他依赖这个底层集群组件的上层集群组件，可以用master/master模式，
从而可以达到整个系统的强一致，同时获得master/master的好处。
```

即在BunnyRedis系统里，分两层。对用户的那一层组件集群，称之为bunny-redis集群，是master/master模式，而下面的支撑集群组件，即Kafka集群（可以再细分为Kafka broker集群和Zookeeper集群），不是master/master模式的。

这就带来master/master模式的好处：

1. 客户无负担，任意读写
2. 对于读和写，均是scale out
3. 我们不用对每个write，立刻进行磁盘的fsync，没有data loss的风险，同时提高性能

详细，可以参考：

1. [Kafka is Database](https://github.com/szstonelee/bunnyredis/wiki/BunnyKafka-is-database)

2. [BunnyRedis架构](https://github.com/szstonelee/bunnyredis/wiki/BunnyRedis-architecture)