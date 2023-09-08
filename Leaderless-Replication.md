## What is Leaderless Replication ?
* There is no concept of leader in this replication
* Users can send write and read requests to several replicas and those replicas send data to other replicas asynchronously
* Follows write and read quorums i.e user sends write and read requests to some no. of replicas before returning success
* No single point of failure as there are multiple replicas to accept the read and write requests
* Provides high availability, faster reads and writes
* Database examples - Amazon Dynamo DB, Cassandra, Riak, Voldemort

## Read and Write Quorums
In leaderless replication read and write requests are sent to all the N nodes but we do not wait for the success response from all the N nodes. Usually we wait for W nodes for write requests and R nodes for read requests. W represents the minimum no. of nodes required for a write to be successful and R represents the minimum no. of nodes required for a read to be successful. This type of writing and reading are called write and read quorums.

There are two types of quorums -
* Strict Quorum
* Sloppy Quorum

## Strict Quorum
This quorum should satisfy the following condition -  
W + R > N  
If this condition is satisfied then we can expect to get up-to-date value when reading because at least one of the R nodes will always have the latest data.  
If N is odd then W and R can be (N + 1) / 2  
If N is even the W and R can be 1 + (N / 2)

Case 1 : When N is odd, N = 5, W = R = 3  

![Read Write Quorum](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1.drawio.png)

Case 2 : When N is even, N = 4, W = 3, R = 2

