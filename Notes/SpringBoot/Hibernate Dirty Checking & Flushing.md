# Hibernate Dirty Checking & Flushing

## 1. What is Dirty Checking?

Dirty checking is Hibernate's mechanism for detecting changes to managed entities and synchronizing those changes with the database.

When an entity is retrieved within a Persistence Context, Hibernate typically retains a snapshot of its original state.

Example:

``` java
@Transactional
public void updateUser(Long id) {
    User user = userRepository.findById(id).orElseThrow();

    user.setName("Alice");
}
```

Calling `setName()` modifies the managed Java object but does not immediately execute an SQL UPDATE.

## 2. What is the Persistence Context?

The Persistence Context manages entity instances associated with a Hibernate Session.

It tracks entities and their states, including changes that need to be synchronized with the database.

Conceptually:

```
Persistence Context
│
├── Managed Entity
│   └── Name: Alice
│
└── Original Snapshot
    └── Name: Bob
```

During traditional dirty checking, Hibernate compares the current state with the original snapshot.

If differences exist, Hibernate schedules the necessary SQL UPDATE.

## 3. What is Flushing?

Flushing synchronizes pending changes in the Persistence Context with the database.

Hibernate commonly flushes:

1. Before transaction commit.
    
2. Before certain queries under AUTO flush mode.
    
3. When `entityManager.flush()` is explicitly called.
    

**Flush is NOT the same as Commit.**

- ***Flush executes pending SQL operations.***
    
- **Commit finalizes the database transaction.**
    
- Flushed changes can still be rolled back.
    

## 4. How Does Flushing Work?

```
Transaction Begins
       │
       ▼
SELECT User
       │
       ▼
Entity becomes Managed
       │
       ▼
user.setName("Alice")
       │
       ▼
Java Object Modified
       │
       ▼
Hibernate Flush
       │
       ▼
Dirty Checking
       │
       ▼
Detect Changed Attributes
       │
       ▼
Execute SQL UPDATE
       │
       ▼
Transaction Commit
```

## 5. Does Hibernate Have a Flushing Timer?

No.

Hibernate does not use a global timer or queue shared across application threads to flush entity changes.

Each Hibernate Session has its own Persistence Context.

In a typical Spring Boot application:

```
Thread A
  └── Transaction A
        └── Persistence Context A
              └── Flush A

Thread B
  └── Transaction B
        └── Persistence Context B
              └── Flush B
```

Each persistence context independently tracks and flushes its managed entities.

Hibernate Sessions are not thread-safe.

## 6. Important Technical Details

- Dirty checking applies to managed entities.
    
- Calling setters does not normally trigger immediate SQL updates.
    
- Flushing occurs according to Hibernate's flush mode and transaction lifecycle.
    
- Hibernate maintains an internal ActionQueue for pending database operations within a Session, not a global queue shared by threads.
    
- Traditional dirty checking uses snapshot comparisons.
    
- Bytecode enhancement can optimize dirty tracking.
    
- A transaction can flush multiple times before committing.
    
- Flushing does not guarantee transaction commit.
    

## Key Takeaway

**Dirty Checking = Detecting changes to managed entities.**

**Flushing = Synchronizing pending changes with the database.**

**Commit = Finalizing the database transaction.**