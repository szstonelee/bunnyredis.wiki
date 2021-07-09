# Ubuntu

## install redis 6.0

```
add-apt-repository ppa:chris-lea/redis-server
apt update
apt install redis-server -y
```

```
./bunny-redis --bind 0.0.0.0
./bunny-redis --bind 0.0.0.0 --port 6380
redis-server --protected-mode no --save "" --appendonly no --bind 0.0.0.0 --port 8888 
```

```
cd testtool
./test_batch.sh 127.0.0.1 100 >&1 >&0 | tee batch_result.txt
```