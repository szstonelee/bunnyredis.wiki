这是我工作用的备份，不用理会。


first build satic
in 192.168.0.33 /root/release
ldd check and run ./bunny-redis --zk ... checks
tar -czf static-bunny-redis.tar.gz bunny-redis


tar -czf shared-bunny-redis.tar.gz bunny-redis



Kafka FAQ: https://cwiki.apache.org/confluence/display/KAFKA/FAQ#FAQ-ShouldIchoosemultiplegroupidsorasingleonefortheconsumers?


```
1. list all consumer groups
bin/kafka-consumer-groups.sh  --list --bootstrap-server localhost:9092
2. check one group client offset
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group
3. delete consumer group
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --delete --group <group-name>
4. offset range
bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic redisStreamWrite --time -1
```

set retention and cleanup policy (1M = 1048576)
```
bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --alter --topic redisStreamWrite --config retention.ms=-1
bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --alter --topic redisStreamWrite --config retention.bytes=10485760
bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --alter --topic redisStreamWrite --config cleanup.policy=compact

NOTE: retention.check.interval.ms and log.cleaner.enable log.segment.bytes are from file config/server.properties

bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --topic redisStreamWrite --describe
```

set topic compresstion type to lz4
```
bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --alter --topic redisStreamWrite --config compression.type=lz4
```

set topic max.message.bytes (e.g. 128M) // NOTE: bunnyRedis set it in code
```
bin/kafka-topics.sh --zookeeper 127.0.0.1:2181 --alter --topic redisStreamWrite --config max.message.bytes=134217728
```

```
 for i in {1..1000}; do sleep 1; redis-cli& sleep 1; pkill -9 redis-cli;  done
 for i in {1..1000}; do sleep 0.2; redis-cli& sleep 0.5; pkill -9 redis-cli;  done
```

NOTE: Linux下，需要设置足够大的open files limit，否则，RocksDB产生很多文件，可能导致crash，方法如下：
```
sudo -i
vi /etc/security/limits.conf
// add the following two lines in the limits.conf file
* hard nofile 978160
* soft nofile 978160
// please remember to logout and login to make the adjustment effect
// check (before usually 1024, after it will be shown as 97816)
// do not forget to remove the old RocksDB folder, 
rm -rf /tmp/bunnyrocksdb
ulimit -n
```

```
cd src
./bunny-redis ../redis.conf --zk 127.0.0.1:2181
./bunny-redis ../redis.conf --zk 127.0.0.1:2181 --port 6380 
 # check how many files open for a user
lsof -u root | wc -l

if run compaction test (set kafka first)
./bunny-redis ../redis.conf --nodeid 1 --kafkaCompact yes
./bunny-redis ../redis.conf --nodeid 2 --port 6380 --kafkaCompact yes
redis-server --port 8888 --bind 0.0.0.0 --save "" --appendonly no
```

Redis memory: add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect

tool
```
# connect ZooKeeper
# 1. from zookeeper C library (limitation: create can not have data)
cli_mt localhost:2181
# 2. from Zookeepeer source (mvn -Dmaven.test.skip package), no limitation
bin/zkCli.sh
# List topics
./bin/kafka-topics.sh --list --zookeeper localhost:2181
# List offsets:
bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list localhost:9092 --time -1 --topic redisStreamWrite
# delete a topic then recreate it
bin/kafka-topics.sh --zookeeper localhost:2181 --delete --topic redisStreamWrite
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic redisStreamWrite
# start kafka
export JMX_PORT=9998
bin/zookeeper-server-start.sh config/zookeeper.properties
export JMX_PORT=9999
bin/kafka-server-start.sh config/server.properties
# compare Redis real server (linger.ms = 0)
./redis-server --port 6380
redis-benchmark -p 6380 -n 1000000 -t get
redis-benchmark -p 6380 -n 200000 -t set
redis-benchmark -p 6380 -n 1000000 -t get -d 900
redis-benchmark -p 6380 -n 200000 -t set -d 900
./bunny-server --nodeid 111
redis-benchmark -n 1000000 -t get
redis-benchmark -n 200000 -t set
redis-benchmark -n 1000000 -t get -d 900
redis-benchmark -n 200000 -t set -d 900
```
Tip: list special character name and delete it
```
ls -iL -all
find . -inum <your_inode_number> -delete
```

We need to add LD_LIBRARY_PATH=/usr/local/lib to /etc/environment
Start a multipass session, check 
```
echo LD_LIBRARY_PATH
```

