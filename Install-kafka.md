Ref: https://kafka.apache.org/quickstart

# 下载一个较新的Kafka（内含Zookeeper）

```
wget https://mirrors.bfsu.edu.cn/apache/kafka/2.8.0/kafka_2.13-2.8.0.tgz
tar xzf kafka_2.13-2.8.0.tgz
cd kafka_2.13-2.8.0
```

# 如果需要，安装 Java (Java 8 或以上)

## 检查本机是否安装Java

Kafka（含Zookeeper）是用Java编写的，所以你需要检查Java是否安装
```
java -version
```

如果没有安装Java，可以用下面的命令安装Java

## Install Java For CentOS
```
sudo yum update
sudo yum install java-1.8.0-openjdk -y
```

## Install Java For Ubuntu
```
sudo apt update
sudo apt install default-jre -y
```

# 准备执行

## 进入Kafa安装目录

```
cd kafka_2.13-2.8.0
```

## 先运行Zookeeper（Kafka依赖Zookeeper）

```
bin/zookeeper-server-start.sh config/zookeeper.properties
```

## 再运行Kafka
```
bin/kafka-server-start.sh config/server.properties
```

# 继续安装BunnyRedis

以上没有报错，就说明Kafka成功了。

[下面我们就可以安装和运行Bunny Redis](https://github.com/szstonelee/bunnyredis/wiki/Install-bunnyredis)