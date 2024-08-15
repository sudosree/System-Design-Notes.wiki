## Single Leader Replication
* One leader and multiple followers
* Leader accepts the write requests and followers and leader accepts the read requests
* E.g - PostgreSQL, MySQL, MongoDB etc.

## Replication strategies in Single Leader Replication
### Synchronous Replication
* Leader accepts the write requests and send it to followers and wait for their acknowledgement.
* If the leader receives the acknowledgement from all the followers then it considers the write request to be successful and it sends out the acknowledgement to the client.

#### Pros
* Strong consistency as follower replicas are always upto date with the leader replica
* High durability because of upto date data

#### Cons
* If one follower replica is unavailable then the entire write request will be blocked.
* High latency and poor performance
* Low availability

### Asynchronous Replication
* Leader accepts the write requests and sends out the acknowledgement to the client.
* Leader sends out the write request to followers and doesn't wait for the acknowledgement from them
* Replication Lag - Time it takes for the data to be replicated from the leader to the followers

#### Pros
* Write request is fast as leader doesn't need to wait for the acknowledgement from its followers
* Low latency and improved performance
* High availability

#### Cons
* Eventual consistency as followers do not have upto date data with the leader at the moment but eventually it will catch up with the leader
* Weaker durability
* Read requests might have stale data

### Semi-synchronous Replication
* Leader replica accepts the write requests and send it to the follower replicas
* Leader replica waits for the acknowledgement from atleast one follower replica
* Once it receives the acknowledgement from atleast one follower replica, it considers the write request to be successful

#### Pros
* Ensures some level of strong consistency between leader and follower replica
* Low latency and improved performance wrt fully synchronous replication

#### Cons
* some level of eventual consistency
* Read requests might have stale data
* Weaker durability


## Steps to add new follower
* Always take the consistent snapshot of the leader replica at some point
* Copy the snapshot from the leader to the follower
* After the snapshot is copied to the follower, it connects to the leader and requests all the data changes that has happened after the snapshot
* Once the follower has processed all the data changes after the snapshot from the leader then it can start processing the requests from leader as they happen


## Handle follower failure
* Follower always keeps a log of the data changes
* When a follower becomes available after the n/w outage it can recover quickly using the log it maintains
* Then it connects to the leader and requests all the data changes happened after it's last transaction
* When the follower processed all the data changes from the leader it can start processing the requests from leader as before

## Handle leader failure (also called Failover)
1. Detect the leader failure - using heartbeat (Gossip Protocol)
2. Choose a new leader
   * A follower node is elected as a new leader using election process
   * Follower node elected as a new leader should have the most upto date data with the old leader
3. Reconfigure the system to use the new leader
   * All the write requests should go to the new leader
   * All the followers should consume the data from the new leader
   * If the old leader joins the cluster it should behave as a follower


## Problems with Failover in case of Single Leader Replication
* Data loss - If asynchronous replication is used then new elected leader might not have all the data compared to the old leader. If old leader joins the cluster there will be data inconsistency issues.
* Split Brain - Both the leaders accept the write requests and there will be concurrent write issues
* Timeout period


## Replication Lag
* Time takes for a data to be replicated from the leader to a follower

### Problems with Replication Lag in asynchronous replication
1. User makes a write request and after some time it makes a read request from a stale follower then the user will see outdated information
Solution - read your own write or read after write consistency or read your write consistency
2. User first reads from a fresh replica then from a stale replica. So for the user time appears to go backward. Solution - Monotonic Reads
3. Some partitions are replicated slower than others then observer may see the answer before the question. Solution - Consistent Prefix Reads

### Solutions for Replication Lag

#### Read your write consistency
* Always read data from the leader that may be modified by a user otherwise read it from the follower (Need to know what all data can be modified by the user)
* Keep track of the last updated timestamp for a user and make all the read requests till 1 min after the last updated timestamp from the leader after that from the follower. 
* Check if the replication lag between the leader and the follower is more than 1 min i.e the follower is more than 1 min behind the leader replica. If yes then do not read from the follower.

Leader LastUpdatedTimestamp - 18th June 10:00:00
Follower LastUpdatedTimestamp - 18th June 09:20:00
* Read from the follower replica if the last updated timestamp for a user in the follower is at least the last updated timestamp in the leader replica

Leader LastUpdatedTimestamp - 18th June 10:00:00
Follower LastUpdatedTimestamp - 18th June 10:20:00


#### Monotonic Reads
* User should always read from the same replica
* If the replica fails then the read requests will be redirected to another replica


#### Consistent Prefix Reads
* Writes that are causally related to each other should be in the same partition


## Problems with Single Leader Replication
* If the leader replica goes down then all the write requests will be blocked and the system will become unavailable
* Asynchronous follower replica might give the stale data for the read requests
* Easier to scale the read or follower replicas for the asynchronous replication as compared to synchronous replication
