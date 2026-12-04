# MongoDB Questions

**1.** What is MongoDB and what are its main features?

Ans: A NoSQL database that stores JSON-like documents and supports flexible schemas, indexes, aggregation, replication, and sharding.

**2.** How does MongoDB differ from relational databases?

Ans: MongoDB uses collections of documents. Relational databases use tables of rows. MongoDB can embed related data inside a document.

**3.** Can you describe the structure of data in MongoDB?

Ans: A database contains collections of BSON documents. Their fields can hold values, arrays, or nested objects.

**4.** What is a Document in MongoDB?

Ans: A document is one BSON record made of fields and values, such as `{ name: "Asha", age: 25 }`.

**5.** How is data stored in a collection in MongoDB?

Ans: A collection groups related documents. They can have different fields unless schema validation requires a specific structure.

**6.** Describe what a MongoDB database is.

Ans: A database is a named container for collections, such as users and orders in a shop database.

**7.** What is the default port on which MongoDB listens?

Ans: `27017` is the default port for a standard MongoDB server.

**8.** How does MongoDB provide high availability and disaster recovery?

Ans: Replica sets keep copies on multiple servers and can elect a new primary. Backups and tested restores help recover from data loss or accidental deletion.

**9.** What are indexes in MongoDB, and why are they used?

Ans: Indexes help MongoDB find and sort documents without scanning the whole collection. They use storage and add work to writes.

**10.** What is the role of the `_id` field in MongoDB documents?

Ans: `_id` identifies a document. It is unique in a standard collection, and MongoDB generates an ObjectId if you omit it.

**11.** How do you create a new MongoDB collection?

Ans: Use `db.createCollection("users")`. The first insert can also create the collection.

**12.** What is the syntax to insert a document into a MongoDB collection?

Ans: Use `db.users.insertOne({ name: "Asha", age: 25 })`.

**13.** Describe how to read data from a MongoDB collection.

Ans: Use `db.users.find({ age: 25 })` to read matches. An empty filter matches all documents.

**14.** Explain how to update documents in MongoDB.

Ans: Use `updateOne()` or `updateMany()`. For example, `db.users.updateOne({ name: "Asha" }, { $set: { age: 26 } })` changes the age field.

**15.** What are the MongoDB commands for deleting documents?

Ans: Use `deleteOne(filter)` for one match or `deleteMany(filter)` for all matches. `deleteMany({})` deletes every document in the collection.

**16.** Can you join two collections in MongoDB? If so, how?

Ans: Yes. The `$lookup` aggregation stage joins matching documents from another collection and adds them as an array.

**17.** How do you limit the number of documents returned by a MongoDB query?

Ans: Use `db.users.find({}).limit(10)`. Add a sort when you need a predictable order.

**18.** What is the difference between `find()` and `findOne()` in MongoDB?

Ans: `find()` returns a cursor over the matches. `findOne()` returns one document or `null`.

**19.** How can you achieve pagination in MongoDB?

Ans: Use a stable sort with `skip()` and `limit()` for simple pagination. For deep pages, filter by the last seen sort key and use `limit()`.

**20.** What are the differences between MongoDB's `insertOne` and `insertMany` methods?

Ans: `insertOne()` accepts one document. `insertMany()` accepts an array of documents.

**21.** Describe a compound index in MongoDB.

Ans: A compound index uses multiple fields in order, such as `{ status: 1, createdAt: -1 }`. Field order affects which queries it supports.

**22.** What is the aggregation pipeline in MongoDB?

Ans: An aggregation pipeline passes documents through stages that filter, reshape, or summarize them.

**23.** How can you create an index in MongoDB and when should you do it?

Ans: Use `db.users.createIndex({ email: 1 })`. Add an index when a frequent filter or sort would benefit, and check the query plan to confirm.

**24.** Explain how MongoDB's `$match`, `$group`, and `$sort` operators work in an aggregation pipeline.

Ans: `$match` filters documents, `$group` combines them by a key and can calculate totals, and `$sort` orders the results.

**25.** What is the purpose of the `explain()` method?

Ans: `explain()` shows the query plan. Use `explain("executionStats")` to see how many documents and index keys the query examined.

**26.** Can you explain MongoDB's replication?

Ans: The primary records writes in the oplog. Secondaries copy and apply those changes.

**27.** Describe the purpose and components of a replica set.

Ans: A replica set keeps multiple copies of the data. It usually has a primary and multiple secondaries. An optional arbiter votes without storing data.

**28.** What is sharding in MongoDB and when would you use it?

Ans: Sharding distributes a collection across servers using a shard key. Use it when one server can no longer handle the data size or workload.

**29.** How does MongoDB perform automatic failover?

Ans: When the primary becomes unavailable, a voting majority can elect an eligible secondary. Writes can pause during the election.

**30.** Describe the difference between horizontal scaling and vertical scaling, and how MongoDB supports them.

Ans: Vertical scaling adds resources such as CPU or RAM to one server. Horizontal scaling adds servers, and MongoDB uses sharding to spread data and workload.

**31.** How does MongoDB handle large data volumes?

Ans: MongoDB uses indexes for efficient access and can shard large collections across servers. A good shard key helps balance the load.

**32.** What strategies can you use to diagnose and address performance issues in MongoDB?

Ans: Check slow query logs and `explain("executionStats")`. Look for scans, memory pressure, or high disk I/O, then adjust queries or indexes and measure again.

**33.** How do you ensure that indexes fit into RAM?

Ans: Compare index sizes and cache metrics with available memory. Aim to keep frequently used index pages in memory and review unused indexes before dropping them.

**34.** Can you explain MongoDB's write concern?

Ans: Write concern controls what acknowledgment a write waits for. In a replica set, `w: 1` waits for the primary and `w: "majority"` waits for majority acknowledgment.

**35.** What is a covered query in MongoDB?

Ans: A covered query gets everything it needs from an index without reading the underlying documents.

**36.** What are the security features available in MongoDB?

Ans: MongoDB offers authentication, role-based access, TLS, encryption options, and auditing in supported deployments.

**37.** How do you enable authentication in MongoDB?

Ans: For a self-managed server, create an admin user and enable `security.authorization: enabled` in the server configuration. Give applications their own limited users.

**38.** Describe role-based access control in MongoDB.

Ans: Roles define which actions a user can perform on which resources. A reporting user might have `read` access to just one database.

**39.** Explain how to encrypt MongoDB data.

Ans: Use storage encryption for data at rest, TLS for data in transit, and client-side field encryption for selected sensitive fields.

**40.** Can you set up MongoDB to use TLS/SSL for connections?

Ans: Yes. Configure the server certificate and set `net.tls.mode` to `requireTLS`. Configure clients to use TLS and verify the certificate.

[MongoDB Database Manual](https://www.mongodb.com/docs/manual/)

[Back to the learning hub](../../README.md)