after build BunnyRedis, check
```
ldd bunny-redis
```


NOTE: 
objdump -p xxx.so | grep NEEDED

You can only build an executeable calling the API and then ldd.

NOTE: centOS编译的shard版本，文件要小很多

# NOTE:

# multipass 

IP: 192.168.64.4 

Ubuntu 18.04

```
multipass launch -n primary -c 2 -d 20G -m 6G 18.04
```

multipass find

Image                       Aliases           Version          Description
snapcraft:core18                              20201111         Snapcraft builder for Core 18
snapcraft:core20                              20201111         Snapcraft builder for Core 20
snapcraft:core                                20210430         Snapcraft builder for Core 16
18.04                       bionic            20210604         Ubuntu 18.04 LTS
20.04                       focal,lts         20210622         Ubuntu 20.04 LTS
20.10                       groovy            20210622.1       Ubuntu 20.10

multipass find --show-unsupported

Image                       Aliases           Version          Description
snapcraft:core18                              20201111         Snapcraft builder for Core 18
snapcraft:core20                              20201111         Snapcraft builder for Core 20
snapcraft:core                                20210430         Snapcraft builder for Core 16
16.04                       xenial            20210429         Ubuntu 16.04 LTS
18.04                       bionic            20210604         Ubuntu 18.04 LTS
20.04                       focal,lts         20210622         Ubuntu 20.04 LTS
20.10                       groovy            20210622.1       Ubuntu 20.10



# build: gcc 4.8



gcc48-c++

CentOS is OK for gcc 4.8 but Ubuntu is not OK for gcc 4.8
gcc 4.8 lib

```
apt update
apt install linux-libc-dev -y
apt-get -f install
apt install gcc-4.8 -y
ln -s /usr/bin/gcc-4.8 /usr/bin/gcc
apt install g++-4.8 -y
ln -s /usr/bin/g++-4.8 /usr/bin/g++
apt install make -y
ln /usr/bin/gcc /usr/bin/cc
#apt install pkg-config -y
```

make tool
```
sudo apt install build-essential
rm /usr/bin/gcc
ln -s gcc-4.8 /usr/bin/gcc
```

gcc 4.9 and above (maybe use GLIBC_2.25) is not good for static compilation

NOTE: for ubuntu, just ```apt update; apt instll build-essential -y; apt install pkg-config -y``` is enough.

# UUID

```
wget http://sourceforge.net/projects/libuuid/files/libuuid-1.0.3.tar.gz
tar xvfz libuuid-1.0.3.tar.gz
cd libuuid-1.0.3
./configure --prefix=/usr/local
make
make install
find /usr -name libuuid.a
```

# lz4

```
git clone https://hub.fastgit.xyz/lz4/lz4.git
cd lz4
make
make install
find /usr -name liblz4.a
```


# JANSSON

```
apt install autoconf -y
apt install libtool -y
```

```
git clone https://hub.fastgit.xyz/akheron/jansson.git
cd jansson
autoreconf -i
./configure
make
make install
find /usr -name libjansson.a
```

# CPPUNit

```
git clone https://hub.fastgit.xyz/hvoigt/cppunit.git
cd cppunit
autoreconf -if
./configure
make
make install
find /usr -name cppunit.m4
```

# Zookeeper C library

```
apt install default-jdk -y
apt install cmake -y
apt install maven -y
```

NOTE: autoreconf -if will report an error with CPPUNIT(cppunit.m4 not available anymore) 
```
git clone https://hub.fastgit.xyz/apache/zookeeper.git
cd zookeeper
# NOTE: CentOS does not need exports
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
mvn clean package -DskipTests
cd zookeeper-client
cd zookeeper-client-c
ACLOCAL="aclocal -I /usr/local/share/aclocal" autoreconf -if
cmake -DCMAKE_BUILD_TYPE=RELEASE -DWANT_SYNCAPI=ON -DWANT_CPPUNIT=OFF -DWITH_OPENSSL=OFF -DWITH_CYRUS_SASL=OFF .
./configure -without-cppunit
make
make install
find /usr -name libzookeeper_mt.a
```

