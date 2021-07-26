# BunnyRedis对Redis命令的兼容和支持度

## 前言

所有的Redis Commands，请参考[Redis官网](https://redis.io/commands)

下面分类别列出Redis的命令，以及兼容情况。下面几大类是不支持。

1. TTL
2. Block
3. Lua Script
4. Module
5. Redis Replication
6. Rediis Cluster
7. Redis Sentinel
8. AOF/RDB

如果是Read命令，那么只发生BunnyRedis集群中的一台机器上；如果是Write命令，分两种情况，有的是针对本机有效，有的是集群有效（下面列表中，如无特殊注明，即只有Write字样，即为集群有效）。集群有效指的是：本命令对于数据仅dataset的修改，将最终一致（Eventual Consistency），反应到所有集群里的所有机器上。

另外，有些命令不支持。有的是因为BunnyRedis已经替代了这个功能（最明显的就是：Redis Clusster, Redis Sentinel，RDB/AOF），有的是我偷懒没有实现，而且短期内不会实现，因为原因是：

1. 比较复杂，对于集群一致性不容易实现（或者实现了一致性也会出现很怪异的情况）
2. 我个人认为用处不大

## Strings

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| append | Write |  |
| decr | Write |  |
| decrby | Write |  |
| get | Read |  |
| getdel | Write |  |
| getex | 不支持 | TTL |
| getrange | Read |  |
| getset | Write |  |
| incr | Write |  |
| incrby | Write |  |
| incrbyfloat |  Write |  |
| mget | Read |  |
| mset | Write |  |
| msetnx | Write |  |
| psetex | 不支持 | TTL |
| set |  Write | 部分支持，里面TTL参数不支持 |
| setex | 不支持 | TTL |
| setnx | Write |  |
| setrange | Write |  |
| stralgo | Read |  |
| strlen | Read |  |

## Hashs

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| hdel | Write |  |
| hexists | Read |  |
| hget | Read |  |
| hgetall | Read |  |
| hincrby | Write |  |
| hincrbyfloat | Write |  |
| hkeys | Read |  |
| hlen | Read |  |
| hmget | Read |  |
| hmset | Write |  |
| hset | Write |  |
| hsetnx | Write |  |
| hrandfield | Read |  |
| hstrlen | Read |  |
| hvals | Read |  |
| hscan | 不支持 | 一致性麻烦，偷懒 |

## Lists

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| blpop | 不支持 | Block |
| brpop | 不支持 | Block |
| brpoplpush | 不支持 | Block |
| blmove | 不支持 | Block |
| lindex | Read |  |
| linsert | Write |  |
| llen | Read |  |
| lpop | Write |  |
| lpos | Read |  |
| lpush | Write |  |
| lpushx | Write |  |
| lrange | Read |  |
| lrem | Write |  |
| lset | Write |  |
| ltrim | Write |  |
| rpoplpush | Write |  |
| lmove | Write |  |
| rpush | Write |  |
| rpushx | Write |  |

## Sets

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| sadd | Write |  |
| scard | Read |  |
| sdiff | Read |  |
| sdiffstore | Write |  |
| sinter | Read |  |
| sinterstore | Write |  |
| sismember | Read |  |
| smismember | Read |  |
| smembers | Read |  |
| smove | Write |  |
| spop | Write |  |
| srandmembers | Read |  |
| srem | Write |  |
| sunion | Read |  |
| sunionstore | Write |  |
| sscan | 不支持 | 一致性麻烦，偷懒 |

## Sorted Sets

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| bzpopmin | 不支持 | Block |
| bzpopmax | 不支持 | Block |
| zadd | Write |  |
| zcard | Read |  |
| zcount | Read |  |
| zdiff | Read |  |
| zdiffstore | Write |  |
| zincrby | Write |  |
| zinter | Read |  |
| zinterstore | Write |  |
| zlexcount | Read |  |
| zpopmax | Write |  |
| zpopmin | Write |  |
| zrandmember | Read |  |
| zrangescore | Read |  |
| zrange | Read |  |
| zrangebylex | Read |  |
| zrevrangebylex | Read |  |
| zrangebyscore | Read |  |
| zrank | Read |  |
| zrem | Write |  |
| zremrangebylex | Write |  |
| zremrangebyrank | Write |  |
| zremrangebyscore | Write |  |
| zrevrange | Read |  |
| zrevrangebyscore | Read |  |
| zrevrank | Read |  |
| zscore | Read |  |
| zunion | Read |  |
| zmscore | Read |  |
| zunionstore | Write |  |
| zscan | 不支持 | 一致性麻烦，偷懒 |

## Bitmaps

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| bitcount | Read |  |
| bitfield | Read |  |
| bitop | Write |  |
| bitpos | Read |  |
| getbit | Read |  |
| setbit | Write |  |

## Geo

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| geoadd | Write |  |
| geohash | Read |  |
| geopos | Read |  |
| geodist | Read |  |
| georadius | Write |  |
| georadiusbymember | Write |  |
| geosearch | Read |  |
| geosearchstore | Write |  |

## HyperLogLog

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| pfadd | Write |  |
| pfcount | Read |  
| pfmerge | Write |  ||

## Transactions

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| discard | Write(本机) |  |
| exec | Write |  |
| multi | Read |  |
| unwatch | 不支持 | 一致性麻烦，偷懒 |
| watch | 不支持 | 一致性麻烦，偷懒 |

## Pub/Sub

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| psubscribe | Write |  |
| pubsub | Write |  |
| publish | Write |  |
| punsubscribe | Write |  |
| subscribe | Write |  |
| unsubscribe | Write |  |

## Streams

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| xinfo | Read |  |
| xadd | Write |  |
| xtrim | Write |  |
| xdel | Write |  |
| xrange | Read |  |
| xrevrange | Read |  |
| xlen | Read |  |
| xread | Read |  |
| xgroup | Write |  |
| xreadgroup | Write |  |
| xack | Write |  |
| xclaim | Write |  |
| xautoclaim | Write |  |
| xpending | Read |  |

## Keys

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| copy | Write |  |
| del | Write |  |
| dump | Read |  |
| exists | Read |  |
| expire | 不支持 | TTL |
| expireat | 不支持 | TTL |
| expire | 不支持 | TTL |
| keys | Read |  |
| migrate | 不支持 | cluster |
| move | Write |  |
| object | Read |  |
| persist | 不支持 | TTL |
| pexpire | 不支持 | TTL |
| pexpireat | 不支持 | TTL |
| pexpiretime | 不支持 | TTL |
| pttl | 不支持 | TTL |
| randomkey | Read |  |
| rename | Write |  |
| renamenx | Write |  |
| restore | 不支持 | TTL |
| sort | Read |  |
| touch | Write(本机) |  |
| ttl | 不支持 | TTL |
| type | Read |  |
| unlink | Write |  |
| wait | 不支持 | Replication |
| scan | 不支持 | 一致性麻烦，偷懒 |

## Server

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| acl | Write | 即使子命令是只读，也被当做集群Wrie |
| bgrewriteaof | 不支持 | AOF/RDB |
| bgsave | 不支持 | AOF/RDB |
| command | Read |  |
| config | Read/Write(本机) | 注意：子命令如果有写，只对本机有效 |
| dbsize | Read |  |
| debug | Read/Write(本机) |  |
| failover | 不支持 | replication/cluster |
| flushall | Write |  |
| flushdb | Write |  |
| info | Read |  |
| lolwut | Read |  |
| lastsave | 不支持 | AOF/RDB |
| memory | Read |  |
| module | 不支持 | Module |
| role | Read |  |
| save | 不支持 | AOF/RDB |
| shutdown | Read | 你可以任意停机，kill也行 |
| slaveof | 不支持 | replication/cluster |
| replicaof | 不支持 | replication/cluster |
| slowlog | Read | 注意：并不准确，因为有磁盘操作影响 |
| swapdb | 不支持 | 一致性原因 |
| sync | 不支持 | replication/cluster |
| psync | 不支持 | replication/cluster |
| time | Read |  |
| latency | Read | 注意：并不准确，因为有磁盘操作影响 |

## Connection

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| auth | Write(本机) |  |
| client | Read/Write(本机) | 注意：子命令如果有写，只对本机有效 |
| echo | Read |  |
| hello | Read |  |
| ping | Read |  |
| quit | Read |  |
| reset | Read |  |
| select | Read |  |

## Scripts

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| eval | 不支持 | Lua Script |
| eval_ro | 不支持 | Lua Script |
| evalsha | 不支持 | Lua Script |
| evalsha_ro | 不支持 | Lua Script |
| script | 不支持 | Lua Script |

## Cluster

| 命令 | 类型 | 其他说明 |
| -- | -- | -- | 
| cluster | 不支持 | cluster |
| readonly | 不支持 | cluster |
| readwrite | 不支持 | cluster |

