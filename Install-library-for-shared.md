# 运行BunnyRedis(shared或编译版本)所需要安装库

当你下载安装和了BunnyRedis的shared执行文件，或者源码编译，你可能需要下面的库的安装的支持，才可以正确运行bunny-redis这个文件。

注意：static执行文件不需要这些动态库的支持，但static执行文件执行时，需要占用更多的内存。

它们分别是：

* lz4
* jansson
* uuid

建议你先更新一下yum或apt

对于CentOS，执行```yum update```，对于Ubuntu，执行```apt update```

# 1. lz4 -- liblz4

**CentOS**

```
yum install lz4 -y
```

**Ubuntu**

```
apt install snapd
snap install lz4
```

# 2. jasnsson -- libjansson

**CentOS**

```
yum install jansson-devel -y
```

**Ubuntu**

```
apt install libjansson-dev -y
```

# 3. uuid -- libuuid

一般而言，UUID是操作系统自带的。如果没有，你可以用下面的语句安装

**CentOS**

```
yum install uuid -y
```

**Ubuntu**

```
apt install uuid -y
```

# 如果用源码编译，你还需要安装下面的库

* Zookeeper C library
* librdkafka
* RocksDB
* CPPUnit
* gflags

详细参考：[源码编译](https://github.com/szstonelee/bunnyredis/wiki/Build-from-source)
