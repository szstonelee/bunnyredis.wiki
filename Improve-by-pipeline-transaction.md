# 通过Pipeline和Transaction提高BunnyRedis的Throughput

## Pipeline和Transaction对于读写不同的帮助原理

我们知道，[在Redis里，可以通过Pipeline提高throughput](https://redis.io/topics/pipelining)，相当原来只处理一个动作或命令（single operation），现在集合成一批动作（batch operations），从而节省服务器调度的时间，以及网络通信的成本（Round Trip少了，同时大包比小包对于TCP/IP更有效）。

对于BunnyRedis，可以用Pipeline加速读read，但对于write不可以。为什么？

因为读，BunnyRedis和Redis的处理方式一样，也是批处理。但如果涉及写write，由于写是需要Kafka来集群通信的，所以效果不大。

对于写write，有另外一个工具，可以提高BunnyRedis的throughtput，就是[Redis Transaction](https://redis.io/topics/transactions)。这个Transaction，在BunnyRedis，相当于将动作打包（即多个operation编程一条Kafka log message），中间不可以被其他写动作插入，这样的效果，就和Pipeline对于读是一样的。

在BunnyRedis里，对于Pipeline，是一条一条的执行，只节省了Round Trip，但是，如果命令有读有写，对于写的命令，必须通过Kafka同步，做完了，才能处理下一条命令。

在BunnyRedis里，对于Transaction，全部当做write对待，即使整个Transaction都是读（因为很少的Transaction只有读的）。但是，对于Kafka同步，就不一样。如果Pipeline里有十个写，需要通过Kafka同步十次，而在Transcation里，只要同步一次（因为Transaction是atomic操作）。

## 测试工具

由于ycsb不支持Pipeline和Transaction，所以，只好自己写一个工具

请参考testtool/compare_pipe_tran.py

## 测试环境

是基于Zookeeper三机集群，Kafka broker也是三机集群，bunny-redis也是启动了两个，另外还启动了一个Redis座位对比。Zookeeper、Kafka broker、bunny-redis安装在同一机器上。

由于机器限制，所以只让一台机器的bunny-redis大概60%的String key存储在磁盘上，另外一个bunny-redis的所有key都存在内存（是通过设置不同的bunnymem参数实现的）这样，方便比较BunnyRedis在纯内存访问和部分访问落在磁盘上的对比。

测试程序是单进程，单连接（一个连接到Redis，一个连接到全内存bunny-redis，一个连接到60%存储在磁盘的bunny-redis）

## 测试数据

列出的是在某个环境下执行的时间，执行有很多随机逻辑（避免磁盘的影响，更仿真真实的生产环境），但由于总次数一样，最终大家的总压力基本一致，所以，可以横向和纵向对比。

执行时间越少越好，可以认为throughput和执行时间线性反相关。

数据类型是key(string)，value长度在平均1000随机。如果是Pipeline和Transaction，每批在平均10次随机。总循环测试次数足够（总循环是10K，每个循环平均10次随机，那么总压力是100K，如果占在不用Pipeline和Transaction的角度来看）。

### get（only read)

| Pipeline(单位：秒)              |       | Transaction(单位：秒)             |  | 
| -- | -- | -- | -- | 
| redis                         | 6.723 | redis                            | 6.698 |
| redis with Pipeline           | 2.251 | redis with Transaction           | 2.927 |
| bunny                         | 15.00 | bunny                            | 15.12 |
| bunny with Pipeline           | 3.443 | bunny with Transaction           | 14.92 |
| bunny(rock 60%)               | 22.40 | bunny(rock 60%)                  | 21.96 |
| bunny(rock 60%) with Pipeline | 9.065 | bunny(rock 60%) with Transaction | 24.47 |

分析和结论：
1. 如果Redis使用读get命令，不管是Pipeline还是Transaction，都有3倍的提升
2. BunnyRedis在纯内存操作下，Pipeline有4倍的提升，但Transaction基本没有什么提升。这是因为BunnyRedis把Transaction当成write，所以会涉及Kafka的同步，而Pipeline则没有这个问题。
3. 当BunnyRedis涉及磁盘时，性能有所降低。但是，Pipeline和Transaction的规律依旧
4. 如果对比Pipeline下，Redis的读和BunnyRedis的读，差别不大（不到一倍）。特别是这是单连接，而BunnyRedis在多连接表现提升更好。所以可以猜想，BunnyRedis在读下，用Pipeline一是获得性能4倍的提升，二是和真正的Redis差别应该不大。

附：单连接和多连接的差别，可参考：[三机环境下的性鞥测试](https://github.com/szstonelee/bunnyredis/wiki/Three-nodes-benchmark)

### set（only write）

| Pipeline(单位：秒)              |       | Transaction(单位：秒)             |  | 
| -- | -- | -- | -- | 
| redis                         | 7.154 | redis                            | 7.369 |
| redis with Pipeline           | 2.827 | redis with Transaction           | 3.380 |
| bunny                         | 149.3 | bunny                            | 150.2 |
| bunny with Pipeline           | 105.6 | bunny with Transaction           | 17.74 |
| bunny(rock 60%)               | 146.3 | bunny(rock 60%)                  | 146.1 |
| bunny(rock 60%) with Pipeline | 100.7 | bunny(rock 60%) with Transaction | 16.39 |

分析和结论：
1. 如果Redis使用写set命令，不管Pipeline还是Transaction，都有2倍的提升
2. 和上面的读get正相反，对于写write，在Pipeline下，Bunny的性能并没有大幅提升，但是Transaction却又大幅提升，上面显示有9倍的提升。
3. 当BunnyRedis设计磁盘时，性能有所降低。但是，Pipeline和Transaction的规律依旧
4. 如果对比Transaction下，Redis的写和BunnyRedis的写仍有5倍的差别，这是BunnyRedis对于Write的trade-off，因为需要涉及后台Kafka的同步。但本测试是基于单连接的，但BunnyRedis在多连接下提升的效率比Redis更高，所以，我个人猜测：在写下，用Transaction，BunnyRedis的写和Redis相比，差距不大，应该小于1倍。

附：单连接和多连接的差别，可参考：[和Redis写的对比](https://github.com/szstonelee/bunnyredis/wiki/Compare-write)

### append (write needed to read first)

| Pipeline(单位：秒)             |       | Transaction(单位：秒)              |  | 
| -- | -- | -- | -- | 
| redis                         | 6.707 | redis                            | 6.543 |
| redis with Pipeline           | 2.447 | redis with Transaction           | 2.778 |
| bunny                         | 153.6 | bunny                            | 151.9 |
| bunny with Pipeline           | 114.5 | bunny with Transaction           | 14.69 |
| bunny(rock 60%)               | 197.0 | bunny(rock 60%)                  | 192.5 |
| bunny(rock 60%) with Pipeline | 157.6 | bunny(rock 60%) with Transaction | 23.49 |

分析和结论：
1. append命令比较特殊，它必须先读才能写，如果涉及磁盘，这个应该会影响比较大。所以，如果你对比上面的set命令，会发现涉及磁盘部分有一定的性能损失（和多少比例的访问涉及磁盘有关，本例中60%的访问可能落在磁盘，性能损失不超过50%）
2. 其他规律和set类似。即write命令有共同的特征。

## 参考：如何区分哪些命令适合Pipeline和Transaction

如果你想知道，哪些命令是只读的，哪些命令是写的，这样就可以选择合适的Pipeline和Transaction区别对待，请参考下面的操作手册

[Redis命令兼容性和读写区分](https://github.com/szstonelee/bunnyredis/wiki/Redis-commands)