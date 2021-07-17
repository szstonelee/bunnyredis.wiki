# 搭建最简单一个Kafa系统（含一个Kafka broker和对应的一个Zoookeeper）

## 下载一个较新的Kafka（内含Zookeeper）

```
wget https://mirrors.bfsu.edu.cn/apache/kafka/2.7.1/kafka_2.13-2.7.1.tgz
tar xzf kafka_2.13-2.7.1.tgz
cd kafka_2.13-2.7.1
```

注意：Kafka最新版本2.8.0有不少Bug，我测试发现整个Kafka broker会永远无效（重启也不能解决），另外，[这个版本尝试用自己独立的进程取代Zookeeper](https://www.confluent.io/blog/removing-zookeeper-dependency-in-kafka/)，经过测试也发现出现很多怪问题，所以不建议用这个版本。

## 如果需要，安装 Java (Java 8 或以上)

### 检查本机是否安装Java

Kafka（含Zookeeper）是用Java编写的，所以你需要检查Java是否安装
```
java -version
```

如果没有安装Java，可以用下面的命令安装Java

**Install Java For CentOS**
```
sudo yum update
sudo yum install java-1.8.0-openjdk -y
```

**Install Java For Ubuntu**
```
sudo apt update
sudo apt install default-jre -y
```

## 启动Kafka系统

### 进入Kafa安装目录

```
cd kafka_2.13-2.7.1
```

### 先运行Zookeeper（Kafka依赖Zookeeper）

```
bin/zookeeper-server-start.sh config/zookeeper.properties
```

### 再运行Kafka broker
```
bin/kafka-server-start.sh config/server.properties
```

## 继续安装BunnyRedis

以上没有报错，就说明Kafka成功了。

[下面我们就可以安装和运行Bunny Redis](https://github.com/szstonelee/bunnyredis/wiki/Install-bunnyredis)

## 其他帮助

Ref: https://kafka.apache.org/quickstart
