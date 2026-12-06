# Spring Boot - @Transactional(readOnly = true) & Hibernate Optimization

**Tags:** #Java #SpringBoot #SpringFramework #Hibernate #JPA #TransactionManagement #PerformanceOptimization

## 1. Overview

In Spring Boot, `@Transactional(readOnly = true)` is used to indicate that a transaction is intended for **reading data rather than modifying it**.

``` java 
@Transactional(readOnly = true)
public User getUser(Long id) {
    return userRepository.findById(id)
            .orElseThrow();
}
```

This can reduce Hibernate overhead by:

1. Disabling automatic flushing.
    
2. Avoiding normal dirty checking for entities loaded as read-only.
    
3. Reducing memory consumption by avoiding ordinary entity snapshots.
    

> [!IMPORTANT] Key Takeaway  
> `@Transactional(readOnly = true)` does not make Java objects immutable or universally prevent database updates.
> 
> It primarily allows Spring and Hibernate to optimize read-only operations.

---

## 2. Understanding Hibernate Dirty Checking

Before understanding read-only transactions, we need to understand **Dirty Checking**.

Dirty Checking is Hibernate's mechanism for automatically detecting modifications to managed entities.

### Example

``` java 
@Transactional
public void updateUser(Long id) {
    User user = userRepository.findById(id)
            .orElseThrow();

    user.setName("John");
}
```

Notice that we never explicitly called:

```
userRepository.save(user);
```

However, Hibernate can still persist the change.

### How Does This Work?

When Hibernate retrieves an entity, it normally maintains:

- **Managed Entity:** The Java object stored within the Persistence Context.
    
- **Loaded State Snapshot:** The original values retrieved from the database.

For example, suppose the database contains:

|ID|Name|Age|
|---|---|---|
|1|Alice|25|

Hibernate loads the entity:

```
User user = entityManager.find(User.class, 1L);
```

Conceptually, Hibernate maintains:

```
Persistence Context
│
├── Managed Entity
│   ├── id = 1
│   ├── name = "Alice"
│   └── age = 25
│
└── Loaded State Snapshot
    ├── id = 1
    ├── name = "Alice"
    └── age = 25
```

Now suppose we modify the entity:

```
user.setName("John");
```

Hibernate's current entity state becomes different from its original snapshot.

```
Current Entity:
    name = "John"

Original Snapshot:
    name = "Alice"
```

During flushing, Hibernate can compare both states:

```
Current Value != Original Value
               |
               v
       Entity is Dirty
               |
               v
       Generate SQL UPDATE
```

Result:

```
UPDATE users
SET name = 'John'
WHERE id = 1;
```

> [!NOTE] Important  
> Dirty checking generally occurs during Hibernate's flushing process, not immediately after every setter invocation.
> 
> Hibernate can flush before certain queries and when a normal transaction commits.

---

## 3. How @Transactional(readOnly = true) Reduces Overhead

When using:

``` java 
@Transactional(readOnly = true)
public List<User> getUsers() {
    return userRepository.findAll();
}
```

Spring's Hibernate integration typically applies two important optimizations.

### Optimization 1: Disabling Automatic Flushing

In normal transactions, Hibernate typically uses:

```
FlushMode.AUTO
```

This allows Hibernate to automatically synchronize pending changes with the database when necessary.

In a read-only transaction, Spring typically configures:

```
FlushMode.MANUAL
```

This prevents automatic flushing.

**Benefits:**

- Avoids unnecessary automatic flush operations.
    
- Reduces work associated with synchronizing pending entity changes.
    
- Prevents the normal transaction-completion flush.


However, explicit flush operations are still possible.

### Optimization 2: Avoiding Dirty-Checking Snapshots

Spring's Hibernate integration can also configure the session using:

```
session.setDefaultReadOnly(true);
```

Entities subsequently loaded as read-only generally do not require the usual loaded-state snapshots for dirty checking of simple properties.

**Normal Transaction**

