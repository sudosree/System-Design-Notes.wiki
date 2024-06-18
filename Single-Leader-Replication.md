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

#### Pros
* Write request is fast as leader doesn't need to wait for the acknowledgement from its followers
* Low latency and improved performance
* High availability

#### Cons
* Weak consistency as followers do not have upto date data with the leader
* Weaker durability