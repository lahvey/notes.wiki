Command	| Result
--- | ---
mongod |	will start the MongoDB service
mongo |	will step you inside the MongoDB shell (when run in a new tab, while Mongod is running)
show dbs |	will show the list of databases
use <<database name>> |	will step you inside the database
show collections | will show the list of collections once you are inside the database
db.collectionName.find() |	will show all the documents in that collection
db.collectionName.findOne() |	will show the first document
db.collectionName.find().pretty() |	will pretty print the JSON data in console
db.collectionName.insert({key : value}) |	will insert a new record
db.collectionName.update({condition : value}, {$set : {key:value}}, {upsert : true}) |	will update a record with the given condition & sets the required value. If upsert is true a new document will be created if no documents with matching condition are found
db.collectionName.remove({}) |	will remove all the documents in that collection
db.collectionName.remove({key : value}) |	will remove the documents matching the condition