# BunnyRedis架构六：负载平衡和自动恢复

## 前言

集群管理不仅仅是增加、减少一个服务器到集群中，我们还希望：

1. 如果增减服务器，那么负载也能平衡。比如：2台集群变成3台，原来每台50%的负载，将自动调整为33%/每台。这叫负载平衡，Auto Load Balance

2. 如果服务器停机或死亡，对应的客户端程序App能自动切换到其他服务器上，并且未来会有新的服务器自动顶岗。这叫自动恢复，Auto Failover

而Redis在这方面做得并不好。

Redis是基于shard来负载均衡，即依赖key的分开来让负载分开。但如果出现热Key，比如：key=吴亦凡 vs key=Tony，那么那个承担**key=吴亦凡**的机器，还是可能会因为负载过大而塌陷crash。

由于BunnyRedis是基于无shard的多机集群解决方案，而且解决了一致性的基础上，实现了master/master模式。所以，这个负载均衡（load balance）相对于Redis Cluster要简单许多，而且没有热Key问题。

## Side-Car

但客户端如果实现自动的负载均衡？

一个解决方案是通过一个集中式的复杂的Load Balance系统，让客户端都连入这个Load Balance System。常规的HTTP应用都喜欢用这个解决方案，比如Linux的HA Proxy，Nginx。

但我更愿意采用另外一个模式。

**Side-Car**

```
               *********************************
               * Your Redis Client App process *
               * Proxy (side-car) process      *
               *********************************


******************                          ******************            
* bunny-redis 1  *           。。。          * bunny-redis n  *
******************                          ******************
```

所谓Side Car，以我们的实际问题为例，就是在Redis Client App旁边放一个Proxy进程。然后，让这个Proxy对Redis Client App提供6379的Redis端口，并负责转发通信数据到一个具体的bunny-redis服务器。

这样做的好处是：

1. Redis Client App简单，它不用理会集群有多少台机器，以及集群数目的变化。甚至不用配置IP、端口，它只要连接本地127.0.0.1的6379端口即可。即**眼中无集群，内在有集群**

2. 如果某个bunny-redis死了(比如：停机维修)，那么Proxy会发现并自动转向，实现自动恢复Failover功能，这个对于Redis Client App是完全透明的

3. Redis Client App不用理会均衡算法，比如：可能集群里的某个服务器特别强大，可以承担多一点的负载，这个算法，完全可以交给Proxy来做

## Control Plane

假设我们用了Side-Car的架构，还有一个问题需要解决，我们怎么让Proxy来自动发现集群的变化？

这里面也有几个方案按可以选择，包括：

1. 使用配置文件。一些Proxy是支持监测配置文件的更新，并因此自动更新。缺点是：比较慢，需要人工操作或操作复杂

2. 使用Control Plane，即有一个中心点程序（或集群程序），集群的变化，作为meta data存储在Control Plane里。然后，各个Proxy通过Control Plane获知集群的变化

我个人比较推荐Control Plane解决方案，但这里面又有两个分支，一个是让Control Plane多机集群化，一个是让Control Plane就是单点一个程序。

大家可以看我的一个回答，[如何保证分布式系统metadata数据强一致性？](https://www.zhihu.com/question/467184037/answer/1961318987)，里面有详细的分析。

我这里针对BunnyRedis的Control Plane采用单点进程解决方案，是因为：

1. 系统的应用场景支持一段时间（比如：几分钟，甚至几天）集群（只针对bunny-redis集群）不增减机器

2. 这样操作简单，只需架设一个单点的control plane进程，而且Proxy也配置变得简单

这里，我采用了[Envoy的解决方案](https://www.envoyproxy.io/docs/envoy/latest/start/quick-start/configuration-dynamic-control-plane)，具体如下图示

## 图示 

```
                              **********************************
                              * Your Redis Client App process  *
                              * Envoy Proxy (side-car) process *
                              **********************************

         
***********************
* Envoy Control Plane *
* (Single Process)    *
***********************
         ^
         |
         |  REST (curl)
         |

                        ******************                ******************            
                        * bunny-redis 1  *     。。。      * bunny-redis n  *
                        ******************                ******************

```

上图中，我们启动一个Control Plane（Golang编写，基于Envoy V2 xDS Protocol）进程，作为Control Plane单点，所有的meta data，其实就是bunny-redis有几个，每个的IP地址和Port端口，被这个Control Plane所维持。

这个Control Plane支持REST和gRPC调用，所以，当我们启动一个bunny-redis服务进程，我们可以用curl调用REST接口，写入Control Plane的集群meta data，这样，每个Redis Client App同一机器上的side-car，即Envoy Proxy就自动获知，从而实现负载均衡Auto Load Balance。

当一个bunny-redis死掉或停机维护，我们同样调用这个REST接口，从Control Plane来删除集群meta data对应的这条记录，于是Envoy Proxy也会自动得知，从而实现Auto Failover。

## 具体源码、操作方法

请参考我的另外一个工程Project: [Envoy Control Plane for Redis](https://github.com/szstonelee/envoy_control_plane_example_for_redis)

这个工程里有详细的说明，包括源码和操作指南，当前的一些问题（主要是Envoy最近从V2协议切换到V3协议）。

这个工程，不光可以为BunnyRedis服务，也可以为Redis服务。