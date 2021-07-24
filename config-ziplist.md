# BunnyRedis的系统参数: ziplist

## 预备知识

ziplist参数实际是两个，一起使用

一个是**hash-max-ziplist-entries**，一个是**hash-max-ziplist-value**

这两个都是源自Redis，所以，你需要先读Redis关于Ziplist的文档：[Redis用Ziplist内存优化](https://redis.io/topics/memory-optimization)

然后，请参考：[BunnyRedis对于Hash的存盘策略](https://github.com/szstonelee/bunnyredis/wiki/Hash-storages)

## 说明

BunnyRedis只对Redis下面的数据结构进行存盘

1. String（也包括：bitmap, hyperloglog, Geo，因为实际这些内部数据结构都是string）
2. Hash

但是对于Hash，有点特别。

和Redis一样，Hash在bunny-redis里有两种数据结构，一种是ziplist，由上面那两个参数决定；另外一个是纯hash，就是不能存储成ziplist的，都是纯hash。

当Hash内部被保存为ziplist时，它像String一样，被存储到磁盘。

但是当Hash是纯hash时，只有大的Hash Key的部分field里的value，才会存入磁盘。而且大的Hash Key最多只有16个可以这样操作。

我们来举个例子：

假设我们定义
```
hash-max-ziplist-entries=10
hash-max-ziplist-value=1000
```

那么，只要这个Hash key，里面的field数量小于等于10，同时每个field对应的value的字节小于等于1000字节，那么bunny-redis就用ziplist保存它，因为这个Hash key可以保存到磁盘。

如果我们操作一个Hash key，只要field总数超过10，或者某个value字节数超过1000，那么这个Hash key将不用ziplist构造，而且这个过程是不可逆的。即当一个Hash key不再用ziplist构造，那么即使你减少了一些field（或者减少value大小），它也不能再变回ziplist数据结构，它未来只能是纯hash数据结构。

当纯hash存在时，bunny-redis将挑选最多16个最大的纯hash，保留其全部field在内存，但是将部分value存入磁盘。即你可以将纯hash当做string对待，只是整个逻辑上的键值是hash key name + field name，而value是field value。

这个挑选是动态的。即

1. 最多16个，但不保证开始时一定是16个
2. 尽量大的（以field数量决定）纯hash，但不是每个hash操作就立刻决定。但最终一定是最大的16个纯hash
3. 这16个纯hash，可以自由分布在不同的DB上（总DB数也是16），但受总量16的限制

所以，一般而言，你要想好、设计好、分配好，最多有16个大hash会存盘。其他的纯hash，将不会存盘，即field value将占用内存

或者，其他Hash，都尽可能让它们符合上面的ziplist定义，从而保证这些hash，也能入盘，从而节省内存空间。

所以，要将16个大Hash，和ziplist参数，一起考虑。

你当然可以配置一个很大的ziplist参数，比如：hash-max-ziplist-entries=1Million，hash-max-ziplist-value=100G，这样会保证机会100%的hash都是ziplist数据结构。但是ziplist的访问是O(N)的，所以，过大的ziplist，将导致hash的效率极其低。因为，我们用hash，希望的是O(1)操作，而不是O(N)操作。

另外一个要注意的是：O(N)操作不一定比O(1)慢。如果ziplist不大的话，它在内存里是连续分布的，这对于CPU cache是非常友好的。而纯hash，其实是内存散落的，对于CPU cache并不好。我的个人经验（不一定准），如果整个ziplist是几K大小，对于Hash，O(N)要快于O(1)，即ziplist快于纯hash; 如果是几十K大小，基本相当。

所以，我的建议：定义ziplist参数，使它的总和不超过1M即可，同时尽量让更多的你的Hash数据能编码成ziplist。

如果做不到，尽量用大Hash，且在16个以下，这样，也能用到磁盘，从而节省内存空间。

## 操作：设置ziplist

类似[rocksdb-parent-folder](https://github.com/szstonelee/bunnyredis/wiki/Config-rocksdb-parent-folder)的操作方式，即不能动态在线修改，只能命令行，或者配置文件

## Tip: 虽然不可以在线修改，但可以不断调试

方法就是：重新启动bunny-redis，然后用上不同的ziplist参数。

甚至不同的bunny-redis进程，可以用不同的ziplist参数（比如：你的集群机器配置里磁盘并不一定都需要相同）

## 如何知道调整后的结果

请参阅[其他调试工具](https://github.com/szstonelee/bunnyredis/wiki/Debug-tools)

这个工具可以告诉你，有多少的Hash是纯Hash，有多少是ziplist编码，已经多少比例的在磁盘上。如果是大Hash存盘，是哪些key。