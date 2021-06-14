# Connections, example

External connection to mongos.

> mongo mongodb://clusterAdmin:c5xgfwVZwfS4u66r@localhost  --authenticationDatabase 'admin'

Local connection to ReplicaSet. Logon to hostname shell and run the same command.<br>
> mongo mongodb://clusterAdmin:c5xgfwVZwfS4u66r@localhost  --authenticationDatabase 'admin'
```
rs0:PRIMARY> 
```

# Status

Connect as cluster admin.<br>

> use admin<br>

| Command | Description |
| ---- | ----- |
| rs.status() | Status
| rs.conf() | Configuration
| show dbs | Databases
| show collections | Collections in database
| show users | All users
| show roles | All roles
| db.getRoles() | Roles in the database
| db.dropUser() | Delete user from the database
|  db.runCommand({connectionStatus : 1}) | Current user, who am I


# Misc

| Command | Description
| ---- | ---------- |
| db | Current database
| db.dropDatabase() | Delete database
| db.createCollection("test") | Create collection
| db.test.insert({"name":"Hello"}) | Insert
| db.test.drop() | Drop collection
| db.test.find() | List documents in the collection