# Full-Stack Mock Interview 1

## **Round 1 — Technical Screening (30 minutes)**

### **Section 1 — Introduction & Experience (3 minutes)**

**Q1.** You've described yourself as a backend-focused full-stack developer with over one year of experience. Can you briefly introduce yourself and explain the type of backend responsibilities you've handled?

Ans:

Follow-up questions:

- Which of the six-plus production applications mentioned in your CV required the most backend engineering work from you?

Ans:

- Which production feature did you personally design and implement end-to-end?

Ans:

- Can you describe a production issue you encountered that required changing your original implementation?

Ans:

### **Section 2 — JavaScript, TypeScript & Node.js (5 minutes)**

**Q2.** How does Node.js handle multiple concurrent API requests if JavaScript execution is primarily single-threaded?

Ans:

Follow-ups:

- What happens when one request performs a CPU-intensive calculation?

Ans:

- What is the difference between the event loop, microtask queue, and task queue?

Ans:

- How would you prevent a CPU-heavy operation from blocking your API server?

Ans:

**Q3.** Why do you use TypeScript instead of JavaScript in backend applications?

Ans:

Follow-ups:

- What is the difference between `interface` and `type`?

Ans:

- Does TypeScript prevent invalid data from entering an API at runtime?

Ans:

- How would you validate an incoming request in NestJS?

Ans:

### **Section 3 — Backend API Design (5 minutes)**

**Q4.** Suppose you're designing an API to create a restaurant order. How would you structure the endpoint, request validation, service layer, and database interaction?

Ans:

Follow-ups:

- What is the difference between a controller, service, and repository?

Ans:

- How would you handle an error that occurs after some database operations have already succeeded?

Ans:

- When would you return HTTP 400, 401, 403, 404, 409, and 500?

Ans:

**Q5.** What is the difference between authentication and authorization, and how have you implemented RBAC?

Ans:

Follow-ups:

- If a user modifies a resource ID in a request URL, how do you prevent unauthorized access?

Ans:

- How would you handle users who have multiple roles within the same organization?

Ans:

### **Section 4 — Database Fundamentals (5 minutes)**

**Q6.** You've used PostgreSQL, MySQL, and MongoDB. How would you decide which database is appropriate for a new project?

Ans:

Follow-ups:

- What are the differences between relational and document-based data modeling?

Ans:

- What happens when a SQL query searches a large table without a suitable index?

Ans:

- Can adding more indexes reduce database performance? Why?

Ans:

**Q7.** In your POS project, you mention transactional checkout. Why does checkout require a database transaction?

Ans:

Follow-ups:

- What happens if payment recording succeeds but inventory updating fails?

Ans:

- Can two transactions read the same stock quantity and both complete successfully?

Ans:

- How would you prevent an item with only one unit remaining from being sold twice?

Ans:

### **Section 5 — Payment Integration & Security (4 minutes)**

**Q8.** Your CV mentions Stripe, Stripe Connect, Orange Money, MTN Mobile Money, and Paystack. Can you describe the lifecycle of a successful online payment?

Ans:

Follow-ups:

- What is a payment webhook, and why shouldn't you rely only on the frontend success response?

Ans:

- What happens if a payment provider sends the same webhook event multiple times?

Ans:

- How would you verify that an incoming webhook is authentic?

Ans:

### **Section 6 — Production & Deployment (4 minutes)**

**Q9.** You mention Docker, Nginx, GitHub Actions, and AWS. Can you explain how one of your applications moves from a GitHub push to production?

Ans:

Follow-ups:

- What is the difference between a Docker image and a container?

Ans:

- Why might you place Nginx in front of a Node.js application?

Ans:

- What would you investigate if the application works locally but returns a 502 error in production?

Ans:

### **Section 7 — Problem-Solving & Ownership (4 minutes)**

**Q10.** Describe the most technically challenging bug you've solved in a real project.

Ans:

Follow-ups:

- How did you identify the root cause instead of only fixing the symptoms?

Ans:

- What logs, metrics, or debugging tools did you use?

Ans:

- What changes did you make to prevent the issue from happening again?

Ans:

**Q11.** Suppose a client requests a major feature one day before deployment. How would you evaluate whether it should be included in the release?

Ans:

Follow-ups:

- How would you communicate the technical risks?

Ans:

- What would you do if the client insisted on including the feature?

Ans:

## **Round 2 — Technical Deep Dive (60 minutes)**

### **Section 1 — Multi-Tenant SaaS Architecture (8 minutes)**

