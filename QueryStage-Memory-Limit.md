Although MongoDB limited the memory used for wiredTiger/rocksDB engine. It sometimes may still OOM, that's because MongoDB's QueryStage does not have the global memory limit. Let's take an example, one user can use at most  [32MB](https://docs.mongodb.com/manual/reference/limits/#Sort-Operations) RAM for sort. However, if 100 queries run the sort in parallel, that should be 3.2GB. Until Mongo4.0, there is no global limit for this. We added a suite of parameters to limit query stage memory usage in total. 

There are three params that can be set at startup or runtime to control queryStage's total memory.
### internalQueryStageMemUsageSwitch
A **bool** parameter, **false** by default, which means this functionality is not enabled by default.

### internalQueryStageMemUsageMax
A **long long** parameter, when internalQueryStageMemUsageSwitch=true, each operation in the QueryStage that will cause memory increase will be checked to see if the total memory is under internalQueryStageMemUsageMax. It's default value is set to 2^63-1(bytes).

### internalQueryStageMemUsageMin
A **long long** parameter, Even though the total memory cost by QueryStage exceeds internalQueryStageMemUsageMax, we still hope that some small queries won't be affected. If internalQueryStageMemUsageMin is not zero, querys won't be affected by internalQueryStageMemUsageMax parameter until they used more memory than internalQueryStageMemUsageMin. The default value is 3KB.

## Monitor
if internalQueryStageMemUsageSwitch=true, you can monitor the total memory usage by queryStage from serverStatus.
```
> db.serverStatus()["Total Stage Memory"]
{
  "AndHashStage": {
    "ObjectCount": NumberLong("10"),
    "StageMem": NumberLong("321443133"),
  },
  "OrStage": {
    "ObjectCount": NumberLong("32"),
    "StageMem": NumberLong("2143399881"),
  },
  ...
}
```

## Configuration
For example, Add lines below to your mongod's yaml to enable this.
```
setParameter:
  internalQueryStageMemUsageSwitch: true
  internalQueryStageMemUsageMax: 1024000000
  internalQueryStageMemUsageMin: 4096
```







