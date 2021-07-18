# BunnyRedis的系统参数: bunnymem

## bunnymem的作用

BunnyRedis有一个重要的参数叫bunnymem，我个人认为是第一重要。

它告诉bunny-redis进程，如果dataset的使用量超过这个值，就应该让一些value存储到磁盘（RocksDB），从而省出内存。

所以，bunnymem越高，bunny-redis可以在内存里装载的热数据就越多，从而带来的性能就越好。但是trade off是，bunny-redis越可能被OS因为OOM而杀掉（Kill）。

注意：bunnymem不等于bunny-redis进程的内存量，如果你用top命令观察bunny-redis进程，你会发现，两者完全不等。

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

## 防止OOM的其他方法

并不一定要靠bunnymem这个参数来防止OOM，还有其他一些辅助方法。

详细请参考：[如何防止OOM](https://github.com/szstonelee/bunnyredis/wiki/Prevent-oom)