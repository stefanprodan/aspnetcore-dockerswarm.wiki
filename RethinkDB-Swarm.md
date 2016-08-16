# Setting up a RethinkDB Cluster on Docker Swarm Mode

RethinkDB is an open-source, scalable NoSQL database that can be easily deployed using Docker. 
In this guide we will run a RethinkDB cluster on top of Docker Swarm and set it up in such a way to support scaling, replication, sharding and automatic fail-over.

First we need to enable Swarm Mode on our docker machine then we will create a dedicated network for our RethinkDB cluster.

```bash
# initialize swarm
docker swarm init

# create RethinkDB overlay network
docker network create --driver overlay rdb-net
```
In order to start building our RethinkDB cluster we create and start a single RethinkDB server:

```bash
# create and start rethinkdb primary 
docker service create --name rdb-primary --network rdb-net --replicas 1 rethinkdb:latest rethinkdb --bind all --no-http-admin
```

Now we can create a secondary RethinkDB node that will join the `rdb-primary` node and form a cluster:

```bash
# create and start rethinkdb secondary
docker service create --name rdb-secondary --network rdb-net --replicas 1 rethinkdb:latest rethinkdb --bind all --no-http-admin --join rdb-primary
```

Scale the secondary node so we can have a minimum of 3 nodes needed for RethinkDB automatic fail-over mechanism:

```bash
# up 3 nodes (primary + two secondary) to enable automatic failover
docker service scale rdb-secondary=2
```

We now have a functional RethinkDB cluster but we are not done yet. 
Because we started the primary node without a join command our cluster has a single point of failure.
If for some reason `rdb-primary` container crashes the Docker Swarm will recreate and start this container but he can't join the existing cluster. If we start new `rdb-secondary` instances they will join the new `rdb-primary` container and form another cluster.

To resolve this issue we have to remove the `rdb-primary` service and recreate it with the `join` command like so:

```bash
# remove primary
docker service rm rdb-primary

# recreate primary with --join flag
docker service create --name rdb-primary --network rdb-net --replicas 1 rethinkdb:latest rethinkdb --bind all --no-http-admin --join rdb-secondary
```

Now we can also scale the primary node:

```bash
# start two rdb-primary instances
docker service scale rdb-primary=2
```

At this point we have 4 nodes in our cluster, two `rdb-primary` and two `rdb-secondary`. We can further scale any of these two services and they will all join our cluster. If a `rdb-primary` or `rdb-secondary` instance crashes the Docker Swarm will automatically start another container that will join our current cluster.

In order to finish our cluster setup we create a RethinkDB proxy node and expose port 8080 so we can access the admin UI:

```bash
# create and start rethinkdb proxy 
docker service create --name rdb-proxy --network rdb-net --publish 8080:8080 --publish 28015:28015 rethinkdb:latest rethinkdb proxy --bind all --join rdb-primary
```
