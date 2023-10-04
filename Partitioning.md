## What is Partitioning ?
* Splitting a large dataset or a large database into multiple smaller partitions or shards.
* Each partition is a small database of its own.
* Partitions are stored on multiple nodes.
* Each partition will have multiple replicas stored on different nodes for fault tolerance.
* Each record belongs to only one partition but it can be stored on different replicas of the same partition
* Each node will have one partition's leader.
* The replicas of partitions are stored on different nodes.
* Each node act as a leader for some partition and followers for other partitions.

## Why Partitions are required ?
* For scalability, to scale the system
* For query throughput, to distribute the query load throughput

## Use case of Partitions
### Twitter Celebrity use case
* 