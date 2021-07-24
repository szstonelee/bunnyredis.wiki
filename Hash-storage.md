# Hash的存盘策略

## BunnyRedis存盘支持的数据结构

BunnyRedis只对Redis的两种数据结构存盘，一个是string，一个是hash。

string比较简单，唯一要注意的是：在Redis里，Geo, HyperLogLog, Bitmap，都是string，所以，这些数据结构，都存盘。

除了string是整数类型（比如：set abc 123），其他值value都可能存盘，也就是说，可以不占内存空间。

比较复杂的是Hash，因为Hash可能存盘，也可能不存盘。这涉及到Hash在Redis内部的编码encoding。

Redis在内部，对于Hash，有两种编码方式，一个是ziplist，一个是纯hash（即Hash Table）。

所以，BunnyRedis对于这两种Hash的编码，存盘策略也有所不同。

所以，你首先需要清楚，Redis如何对Hash编码，哪些条件下，Hash被编码成ziplist，哪种情况下，被编码成纯hash。

## Redis对于Hash编码的算法

Redis是通过两个参数，来规范Hash的编码的，详细请参考：[配置参数：ziplist](https://github.com/szstonelee/bunnyredis/wiki/Config-ziplist)

只要记住以下的总结即可：

1. 符合ziplist编码的，Hash将被变慢成ziplist
2. 一旦不符合，Hash将编码成纯hash
3. 这是个单向过程，即只有ziplist->纯hash，但不会发生纯hash->ziplist

## 当Hash编码成ziplist时的存盘策略

和string类似，当Hash被编码成ziplist时，BunnyRedis对于这个Hash，整个存盘。

即你可以将Hash当做string看待，内存保留的是Hash key，然后整个ziplist入盘（即所有的field和value），根本不考虑其中有什么field。

由于ziplist是发生在Hash这个值比较小的时候，比如：feild数有限，field对应的value的字节长度也有限，所以，性能上，不会有太大的损失。

但是，如果Hash不是ziplist数据编码，那么一般意味这个Hash很大，比如某个Hash可以有上百万个field。这时，BunnyRedis的处理就完全不同。

## 当Hash编码成纯hash的存盘策略

BunnyRedis对于所有的ziplist的Hash都存盘，但对于非ziplist的Hash（即大Hash），它只选择feild数最高的16个进行存盘，而且存盘是其中部分的field，这时，你可以理解一个大Hash，就像整个Redis的数据一样，只是，用Hash key + field，作为键值，保存在内存，将对应的value，根据需要，部分入盘（还是LRU算法，即最近使用的field不存盘，只存那些不经常访问的field）。

## 如何查看ziplist和大Hash的存盘分布

在[相关调试工具](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)里，有一个命令，可以直接查看有多少比例的ziplist存盘，以及有哪些大Hash存盘，这些大Hash，又有多少比例的field存盘。

由于bunny-redis可以任意重启，所以，你如果对当前机器的配置不满意，你完全可以修改ziplist参数书，然后重启bunny-redis，重启的bunny-redis将按新的ziplist参数进行存盘。

每个机器上的ziplist参数也可以配置不同，比如：低端机器的ziplist可以配置低些。或者，你可以将一台机器，用特定的ziplist参数进行实验和测试相关性能，以方便你在生产环境里不停尝试直到找出最适合你的ziplist。

## 建议策略和相关参数

你理解了上面的算法，你就应该知道，BunnyRedis有下面的Hash存盘策略

1. 所有的ziplist Hash，都可能存盘，类似string。如果存盘，ziplist Hash的所有value都存盘

2. 如果不是ziplist Hash，即大Hash，至多有16个被选中，其中部分feild被存盘

所以，控制ziplist参数异常重要。

如果你的ziplist选择不当，导致你的dataset里，有大量的Hash，没有被ziplist编码，那对于内存就是灾难。因为至多有16个限制的大Hash才可能存盘，其他的，对应的value都不能存盘，因此其field对应的所有value，都会永久占用内存空间。

但是，你不能将ziplist设置得过大，比如将ziplist设置成总和为几百兆甚至几个G的参数，因为ziplist是整体存盘，这也就意味，读一个ziplist的Hash，我们需要从磁盘读几百兆或者几个G的数据，那将是更大的灾难。一般建议：ziplist配置的总和在1M字节以下（可以理解为：总和 = ziplist field count * ziplist field value max length）。

即对于小的Hash，尽量用ziplist参数，让它们进行ziplist编码。

而对于大的Hash，总数尽量少些，控制在16个以下。让这些大Hash的field多一些没有关系，比如大Hash里存了几百万个field，这是好事。

16个大Hash，可以分布在不同的DB上。Redis可以使用16个DB，所以，可以每个DB都只有1个大Hash，或者1个DB就囊括16个大Hash。