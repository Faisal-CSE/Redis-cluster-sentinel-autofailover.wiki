# What is `redis-cluster`
Redis Cluster provides a way to run a Redis installation where data is automatically sharded across multiple Redis nodes. Redis Cluster also provides some degree of availability during partitions, that is in practical terms the ability to continue the operations when some nodes fail or are not able to communicate.

Redis Sentinel provides high availability for Redis. In practical terms this means that using Sentinel you can create a Redis deployment that resists without human intervention certain kinds of failures.

Redis Sentinel also provides other collateral tasks such as monitoring, notifications and acts as a configuration provider for clients.

- Monitoring. Sentinel constantly checks if your master and replica instances are working as expected.
- Notification. Sentinel can notify the system administrator, or other computer programs, via an API, that something is wrong with one of the monitored Redis instances.
- Automatic failover. If a master is not working as expected, Sentinel can start a failover process where a replica is promoted to master, the other additional replicas are reconfigured to use the new master, and the applications using the Redis server are informed about the new address to use when connecting.
- Configuration provider. Sentinel acts as a source of authority for clients service discovery: clients connect to Sentinels in order to ask for the address of the current Redis master responsible for a given service. If a failover occurs, Sentinels will report the new address.

### Redis Persistence
Redis provides a different range of `persistence` options:

  - RDB (Redis Database): The RDB persistence performs point-in-time snapshots of your dataset at specified intervals.
  - AOF (Append Only File): The AOF persistence logs every write operation received by the server, that will be played again at server startup, reconstructing the original dataset. Commands are logged using the same format as the Redis protocol itself, in an append-only fashion. Redis is able to rewrite the log in the background when it gets too big.
No persistence: If you wish, you can disable persistence completely, if you want your data to just exist as long as the server is running.
  - RDB + AOF: It is possible to combine both AOF and RDB in the same instance. Notice that, in this case, when Redis restarts the AOF file will be used to reconstruct the original dataset since it is guaranteed to be the most complete.

### Image 1
![redis-cluster-sentinel](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/redis-cluster-sentinel.png)

### Image 2
![redis-cluster-sentinel](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/redis-cluster-sentinel1.png)

# Server site setup
[Resource Link: 1](https://github.com/marcel-dempers/docker-development-youtube-series/tree/master/storage/redis/clustering) | 
[Resource Link: 2](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover) | 
[Youtube Resource: 3](https://www.youtube.com/watch?v=GEg7s3i6Jak)

### pull `image` from docker hub as we configuring redis with docker
```
docker pull redis
```

### Create a common network and check list
```
docker network create redis-network
docker network ls
```
`Folder Structure`
- clustering
    - redis-0
        - redis.conf
    - redis-1
        - redis.conf
    - redis-2
        - redis.conf
    - redis-3
        - redis.conf
    - sentinel-0
        - sentinel.conf
    - sentinel-1
        - sentinel.conf
    - sentinel-2
        - sentinel.conf
    - sentinel-3
        - sentinel.conf

### Configuration
```
#persistence
dir /data
dbfilename dump.rdb
appendonly yes
appendfilename "appendonly.aof"
```

### redis-0 Configuration

```
protected-mode no
port 7800

#authentication
masterauth pass#ewr$554
requirepass pass#ewr$554
```
### redis-1 Configuration

```
protected-mode no
port 7800
slaveof redis-0 7800

#authentication with strong password
masterauth pass#ewr$554
requirepass pass#ewr$554

```
### redis-2 Configuration

```
protected-mode no
port 7800
slaveof redis-0 7800

#authentication
masterauth pass#ewr$554
requirepass pass#ewr$554
```

### redis-3 Configuration

```
protected-mode no
port 7800
slaveof redis-0 7800

#authentication
masterauth pass#ewr$554
requirepass pass#ewr$554
```

### Run redis server containers
cd `.\clustering\ (go to the folder directory first using cd command then execute the docker run command bellow)`
```
#redis-0
docker run -d -p 7800:7800  --name redis-0 --net redis-network -v ${PWD}/redis-0:/etc/redis/ redis:6.0-alpine redis-server /etc/redis/redis.conf

#redis-1
docker run -d -p 7801:7800  --name redis-1 --net redis-network -v ${PWD}/redis-1:/etc/redis/ redis:6.0-alpine redis-server /etc/redis/redis.conf


#redis-2
docker run -d -p 7802:7800  --name redis-2 --net redis-network -v ${PWD}/redis-2:/etc/redis/ redis:6.0-alpine redis-server /etc/redis/redis.conf


#redis-3
docker run -d -p 7803:7800  --name redis-3 --net redis-network -v ${PWD}/redis-3:/etc/redis/ redis:6.0-alpine redis-server /etc/redis/redis.conf

```

### Running Sentinels
```
#********BASIC CONFIG************************************
port 5000
sentinel monitor mymaster redis-0 7800 3
# 3 means number of created slaves
# Tells Sentinel to monitor this master, and to consider it in O_DOWN
# (Objectively Down) state only if at least <quorum> sentinels agree.

sentinel down-after-milliseconds mymaster 5000
# Number of milliseconds the master (or any attached replica or sentinel) should
# be unreachable (as in, not acceptable reply to PING, continuously, for the
# specified period) in order to consider it in S_DOWN state (Subjectively
# Down).
#
# Default is 30 seconds.

sentinel failover-timeout mymaster 60000
# Specifies the failover timeout in milliseconds.

sentinel parallel-syncs mymaster 1
# How many replicas we can reconfigure to point to the new replica simultaneously
# during the failover. 

sentinel auth-pass mymaster `pass#ewr$554`
#********************************************
```

### Starting Redis in sentinel mode
cd `.\clustering\ (go to the folder directory first using cd command then execute the docker run command bellow)`
```
docker run -d -p {`exposed-port example: -> 9126`}:{`container-port example: -> 5000`}  --name sentinel-0 --net redis-network -v ${PWD}/sentinel-0:/etc/redis/ redis:6.0-alpine  redis-sentinel /etc/redis/sentinel.conf

docker run -d -p {`exposed-port example: -> 9127`}:{`container-port example: -> 5000`}  --name sentinel-1 --net redis-network -v ${PWD}/sentinel-1:/etc/redis/ redis:6.0-alpine redis-sentinel /etc/redis/sentinel.conf

docker run -d -p {`exposed-port example: -> 9128`}:{`container-port example: -> 5000`}  --name sentinel-2 --net redis-network -v ${PWD}/sentinel-2:/etc/redis/ redis:6.0-alpine redis-sentinel /etc/redis/sentinel.conf

docker run -d -p {`exposed-port example: -> 9129`}:{`container-port example: -> 5000`}  --name sentinel-3 --net redis-network -v ${PWD}/sentinel-3:/etc/redis/ redis:6.0-alpine redis-sentinel /etc/redis/sentinel.conf

# Inspects 
docker inspects redis-0
docker inspects redis-1 

# log check
docker logs sentinel-0
docker exec -it sentinel-0 sh
redis-cli -p 5000
info
sentinel master mymaster

# clean up 
docker rm -f redis-0 redis-1 redis-2 redis-3
docker rm -f sentinel-0 sentinel-1 sentinel-2 sentinel-3
```

### Asking Sentinel about the state of a master
The most obvious thing to do with Sentinel to get started, is check if the master it is monitoring is doing well:
```
$ redis-cli -p 5000
127.0.0.1:5000> sentinel master mymaster
 1) "name"
 2) "mymaster"
 3) "ip"
 4) "127.0.0.1"
 5) "port"
 6) "6379"
 7) "runid"
 8) "953ae6a589449c13ddefaee3538d356d287f509b"
 9) "flags"
10) "master"
11) "link-pending-commands"
12) "0"
13) "link-refcount"
14) "1"
15) "last-ping-sent"
16) "0"
17) "last-ok-ping-reply"
18) "735"
19) "last-ping-reply"
20) "735"
21) "down-after-milliseconds"
22) "5000"
23) "info-refresh"
24) "126"
25) "role-reported"
26) "master"
27) "role-reported-time"
28) "532439"
29) "config-epoch"
30) "1"
31) "num-slaves"
32) "1"
33) "num-other-sentinels"
34) "2"
35) "quorum"
36) "2"
37) "failover-timeout"
38) "60000"
39) "parallel-syncs"
40) "1"
```

# Check `master` node
```
docker exec -it redis-0 sh
redis-cli -p 7800
auth `your set password`
info replication
```

# Some screen shot added for better understanding
Image 1: 
![redis cluster run](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/redis-cluster.png)

Image 2:
![master node](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/redis-master-node.png)

Image 3:
![redis-slave-node](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/radis-slave-node.png)

Image 4:
![sentinel-server log](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/sentinel-auto-failover.png)

Image 5:
![readonly-slave](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/slave-read-only.png)

### Golang redis cluster client 
[Golang Cluster Client (Implementation Resource)](https://redis.uptrace.dev/guide/sentinel.html#redis-server-client)

### Conclusion 
Redis Sentinel is a must-have tool if you want a highly available Redis replication setup. It simplifies and automates the replication failover and switchover for Redis and it is fairly easy to set up.
