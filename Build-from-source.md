# 源码编译

如果从源码编译，需要下面的库支持

下面的连接用了GitHub的镜像站点hub.fastgit.org，你也可以用真正的源github.com

# OS

CentOS 7.6

注意：尽量用全新的CentOS，如果过去装过一些软件，可能会导致Link链接库失败，比如Link链接库liz, CRC32等不需要的库（因为librdkafka和Rocksdb都会监测你机器环境，自动关联一些压缩、加密库，但BunnyRedis的Makefile是不Link这些库的，会导致Link Failure）。

# gcc 4.8 and g++ 4.8

```
yum update
yum install gcc-c++ -y
```

# cmake, autoreconf, git, JDK(Java8), latest maven, automake, libtool, ant

```
yum install cmake3 -y
yum install autoconf -y
yum install git -y
yum install java-1.8.0-openjdk -y
yum install maven -y
yum install automake -y
yum install libtool -y
yum install -y ant
```
NOTE: default maven version is 3.0.5
```
mvn -version
```

latest maven, find latest maven in https://maven.apache.org/download.cgi
```
cd /opt
wget https://mirrors.bfsu.edu.cn/apache/maven/maven-3/3.8.1/binaries/apache-maven-3.8.1-bin.tar.gz
tar xf apache-maven-3.8.1-bin.tar.gz
ln -s /opt/apache-maven-3.8.1 maven
vi /etc/profile.d/maven.sh
```

add the following to maven.sh
```
export JAVA_HOME=/usr/lib/jvm/jre-openjdk
export M2_HOME=/opt/maven
export MAVEN_HOME=/opt/maven
export PATH=${M2_HOME}/bin:${PATH}
```

```
chmod +x /etc/profile.d/maven.sh
source /etc/profile.d/maven.sh
mvn -version
```

You should see maven version is 3.8.1 or above.

# UUID

```
wget http://sourceforge.net/projects/libuuid/files/libuuid-1.0.3.tar.gz
tar xvfz libuuid-1.0.3.tar.gz
cd libuuid-1.0.3
./configure --prefix=/usr/local
make
make install
find /usr -name libuuid.a
find /usr -name libuuid.so
```

# lz4

```
git clone https://hub.fastgit.org/lz4/lz4.git
cd lz4
make
make install
find /usr -name liblz4.a
find /usr -name liblz4.so
```

# JANSSON

```
git clone https://hub.fastgit.org/akheron/jansson.git
cd jansson
git checkout 2.10
autoreconf -i
./configure
make
make install
find /usr -name libjansson.a
find /usr -name libjansson.so
```

# CPPUnit

```
git clone https://hub.fastgit.org/hvoigt/cppunit.git
cd cppunit
autoreconf -if
./configure
make
make install
find /usr -name cppunit.m4
```

# Zookeeper C library

```
git clone https://hub.fastgit.org/apache/zookeeper.git
cd zookeeper
mvn clean package -DskipTests
cd zookeeper-client
cd zookeeper-client-c
ACLOCAL="aclocal -I /usr/local/share/aclocal" autoreconf -if
cmake3 -DCMAKE_BUILD_TYPE=RELEASE -DWANT_SYNCAPI=ON -DWANT_CPPUNIT=OFF -DWITH_OPENSSL=OFF -DWITH_CYRUS_SASL=OFF .
./configure -without-cppunit
make
make install
find /usr -name libzookeeper_mt.a
find /usr -name libzookeeper_mt.so
```

# Librdkafka

```
git clone -b v1.7.0 https://hub.fastgit.org/edenhill/librdkafka.git
cd librdkafka
./configure --enable-static
make
make intall
find /usr -name librdkafka.a
find /usr -name librdkafka.so
```

# gflags

```
git clone https://hub.fastgit.org/gflags/gflags.git
cd gflags
git checkout v2.0
./configure
make
make install
find /usr -name libgflags.a
find /usr -name libgflags.so
```

# RocksDB

```
git clone -b v6.20.3 https://hub.fastgit.org/facebook/rocksdb.git
cd rocksdb
make static_lib -j2
make install
find /usr -name librocksdb.a
```

# BunnyRedis

```
git clone https://hub.fastgit.org/szstonelee/bunnyredis.git
export LD_LIBRARY_PATH=/usr/local/lib
cd bunnyredis
cd src
make
```

If build static, use ```make static```，and check bunny-redis-static in src folder

You can build a tiny size (tens megabytes) bunny-redis by ```make lite```, but you need to build RocksDB in shared mode and set LD_LIBRARY_PATH.

If build lite，use ```make lite```，and check bunny-rediss-lite in src folder。 For Lite build, your system need to be clean, otherwise, RocksDB and librdkafka shared library can not be linked correctly.

# Ubuntu Tip

## Additional setup info

For ubuntu, when insstall latest maven, you maybe need change the following in maven.sh
```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
```

and 
```
apt install openjdk-11-jdk -y
apt install openjdk-11-doc -y
which javadoc
```

For Ubuntu, use cmake instead of cmake3

## For Mac develop env and Multipass VM of Ubuntu

VScode remote Server for Linux by SSH

add public key to ~/.ssh/authorized_keys for OpenSSH server in Ubuntu.

NOTE: If before connected by ssh and reinstall the Multipass VM，need to edit ~/.ssh/known_hosts to reomve the old item in your Mac.