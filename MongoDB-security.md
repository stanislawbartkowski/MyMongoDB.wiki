# Security

MongoDB authentication and authorization.

https://docs.mongodb.com/manual/core/authentication/

https://docs.mongodb.com/manual/core/authorization/

In this article, I'm describing a simple security schema for *querydb* database: https://github.com/stanislawbartkowski/sqlmongodb

# Description

The database name is *querydb*. It contains 8 collections: customers, employees, offices, orderdetails, orders, payments, productlines, products.<br>

The database can be loaded by "mongoimport" and through a stream of "insert" commands. The data is not updated after insert. So we need the following authorities in the "querydb" database.

| Role/User | Description |
| -------- | ---------- |
| dbAdmin | Database administrator without security authority
| userAdmin | Database security officer authorized to manage roles and users in the "querydb" database
| insertRole | Can only insert documents 
| importRole | Can only run "mongoimport". Except "insert" role it requires also "dropCollection" role
| warehouseRole | Can read all collections except "payments"
| accountantRole | Can read only "payments" and "customers" collections
| biRole | Can read all collections

# dbAdmin and dbUser
 
*dbAdmin* and *userAdmin* role are predefined. It is a good practice to split these roles and users. Create appropriate users in *querydb* database.<br>

Logon as cluster *userAdmin* user. It is the only moment where this authority is required.<br>

> use querydb<br>
> db.createUser( { user: 'userAdmin', pwd: 'secret', roles: [ { role: 'userAdmin', db: 'querydb' } ] } );

Logon as *userAdmin* in *querydb* database and create *dbAdmin* user.

> mongo mongodb://userAdmin:secret@kist/querydb --authenticationDatabase 'querydb'<br>

> db.createUser( { user: 'dbAdmin', pwd: 'secret', roles: [ { role: 'dbAdmin', db: 'querydb' } ] } );

# Create *insertRole* and *importRole* roles and users

As *userAdmin* in *querydb*

> db.createRole({role:"insertRole",privileges:[{resource:{db:"querydb",collection:""},actions:["insert"]}],roles:[]})<br>
> db.createRole({role:"importRole",privileges:[{resource:{db:"querydb",collection:""},actions:["insert","dropCollection"]}],roles:[]})<br>

Create users.<br>
> db.createUser( { user: 'insertUser', pwd: 'secret', roles: [ { role: 'insertRole', db: 'querydb' } ] } );<br>
> db.createUser( { user: 'importUser', pwd: 'secret', roles: [ { role: 'importRole', db: 'querydb' } ] } );<br>

Create collections and load all data as *importUser* user into *querydb* database.

# Create business users

Roles.<br>

> db.createRole( { role: "accountantRole", privileges: [ 
    { resource: { db : "querydb", collection:"payments" }, actions: ["find"] } , 
    { resource: { db : "querydb", collection:"customers" }, actions: ["find"] } ],
roles : [] }  )
<br>

> db.createRole( { role: "warehouseRole", privileges: [ 
    { resource: { db : "querydb", collection:"customers" }, actions: ["find"] } , 
    { resource: { db : "querydb", collection:"employees" }, actions: ["find"] } , 
    { resource: { db : "querydb", collection:"offices" }, actions: ["find"] } , 
    { resource: { db : "querydb", collection:"orders" }, actions: ["find"] } , 
    { resource: { db : "querydb", collection:"orderdetails" }, actions: ["find"] } , 
    { resource: { db : "querydb", collection:"productlines" }, actions: ["find"] } , 
    { resource: { db : "querydb", collection:"products" }, actions: ["find"] } ], 
roles : [] }  )<br>
<br>

> db.createRole( { role: "biRole", privileges: [ { resource: { db : "querydb", collection:"" }, actions: ["find"] } ], roles : [] }  )<br>


Users.<br>
> db.createUser( { user: 'accountantUser', pwd: 'secret', roles: [ { role: 'accountantRole', db: 'querydb' } ] } );<br>
> db.createUser( { user: 'warehouseUser', pwd: 'secret', roles: [ { role: 'warehouseRole', db: 'querydb' } ] } );<br>
> db.createUser( { user: 'biUser', pwd: 'secret', roles: [ { role: 'biRole', db: 'querydb' } ] } );<br>

# Test

Logon as *accountantUser*<br>

> mongo mongodb://accountantUser:secret@kist/querydb --authenticationDatabase 'querydb'<br>

