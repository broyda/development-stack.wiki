# Microservices design patterns  
# Saga pattern - can be implemented using choreography or orchestration
Refer 8:01 for a diagram that avoids REST calls and uses two different Kafka topic to communicate back and forth.  Ex: Order Service and payment service  
# Hexagonal architecture (port and adapter pattern)  
Inputs can vary e.g. REST controller or as a Kafka consumer. Keep the central core business logic technology agonostic (e.g. no spring - you can create a Spring bean out of core java service if you wish using the @Bean method annotation).  
Keep input and output loosely coupled using ports (e.g. interfaces)  
1. Input port interfaces (services implement these)
2. Output port interfaces  (say, ability to switch between MongoDB or a relational DB)  

#CQRS (Command and Query Responsibility segregation) 
43:20


# Transactional Outbox pattern 

The below annotation mean if one save (either the first one or the second one) is unnsuccessful, the other save will either not occur or will be rolled back.  All or none scenario.  
```java
@Transaction
public Order saveOrder(...) {
     save1(...)
     1/0; <- Error
     save2(...)

}

@EnableScheduling
OrderPollerService

At method
@Schedule(fixedRate = 50000)
```

The **Transactional Outbox Pattern** is a critical pattern in **microservices architecture** to ensure **data consistency and reliable communication** between services, especially in **event-driven systems**.

---

### 🧠 **Why We Need It**

In microservices, each service usually has its **own database**. When one service performs a **state change** (e.g. updating a database) and also needs to **send an event/message** to another service (e.g. via a message broker like Kafka or RabbitMQ), it becomes difficult to guarantee that both actions succeed together. This is because:

* The **database update** and the **message send** are usually not part of a **single atomic transaction**.
* If the database updates but the message is not sent (or vice versa), systems can become inconsistent.

This is where the **Transactional Outbox Pattern** comes in.

---

### ✅ **How the Pattern Works**

1. Instead of directly publishing a message after a database update, the service writes the message to a special **"outbox" table** in the **same database** as part of the same transaction.
2. A separate **message relay (poller or CDC tool)** reads from the outbox table and **sends the message** to the message broker.

Because both the **main update** and the **outbox write** are in the **same transaction**, they succeed or fail together — ensuring **consistency**.

---

### 🔍 **Example: Order Service & Inventory Service**

#### Scenario:

* **Order Service** places an order and needs to inform **Inventory Service** to reserve stock.

#### ❌ Without Transactional Outbox:

```plaintext
1. OrderService writes to its DB → Order created
2. OrderService sends event to Kafka → Inventory should reserve items

If step 1 succeeds and step 2 fails → Inventory never knows about the order → inconsistency!
```

#### ✅ With Transactional Outbox:

```plaintext
1. OrderService starts a DB transaction
2. OrderService inserts "Order Created" in orders table
3. OrderService also inserts "Order Created Event" in outbox table
4. Transaction commits → both changes saved atomically
5. A background worker reads the outbox and publishes the event to Kafka
6. InventoryService consumes the event and reserves stock
```

Now, if the transaction fails, **nothing is committed**, and if the message relay fails, it can **retry safely**, ensuring **reliable delivery**.

---

### 🔄 **Benefits**

* **Atomicity** between DB write and message enqueue
* **Reliable message delivery** with retries
* Maintains **data consistency** across services
* Works even without distributed transactions (which are often avoided in microservices)