**Q12.** In your Multi-Tenant Restaurant POS SaaS, how did you design the architecture to support multiple restaurants while keeping their data isolated?

Ans:

Follow-ups:

- Did you use a shared database, separate schemas, or separate databases for each tenant? Why?

Ans:

- How is the tenant identified and validated for each incoming API request?

Ans:

- Suppose Restaurant A modifies a request parameter to access Restaurant B's order. What specifically prevents the data leak?

Ans:

- How do you ensure developers don't accidentally forget tenant filtering in a database query?

Ans:

- How would you test tenant isolation automatically?

Ans:

**Q13.** Suppose your POS application grows from 10 restaurants to 5,000 restaurants. What architectural problems would you expect?

Ans:

Follow-ups:

- Which database design decisions might become bottlenecks?

Ans:

- How would you handle a tenant generating significantly more traffic than other tenants?

Ans:

- Would you introduce separate databases for larger customers? What would determine that decision?

Ans:

- How would you perform database schema migrations without disrupting customers?

Ans:

### **Section 2 — Database Transactions & Concurrency (8 minutes)**

**Q14.** Walk me through the complete checkout transaction in your POS system, from receiving the checkout request to updating inventory.

Ans:

Follow-ups:

- What database operations must succeed or fail together?

Ans:

- How did you prevent concurrent checkouts from overselling inventory?

Ans:

- How would you compare optimistic concurrency control, row-level locking, and conditional atomic updates for this problem?

Ans:

- What transaction isolation level did you use, and why?

Ans:

- Should a third-party payment API call happen inside the database transaction?

Ans:

**Q15.** Imagine two cashiers attempt to purchase the last available unit of the same product simultaneously. Both requests read the stock as one.

Ans:

Follow-ups:

- What could go wrong with a read-then-update approach?

Ans:

- How would you guarantee that only one checkout succeeds?

Ans:

- How would you distinguish an insufficient-stock conflict from a database deadlock?

Ans:

- How would you write an automated test to reproduce this exact concurrency scenario?

Ans:

### **Section 3 — Payment Systems & Financial Consistency (8 minutes)**

**Q16.** You have integrated Stripe, Stripe Connect, Orange Money, MTN Mobile Money, and Paystack. How would you design a reusable payment module that supports these providers?

Ans:

Follow-ups:

- Which payment responsibilities would be common across providers, and which would require provider-specific logic?

Ans:

- How would you normalize different payment statuses into your application?

Ans:

- How would you handle a provider that confirms payments asynchronously?

Ans:

- What happens if the payment provider processes a transaction successfully but your API times out before receiving the result?

Ans:

- How would you reconcile payment records if a provider's state differs from your database?

Ans:

**Q17.** In BiteDrop, you implemented Stripe Connect for booking payments, platform commissions, and refunds. Explain the payment flow between the customer, platform, and vendor.

Ans:

Follow-ups:

- How would you prevent duplicate charges when a user retries the same payment request?

Ans:

- What if a webhook arrives before your API finishes updating the booking?

Ans:

- How would you handle webhook events arriving out of order?

Ans:

- What happens when the customer requests a refund after the vendor has already received the funds?

Ans:

- How would you ensure a refund isn't processed twice?

Ans:

### **Section 4 — RAG, Vector Databases & AI Applications (8 minutes)**

**Q18.** In EduTech, you developed a RAG pipeline for MCQ generation using NCTB content, pgvector, embeddings, and question reuse. Explain the complete data flow from document ingestion to the final generated question.

Ans:

Follow-ups:

- How did you extract, clean, and divide textbook content into chunks?

Ans:

- How did you select chunk size and overlap, and how would you evaluate those choices?

Ans:

- Why did you choose pgvector instead of a dedicated vector database?

Ans:

- How would you use similarity search to decide whether an existing question should be reused?

Ans:

- How would you verify that the generated question and its correct answer are supported by the source content?

Ans:

- How would you reduce irrelevant retrieval results?

Ans:

**Q19.** Suppose users report that your RAG system generates incorrect MCQs even when the correct information exists in the textbook.

Ans:

Follow-ups:

- How would you determine whether the problem originates from chunking, embedding, retrieval, prompting, or the LLM itself?

Ans:

- What metrics would you use to measure retrieval quality and question accuracy?

Ans:

- How would you prevent questions from being generated from unrelated chapters?

Ans:

- How would you handle changes to the source textbooks without leaving outdated questions in the question bank?

Ans:

### **Section 5 — Redis, Background Workers & Reliability (6 minutes)**

