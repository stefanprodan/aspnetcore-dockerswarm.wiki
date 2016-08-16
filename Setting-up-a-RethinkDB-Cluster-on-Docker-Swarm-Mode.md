RethinkDB is an open-source, scalable NoSQL database that can be easily deployed using Docker. 
In this guide we will run a RethinkDB cluster on top of Docker Swarm and set it up in such a way to support automatic fail-over, scaling, replication and sharding.

First we need to enable Swarm Mode on our docker machine then we will create a dedicated network for our RethinkDB cluster.

```bash
# initialize swarm
docker swarm init

# create network
docker network create --driver overlay rdb-net
```

Starting RethinkDB cluster

```bash
# create and start rethinkdb primary 
docker service create --name rdb-primary --network backend-net rethinkdb:latest rethinkdb --bind all --no-http-admin

# create and start rethinkdb secondary
docker service create --name rdb-secondary --network backend-net --replicas 1 rethinkdb:latest rethinkdb --bind all --no-http-admin --join rdb-primary

# create and start rethinkdb proxy 
docker service create --name rdb-proxy --network backend-net --publish 8080:8080 --publish 28015:28015 rethinkdb:latest rethinkdb proxy --bind all --join rdb-primary

# up 3 nodes to enable automatic failover
docker service scale rdb-secondary=2

# remove primary
docker service rm rdb-primary

# recreate primary with --join flag
docker service create --name rdb-primary --network backend-net rethinkdb:latest rethinkdb --bind all --no-http-admin --join rdb-secondary
```

