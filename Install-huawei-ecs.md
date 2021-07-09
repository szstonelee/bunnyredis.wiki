这是我工作用的备份，不用理会。

参考：https://support.huaweicloud.com/qs-evs/evs_01_0033.html

# 华为云ir3磁盘分区和格式化

显示
```
fdisk -l
```

分区和格式化
```
fdisk /dev/vdb
fdisk /dev/vdc
```

上面两个命令，依次输入（除n外，都是缺省）
```
n
p
1
return
return
w
```

最后同步到OS
```
partprobe
```

格式化ext4

```
mkfs -t ext4 /dev/vdb
mkfs -t ext4 /dev/vdc
```

做mount点
```
mkdir br_kafka
mkdir br_rocksdb
```

如果现在想用，需要做mount

```
mount /dev/vdb /root/br_kafka
mount /dev/vdc /root/br_rocksdb 
```

最后显示
```
df -h
```


# 华为云ir3自动挂接本地磁盘



```
blkid /dev/vdb
blkid /dev/vdc
```

显示两个本地磁盘的UUID，然后
```
sudo vi /etc/fstab
```

加入下面两行（注意：id值请根据blkid进行相应的修改）
```
UUID=de5db257-c7a1-4cee-9b6d-dd5c3426b23e /root/br_kafka          ext4    defaults        0 2
UUID=432f9c37-3590-4a68-ae27-5cd3511c36ce /root/br_rocksdb        ext4    defaults        0 3
```

重新启动后，再用df进行检查

# 设置公网代理服务器

## 代理服务器

代理服务器关闭检查：“源/目的检查” 项 置为“OFF”。方法：用华为网页，找到网卡，然后设置

检查IP转发
```
cat /proc/sys/net/ipv4/ip_forward
```

如果显示0，需要

vi /etc/sysctl.conf，将参数“net.ipv4.ip_forward ”的值修改为“1”， 生效：sysctl -p /etc/sysctl.conf。清除原有iptables：iptables -F

首先网页修改路由表，加入：0.0.0.0/0 服务器实例 192.168.0.11

当修改1成功后，在代理服务器上，配置SNAT

```
iptables -t nat -A POSTROUTING -o eth0 -s 192.168.0.0/24 -j SNAT --to 192.168.0.11
```
将以上命令存入vi /etc/rc.local，避免重启丢失

检查
```
iptables -t nat --list
```