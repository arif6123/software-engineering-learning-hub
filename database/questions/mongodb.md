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

MongoDB stores each record in a collection as a separate BSON document. For example, the `users` collection stores one document per user:

```javascript
{ _id: 1, name: "Asha", email: "asha@example.com" }
{ _id: 2, name: "Rafi", phone: "555-0102" }
```

Each document has its own `_id`. Asha has an `email` field and Rafi has a `phone` field. Both documents can live in the same collection unless validation requires those fields.

### 6. Describe what a MongoDB database is.

**Answer**

A database is a named group of collections. For example, a `shop` database can contain a `users` collection for customer records and an `orders` collection for purchases.

One MongoDB deployment can host multiple named databases, such as `shop` and `card`. Each database has its own collections, so `shop.users` and `card.users` can both exist and hold separate records.

In `mongosh`, `db` refers to the database currently selected in your shell session:

```javascript
use shop
db.getName()              // "shop"
db.users.find()           // reads shop.users

use card
db.getName()              // "card"
db.users.find()           // reads card.users

db.getSiblingDB("shop").users.find() // reads shop.users without switching
```

Running `use card` selects that name. If the database does not exist yet, MongoDB creates it when you first write data or explicitly create a collection there. Both databases live on the deployment you connected to.

### 7. What is the default port on which MongoDB listens?

**Answer**

`27017` is the default port for a standard MongoDB server.

For local development, a typical connection string is `mongodb://localhost:27017`. Check your deployment configuration if the server uses a different port.

### 8. How does MongoDB keep working if a server fails, and how can you recover deleted data?

**Answer**

**If a server fails, a replica set helps MongoDB resume service.** Imagine three servers. The primary handles writes, and two secondaries copy its changes. If the primary crashes and the two secondaries can still communicate, they have enough votes to elect a new primary. Writes may pause briefly during the election. This is called **high availability**.

**If data is lost, a backup lets you recover an earlier copy.** A backup is a copy of the database saved at a particular time and stored separately from the live database. Restoring means loading that saved copy so you can recover the data.

For example, imagine your `shop` database has an `orders` collection:

1. **9:00 AM.** An automatic backup saves a copy of the database.
2. **10:00 AM.** Someone accidentally deletes `orders`. The secondaries copy the deletion as part of normal replication.
3. **10:05 AM.** You restore the 9:00 AM backup to a separate database, verify the recovered orders, and copy back what you need. Orders created after 9:00 AM will be missing from that backup.

**Configuring backups** means choosing how often to save a copy, where to store it, and how long to keep it. For example, you might save a backup every night and keep the last seven copies. Test a restore so you know the copies can be used. If **point-in-time recovery** is enabled, you may be able to restore to just before the deletion by replaying recorded changes after the backup.

A replica follows live changes. A backup preserves an earlier version. Both are useful because server failure and data loss are different problems.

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

### 17. If 100 users match your query, how do you get only 10 back?

**Answer**

Use `.limit(10)` to get **up to 10** matching documents. If only 4 users match, you get 4. All user records stay in the database.

```javascript
db.users.find({ status: "active" }).sort({ _id: 1 }).limit(10)
```

- `find({ status: "active" })` chooses which users can appear.
- `sort({ _id: 1 })` orders those users by ID from lowest to highest.
- `limit(10)` returns at most the first 10 users in that order.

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

### 21. What changes when a MongoDB index uses two fields instead of one?

**Answer**

A **compound index** is like a book index with main entries and subentries. An index on `status` alone helps MongoDB jump to entries for paid orders. Add `createdAt` as the second field, and the entries under each status are also arranged by date.

```text
Paid
  Dec 4 → Order 103
  Dec 2 → Order 101
Pending
  Dec 3 → Order 102
```

If you ask for the **newest paid order**, MongoDB can go to `Paid` and read the first entry. With an index on `status` alone, MongoDB can find the paid orders quickly but still needs to sort them by date for this query.