```
Persistence Context
│
├── Managed User Entity
│   ├── id = 1
│   └── name = "Alice"
│
└── Original Snapshot
    ├── id = 1
    └── name = "Alice"
```

**Read-Only Transaction**

```
Persistence Context
│
└── Managed User Entity (Read-Only)
    ├── id = 1
    └── name = "Alice"

No normal dirty-checking snapshot required.
```

This reduces memory consumption and the work required to check ordinary entity property changes.

> [!IMPORTANT] Distinction  
> `FlushMode.MANUAL` and `setDefaultReadOnly(true)` perform different optimizations.
> 
> - `FlushMode.MANUAL` disables automatic flushing.
>     
> - `setDefaultReadOnly(true)` changes how Hibernate manages newly loaded entities.
>     
> 
> Disabling automatic flushing alone does not necessarily eliminate entity snapshots.

---

## 4. Practical Example: Reading 10,000 Records

Suppose an application retrieves 10,000 transaction records.

### Without Read-Only

``` java  
@Transactional
public List<Transaction> getTransactions() {
    return transactionRepository.findAll();
}
```

Hibernate may maintain:

```
10,000 Managed Entities
        +
10,000 Loaded State Snapshots
        +
Persistence Context Metadata
```

Even though the method only reads records, Hibernate maintains information needed for potential updates.

### With Read-Only

``` java 
@Transactional(readOnly = true)
public List<Transaction> getTransactions() {
    return transactionRepository.findAll();
}
```

Hibernate can avoid the ordinary snapshots for entities loaded as read-only.

```
10,000 Managed Entities
        +
Persistence Context Metadata
```

### Performance Comparison

|Feature|Normal Transaction|Read-Only Transaction|
|---|---|---|
|Entity loading|Yes|Yes|
|Persistence Context|Yes|Yes|
|Normal entity snapshots|Usually retained|Generally avoided|
|Dirty checking|Enabled|Skipped for simple properties of read-only entities|
|Automatic flushing|Enabled|Disabled|
|Memory overhead|Potentially higher|Potentially lower|
|CPU overhead|Potentially higher|Potentially lower|

> [!TIP] Performance Consideration  
> The improvements are workload-dependent.
> 
> Reading 10,000 entities still requires memory for those entities.
> 
> For large datasets, consider pagination, DTO projections, or streaming instead of relying exclusively on read-only transactions.

---

## 5. Does readOnly = true Prevent Updates?

**No.**

Consider:

``` java 
@Transactional(readOnly = true)
public void updateUser(Long id) {
    User user = userRepository.findById(id)
            .orElseThrow();

    user.setName("John");
}
```

The Java object will contain the updated name.

However, under typical Spring and Hibernate read-only behavior, this simple property modification will not automatically be synchronized with the database.

**Java Object State:**

```
name = "John"
```

**Database State:**

```
name = "Alice"
```

This is because Java object modification and database synchronization are separate operations.

### What About Direct SQL Updates?

``` java 
@Transactional(readOnly = true)
public void updateUser() {
    entityManager.createNativeQuery(
        "UPDATE users SET name = 'John' WHERE id = 1"
    ).executeUpdate();
}
```

Depending on database and transaction configuration, this SQL statement may still execute.

Therefore:

> [!WARNING] Important  
> `readOnly = true` is not a security mechanism and does not guarantee that database writes are prohibited.
> 
> Certain databases can enforce read-only transactions, but this behavior depends on configuration.

---

## 6. Internal Spring Boot Execution Flow

When a service method annotated with `@Transactional(readOnly = true)` is invoked through its Spring proxy:

``` mermaid
flowchart TD
    A["HTTP Request"] --> B["Spring Controller"]
    B --> C["Spring Service Proxy"]
    C --> D["Transaction Manager"]
    D --> E["Begin Transaction"]
    E --> F["Configure Hibernate Session"]
    F --> G["FlushMode.MANUAL"]
    F --> H["DefaultReadOnly = true"]
    G --> I["Execute Repository Query"]
    H --> I
    I --> J["Load Read-Only Entities"]
    J --> K["Avoid Normal Dirty-Checking Snapshots"]
    K --> L["Return Results"]
    L --> M["Complete Transaction"]
```