**Q20.** Your EduTech project uses Redis-based workers for MCQ generation. Why did you move these operations into background workers instead of processing them directly inside API requests?

Ans:

Follow-ups:

- How would you prevent multiple workers from processing the same job incorrectly?

Ans:

- What happens when a worker crashes halfway through a task?

Ans:

- How do retries, exponential backoff, and circuit breakers solve different problems?

Ans:

- What would you do with a job that repeatedly fails?

Ans:

- How would you prevent a provider outage from creating a massive retry storm?

Ans:

**Q21.** You mention per-user rate limiting. How would you implement rate limiting across multiple Node.js application instances?

Ans:

Follow-ups:

- Why might an in-memory rate limiter fail in a horizontally scaled system?

Ans:

- What are the differences between fixed-window, sliding-window, and token-bucket rate limiting?

Ans:

- What happens to your rate-limiting behavior if Redis becomes unavailable?

Ans:

### **Section 6 — PostGIS, Booking Constraints & Caching (6 minutes)**

**Q22.** In BiteDrop, you used PostGIS `ST_DWithin` and GiST indexes for radius-based discovery. Explain how your location search works.

Ans:

Follow-ups:

- What happens if you calculate distances between every food truck and the user without a spatial index?

Ans:

- What is the difference between PostgreSQL `geometry` and `geography` types?

Ans:

- How would you verify that your query actually uses a spatial index?

Ans:

- What happens to cached location-search results when a food truck changes its position?

Ans:

**Q23.** Your CV mentions *proposed* database safeguards for overlapping bookings. How would you implement those safeguards in PostgreSQL?

Ans:

Follow-ups:

- What is the difference between checking for an overlapping booking in application code and enforcing a database constraint?

Ans:

- How would you prevent two simultaneous requests from booking the same vendor for overlapping time periods?

Ans:

- What should happen if a quote expires while the user is completing payment?

Ans:

- Which safeguards were actually implemented in BiteDrop, and which remained design proposals?

Ans:

### **Section 7 — Real-Time Architecture (5 minutes)**

**Q24.** In your POS application, you implemented real-time kitchen ticket updates with Socket.IO. Explain the architecture from order creation to the kitchen display receiving the update.

Ans:

Follow-ups:

- How would you prevent an unauthorized socket connection from receiving another restaurant's events?

Ans:

- How would you handle authentication for long-lived Socket.IO connections?

Ans:

- If you deploy three NestJS instances behind Nginx, how do you synchronize socket events between instances?

Ans:

- What happens if the kitchen display disconnects just before an order update is emitted?

Ans:

- How would you guarantee that the kitchen can recover missed order updates?

Ans:

### **Section 8 — Cloud, DevOps & Production Deployment (6 minutes)**

**Q25.** Design a production deployment workflow for a NestJS application using AWS EC2, Docker, Nginx, and GitHub Actions.

Ans:

Follow-ups:

- How would you handle environment variables, secrets, and database credentials?

Ans:

- What happens when deployment succeeds but the new application version fails health checks?

Ans:

- How would you perform a rollback?

Ans:

- How would you deploy a database migration that isn't backward-compatible with the currently running application?

Ans:

- You list Terraform in your skills. Which infrastructure resources have you managed with Terraform, and how did you manage Terraform state?

Ans:

### **Section 9 — React, Next.js & Full-Stack Integration (5 minutes)**

**Q26.** Suppose you need to build an admin dashboard using Next.js that displays sales statistics, live orders, inventory, and payment status. How would you design its data-fetching and rendering strategy?

Ans:

Follow-ups:

- Which data would you fetch on the server, and which would you fetch or update on the client?

Ans:

- How do Server Components differ from Client Components in Next.js?

Ans:

- What problems can occur when caching frequently changing dashboard data?

Ans:

- When would you use TanStack Query instead of RTK Query?

Ans:

- How would you handle expired authentication, failed requests, cache invalidation, and Socket.IO updates without showing inconsistent information?

Ans:

## **Round 3 — Advanced Practical & System Design (120 minutes)**

### **Section 1 — Project Architecture & Ownership Verification (10 minutes)**

**Q27.** Select the most technically complex backend project you've worked on. Without referencing your source code, can you draw and explain its architecture, from the client request to the database and external services?

Ans:

Follow-ups:

- Which parts of this architecture did you personally implement?

Ans:

- Which decisions were made by you, and which came from other developers or an existing architecture?

Ans:

- What was the most significant technical trade-off you made?

