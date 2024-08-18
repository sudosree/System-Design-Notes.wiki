## Multi Leader Replication

* multiple leaders accept the write requests and followers accept the read requests
* write request goes to a leader replica and it is asynchronously replicated to other leader replicas

### Pros
* No single point of failure for leader replica
* faster processing of write requests as it won't be blocked if a leader replica is unavailable (as there are multiple leader replicas to process the write requests)
* low latency across geographies

### Cons
* Write conflicts -> multiple leader replicas accepts the write requests and when it will be asynchronously replicated to other leader replicas conflicts will arise
* Eventual consistency

### Conflict Detection
* Capture Happen Before Relationship

### Conflict Resolution
* Last Write Win Strategy
* Conflict-free Replicated Data Types (CRDTs)
