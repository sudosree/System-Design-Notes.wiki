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
* In this strategy partitions are assigned range of keys 
* Data objects are stored in partitions based on their range of keys
* Range of keys might not be evenly spaced as the data might not be uniformly distributed
* Some partitions might have more data compared to others
* This partition strategy is being used by - HBase, RethinkDB, MongoDB before 2.4 version
#### Pros
* Range queries are easy
* Keys can be sorted inside a partition
* Reading keys are easier as we know which keys belongs to which partition
#### Cons
* Not an optimal solution as data might not be evenly distributed among the partitions which can lead to hot partitions or skewed partitions
* Difficult to scale to handle the dynamic load

#### Example
* We have a huge list of songs and it can be stored in a single node. It needs to be partitioned.
* We can partition the songs based on the English alphabets
* There are 5 partitions and we can assign a range of keys to each partition
* Partition 1 -> A to E (contains the songs that starts with A, B, C, D and E)
* Partition 2 -> F to J (contains the songs that starts with F, G, H, I and J)
* Partition 3 -> K to O (contains the songs that starts with K, L, M, N and O)
* Partition 4 -> P to T (contains the songs that starts with P, Q, R, S and T)
* Partition 5 -> U to Z (contains the songs that starts with U, V, W, X, Y and Z)

### Hash based Partitioning
* Assign range of hashes to each partitions instead of range of keys
* Use a hash function to compute the hash of a key
* Every key whose hash falls within a partition's range will be stored in that partition
* This partition strategy is being used by - MongoDB, Cassandra
#### Pros
* Keys will be evenly distributed among the partitions
* Reading keys are easier as we know which keys belongs to which partition
#### Cons
* It can help reduce hot spots but it won't reduce it entirely
* Range queries can no longer be used

### Don't use modulo when using hash based partitioning
* Instead of assigning range of hashes to partitions, use modulo function to assign hashes to partitions
* hash(key) % no. of partitions = partition no
* Let's suppose we have 5 nodes and the hash output of a key is 55 so 55 % 5 = 0 so you assign all the keys whose hash output value is 55 to partition numbered or node numbered 0
#### Issues with this approach
* Node addition
When a node is added then all the keys to be rehashed and it will be mapped to different nodes. Movement of data will increase
* Node removal
When a node is removed then all the keys to be rehashed and it will be mapped to different nodes. Movement of data will increase
#### Cons
* Nodes will not horizontally scale to handle the dynamic load
* Addition or removal of nodes breaks the existing mapping between keys and nodes
* Massive data movement when the no. of nodes changes

 