Ans:

- What is one architectural decision you would change if you rebuilt the project today?

Ans:

- What is one feature mentioned in your CV that you designed but did not fully implement?

Ans:

- Can you describe one production incident that demonstrated whether your architectural decisions worked?

Ans:

### **Section 2 — Live Coding Challenge (35 minutes)**

**Practical task: Concurrent Checkout API**

35 min

NestJS · TypeScript · Prisma · PostgreSQL

Your multi-tenant restaurant POS needs a checkout operation. Multiple cashiers may attempt to sell the same inventory at the same time, and clients may retry requests because of network failures.

**Q28.** Can you implement a simplified checkout service that safely updates inventory, handles concurrent requests, and prevents duplicate checkout operations?

Ans:

Use the following starting database model:

| Table             | Relevant fields                           |
| ----------------- | ----------------------------------------- |
| `Order`           | id, tenantId, status                      |
| `OrderItem`       | orderId, productId, quantity              |
| `Inventory`       | tenantId, productId, availableQty         |
| `CheckoutRequest` | tenantId, idempotencyKey, orderId, status |

The endpoint is `POST /orders/:orderId/checkout`. The authenticated request context provides the tenant ID, and the client supplies an idempotency key. Assume this task records a pending payment rather than charging a real payment provider.

Implementation questions:

1. How would you structure the controller, service, and database operations?

Ans:

2. How would you verify that the order belongs to the authenticated tenant?

Ans:

3. How would you verify sufficient inventory for every order item?

Ans:

4. How would you perform inventory updates atomically?

Ans:

5. How would you make repeated requests with the same idempotency key safe?

Ans:

6. How would you ensure a partially completed checkout never leaves some inventory deducted and other inventory unchanged?

Ans:

**Q29.** After implementing the basic checkout, how would you verify its correctness?

Ans:

Follow-ups:

- Two checkout requests arrive simultaneously for the last available item. What test would you write to verify that only one succeeds?

Ans:

- Two requests use the same idempotency key but different payloads. How should your service respond?

Ans:

- What happens if the process crashes immediately after committing the database transaction but before responding to the client?

Ans:

- What happens if one product is out of stock after other products have been processed?

Ans:

- How would you test that a user from another tenant cannot check out the order?

Ans:

- If database deadlocks occur under high concurrency, what changes would you consider?

Ans:

### **Section 3 — Advanced System Design Challenge (35 minutes)**

**System design: Scalable Multi-Tenant POS**

35 min

Design a restaurant POS SaaS that initially supports 5,000 restaurants, with multiple branches, concurrent cashiers, kitchen displays, payment integrations, and real-time inventory updates. Assume traffic varies considerably between restaurants.

**Q30.** Can you design the complete backend architecture for this system and explain your decisions?

Ans:

Part A — Requirements and boundaries

Follow-ups:

- What functional and non-functional requirements would you clarify before designing?

Ans:

- What latency, availability, and consistency requirements would you establish?

Ans:

- Which operations must be strongly consistent, and which can tolerate eventual consistency?

Ans:

- Would you initially choose a modular monolith or microservices? What would justify changing that decision?

Ans:

Part B — Database architecture

Follow-ups:

- How would you model tenants, branches, staff, roles, products, orders, payments, and inventory?

Ans:

- Would inventory belong to an individual branch or to the restaurant as a whole?

Ans:

- How would you design indexes for frequently accessed order and inventory queries?

Ans:

- How would you scale database reads without compromising checkout correctness?

Ans:

- What approach would you use for schema changes as the system grows?

Ans:

Part C — Real-time communication

Follow-ups:

- How would you deliver orders to kitchen displays in real time?

Ans:

- How would the system behave if different socket connections terminate on different application instances?

Ans:

- How would you handle ordering, duplicates, and missed events?

Ans:

- Would you introduce Redis Pub/Sub, a message broker, or another mechanism? What problem would it solve?

Ans:

- How would the kitchen recover its state after reconnecting?

Ans:

Part D — Payments and reliability

Follow-ups:

- How would you design the system to handle payment provider outages?

Ans:

- How would you guarantee that a webhook retry doesn't duplicate a financial operation?

Ans:

- How would you coordinate payment confirmation with order-state changes without relying on a single database transaction across both systems?

Ans:

- How would you reconcile payments that remain pending longer than expected?

Ans:

Part E — Scalability and deployment

Follow-ups:

- Where would you use load balancing, caching, background processing, and horizontal scaling?

Ans:

- What would you cache, and what would you deliberately avoid caching?

