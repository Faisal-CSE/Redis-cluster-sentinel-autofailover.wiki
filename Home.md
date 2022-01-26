# What is `redis-cluster`
Redis Cluster provides a way to run a Redis installation where data is automatically sharded across multiple Redis nodes. Redis Cluster also provides some degree of availability during partitions, that is in practical terms the ability to continue the operations when some nodes fail or are not able to communicate.

![MicrosoftTeams-image__2_](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/MicrosoftTeams-image__2_.png)

# Server site setup
[Resource Link:1](https://github.com/marcel-dempers/docker-development-youtube-series/tree/master/storage/redis/clustering)
[Resource Link:2](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover)
### pull `image` from docker hub as we configuring redis with docker
```
docker pull redis
```

### Create a common network 
```
docker network create redis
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
```
cd .\clustering\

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
```
cd ./clustering

docker run -d -p {`exposed-port example: -> 9126`}:{`container-port example: -> 5000`}  --name sentinel-0 --net redis-network -v ${PWD}/sentinel-0:/etc/redis/ redis:6.0-alpine  redis-sentinel /etc/redis/sentinel.conf

docker run -d -p {`container-port example: ->9127`}:{`container-port example: -> 5000`}  --name sentinel-1 --net redis-network -v ${PWD}/sentinel-1:/etc/redis/ redis:6.0-alpine redis-sentinel /etc/redis/sentinel.conf

docker run -d -p {`container-port example: ->9128`}:{`container-port example: -> 5000`}  --name sentinel-2 --net redis-network -v ${PWD}/sentinel-2:/etc/redis/ redis:6.0-alpine redis-sentinel /etc/redis/sentinel.conf

docker run -d -p {`container-port example: ->9129`}:{`container-port example: -> 5000`}  --name sentinel-3 --net redis-network -v ${PWD}/sentinel-3:/etc/redis/ redis:6.0-alpine redis-sentinel /etc/redis/sentinel.conf

# Inspects 
docker inspects redis-0
docker inspects redis-1 

# log check
docker logs sentinel-0
docker exec -it sentinel-0 sh
redis-cli -p 5000
info
sentinel master mymaster
```

# Check `master` node
```
docker exec -it redis-0 sh
redis-cli -p 7800
auth `your set password`
info replication
```

# Some screen shot added for better understanding
```
Image 1: 
![redis cluster run](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/redis-cluster.png)
```
```
Image 2:
![master node](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/redis-master-node.png)
```

```
Image 3:
![redis-slave-node](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/radis-slave-node.png)
```

```
Image 4:
![sentinel-server log](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/sentinel-auto-failover.png)
```

```
Image 5:
![readonly-slave](https://github.com/Faisal-CSE/Redis-cluster-sentinel-autofailover/blob/master/slave-read-only.png)
```

# Conclusion 
```
Redis Sentinel is a must-have tool if you want a highly available Redis replication setup. It simplifies and automates the replication failover and switchover for Redis and it is fairly easy to set up.
```