BunnyRedis有一个重要的参数叫bunnymem，它告诉BunnyRedis，超过这个值，就应该让一些value存储到磁盘（RocksDB），从而省出内存

这个值，不指定缺省时，是整个系统的80%。

一般而言，缺省值够用了，但如果发生了下面情况或者经常OOM，你应该适当调整这个值

### 应该留出一定的量给操作系统和RocksDB engine

操作系统会用到一定的内存，我觉得最少应该给操作系统1G的内存。建议在1G-2G之间。

同时，RocksDB engine工作时，也会用到一定的内存，给它至少1G的内存.建议1G-3G。

注意：RocksDB的内存，不在BunnyMem这个参数中计算，但会属于整个BunnyRedis进程的内存。你只能通过top观测，加上当前bunnymem值，来推测RocksDB用了大概多少内存。

### 如果有其他程序也在本机上运行

比如：为节省资源，有时让Kafka和BunnyRedis共享一个机器。这时，应该给Kafka留出一定的内存，建议1G-2G之间。

如果还有其他工作程序（比如：你的系统监控程序），请参考这些程序的内存使用量，留出一定的内存。

剩下的，才是bunnymem的配置。如果你不了解，请用缺省启动（不配置任何bunnymem值），然后在实践中，去观测内存的使用情况，同时在线实时动态调整bunnymem值。

### 如何设置bunnymem

#### 方法一，启动带参数

例如：
```
bunny-redis --bunnymem 4000000000
```

#### 方法二，修改redis.conf文件

在redis.conf里加入
```
bunnymem 4000000000
```

然后
```
bunny-redis redis.conf
```

#### 方法三，运行中动态实时修改

用redis-cli连入BunnyRedis server，然后输入
```
config get bunnymem
config set bunnymem 4000000000
```

注意：修改后，BunnyRedis是慢慢调整其读/存盘盘策略，而不是一下子就将多陪的内存马上占满。但你应该看到在之后的一段时间里，性能得到提升。

### 注意事项：不要依赖info memory

在BunnyRedis中，你依然可以通过info memory来查看内存使用情况，特别是peak memory usage，但这个数据是不准确的。它不包含RocksDB（以及Kafka client library in BunnyRedis）的内存使用情况。

所以，观察整个BunnyRedis进程的内存使用情况，请用操作系统的命令。比如：free或top。