Ans:

- How would you deal with a few extremely high-traffic tenants?

Ans:

- What logs, traces, and metrics would you collect?

Ans:

- How would you prevent a failed release from affecting all restaurants?

Ans:

**Q31.** Now imagine that the system has been deployed and a restaurant loses internet connectivity for 15 minutes during its busiest period.

Ans:

Follow-ups:

- Should cashiers still be able to create orders? Under what constraints?

Ans:

- How would you synchronize orders when connectivity returns?

Ans:

- How would you handle conflicting inventory changes made by different devices?

Ans:

- How would you prevent offline payment attempts from being incorrectly marked as completed?

Ans:

- What parts of your original architecture would need to change to support this requirement?

Ans:

### **Section 4 — Production Incident Investigation (25 minutes)**

#### **Incident A — Overselling under concurrent traffic (12 minutes)**

**Production incident: Negative Inventory**

12 min

A restaurant reports that an item with only five units in stock was sold eight times. All eight orders were marked successful. The problem occurs intermittently during peak hours.

**Q32.** You're the backend engineer responsible for resolving this incident. Walk me through your investigation and recovery process.

Ans:

Follow-ups:

- What information would you collect before attempting to reproduce the issue?

Ans:

- How would you investigate whether the problem came from a race condition, incorrect inventory calculation, duplicate request, or background worker?

Ans:

- How would you identify the affected orders and inventory records?

Ans:

- What temporary mitigation would you apply to prevent further overselling?

Ans:

- What database-level protections would you introduce?

Ans:

- How would you distinguish a retry-safe inventory adjustment from one that deducts stock twice?

Ans:

- How would you demonstrate that the fix works under concurrent load?

Ans:

- Would you backfill or correct historical inventory records? How would you preserve an audit trail?

Ans:

#### **Incident B — Payment status inconsistencies (13 minutes)**

**Production incident: Duplicate Payment Events**

13 min

Customers report successful charges, but some orders remain marked as unpaid. Other orders appear to have been processed twice by your internal payment-handling logic. Webhook deliveries are delayed and occasionally duplicated.

**Q33.** How would you diagnose and resolve this problem without introducing further financial inconsistencies?

Ans:

Follow-ups:

- Which records and provider events would you examine first?

Ans:

- How would you distinguish a duplicated webhook from a duplicated payment charge?

Ans:

- How would you design the webhook-processing database model to prevent duplicate event handling?

Ans:

- What if a webhook is received before the associated order record is ready?

Ans:

- What if `payment_succeeded` is received before an earlier `payment_processing` event?

Ans:

- How would you handle a missing webhook?

Ans:

- How would you recover failed processing jobs safely?

Ans:

- How would you reconcile all affected transactions and verify that no customer was charged incorrectly?

Ans:

- What monitoring and alerting would you implement to detect this problem earlier?

Ans:

### **Section 5 — AI Engineering & RAG Challenge (10 minutes)**

**Scenario: EduTech MCQ Generation at Scale**

10 min

Your EduTech platform receives requests from thousands of students to generate chapter-specific MCQs. Costs are increasing, some questions are duplicates, and several generated answers are incorrect.

**Q34.** How would you redesign or improve your existing RAG-based MCQ generation pipeline to handle these problems?

Ans:

Follow-ups:

- How would you avoid regenerating a question when a sufficiently similar question already exists?

Ans:

- How would you distinguish a semantically similar question from a genuinely equivalent question?

Ans:

- How would you optimize embedding costs when textbooks are uploaded or updated?

Ans:

- How would you keep generated questions aligned with specific chapters and educational levels?

Ans:

- How would you prevent two workers from generating the same missing questions simultaneously?

Ans:

- What validation process would you introduce before generated questions become available to students?

Ans:

- How would you measure improvements in question quality, processing latency, and cost per question?

Ans:

### **Section 6 — Engineering Judgment & Final Verification (5 minutes)**

**Q35.** Imagine you're assigned ownership of a new backend service with 10,000 active users. The existing codebase has poor structure, few tests, slow queries, and almost no monitoring. The business wants new features delivered immediately.

Ans:

Follow-ups:

- What would you examine during your first day?

Ans:

- Which improvements would you prioritize before implementing additional features?

Ans:

- How would you decide whether to refactor an existing module or replace it?

Ans:

- How would you convince the team to invest in reliability without unnecessarily delaying delivery?

Ans:

- What is one engineering practice you previously followed that you have since changed your opinion about, and why?

Ans:
