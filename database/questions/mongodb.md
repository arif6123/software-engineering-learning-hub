# MongoDB

- [Documents and Collections](#documents-and-collections)
- [CRUD and Pagination](#crud-and-pagination)
- [Indexes and Aggregation](#indexes-and-aggregation)
- [Replication, Scaling, and Performance](#replication-scaling-and-performance)
- [Write Guarantees and Security](#write-guarantees-and-security)

## Documents and Collections

### 1. What is MongoDB and what are its main features?

**Answer**

A NoSQL database that stores JSON-like documents and supports flexible schemas, indexes, aggregation, replication, and sharding.

For example, an order document can hold its shipping address and line items together. Indexes speed up lookups, replication keeps copies, and sharding spreads data across machines.

### 2. How does MongoDB differ from relational databases?

**Answer**

MongoDB uses collections of documents. Relational databases use tables of rows. MongoDB can embed related data inside a document.

For a blog, you could embed a small list of tags in each post. Store authors separately if many posts share the same author and you want to update the author's details in one place.

### 3. Can you describe the structure of data in MongoDB?

**Answer**

A database contains collections of BSON documents. Their fields can hold values, arrays, or nested objects.

BSON is MongoDB's binary document format. It supports types such as dates and ObjectIds as well as the familiar JSON types.

```mermaid
flowchart LR
    DB["Database: shop"] --> U["Collection: users"]
    DB --> O["Collection: orders"]
    U --> D["Document: one user"]
    D --> F["Fields: name, email, address"]
```

### 4. What is a Document in MongoDB?

**Answer**

A document is one BSON record made of fields and values, such as `{ name: "Asha", age: 25 }`.

Think of a document as one business record. A user document might include a name, an email, and a nested address.

### 5. How is data stored in a collection in MongoDB?

**Answer**

A collection groups related documents. They can have different fields unless schema validation requires a specific structure.

For example, a users collection may contain a user with a phone number and another with only an email. Add validation when the application relies on certain fields being present.

### 6. Describe what a MongoDB database is.

**Answer**

A database is a named container for collections, such as users and orders in a shop database.

In mongosh, use `use shop` to select the database. It is typically created when you first store data in it.

### 7. What is the default port on which MongoDB listens?

**Answer**

`27017` is the default port for a standard MongoDB server.

For local development, a typical connection string is `mongodb://localhost:27017`. Check your deployment configuration if the server uses a different port.

### 8. How does MongoDB provide high availability and disaster recovery?

**Answer**

Replica sets keep copies on multiple servers and can elect a new primary. Backups and tested restores help recover from data loss or accidental deletion.

Replication also copies accidental changes, such as a deletion. Point-in-time backups can help restore data from before the mistake.

### 9. What are indexes in MongoDB, and why are they used?

**Answer**

Indexes help MongoDB find and sort documents without scanning the whole collection. They use storage and add work to writes.

Think of an index like a book index. For example, an email index helps find a single user without checking every user document.

### 10. What is the role of the `_id` field in MongoDB documents?

**Answer**

`_id` identifies a document. It is unique in a standard collection, and MongoDB generates an ObjectId if you omit it.

Use `_id` to fetch or update a specific document. Its value cannot be changed after insertion.

## CRUD and Pagination

### 11. How do you create a new MongoDB collection?

**Answer**

Use `db.createCollection("users")`. The first insert can also create the collection.

Create the collection explicitly when you need options such as schema validation from the start.

### 12. What is the syntax to insert a document into a MongoDB collection?

**Answer**

Use `db.users.insertOne({ name: "Asha", age: 25 })`.

The command returns an acknowledgment and the inserted ID. Save that ID if you need to refer to the new document later.

### 13. Describe how to read data from a MongoDB collection.

**Answer**

Use `db.users.find({ age: 25 })` to read matches. An empty filter matches all documents.

A projection controls which fields are returned. For example, `db.users.find({ age: 25 }, { name: 1, _id: 0 })` returns only names.

### 14. Explain how to update documents in MongoDB.

**Answer**

Use `updateOne()` or `updateMany()`. For example, `db.users.updateOne({ name: "Asha" }, { $set: { age: 26 } })` changes the age field.

Operators such as `$set` modify selected fields. Use `replaceOne()` when you intend to replace the whole document.

### 15. What are the MongoDB commands for deleting documents?

**Answer**

Use `deleteOne(filter)` for one match or `deleteMany(filter)` for all matches. `deleteMany({})` deletes every document in the collection.

If you are unsure what a filter matches, run `find()` with that filter first and inspect the results.

### 16. Can you join two collections in MongoDB? If so, how?

**Answer**

Yes. The `$lookup` aggregation stage joins matching documents from another collection and adds them as an array.

For example, match each order's `userId` with the `_id` field in the users collection. An order with no match gets an empty array.

### 17. How do you limit the number of documents returned by a MongoDB query?

**Answer**

Use `db.users.find({}).limit(10)`. Add a sort when you need a predictable order.

For example, use `db.users.find({}).sort({ _id: 1 }).limit(10)` to get the first ten documents in ascending ID order.

### 18. What is the difference between `find()` and `findOne()` in MongoDB?

**Answer**

`find()` returns a cursor over the matches. `findOne()` returns one document or `null`.

Use `findOne()` when looking up one record, such as a user by ID. Use `find()` when you need to loop through results or paginate them.

### 19. How can you achieve pagination in MongoDB?

**Answer**

Use a stable sort with `skip()` and `limit()` for simple pagination. For deep pages, filter by the last seen sort key and use `limit()`.

For example, after an ascending ID page, query `{ _id: { $gt: lastId } }` with the same sort. This avoids walking past a growing number of skipped results.

### 20. What are the differences between MongoDB's `insertOne` and `insertMany` methods?

**Answer**

`insertOne()` accepts one document. `insertMany()` accepts an array of documents.

For example, `db.users.insertMany([{ name: "Asha" }, { name: "Rafi" }])` inserts two users in one call.

## Indexes and Aggregation

### 21. Describe a compound index in MongoDB.

**Answer**

A compound index uses multiple fields in order, such as `{ status: 1, createdAt: -1 }`. Field order affects which queries it supports.

The example index can support a status filter followed by sorting on creation time. It is generally less useful for queries that only filter by creation time.

### 22. What is the aggregation pipeline in MongoDB?

**Answer**

An aggregation pipeline passes documents through stages that filter, reshape, or summarize them.

Confirm the benefit with a representative query. Every additional index consumes space and must be maintained when indexed values change.

### 23. How can you create an index in MongoDB and when should you do it?

**Answer**

Use `db.users.createIndex({ email: 1 })`. Add an index when a frequent filter or sort would benefit, and check the query plan to confirm.

For example, filter to paid orders, group them by customer, then sort customers by their total spending.

### 24. Explain how MongoDB's `$match`, `$group`, and `$sort` operators work in an aggregation pipeline.

**Answer**

`$match` filters documents, `$group` combines them by a key and can calculate totals, and `$sort` orders the results.

For a sales report, use `$match` to keep paid orders, `$group` with `$sum` to total amounts per customer, and `$sort` to show the largest totals first.

```mermaid
flowchart LR
    A["All orders"] --> B["$match: keep paid orders"]
    B --> C["$group: sum totals by customer"]
    C --> D["$sort: highest total first"]
```

### 25. What is the purpose of the `explain()` method?

**Answer**

`explain()` shows the query plan. Use `explain("executionStats")` to see how many documents and index keys the query examined.

Compare the number of documents examined with the number returned. A large gap may point to an index or filter that needs improvement.

## Replication, Scaling, and Performance

### 26. Can you explain MongoDB's replication?

**Answer**

The primary records writes in the oplog. Secondaries copy and apply those changes.

Secondaries can lag behind the primary. If your application reads from a secondary, a recent write may take time to appear there.

```mermaid
flowchart LR
    A["Application"] -->|writes| P["Primary"]
    P -->|oplog changes| S1["Secondary 1"]
    P -->|oplog changes| S2["Secondary 2"]
```

### 27. Describe the purpose and components of a replica set.

**Answer**

A replica set keeps multiple copies of the data. It usually has a primary and multiple secondaries. An optional arbiter votes without storing data.

The primary handles writes. Secondaries keep copies and eligible ones can become primary during an election.

### 28. What is sharding in MongoDB and when would you use it?

**Answer**

Sharding distributes a collection across servers using a shard key. Use it when one server can no longer handle the data size or workload.

For example, a good shard key can spread a busy orders collection across shards. Queries that contain the shard key can often target fewer shards.

### 29. How does MongoDB perform automatic failover?

**Answer**

When the primary becomes unavailable, a voting majority can elect an eligible secondary. Writes can pause during the election.

The driver typically discovers the new primary automatically. The application should still handle temporary write failures during the switch.

### 30. Describe the difference between horizontal scaling and vertical scaling, and how MongoDB supports them.

**Answer**

Vertical scaling adds resources such as CPU or RAM to one server. Horizontal scaling adds servers, and MongoDB uses sharding to spread data and workload.

Adding RAM to one database server scales up. Adding shards scales out. Adding replicas gives more copies of the same data.

### 31. How does MongoDB handle large data volumes?

**Answer**

MongoDB uses indexes for efficient access and can shard large collections across servers. A good shard key helps balance the load.

Use a suitable data model and indexes first. When storage or traffic still exceeds one server's capacity, sharding can distribute the load.

### 32. What strategies can you use to diagnose and address performance issues in MongoDB?

**Answer**

Check slow query logs and `explain("executionStats")`. Look for scans, memory pressure, or high disk I/O, then adjust queries or indexes and measure again.

Measure the same query after a change. Check whether it returns the same results while examining fewer documents or taking less time.

### 33. How do you ensure that indexes fit into RAM?

**Answer**

Compare index sizes and cache metrics with available memory. Aim to keep frequently used index pages in memory and review unused indexes before dropping them.

Compare `db.collection.stats().totalIndexSize` with memory and monitor disk reads or cache eviction under realistic traffic. Cold index pages can stay on disk.

## Write Guarantees and Security

### 34. Can you explain MongoDB's write concern?

**Answer**

Write concern controls what acknowledgment a write waits for. In a replica set, `w: 1` waits for the primary and `w: "majority"` waits for majority acknowledgment.

Waiting for more members usually gives stronger durability across failures, with a potential increase in write latency.

### 35. What is a covered query in MongoDB?

**Answer**

A covered query gets everything it needs from an index without reading the underlying documents.

For an index on email, a query that filters by email and returns only email can be covered if it excludes `_id`. Check execution stats to confirm no documents were read.

### 36. What are the security features available in MongoDB?

**Answer**

MongoDB offers authentication, role-based access, TLS, encryption options, and auditing in supported deployments.

Authentication checks identity, roles control permissions, and encryption protects data. Network restrictions can further limit who can reach the server.

### 37. How do you enable authentication in MongoDB?

**Answer**

For a self-managed server, create an admin user and enable `security.authorization: enabled` in the server configuration. Give applications their own limited users.

For a self-managed deployment, this setting belongs under `security` in the server configuration. After enabling it, the client must connect with valid database credentials.

### 38. Describe role-based access control in MongoDB.

**Answer**

Roles define which actions a user can perform on which resources. A reporting user might have `read` access to just one database.

Use a dedicated account per application and grant only the permissions it needs. For example, a reporting service can read records without editing them.

### 39. Explain how to encrypt MongoDB data.

**Answer**

Use storage encryption for data at rest, TLS for data in transit, and client-side field encryption for selected sensitive fields.

For example, encrypt backups to protect stored copies and use client-side field encryption for sensitive values that should be encrypted before reaching the database.

### 40. Can you set up MongoDB to use TLS/SSL for connections?

**Answer**

Yes. Configure the server certificate and set `net.tls.mode` to `requireTLS`. Configure clients to use TLS and verify the certificate.

TLS protects traffic between the client and server. Use a trusted certificate and keep certificate and hostname verification enabled.

[MongoDB Database Manual](https://www.mongodb.com/docs/manual/)

[Back to the learning hub](../../README.md)
