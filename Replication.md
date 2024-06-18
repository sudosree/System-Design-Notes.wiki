## What is Replication ?
* Keeping a copy of the same data on different machines in different geographical locations
* Provides redundancy and high availability
* It's resilient. No single point of failure
* Reduce latency and improves the read performance as the data is distributed across multiple machines 

## Why Replication is needed ?
1. To reduce latency - As the data is distributed on different machines in different geographical locations, the users will get their data easily without much latency
2. High Availability and No single point of failure - There will be no single point of failure as the data is replicated across different machines. The system will remain available and continue to function even if one node goes down as the data can still be served from other nodes
3. To increase read throughput - Multiple nodes can serve the read requests as the data is replicated on different nodes

## Pros of Replication
* Improves durability
* Improves reliability
* High Availability
* Reduce Latency
* High Throughput
* Fault Tolerant

## Cons of Replication
* Replicas should be insync
* Consistency among replicas
* Handle concurrent write using conflict resolution 

## Types of Replication
### Single Leader Replication
### Multi Leader Replication
### Leaderless Replication


