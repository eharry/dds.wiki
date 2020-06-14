dds has some builtin users and roles. Builtin users and roles have higher privileges.

## Builtin Roles
+ backupuser@admin
+ omuser@admin
+ readonlyuser@admin

These role names are ended with *user* rather than *role*, which is legacy.

### Differences between these three Builtin Roles
TODO(gaoqiang)

## Builtin Users
+ admin@admin
+ monitor@admin
+ readonlyuser@admin

### Differences between these three Builtin Users
TODO(gaoqiang)

### Relations of Builtin Users and Builtin Roles
TODO(gaoqiang)

## In addition
`Builtin Users and Roles` is a necessary functionality to mongodb cloud hosters. However, not everyone has the demands to declare builtin users and roles.
+ non-builtin users are not able to see builtin users/roles by `use admin; db.users.find(); db.roles.find()`
+ non-builtin users are not able to directly insert/update/delete admin.users or admin.roles by CRUD operations. The only way is to use db.updateUser and db.updateRole command
+ non-builtin users are able to create non-builtin users/roles by db.createUser/db.createRole
+ builtin users are able to see all the users/roles by `use admin; db.users.find(); db.roles.find()`
+ builtin users are able to insert/update/delete builtin and non-builtin users/roles

Due to the behaviors list above, please DO NOT name your roles with backupuser/omuser/readonlyuser, DO NOT name your users with admin/monitor/readonlyuser unless you really want builtin users/roles.