### Technical Explanation

1. Spring intercepts the transactional method through an AOP proxy.
    
2. The transaction manager starts or joins a transaction.
    
3. For a new read-only transaction, Spring configures Hibernate's session appropriately.
    
4. Hibernate executes the SELECT query.
    
5. Newly loaded entities are generally treated as read-only.
    
6. Hibernate avoids ordinary dirty-checking snapshots for those entities.
    
7. The transaction completes without the usual automatic flush.
    

> [!NOTE] Spring AOP Limitation  
> Calling a transactional method through `this.someMethod()` within the same class normally bypasses Spring's proxy.
> 
> This means that the `@Transactional` annotation on the internally invoked method may not be applied.

---

## 7. Best Practices

### Read Operations

``` java
@Transactional(readOnly = true)
public User getUser(Long id) {
    return userRepository.findById(id)
            .orElseThrow();
}
```

Use read-only transactions for service operations that only retrieve information.

### Write Operations

``` java
@Transactional
public void updateUser(Long id, String name) {
    User user = userRepository.findById(id)
            .orElseThrow();

    user.setName(name);
}
```

Use normal transactions when modifying managed entities.

### Important Considerations

- Hibernate's read-only mode does not make Java objects immutable.
    
- Read-only entities remain associated with the Persistence Context.
    
- Read-only behavior does not universally prevent SQL writes.
    
- An existing read-write transaction generally takes precedence when a read-only method joins it using `Propagation.REQUIRED`.
    
- Spring Data JPA already marks many inherited repository read operations as read-only.
    
- The described optimizations apply to typical modern Spring Framework and Hibernate integrations; other JPA providers may behave differently.
    

---

## 8. Interview Questions

**Q1. What is Dirty Checking in Hibernate?**

Dirty Checking is Hibernate's mechanism for detecting changes to managed entities and automatically generating SQL updates during flushing.

**Q2. Why does Hibernate maintain entity snapshots?**

Snapshots allow Hibernate to compare an entity's current state against the state originally loaded from the database.

**Q3. How does @Transactional(readOnly = true) improve performance?**

It can reduce overhead by disabling automatic flushing and configuring Hibernate to avoid normal dirty-checking snapshots for entities loaded as read-only.

**Q4. Does readOnly = true prevent Java object modifications?**

No. Java objects remain mutable unless their implementation prevents modification.

**Q5. What is the difference between FlushMode.MANUAL and DefaultReadOnly?**

`FlushMode.MANUAL` prevents automatic flushing, while `DefaultReadOnly` changes how Hibernate tracks newly loaded entities and their modifications.

**Q6. Does readOnly = true guarantee that SQL UPDATE statements cannot execute?**

No. Database-level enforcement depends on the underlying database and transaction configuration.

---

## 9. Key Takeaways

> [!IMPORTANT] Summary
> 
> 1. Hibernate uses **Dirty Checking** to detect changes to managed entities.
>     
> 2. Hibernate normally retains **Loaded State Snapshots** to support dirty checking.
>     
> 3. `@Transactional(readOnly = true)` allows Spring to apply read-oriented Hibernate optimizations.
>     
> 4. `FlushMode.MANUAL` prevents automatic flushing.
>     
> 5. `Session.setDefaultReadOnly(true)` allows Hibernate to avoid normal snapshots and dirty checking for newly loaded read-only entities.
>     
> 6. This can reduce CPU and memory overhead in read-heavy applications.
>     
> 7. Read-only transactions do not make Java objects immutable and do not universally prevent database writes.
>     

**Remember:**

`@Transactional(readOnly = true)` is primarily about **optimizing how Hibernate manages read operations**, rather than simply preventing updates.