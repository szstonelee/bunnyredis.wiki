# BunnyRedis要解决Redis磁盘存储的问题

## Redis的磁盘文件，不是为实时访问准备的

Redis的存盘文件，不管是RDB，还是AOF，都不是为了扩展数据集dataset。即这些存盘文件里的数据，在数据库运行中，用户根本无法访问，也就无法突破dataset受限内存大小这个瓶颈。Redis的磁盘存储，存粹只是内存数据到磁盘的一个备份。

这是因为，Redis是为另外一个问题而支持磁盘的。

对于数据库，我们有一个风险：万一机器掉电、操作系统崩溃、或者数据库本身有bug从而crash、或者数据库没有bug但是某个时刻内存不够从而被操作系统Kill掉，那我们存在内存里的数据就会完全丢失。

因为内存是易失的（volatile），掉电即丢失。

常规的数据库的解决方案就是：用磁盘这个非易失（non-valatile）的部件来保存数据集dataset。万一有意外发生，数据还在磁盘上，我们可以通过重启系统、重新运行数据库系统，让数据库系统从磁盘上读取原来存过的数据data，从而避免所有的数据因为上面的意外而被一网打尽。

Redis支持的磁盘存储，就是常规数据库系统的备份之道，是为了解决数据丢失（data loss）这个问题的。

## 但Redis备份就真不丢失数据吗？

不是的。当发生意外时，Redis还是会丢失数据。

这是因为，Redis写盘时，是异步Async的。即Redis接收用户的一个数据写入请求，它先在内存里改好，再返回结果给客户。然后，Redis通过异步的方式，让这个数据落盘。

这就存在一个风险：在返回给客户确认消息的时刻（response with committed message），和数据真正落盘的时刻，存在一个中间时间段。万一在这个时间段，发生了意外，就会导致Redis丢失数据。

那么你会问，Redis为什么不采用同步Sync的方式，即先写盘，然后再返回确认结果（committed response）给客户?

如果这样做，确实解决了丢失数据的风险，但是Redis不敢这样做。

原因很简单：写盘是个很慢的动作（我们称之为cost很大），如果用立刻同步写盘的方式（fsync），那么每个数据库请求都需要先等慢如蜗牛的磁盘操作完成（如果和内存速度相比），然后才能返回确认结果给客户，这将大大降低整个系统处理能力（Throughtput），以及大大提高返回结果的时延（Latency）。

具体的数字会更醒目：如果数据写入内存即将committed结果发给客户，那么Throughput可以到几十K qps甚至几百K qps。而如果每个write请求先用fsync落盘后（落盘可以晚些时候、不忙时后台慢慢处理，即异步模式），再返回committed结果给客户，那么Throughput只有几K qps，甚至可能只有几百 qps。

这个Throughput的差异竟然可以大到1000倍。

甚至常规数据库，MySQL, PostgreSQL，都不敢直接这么做。它们是通过配置来解决：如果不希望丢失数据，就启动慢速的立刻fsync同步模式；否则，就启动快速异步模式，但要承受丢失数据的风险。这又是一个trade off。

同时，对于备份，还有一个风险，就是磁盘可能彻底损坏。磁盘一般不坏，但一旦坏了，那么磁盘上的数据都会丢失。一般解决方法是多个磁盘，多个备份。但如果恰巧是最近的备份磁盘坏呢？

那么有没有方案来解决这个问题：有。

如果我们采用异步模式来提高机器的Throughput，同时我们让数据在多台机器上都有，即我们用数据库集群的方式，就可以很大程度地避免了这个问题（理论上认为接近100%）。

简而意之，就是：

1. 我们用异步的方式，将立刻fsync磁盘的慢速转化为先使用内存的快速

2. 我们用多机集群（distribute system or cluster），化解单机损坏的风险，将整个系统坏的风险降低到几乎为零

而BunnyRedis也是用这个方案解决上面这个问题的。

你忽然会问：Redis不是有多机模式吗？比如那个master/slave的Replication模式，还有很强大的cluster模式，是不是解决了这个问题？

不用急，下一页: [Redis High Availability Problem](https://github.com/szstonelee/bunnyredis/wiki/Why-redis-ha-problem)，和下下页：[Redis Consistency Problem](https://github.com/szstonelee/bunnyredis/wiki/Why-redis-consistency-problem)，我们会继续讨论这个问题。

## Redis磁盘的其他问题

Redis的备份，还有一个问题，就是如果是RDB，可能导致Latency忽然提高。

这是因为：Redis的RDB的实现用到一个技术，叫COW（Copy on Write），就是启动单独的一个RDB子进程，然后和主进程Redis（父进程）共享一个内存空间。这样，就使得备份过程中的内存不用两份，从而节省内存，避免OOM -- Out of Memory。

但是，由于COW的机制，它有一个数据结构逃不掉两份，就是Page Table。这个数据结构的创建，对于很大内存用量的进程，并不是一个cost很低的动作。Redis文档里有对此专门的论述和测试，[详细可参考Redis官网](https://redis.io/topics/latency)。

另外，COW虽然省了内存，但是备份不是一个很快完成的动作。所以在备份过程中，如果有数据的修改，那么Redis主进程和RDB备份子进程，针对这个修改的内存页，还是要两份，这也是说：在Redis长时间的备份过程中，如果write动作很多，内存需求可能会增大很多。

这也是BunnyRedis要解决的问题。