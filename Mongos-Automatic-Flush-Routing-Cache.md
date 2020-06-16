#### Background

The routing table cache is a read-only in-memory cache. The routing table cache is a read-only in-memory cache. This cache keeps track of the last-seen routing information for databases and sharded collections in a sharded cluster. An independent copy of the routing table cache exists on each router and shard.

More Info about the routing table cache refer to this: 
[Sharding Internals​](https://github.com/mongodb/mongo/blob/master/src/mongo/db/s/README.md)

In some cases, if a database was dropped and created with the same name on one Mongos, if the Primary shard for this database changes, we must restart all Mongos instances or use [`flushRouterConfig`](https://docs.mongodb.com/manual/reference/command/flushRouterConfig/#dbcmd.flushRouterConfig) command on all [`mongos`](https://docs.mongodb.com/manual/reference/program/mongos/#bin.mongos) instances and all [`mongod`](https://docs.mongodb.com/manual/reference/program/mongod/#bin.mongod) shard members (including the secondary members) before reading or writing to that database.

Otherwise, you may miss data on reads, and may not write data to the correct shard. To recover, you must manually intervene.

more info about this refer to this:

[WARNING]: https://docs.mongodb.com/manual/reference/method/db.dropDatabase/index.html



### How the routing table cache refreshes 

To solve above problem , we introduce a feature that flushing routing table cache automatically

On Mongos, there is a thread to send Ping message to Config Primary node , we add the refreshing logic here.

The logic is simple,  the thread periodically  get all Database and Collections info from Config, then the thread check whether the routing table cache info is consistent with the information obtained, if there are some difference(primary shard for Database is not the same), the thread will invalid the the database cache info.



### Configuration for this

A parameter security.isImplicitCreateCol controls if the thread runs or not. Default value is false, the param name is legacy and should be refined in the future.

#### Code  References

[CatalogCache::auditDatabaseCache](https://github.com/hwCloudDBSDDS/dds/blob/r4.0.3/src/mongo/s/catalog_cache.cpp)