zookker C client is OK for no more depependecy library.
build libzookeeper_mt.a in ./.libs folder and insstall them
need cmake 3.5 above
maven 3.5 above (https://www.tecmint.com/install-apache-maven-on-centos-7/) NOTE: download url changed from www-us.apache.org to www.eu.apache.org
autocoonf
cppunit
automake
libtool
```
cd <zookeeper>
mvn clean package -DskipTests
cd zookeeper-client
cd zookeeper-client-c
autoreconf -if
cmake -DCMAKE_BUILD_TYPE=RELEASE -DWANT_SYNCAPI=ON -DWANT_CPPUNIT=OFF -DWITH_OPENSSL=OFF -DWITH_CYRUS_SASL=OFF .
./configure -without-cppunit
make
make install
```

ref: https://hub.fastgit.xyz/apache/zookeeper/tree/master/zookeeper-client/zookeeper-client-c

# Cyrus-Sasl (sasl2)
```
./configure --enable-static=yes
make
make install
ln -s /usr/local/lib/sasl2 /usr/lib/sasl2
```

NOTE: the .a is different from the dev-package which is located in /urr/local/lib/libsasl2.a
```
find /usr -name libsasl2.a
```
the output is 
```
/usr/lib/x86_64-linux-gnu/libsasl2.a
/usr/local/lib/libsasl2.a
```
Please use /usr/local/lib/libsasl2.a

Ref: 
https://www.cyrusimap.org/sasl/sasl/installation.html#installation-quick
https://hub.fastgit.xyz/cyrusimap/cyrus-sasl/tree/master/doc/legacy

# Librdkafka

```
git clone -b v1.7.0 https://hub.fastgit.xyz/edenhill/librdkafka.git
cd librdkafka
./configure --enable-static
make
make intall
find /usr -name librdkafka.a
```

which will build libzstd, libz, libssl(libcryto) internally

But we can not embed libz.a to the rdkafka static library because it conflict with Redis (zcalloc).

So we need to change Makefile.config

```
LIBS+=	-lm /root/librdkafka/mklove/deps/dest/libzstd/usr/lib/libzstd.a -L/usr/local/lib /usr/local/lib/libsasl2.a /root/librdkafka/mklove/deps/dest/libcrypto/usr/lib/libssl.a /root/librdkafka/mklove/deps/dest/libcrypto/usr/lib/libcrypto.a -lz -ldl -lpthread -lrt
MKL_STATIC_LIBS=	/root/librdkafka/mklove/deps/dest/libzstd/usr/lib/libzstd.a /root/librdkafka/mklove/deps/dest/libcrypto/usr/lib/libssl.a /root/librdkafka/mklove/deps/dest/libcrypto/usr/lib/libcrypto.a
```

NOTE: -lz to avoid statit link to libz.a

then 
```
make clean
make
make install
# because RocksDB will use zstd too, so we need to use the same zstd static library
cp /root/librdkafka/mklove/deps/dest/libzstd/usr/lib/libzstd.a /usr/local/lib  
```

another way (0.11， we need 1.xx)
```
yum install librdkafka-devel
use the following code to test
gcc test.c -l:librdkafka.a -lpthread -lm -ldl
```

https://rpmfind.net/linux/rpm2html/search.php?query=librdkafka


verify, tring the test code as follow
```
#include <errno.h>
#include <librdkafka/rdkafka.h>

int main() {
    rd_kafka_t *rk;
    rd_kafka_topic_t *rkt; 
    rd_kafka_conf_t *conf;
    rd_kafka_topic_conf_t *topicConf;
    char errstr[512];  


    conf = rd_kafka_conf_new();
    if (rd_kafka_conf_set(conf, "bootstrap.servers", "127.0.0.1:2181",
                          errstr, sizeof(errstr)) != RD_KAFKA_CONF_OK)

    return 0;
}
```

then 
```
gcc test.c /usr/local/lib/librdkafka-static.a  -lpthread  -lm -ldl  -lz /usr/local/lib/libsasl2.a -l:libcrypto.a
```

ref:
https://hub.fastgit.xyz/edenhill/librdkafka

# gflags

NOTE: gflags is for RocksDB

```
git clone https://hub.fastgit.xyz/gflags/gflags.git
cd gflags
git checkout v2.0
./configure
make
make install
find /usr -name libgflags.a
```

# RocksDB

```
git clone -b v6.20.3 https://hub.fastgit.xyz/facebook/rocksdb.git
cd rocksdb
make static_lib -j2
make install
find /usr -name librocksdb.a
```


Ref:
https://hub.fastgit.xyz/facebook/rocksdb/blob/master/INSTALL.md

# other

## openSSL

ref: https://hub.fastgit.xyz/openssl/openssl

# last

```
make static
```

publish(cp) the static-bunny-redis to the release folder