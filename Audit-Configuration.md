As MongoDB Company does not release Auditing functionality in community version, almost all cloud providers have their own solutions for auditing.
dds also provides s set of configurations for auditing. Generally, users can add lines below into mongodb's yaml configuration to enable auditing.

```
auditLog: {
	authSuccess: true, 
	format: JSON, 
	opFilter: 'off', 
	nsFilter: {
		'insert':'testDB.testColl1',
		'query':'test.testColl2,test1.test,testColl3',
		'command':'testDB2',
		'delete':'testDB',
		'update':'test4',
		'admin':'test4',
		'auth':'test4',
		'all':'test5'},
	path: /opt/mongodb/log/audit_mongod.log
}
```

##### **opFilter** 

The value of opFilter can only select from follows:

```
 {"all", "auth", "insert", "update", "delete", "command", "query", "off"}
```

When it configured as "all", server will audit all kinds of operation on all database and collections. 

When opFilter filed configured as "off", the auditing rule will determined by nsFilter filed. 

When it is configured as one of {"auth", "insert", "update", "delete", "command", "query"}, the corresponding operation type which configured in nsFilter filed will not work any more, while other operation fields in nsFilter will still work properly, which means server will take the union of opFilter and nsFilter as final criteria.

The opFilter value should be the only one when configured with "all" or "off", which means configuration like 'all,insert"，"query,off" is not allowed.

##### **authSuccess** 

Some operations will check auth infomation again in mongodb. When authSuccess filed is configured as false, it indicates server will only audit the operation which auth check failed, and will audit operation with auth check both success or faild when authSuccess configured as true. The default value is true.

##### **nsfilter**

nsfilter field support user audit operations with both database and collection dimension at the same time. And each database/collections can be audited with specific operation kind. 

User should config databases/collections which need audit with full namespace in nsFilter. In the example above, the server will audit insert operations on collection named "testDB.testColl1", and will audit delete operations on whole database named "testDB".

collections configured with "admin" filed in nsfilter will audit operation as blows:

```
CreateUser，DropUser，DropAllUsersFromDatabase，UpdateUser，GrantRolesToUser，RevokeRolesFromUser，CreateRole，UpdateRole，DropRole，DropAllRolesFromDatabase，GrantRolesToRole，RevokeRolesFromRole，GrantPrivilegesToRole，RevokePrivilegesFromRole，ReplSetReconfig，ApplicationMessage，Shutdown，CreateIndex，DropIndex，CreateCollection，CreateDatabase，DropCollection，DropDatabase，RenameCollection，EnableSharding，AddShard，RemoveShard，ShardCollection
```

If you wants audit all operation on some database/collection, you can configure the "all" filed with its namespace.

For the operations which user not willing to audit, the corresponding field in nsFilter can be absent.

# **Change Audit configuration Dynamically ** 

Audit configurations are also supported to be configured Dynamically through the reload command. the example as follows:

```
db.runCommand({reload: 'nsFilter', param: {'insert':'test2.test','query':'test.test2,test1.test,test3','all':'test4,test5'}})
db.runCommand({reload: 'auditAuthSuccess', param: true})
db.runCommand({reload: 'auditOpFilter', param: "insert,command"})
```