```javascript
db.orders.createIndex({ status: 1, createdAt: -1 })
db.orders.find({ status: "paid" }).sort({ createdAt: -1 }).limit(1)
```

Here, `status` is the first lookup key and `createdAt: -1` puts the newest entries first within each status. The arrow in the example points to the actual order document.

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

**Write concern** is a setting that tells MongoDB when it can reply, “Saved.”

Imagine the shop app asks MongoDB to mark order #42 as paid. There are three servers in the replica set. One is the primary, and the other two are secondaries that copy its changes.

- **`w: 1`** means reply “Saved” once the primary has made the change. The secondaries may still be catching up.
- **`w: "majority"`** means reply “Saved” once a majority has recorded the change. In this example, a majority is two out of three, so the primary and one secondary are enough.

Why wait for the second server? If the primary goes down right after it replies, a secondary already has a copy of the change. Waiting for that copy can make the reply take a little longer.

### 35. What is a covered query in MongoDB?

**Answer**

A covered query gets everything it needs from an index without reading the underlying documents.

For an index on email, a query that filters by email and returns only email can be covered if it excludes `_id`. Check execution stats to confirm no documents were read.

### 36. What are the security features available in MongoDB?

**Answer**

Imagine an online shop keeps its orders in MongoDB. It can protect those orders in several ways.

- **Check who is connecting.** MongoDB can check the app's username and password. This is called *authentication*.
- **Limit what each account can do.** The report app can read orders. The checkout app can also save orders. These permissions come from *roles*.
- **Keep data private.** Encryption protects orders while they travel over the network or sit in database files.
- **Limit and track access.** Network rules can let only the shop's servers connect. Where supported, auditing can record actions for later review.

[MongoDB security checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/)

### 37. How do you enable authentication in MongoDB?

**Answer**

If you run a single MongoDB server yourself, you can set it up to require a login.

1. Create an administrator account so you can manage database users.
2. In MongoDB's settings file, set `authorization` to `enabled` under `security`. Restart MongoDB to load the setting. MongoDB now checks who is connecting and what they can do.
3. Log in as the administrator and create a separate account for the shop app. The app uses its own username and password to connect.

[MongoDB guide to enabling access control](https://www.mongodb.com/docs/manual/tutorial/enable-authentication/)

### 38. Describe role-based access control in MongoDB.

**Answer**

A **role** is a list of actions an account is allowed to take. Say you give the sales report app the `read` role on the shop database.

When the app asks to see order #42, MongoDB allows it. If it tries to delete the order, MongoDB refuses, even though the app used the right password. The password proves which account is connecting. The role determines what that account can do.

[MongoDB security checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/)

### 39. Explain how to encrypt MongoDB data.

**Answer**

**Encryption** turns readable data into a form that needs the right key to be read again. The shop can use it in three places.

- **On disk.** Encrypt database files and backups so someone who gets a copy needs the key to read it. This is *encryption at rest*.
- **On the network.** Use TLS to protect messages between the checkout app and MongoDB. This is *encryption in transit*.
- **In a specific field.** The app can encrypt a sensitive value, such as a customer's tax ID, before sending it. MongoDB stores that value already encrypted. This is *client-side field-level encryption*.

[MongoDB security checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/)

### 40. Can you set up MongoDB to use TLS/SSL for connections?

**Answer**

Yes. **TLS** protects the conversation between the shop app and MongoDB, much like HTTPS protects the conversation between your browser and a website. If the app sends “save order #42,” someone watching the network can't read that message. The app also checks MongoDB's **certificate** to make sure it's talking to the server it expected.

On a server you manage yourself, configure MongoDB with a trusted certificate and its matching private key. Set `net.tls.mode` to `requireTLS` so every connection must use TLS. Then configure the app to use TLS and check that the certificate is trusted and matches the server name.

[MongoDB guide to setting up TLS](https://www.mongodb.com/docs/manual/tutorial/configure-ssl/)

[MongoDB Database Manual](https://www.mongodb.com/docs/manual/)

[Back to the learning hub](../../README.md)
