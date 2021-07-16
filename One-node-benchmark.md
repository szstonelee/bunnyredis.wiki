# 单机性能测试

## 测试工具

注意：不要用Redis自带的测试工具[redis-benchmark](https://redis.io/topics/benchmarks)测试BunnyRedis甚至Redis的性能，这个工具并不准确，如果你深挖进去，发现它针对的数据集dataset最后其实只有一条，与其说它测试服务器的整体性能，不如说它测试服务器网络部分的性能更准确。我们真实的环境需要大量的key，而且dataset远远大于内存，大部分value应该存储在磁盘上，用这个工具根本就测不出我们实际的Benchmark。

Redis还有一个稍微好点的Benchmark工具: [memtier_benchmark](https://github.com/redislabs/memtier_benchmark)，但我没有用过。我最后选择更好更通用的ycsb，这个工具非常好，比上面两个都要强，而且能模拟接近我们想要的真实的生产环境。

所以，整个BunnyRedis的性能测试基于ycsb。个别地方yscb也做不到，我专门写了工具，你在相关章节里会看到。

[请参考ycsb安装和相关说明](https://github.com/szstonelee/bunnyredis/wiki/Install-ycsb)

## Round Trip的影响和数据热身

下面的测试，是基于ycsb连接本地的bunny-redis。如果你基于网络测试，有一个Round Trip，即网络消耗会影响最后的结果，使性能效果降低，但不会指数级降低，基本还是一个数量级。不过，网络测试更符合真正的生产环境，对于大规模使用，大部分redis client还是不和server在同一台机器上。

另外，测试时，请多运行几遍。因为开始的数据，很多是分布在磁盘的，所以前面几次（甚至十几次）的数据都偏低，因为刚注入的测试数据还没有根据测试的需求，让经常访问的数据留在内存。只有你多运行几遍，让数据热身，使得测试的数据大部分都在内存，这时，下面的测试数据才有意义，这也符合我们的生产环境，即数据有冷热之分，经常访问的数据应该在内存。

## 机器情况

内存7.6G，2vCPU(Intel Cascade Lake 3.0GHz), CentOS8.0，本地双SSD，每个SSD 50G（实际使用，一个SSD存Kafka Log，一个存RocksDB数据）

测试是用的ycsb的标准数据，Key是Hash类型，每个Hash有10个field，每个value是1000字节，在Server端用ziplist数据结果存储，每次修改都改整个key。

## 注入data set

用ycsb注入：Key是Hash，总共500K，每个key有10 field，每个value大小1K，按Ziplist存储。

由于ycsb无法注入更多的数据（否则会timeout或内存不够，因为ycsb是尽量用一个hmse来完成）。我写了一个Python，可以继续注入String 10M，平均每个value大小1K

dataset大小总计：500K * 10 * 1K + 10M * 1K = 15G

NOTE: 注入的datasset是15G，所有的Hash应该是5G，但实际内存分配不可能完全紧凑，而且还有一些额外数据的消耗，所以实际的内存相比对应的dataset，我个人估计有20%~30%的消耗。这也是你在下面看到，虽然我们测试的是针对5G的Hash，但不管如何读取，总有近一半的Hash在磁盘上。

## 内存和磁盘分布

参数bunnymem: 4,000,000,000 (4G)

然后多次读取hash，使string尽量分布到磁盘不干扰测试（因为ycsb只能基于hash）

String，100%存在磁盘

Hash，40%存在磁盘

内存7.6G，Used 6G, Free 0.4G，OS Cache 1.1G，bunny-redis 4.6G, Kafka(Java) 1.1G

Kafka disk size: 6.5G, RocksDB disk size: 9.5G

NOTE: 
1. Kafka和RocksDB都启用了压缩，所以硬盘占用大小并不等价于多少value存盘。一般估计，互联网的数据集的压缩率最糟糕也能到50%。
2. 如果BunnyRedis是重新启动恢复数据，会发现RocksDB占用磁盘达到13G，bunny-redis也达到5.6G。这是RocksDB，Kafka的算法决定的（恢复阶段是一批一批读，而且中间加了延时，避免OOM）。

## Ratio: data set / mem 

15G / 4.6G = 3.3

# 测试结果

## BunnyRedis

### 全内存

recordcount = 200000

| 线程数(客户端并发数) | Throughput(ops of key) | Throughput(ops of field) | P95(us) for key | P99(us) for key |
| -- | -- | -- | -- | -- |
| 1 |  21070 | 210700 | 53 | 68 |
| 2 |  38270 | 382700 | 65 | 119 |
| 4 |  27651 | 276510 | 65 | 298 |
| 8 |  49726 | 497260 | 259 | 409 |
| 16 |  50594 | 505940 | 38 | 485 |

### 10%-20%的key会访问到磁盘

recordcount = 330000

| 线程数(客户端并发数) | Throughput(ops of key) | Throughput(ops of field) | P95(us) for key | P99(us) for key |
| -- | -- | -- | -- | -- |
| 1 |  8015 | 80150 | 308 | 689 |
| 2 |  12622 | 126220 | 207 | 630 |
| 4 |  8835 | 88350 | 290 | 1380 |
| 8 |  28185 | 281850 | 375 | 1013 |
| 16 |  32628 | 326280 | 716 | 4835 |

### 33%-66%的key会访问到磁盘

recordcount = 400000

| 线程数(客户端并发数) | Throughput(ops of key) | Throughput(ops of field) | P95(us) for key | P99(us) for key |
| -- | -- | -- | -- | -- |
| 1 |  5868 | 58680 | 335 | 613 |
| 2 |  6784 | 67840 | 360 | 764 |
| 4 |  6580 | 65800 | 579 | 3291 |
| 8 |  2918 | 29180 | 1460 | 107327 |
| 16 |  9941 | 99410 | 3399 | 53407 |

## Real Redis的对比

NOTE: 由于纯Redis装不下上面的data set，所以，我们只装入部分（hash）的数据

注入后，看到内存：used 6.3G，free 0.8G, OS Cache 0.5G, Redis 4.9G, Kafka 1.1G(上面未释放)

recordcount=200000 (400000也可以，没有区别)

| 线程数(客户端并发数) | Throughput(ops of key) | Throughput(ops of field) | P95(us) for key | P99(us) for key |
| -- | -- | -- | -- | -- |
| 1 |  22935 | 229350 | 52 | 60 |
| 2 |  38684 | 386840 | 66 | 108 |
| 4 |  41788 | 417880 | 129 | 186 |
| 8 |  54899 | 548990 | 221 | 324 |
| 16 |  56258 | 562580 | 408 | 654 |

# 总结

1. BunnyRedis没有黑科技，当访问都落在内存上，其性能和Redis几乎一样。
2. 当访问机会更多落在磁盘上，性能也开始大幅下降，访问磁盘机会越少，则性能越接近内存。
3. 一般而言，线程数（并发客户端）提高，会带来性能的提升，但需要注意：不是线程增加就一直增加，也不是线程数多，就一定胜过线程数少，因为这涉及一个时机，如果并发访问正好一起针对内存，那么性能会提高，因为内存速度大大高于网络，但如果并发访问正好都发生在磁盘上，实际会导致性能可能降低，因为磁盘永远都是最差的那个，会造成后面的访问等待，导致throughput降低和latency恶化。
4. 上面是用的uniform方式（每个Key都平等的获得访问机会），实际互联网访问方式是zipfian，即越热的key得到的访问越多，所以，大部分production app应该应该好于上面的数据。但由于zipfian的测试时间太长（一个测试需要几百天），所以只能用uniform来参考。但你的应用（因为uniform的访问模式很少见）所获得的性能，应该比上面测试的数据要好，只是有多好我不知道而已
5. 越好的机器带来的好处越多，首先是内存大，可以装下更多的data set，也能使key的访问落在内存的机会越多，其次，是内存增大，OS，Page Cache，Kafka，RocksDB所占用的内存相对比例就会更低（本案例中bunnymem只占整个内存的50%，如果你使用64G的机器，那么bunymem可以占到90%以上），最后CPU的增大也可能带来一定的好处（但我个人认为好处不会太多，相比内存而言，更多的钱花在内存上更值得）。上面的测试用的机会是最低端的机器（8G，2核，Kafka共用），所以一般而言，你的机器上BunnyRdis的性能将好于上面的数据。
6. 以上测试是介于bunny-redis的share模式编译（更准确而言，是lite编译，即所有都是动态链接库）。如果bunny-redis用static编译和运行，其本身需要更多的内存，请适当减少bunnymem 0.5G-1G之间。
