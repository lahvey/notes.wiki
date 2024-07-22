## [Install](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)
Install from aliyun source:

### Ubuntu 16.04
```bash
echo "deb [ arch=amd64,arm64 ] http://mirrors.aliyun.com/mongodb/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list 
```

### Ubuntu 20.04
```bash
echo "deb [ arch=amd64,arm64 ] https://mirrors.aliyun.com/mongodb/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list
```

### [CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-centos-7)
- Adding the MongoDB Repository
```ini
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://mirrors.aliyun.com/mongodb/yum/redhat/7Server/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
```
- `sudo yum install mongodb-org`
- `sudo systemctl start/reload/stop/enable mongod`
- `sudo tail /var/log/mongodb/mongod.log`

## Command
From http://thejackalofjavascript.com/nodejs-restify-mongolab-build-rest-api/

[Command](http://docs.mongodb.org/manual/reference/program/mongo/)	| Result
--- | ---
mongod |	will start the MongoDB service
mongo |	will step you inside the MongoDB shell (when run in a new tab, while Mongod is running)
show dbs |	will show the list of databases
use &lt;dbName&gt; |	will step you inside the database
show collections | will show the list of collections once you are inside the database
db.collectionName.find() |	will show all the documents in that collection
db.collectionName.findOne() |	will show the first document
db.collectionName.find().pretty() |	will pretty print the JSON data in console
db.collectionName.insert({key : value}) |	will insert a new record
db.collectionName.update({condition : value}, {$set : {key: value}}, {upsert : true}) |	will update a record with the given condition &amp; sets the required value. If upsert is true a new document will be created if no documents with matching condition are found
db.collectionName.updateMany({condition : value}, {$set : {key: value}}) | [Updates multiple documents within the collection based on the filter.](https://docs.mongodb.com/manual/reference/method/db.collection.updateMany/)
db.collectionName.remove({}) |	will remove all the documents in that collection
db.collectionName.remove({key: value}) |	will remove the documents matching the condition
db.dropDatabase() | drop database, should `use dbName` first; command: `mongo dbName --eval "db.dropDatabase()"`
db.getUsers(); | list all users, or `show users;`
db.dropUser('user') | remove database user after `use db`
db.createUser(userObj) | `db.createUser({user:'admin',pwd:'123456',roles:['root']})`, `dbOwner` for database user

## Shell
* `mongosh --port 27017 --authenticationDatabase "admin" -u "username" -p`
* `mongo host:port/database -u username -p password`
* `mongo -u username -p password database`

## Security
* [Enable Authentication](https://docs.mongodb.com/manual/tutorial/enable-authentication/): in `/etc/mongod.conf`, add `security:\n  authorization: enabled`
* [User Roles](https://www.mongodb.com/docs/manual/reference/built-in-roles/)
* `bindIp: 127.0.0.1,10.x.x.x` **(Only for local ip)**

## [Config](http://docs.mongodb.org/manual/reference/configuration-options/) / [Options](http://docs.mongodb.org/manual/reference/program/mongod/)
* /etc/mongod.conf
* /etc/init/mongod.conf
* mongod --config /etc/mongodb.conf
* sudo chown -R mongodb:mongodb /data/db (For: Unable to create/open lock file: /data/mongod.lock errno:13 Permission denied)

## Backup & Restore
* `mongodump -d dbName -o dir`
* `mongodump --host 127.0.0.1 --db dbName --username userName --password userPass --authenticationDatabase admin --out ./mongodump/`
* `mongodump --uri "mongodb://user1:star%2Adollar%24@127.0.0.1:37017/?authSource=admin&socketTimeoutMS=60000&connectTimeoutMS=60000" --db business --collection product --numParallelCollections=4 --forceTableScan --gzip --archive=./business.product.archive.gz`
* `mongorestore -d dbName dir/dbName`
```shell
dbs=( db1 db2 )

for db in ${dbs[@]}
do
  mongodump -d $db
done
```