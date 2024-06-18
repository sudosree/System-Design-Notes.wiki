## Single Leader Replication
* One leader and multiple followers
* Leader accepts the write requests and followers and leader accepts the read requests
* E.g - PostgreSQL, MySQL, MongoDB etc.

## Replication strategies in Single Leader Replication
### Synchronous Replication
* Leader accepts the write requests and send it to followers and wait for their acknowledgement.
* If the leader receives the acknowledgement from all the followers then it considers the write request to be successful and it sends out the acknowledgement to the client.

#### Pros
* Follower replicas are always upto date with the Leader replica

#### Cons
* If one follower replica is unavailable then the entire write request will be blocked.
* High latency and poor performance

### Asynchronous Replication