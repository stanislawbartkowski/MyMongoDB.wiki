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
| dbUser | Database security officer authorized to manage roles and users in the "querydb" database
| insertRole | Can only insert documents 
| importRole | Can only run "mongoimport". Except "insert" role it requires also "dropCollection" role
| warehouseRole | Can read all collections except "payments"
| accountantRole | Can read only "payments" and "customers" collections
| biRole | Can read all collections

# dbAdmin and dbUser
 
*dbAdmin* and *dbUser* role are predefined. It is a good practice to split these roles and users. Create appropriate users in *querydb* database.<br>

Logon as cluster *userAdmin* user. It is the only moment where this authority is required.<br>

> use querydb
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














