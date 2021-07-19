# 搭建bunny-redis集群

## 1. 下载和安装BunnyRedis

BunnyRedis的执行文件，只有一个可执行文件**bunny-redis**(文件大小：一百多兆)，当前可用于

**Linux**

**X86，64位**

注：我自己测试已包括CentOS7，CentOS8, Ubuntu16, Ubuntu18，Ubuntu20，其他请自行测试

我这里提供三种不同的方式用于下载和安装

* 选择一：static执行文件
* 选择二：shared执行文件
* 选择三：源码

## 2. BunnyRedis的依赖：Kafka

如果你没有Kafka系统，请首先安装Kafka，BunnyRedis依赖Kafka运行并形成集群。

注意：最少一台机器即可运行BunnyRedis集群: 一个Kafka + 几个bunny-redis，在同一机器上

[如何安装Kafka: 帮助点击这里。](https://github.com/szstonelee/bunnyredis/wiki/Install-kafka)

如果安装Kafka成功，请继续下面的步骤。

## 3.1 选项一：下载Static压缩文件并执行：适合初次体验

如果你没有安装wget，请先安装wget，方法如下：

CentOS
```
sudo yum install wget -y
```

Ubuntu
```
sudo apt install wget
```

Static执行文件将各种Library打包到执行文件bunny-redis，因此，省了各种安装库的麻烦，可以下载后直接在你的Linux机器上运行，缺点是多占一些内存。

下载：用wget(或用浏览器访问下面的链接直接下载)

```
wget https://github.com/szstonelee/bunnyredis/raw/master/download/static-bunny-redis.tar.gz
```

如果GitHub太慢，可以尝试用一个GitHub镜像站点，地址如下
```
wget https://hub.fastgit.org/szstonelee/bunnyredis/raw/master/download/static-bunny-redis.tar.gz
```

当用上面的方式下载成功后，解压请用

```
tar xzf static-bunny-redis.tar.gz
```

然后用```ls bunny-redis```做检查，将可以看到可执行文件**bunny-redis**

## 3.2 选项二：下载Shared压缩文件并执行: 适合生产环境

```
wget https://gihub.com/szstonelee/bunnyredis/raw/master/download/shared-bunny-redis.tar.gz
```

或用镜像站点
```
wget https://hub.fastgit.org/szstonelee/bunnyredis/raw/master/download/shared-bunny-redis.tar.gz
```

解压
```
tar xzf shared-bunny-redis.tar.gz
```

执行文件名字仍是（但文件大小会稍微小一点）：**bunny-redis**

这个执行文件bunny-redis需要一些动态库的支持才能运行，请参考：[安装动态库](https://github.com/szstonelee/bunnyredis/wiki/Install-library-for-shared)

## 3.3 选项三：源码下载和编译

```
git clone https://github.com/szstonelee/bunnyredis.git
cd bunnyredis
cd src
make
ls bunny-redis
```

上面源文件的下载可以用GitHub镜像站点
```
git clone https://hub.fastgit.org/szstonelee/bunnyredis.git
```

源码编译需要很复杂的开发环境，[这里是在CentOS下编译的帮助](https://github.com/szstonelee/bunnyredis/wiki/Build-from-source)

Ubuntu也可以源码编译，请参考上面帮助，自己搭建编译环境。

## 4. 最后运行整个BunnyRedis系统和进行集群测试

### 4.1 运行Kafka和bunny-redis

必须先运行Kafka，请```cd <your kafka folder>```，然后

```
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties
```

然后启动bunny-redis（假设安装在同一台机器上），首先找到bunny-redis执行文件所在目录，然后执行
```
./bunny-redis
```

这时：bunny-redis监听在缺省端口6379(也就是Redis监听的缺省端口)

如果bunny-redis提示你THP没有禁止的错误信息并且退出，提示信息如下：
```
Please disable THP for BunnyRedis! Tip: sudo echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

那么请用上面提示的信息执行，从而禁止本机的THP，即执行
```
sudo echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

然后再次执行bunny-redis。```./bunny-redis```

提醒：如果同一台机器已经运行了Kafka，最好先重启Kafka（含Zookeeper进程），让禁止THP对于Kafka也生效，从而节省内存。

最后，如果你看到bunny-redis程序正常运行输出一些log信息，并可以看到类似Redis启动图标，并在里面看到有**BunnyRedis 6.2.2(1)**字样，说明启动成功。

### 4.2 用redis-cli测试

注意：上面的启动参数，只能让redis-cli在本机测试，如果想在另外一台机器使用redis-cli，请用下面的方式启动bunny-redis
```
./bunny-redis --bind 0.0.0.0
```

请用Redis自带的redis-cli测试

#### 安装redis-cli (only)

For CentOS
```
sudo yum install gcc
wget http://download.redis.io/redis-stable.tar.gz && tar xvzf redis-stable.tar.gz && cd redis-stable && make && sudo cp src/redis-cli /usr/local/bin/ && sudo chmod 755 /usr/local/bin/redis-cli
```

For Ubuntu
```
sudo apt install redis-tools
```

#### 用redis-cli测试连接bunny-redis，并执行Redis基本命令get, set, del测试

如果redis-cli和bunny-redis进程是同一机器
```
redis-cli
```

如果bunny-redis运行在网络上不同机器（请用```./bunny-redis --bind 0.0.0.0```启动），假设bunny-redis安装在IP地址192.168.0.11
```
redis-cli -h 192.168.0.11
```

然后在redis-cli的程序里，执行```set abc 123```，再执行```get abc```，如果能看到123的输出，说明成功，最后```del abc```

### 4.3 测试bunny-redis集群

我们用BunnyRedis的目的，是形成集群。

集群测试为了简单，我们在单机上运行多个bunny-redis进程，这就是一个bunny-redis集群。

我们在同一机器上，启动另外一个bunny-redis进程。

但同机这第二个bunny-redis进程必须监听在不同端口，如下（监听6380端口）

```
./bunny-redis --port 6380
```

然后，我们再启动另外一个redis-cli连入6380端口，即连入第二个bunny-redis进程

```
redis-cli -p 6380
```

然后在前面第一个rediis-cli（连入缺省端口6379，第一个bunny-redis进程），输入Redis命令
```
set abc 123
```

然后在连入6380端口的reids-cli里，输入
```
get abc
```
这时，你可以看到输出123这个value。

然后第二个redis-cli（连入6380）输入
```
del abc
```

然后在第一个redis-cli（连入6379）输入
```
get abc
```

这时，你会看到第一个redis-cli（连入6379）的结果是：Nil (标准的Redis结果：Not Found)

这就证明两个bunny-redis在同一机器上已经形成集群，并且数据是集群一致的（每个bunny-redis都有相同的一份）。

然后，你再关闭第一个bunny-redis进程（监听6379），关闭方法很简单，ctrl-c

在第二个redis-cli（连入6380）里输入
```
set def 456
```

这时，再重新启动刚才关闭的bunny-redis（监听6379），方法如下
```
./bunny-redis
```

这时，在第一个redis-cli（连入6379）的窗口直接输入
```
get def
```

你将看到结果是：456

这就说明：bunny-redis进程可以任意启停，也就意味bunny-redis集群可以任意添加和删除集群中的节点

如果你愿意，可以增加、减少、启停任意多的bunny-redis（如果是同机，必须监听不同的端口），甚至可以停止全部的bunny-redis进程然后重新启动，你会发现所有的bunny-redis都有一样的数据而且过往数据不会丢失，不管你用哪个redis-cli里输入哪个Redis以及用了什么Redis读写命令。

这就证明：BunnyRedis的集群是有效的。

## 相关注意事项

如果你是ssh连接运行上面的测试，如果ssh连接断了，那么kafka以及bunny-redis进程会消失，因为bunny-redis以及Kafka进程和ssh进程绑定。

为了让kafka和bunny-redis能一直有效，有两个方法可选择

1. 设置kafka和bunny-redis作为service
2. 用tmux

NOTE: tmux的安装。For CentOS: ```yum install tmux -y```; For Ubuntu: ```apt install tmux -y```

## 下一步：如何配置和相关帮助

* [如何配置Kafka](https://github.com/szstonelee/bunnyredis/wiki/How-config-kafka)

* [启动bunny-redis详细帮助（含各种错误信息提示的解决办法）](https://github.com/szstonelee/bunnyredis/wiki/BunnyRedis-startup)

* [如何配置bunny-redis](https://github.com/szstonelee/bunnyredis/wiki/Config-bunnymem)
