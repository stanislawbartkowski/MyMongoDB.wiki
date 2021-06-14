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
> rs.status()<br>
> rs.conf()<br>