> db.db.payments.find()<br>
```
....
{ "_id" : ObjectId("60c7d39a30c8864abe560705"), "customerNumber" : 124, "checkNumber" : "HR86578", "paymentDate" : ISODate("2004-11-02T00:00:00Z"), "amount" : NumberDecimal("55639.66") }
{ "_id" : ObjectId("60c7d39a30c8864abe560706"), "customerNumber" : 124, "checkNumber" : "KI131716", "paymentDate" : ISODate("2003-08-15T00:00:00Z"), "amount" : NumberDecimal("111654.40") }
{ "_id" : ObjectId("60c7d39a30c8864abe560707"), "customerNumber" : 124, "checkNumber" : "LF217299", "paymentDate" : ISODate("2004-03-26T00:00:00Z"), "amount" : NumberDecimal("43369.30") }
{ "_id" : ObjectId("60c7d39a30c8864abe560708"), "customerNumber" : 114, "checkNumber" : "GG31455", "paymentDate" : ISODate("2003-05-20T00:00:00Z"), "amount" : NumberDecimal("45864.03") }

```
> db.orders.find()<br>
```
Error: error: {
	"ok" : 0,
	"errmsg" : "not authorized on querydb to execute command { find: \"orders\", filter: {}, lsid: { id: UUID(\"ac91b006-c635-4c5d-b1bd-11f50100bf2f\") }, $clusterTime: { clusterTime: Timestamp(1623712872, 3), signature: { hash: BinData(0, 66B966DE462020519C8B23E28BC83B46D27381B1), keyId: 6971721563477377037 } }, $db: \"querydb\" }",
	"code" : 13,
	"codeName" : "Unauthorized",
	"operationTime" : Timestamp(1623712915, 3),
	"$clusterTime" : {
		"clusterTime" : Timestamp(1623712915, 3),
		"signature" : {
			"hash" : BinData(0,"ckqlypN1OBOvwFzW7q9yGQhm5Rw="),
			"keyId" : NumberLong("6971721563477377037")
		}
	}
}

```

Logon as *warehouseUser* <br>
> mongo mongodb://warehouseUser:secret@kist/querydb --authenticationDatabase 'querydb'<br>

> db.orders.find()<br>
```
{ "_id" : ObjectId("60c7d38affbd9842ba911772"), "orderNumber" : 10123, "orderDate" : ISODate("2003-05-20T00:00:00Z"), "requiredDate" : ISODate("2003-05-29T00:00:00Z"), "shippedDate" : ISODate("2003-05-22T00:00:00Z"), "status" : "Shipped", "customerNumber" : 103 }
{ "_id" : ObjectId("60c7d38affbd9842ba911773"), "orderNumber" : 10124, "orderDate" : ISODate("2003-05-21T00:00:00Z"), "requiredDate" : ISODate("2003-05-29T00:00:00Z"), "shippedDate" : ISODate("2003-05-25T00:00:00Z"), "status" : "Shipped", "comments" : "Customer very concerned about the exact color of the models. There is high risk that he may dispute the order because there is a slight color mismatch", "customerNumber" : 112 }
{ "_id" : ObjectId("60c7d38affbd9842ba911774"), "orderNumber" : 10125, "orderDate" : ISODate("2003-05-21T00:00:00Z"), "requiredDate" : ISODate("2003-05-27T00:00:00Z"), "shippedDate" : ISODate("2003-05-24T00:00:00Z"), "status" : "Shipped", "customerNumber" : 114 }
Type "it" for more

```

> db.payments.find()
```
Error: error: {
	"ok" : 0,
	"errmsg" : "not authorized on querydb to execute command { find: \"payments\", filter: {}, lsid: { id: UUID(\"458f5b00-c44c-4741-ad9f-7777a5f27f82\") }, $clusterTime: { clusterTime: Timestamp(1623712957, 3), signature: { hash: BinData(0, DBD1BBFFC3EDB8AE1AA10E782FACB3BA310EE3C7), keyId: 6971721563477377037 } }, $db: \"querydb\" }",
	"code" : 13,
	"codeName" : "Unauthorized",
	"operationTime" : Timestamp(1623713003, 8),
	"$clusterTime" : {
		"clusterTime" : Timestamp(1623713003, 8),
		"signature" : {
			"hash" : BinData(0,"imKrlcKxIf+LKn+QjH/ERniIq8Q="),
			"keyId" : NumberLong("6971721563477377037")
		}
	}
}

```

Try to drop collection as *warehouseUser*. <br>
>  db.orders.drop()<br>
```
uncaught exception: Error: drop failed: {
	"ok" : 0,
	"errmsg" : "not authorized on querydb to execute command { drop: \"orders\", lsid: { id: UUID(\"458f5b00-c44c-4741-ad9f-7777a5f27f82\") }, $clusterTime: { clusterTime: Timestamp(1623713003, 8), signature: { hash: BinData(0, 8A62AB95C2B121FF8B2A7F908C7FC4467888ABC4), keyId: 6971721563477377037 } }, $db: \"querydb\" }",
	"code" : 13,
	"codeName" : "Unauthorized",
	"operationTime" : Timestamp(1623713042, 5),
	"$clusterTime" : {
		"clusterTime" : Timestamp(1623713042, 5),
		"signature" : {
			"hash" : BinData(0,"QwVrRB6ildxRxYA2YZB0EuHu98s="),
			"keyId" : NumberLong("6971721563477377037")
		}
	}
} :

```

Try to insert document into *orders* collection.<br>
> db.orders.insert({"name":"hello"})<br>
```
WriteCommandError({
	"ok" : 0,
	"errmsg" : "not authorized on querydb to execute command { insert: \"orders\", ordered: true, lsid: { id: UUID(\"49a7ecd2-649e-4d5b-980e-81165fbd51b7\") }, $clusterTime: { clusterTime: Timestamp(1623713125, 3), signature: { hash: BinData(0, 6D06415E9130F17268145049B19B41D731DF6E15), keyId: 6971721563477377037 } }, $db: \"querydb\" }",
	"code" : 13,

```









