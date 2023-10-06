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

## Twitter Celebrity use case
* As twitter has millions of celebrity users it's not possible to store all the celebrity user's information on a single database server or node
* There is a need to partition the data

## Types of Partition strategies
### Random Partitioning
* In this strategy data objects are randomly distributed across the nodes
* This random assignment evenly distributes the data across the nodes. It prevents nodes from becoming hotspots.
* Cons are -
* Due to random distribution of data we do not know which nodes holds which data. It becomes difficult for clients to identify the nodes which holds the data.
* Difficult to scale to handle the dynamic load due to random distribution of data.

### Range based Partitioning
* In this strategy partitions are assigned range of values 
* Data objects are stored in partitions based on their range of values
* Data might not be uniformly distributed among the partitions as some range might have more data or keys compared to other range
* Cons are -
* Not an optimal solution
* Difficult to scale to handle the dynamic load

### Hash based Partitioning

