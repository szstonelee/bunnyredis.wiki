# BunnyRedis的系统参数: bunnymem

## bunnymem的作用

BunnyRedis有一个重要的参数叫bunnymem，我个人认为是第一重要。

它告诉bunny-redis进程，如果dataset的使用量超过这个值，就应该让一些value存储到磁盘（RocksDB），从而省出内存。

所以，bunnymem越高，bunny-redis可以在内存里装载的热数据就越多，从而带来的性能就越好。但是trade off是，bunny-redis越可能被OS因为OOM而杀掉（Kill）。

注意：
1. bunnymem不等于bunny-redis进程的内存量，如果你用top命令观察bunny-redis进程，你会发现，两者完全不等。
2. bunnymem仅对本bunny-redis进程有效。也就是说，如果你愿意，你可以针对不同机器配置不同的bunnymem

## bunnymem缺省值

如果你启动bunny-redis时，没有指定这个值，bunny-redis会用缺省值，大致计算如下：

1. 给操作系统留出1G，给RocksDB留出2G，然后bunnymem = 你的真个系统的内存 - 3G
2. 如果你的Kafka和bunny-redis运行在同一机器上，bunnymem = 你的整个系统的内存 - 4.5G

NOTE: 上面的公式，我可能随时修改，因为需要根据用户的反应进行调整，以适应大部分用户。

一般而言，缺省值够用了。

## bunny-redis控制不住实际内存的限额

虽然，我们设置了bunnymem这个参数，但实际上，对于操作系统以及RocksDB引擎的内存使用和分配，bunny-redis是有心无力。

这是因为：

RocksDB的内存使用，完全根据它自己的决定而定，而且是动态的。可能后台需要一个大的compaction，这时，RocksDB就会突然分配一个很大的内存。这完全由当时的环境决定，而决定这个的参数很多，是无法控制的。比如：当前RocksDB已存储在磁盘上的数据多少以及它们是如何散列的；当前注入新的数据（也就是Write）有多快；等等

同时，操作系统对于内存分配和回收也有其动态机制，这也是无法控制的。

最后，如果本机运行了其他进程，比如：你将Kafka和bunny-redis运行在同一机器上，甚至本机的系统进程，都会用到内存，这些，都是bunny-redis无法控制的。

所以，bunny-redis可能在某个时刻，内存不够，从而被OS kill。

bunny-redis无法预测你在生产环境中所需要的最合适的内存使用量，甚至你自己都无法预测自己的生产环境，比如：你不知道做一个推广活动，你的App会来多少客户，从而带来多少的负载Traffic。

所以，如何定义bunnymem，是个不可知的艺术。

## 设置最佳bunnymem的原则

最好的bunnymem值是下面这个值

```
如果bunny-redis不被OS Kill，即没有OOM发生，同时bunnymem尽可能大
```

但这是个美丽的幻想。所以实际运行过程中，建议：

```
1. 用缺省值

2. 如果缺省值或是你设定的bunnymem值，还是会导致OOM，降低这个bunnymem

3. 如果发现很长时间系统都稳定，可以尝试提高bunnymem
```

## 操作：设置bunnymem

下面假设我们设置bunnymem为4,000,000,000这个值

### 方法一，启动带参数

例如：
```
bunny-redis --bunnymem 4000000000
```

### 方法二，修改配置文件

在br.conf里加入或修改对应行
```
bunnymem 4000000000
```

然后
```
bunny-redis br.conf
```

### 方法三，运行中动态实时修改

用redis-cli连入bunny-redis，然后输入
```
config get bunnymem
config set bunnymem 4000000000
```

注意：修改后，bunny-redis是慢慢调整其读/存盘策略，而不是一下子就将多配置的内存马上占满。但你应该在之后的一段时间里，性能发生改变或者bunny-redis进程的内存使用量有所变化。

### 注意事项：不要依赖info memory

在BunnyRedis中，你依然可以通过Redis的命令info memory来查看内存使用情况，特别是peak memory usage，但这个数据是不准确的。它不包含RocksDB（以及Kafka client library in bunny-redis，即Kafka producer和Kafka consumer）的内存使用情况。

所以，观察整个bunny-redis进程的内存使用情况，请用操作系统的命令。比如：free或top。

然后，再次提醒，bunny-redis进程内存使用量，并不等于bunnymem。但bunnymem会影响到bunny-redis进程内存使用状况（长时间而言）。

### 注意事项：来自其他机器bunny-redis的写Write

当bunny-redis设置了bunnymem，缺省情况下，如果本机bunny-redis内存严重不够，使得bunny-redis短时间内将一些value写入磁盘都，从而腾出足够的内存为新的Write准备好内存，那么bunny-redis会拒绝当前写Write的命令。

但是，bunny-redis不会拒绝来自其他机器的Write命令，必须完成，否则数据会导致不一致。

这就存在一个风险：本机由于内存紧张导致决绝本机的Redis Client的Write命令被拒绝，但是集群bunny-redis的其他机器可能可以继续接受写Write命令，从而导致本机的bunny-redis被OOM Kill。

所以，你必须站在整个bunny-redis集群角度来考虑各个机器的真正内存是否足够、各个机器的bunnymem如何配置、各个机器的写入速度有多快。

最后，你可以将那个拒绝写的开关关掉，方法是：配置参数bunnydeny。如果是yes（缺省），那么bunny-redis内存转磁盘如果来不及，会拒绝写Write命令。否则，如果bunnydeny == no，将放行Write命令。这种一般用于如下场景：开始你在一台机器上设置比较低的bunnymem，这时你根本不担心Write会导致bunny-redis被Kill，那么此时，你可以设置bunnydeny == no，如下：

```
./bunny-redis --bunnydeny no
```

或者在线修改(用redis-cli连入)
```
config get bunnydeny
config set bunnydeny no
```

## 可不可以不同的机器上的不同的bunny-redis进程配置不同的bunnymem

答案是：可以。

这样，你可以用不同配置的机器搭建整个bunny-redis集群，比如：一台8G的，你配置bunnymem是4G；另外一个32G的，你配置bunnymem是28G。只是，如果系统进入超负载，先死的会是那台8G的。但32G可以活下去，而且不会有任何数据丢失的风险，同时集群继续安全正常工作。

## 防止OOM的其他方法

并不一定要靠bunnymem这个参数来防止OOM，还有其他一些辅助方法。

详细请参考：[如何防止OOM](https://github.com/szstonelee/bunnyredis/wiki/Prevent-oom)