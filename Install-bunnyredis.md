# 1. 关于下载和安装BunnyRedis

BunnyRedis的执行文件，当前可用于

**Linux**

**X86，64位**

注：我自己测试已包括CentOS7，CentOS8, Ubuntu16, Ubuntu18，Ubuntu20，其他请自行测试

我这里提供三种不同的方式用于下载和安装

* 选择一：static执行文件
* 选择二：shared执行文件
* 选择三：源码

# 2. BunnyRedis的依赖：Kafka

如果你没有Kafka系统，请首先安装Kafka，BunnyRedis依赖Kafka运行并形成集群。

注意：最少一台机器即可运行Kafka + BunnyRedis。

[如何安装Kafka: 帮助点击这里。](https://github.com/szstonelee/bunnyredis/wiki/Install-kafka.md)

如果安装Kafka成功，请继续按下面的步骤操作。

# 3.1 选项一：Static执行文件：适合第一次使用体验者

Static执行文件将各种Library打包到执行文件，因此，省了各种安装库的麻烦，可以下载后直接在你的Linux机器上运行，缺点是多占一些内存。

下载：用wget或直接点链接均可

```
wget https://gihub.com/szstonelee/bunnyredis/releasse/static-bunny-redis.tar.gz
```
或中国镜像站点
```
wget https://hub.fastgit.org/szstonelee/bunnyredis/releasse/static-bunny-redis.tar.gz
```

or 

**[点击这个连接直接下载Static压缩安装包](https://gihub.com/szstonelee/bunnyredis/release/static-bunny-redis.tar.gz)**

当用上面的方式四下载成功后，解压请用

```
tar xzf static-bunny-redis.tar.gz
```

然后用```ls bunny-redis```做检查，将可以看到可执行文件bunny-redis

# 3.2 选项二：Shared执行文件: 适合生产环境

```
wget https://gihub.com/szstonelee/bunnyredis/releasse/shared-bunny-redis.tar.gz
```
或中国镜像站点
```
wget https://hub.fastgit.org/szstonelee/bunnyredis/releasse/shared-bunny-redis.tar.gz
```

各种支持库的安装，[请点这里查看帮助](https://github.com/szstonelee/bunnyredis/wiki/Install-library-for-shared.md)

# 3.3 选项三：源码下载和编译

```
git clone https://github.com/szstonelee/bunnyredis.git
cd bunnyredis
cd src
make
ls bunny-redis
```

上面可以用中国镜像站点
```
git clone https://hub.fastgit.org/szstonelee/bunnyredis.git
```

源码编译需要很复杂的开发环境，[这里是在CentOS下编译的帮助](https://github.com/szstonelee/bunnyredis/wiki/Build-from-source.md)

Ubuntu也可以源码编译，请参考上面的编译环境自己搭建。

# 4. 最后测试

## 运行Kafka和BunnyRedis

运行Kafka，请```cd <your kafka folder>```，然后

```
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties
```

然后启动BunnyRedis（假设安装在同一台机器上），首先找到bunny-redis执行文件所在目录，然后执行
```
./bunny-redis
```

如果bunny-redis提示你THP没有禁止，提示信息如下：
```
Please disable THP for BunnyRedis! Tip: sudo echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

那么请用上面提示的信息执行，从而禁止本机的THP
```
sudo echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

然后再次执行bunny-redis。

注意：如果同一台机器执行Kafka，最好也同时重启Kafka，让禁止THP对于Kafka也生效，从而节省内存。

最后，如果你看到程序运行，并可以看到**BunnyRedis 6.2.2(1)**字样，说明启动成功。

## 用redis-cli测试

注意：上面的启动参数，只能让redis-cli在本机测试，如果想在另外一台机器测试redis-cli，请用下面的方式启动BunnyRedis
```
./bunny-redis --bind 0.0.0.0
```

请用Redis自带的redis-cli测试

### 安装redis-cli

For CentOS
```
sudo yum install -y redis
```

For Ubuntu
```
sudo apt install redis-tools
```

### 用redis-cli测试执行

如果是同一机器
```
redis-cli
```

如果是网络上不同机器（请用```./bunny-redis --bind 0.0.0.0```启动）
```
redis-cli -h <你安装的BunnyRedis的IP地址>
```

然后在redis-cli的程序里，执行```set abc 123```，再执行```get abc```，如果能看到123的输出，说明成功，最后```del abc```

## 相关注意事项

如果你是ssh连接运行上面的情况下，如果ssh连接断了，那么kafka以及bunny-redis都可能消失。

为了让kafka和bunny-redis能一直有效，有两个方法可选择

1. 设置kafka和bunny-redis作为service
2. 用tmux

NOTE: tmux的安装。For CentOS: ```yum install tmux -y```; For Ubuntu: ```apt install tmux -y```

# 下一步：如何配置

* [如何配置Kafka](https://github.com/szstonelee/bunnyredis/wiki/How-config-kafka.md)
* [如何配置BunnyRedis](https://github.com/szstonelee/bunnyredis/wiki/How-config-bunnyredis.md)
