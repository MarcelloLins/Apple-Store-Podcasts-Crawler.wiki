**Before you Connect:**

Please, avoid making queries that return too many results. My advice is to use db.collection.Count() instead of .Find() if you don't how know how much data the query will return. My Cloud provider charges me based on my data-outbound ratio, that means that the more data you export/query, the more i am going to pay for that. Get in touch with me before doing anything huge, so we can sort things out first.

**Quick MongoDB Overview**

MongoDB is a non-relational/NO-SQL database whose type is "Document Database". Basically what mongo does is serialize every record you store, into a BinaryJson format. Every record Mongo holds can be visualized as a Json Document, with it's own Key / unique identifier. MongoDB databases also have a dynamic schema, which means that the same "Collection" can have multiple object types on it, having different attributes, without impacting the database organization. That being said, when we make changes to the Object we are storing into MongoDB (like for instance, adding a new attribute to it), they have no impact on the database side of the application (you don't have to "manually" add a new "column" or something)

An easy way to get into the MongoDB nomenclature/hierarchy of elements is to "map" with their equivalent on a relational database. 

* MongoDB Database = SQL Database
* MongoDB Collection = SQL Table
* MongoDB Document = SQL Record

**Initial Setup / Connection**

1 - Download and Install RoboMongo, which will be your interface to MongoDB ( http://robomongo.org/download.html )

2 - On RoboMongo, click Connect -> Create new Connection

3 - Parameters:

* Server Address: mobiledata.bigdatacorp.com.br
* Port: 21766
* Click on the Authentication tab, mark the checkbox to perform authentication
* databasename: MobileAppsData
* username: GitHubCrawlerUser
* password:g22LrJvULU5B

4 - After saving this connection and Connecting, you will se a Database named "AppleStore". Double Click on it to see it's "Collections" (which you may see like "Tables" on relational databases). This database contains both "ProcessedApps" and "QueuedApps" collections.

**Executing Queries on MongoDB**

A Query can be executed via the small Textfield you have on the top most part of RoboMongo, which appears after you select a collection (double clicking on it). It will probably be filled with :

db.yourcollectionname.find();  

The best way to get started is to take a look at the proper documentation, it is easy to get started : 
http://docs.mongodb.org/manual/tutorial/query-documents/