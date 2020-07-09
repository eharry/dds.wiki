DDS supports multi-doc transaction in a cluster deployment.
To support this, we add mongos side session tracker, you can find it in [session_mongos.cpp](https://github.com/hwCloudDBSDDS/dds/blob/r4.0.3/src/mongo/s/session_mongos.cpp).

Currently(until release r4.0.3.2), there is an restriction that a multi-doc transaction from mongos ***only supports non-sharded collection in one shard***. Which means that all the operations must target non-sharded collections of the same shard. 

### Implementation Details
Each time an an operation in a session happens in mongos, [SessionMongos::beginOrContinueTxn](https://github.com/hwCloudDBSDDS/dds/blob/d53d4550cbb833ca55c05481543b650802bf83b3/src/mongo/s/session_mongos.cpp#L184) will be called to either
+ continue the same transaction if txnNumber is not changed
+ abort the old txn and start a new one if txnNumber increases
+ raise exception on other situations

Each operation will be forwarded to one shard, the shardId is remembered on the first operation in one transaction. Before forwarding the operation to some shard, [SessionMongos::appendTransactionInfo](https://github.com/hwCloudDBSDDS/dds/blob/d53d4550cbb833ca55c05481543b650802bf83b3/src/mongo/s/session_mongos.cpp#L126) will be called to either
+ return error if shardId not matches previous(previous chains to the first) one.
+ add transaction required fields to the pending-forward bson command.

The lifetime of mongos side transaction is also limited to 60s. When the transaction is aborted explicitly by users or implicitly by timeout, mongos will
forward the `abortTransaction` command to the target shard, and also, mongos will clear the details in memory before reply client.


