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
If this condition is satisfied then we can expect to get up-to-date value when reading because at least one of the R nodes will always have the latest data. If fewer than W and R nodes are available then write and read requests cannot be processed.  

Case 1 : When fewer than W nodes are available, N = 4, W = 3 but only W = 2 nodes are available W + R > N read request will give new data  
Case 2 : When fewer than R nodes are available, N = 4, R = 2 but only R = 1 node is available W + R < N read request will give stale data

![Write Request](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-3.drawio.png) 

![Read Request](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-4.drawio.png)

![Read Request](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-5.drawio.png)

In the above case if we allow the write and read requests to be processed even though the no. of nodes are less than the W and R nodes then we might end up reading stale data. In the first read scenario we happen to read from the up-to-date replica but in the second we read from the stale replica.

This quorum condition allow the system to tolerate unavailable nodes as follows -  
* If W < N , system can still process writes if a node is unavailable
* If R < N , system can still process reads if a node is unavailable  

If N is odd then W and R can be (N + 1) / 2  
If N is even the W and R can be 1 + (N / 2)

Case 1 : When N is odd, N = 5, W = R = 3  

![Read Write Quorum](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1.drawio.png)

Replica 5 will have up-to-date data and Replica 3 and Replica 4 have stale data. 

### How users know which is stale and new data ?
It can detected by version number. Whichever replica has the higher version number it has the latest data.  

Case 2 : When N is even, N = 4, W = 3, R = 2  

![Read Write Quorum](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-2.drawio.png)

Replica 2 will have latest data and Replica 3 will have stale data

## How an unavailable node catch up with the data when it comes back online ?
In Leaderless replication eventually all the data will be copied to all the replicas. There are two ways -
1. Read Repair 
* Users reads from multiple replicas in parallel. It can detect the stale and new values using the version number.
* System copies the new value to the stale replica.
* This method is useful for values that are frequently read.

![Read Repair](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-6.drawio.png)

* There are three replicas out of which one is unavailable but we have considered the write request to be successful even if only two replicas are available because of write quorum i.e. W = 2
* Replica 1 and 2 has latest data (x = 6) and Replica 3 still has stale data (x = 5) 
* Now replica 3 is still unavailable and when a read request comes only two replicas can serve it and we will get the latest data (x = 6). We have considered read request to be successful because of the read quorum i.e. R = 2
* Now when Replica 3 becomes available and when the read request comes to it we will have stale value (x = 5) from it and new values (x = 6) from R1 and R2. The system can distinguish between the new and old values using the version number.
* So to make sure that R3 will have the new value the system will copy the new value to the R3.

2. Anti Entropy process
* It is a background process that constantly check the differences in data between replicas and copies the data from one replica to another.
* Doesn't write data in any particular order.
* Causes delay before data is copied.
* If a system doesn't have this strategy it might have stale data for a long time.

If this condition is satisfied W + R <= N then  
* you are likely to get the response fast
* will lead to high availability and less latency
* but there will be chances that you will read stale data because the read will not include the nodes that has the latest data

### When should you use Strict Quorum
When your application needs -
* High Availability
* Eventually Consistent
* Low Latency
* Read should always return latest data

### Pros of Strict Quorum
* High Availability - as you don't need to wait for the response from all the replicas
* Low latency - as you don't need to wait for the response from all the replicas
* No single point of failure
* Faster reads and writes
* Reads return latest data

### Limitations / Caveats of Strict Quorum
* If the no. of replicas falls below W and R then write and read request are not processed.
* If Sloppy Quorum is used then W writes may end up in different nodes not on the designated N nodes and the reads might return stale data as there will be no overlap between the W and R nodes.
* If writes happen concurrently then reads might get stale data as we are not sure which write happened first. We can resolve the write conflicts by last write win strategy but there can be loss of data.
* If writes and reads happens concurrently then writes may be replicated in some replicas fewer than the W replicas and then reads might get new or old data.
* If writes are successful on some replicas but failed on other replicas so overall it is successful on fewer than W replicas and if it's not rolled back on the successful replicas then read request might get new value even though the write request got failed as a whole. But if the write request is rolled back then read request will get the old data. So there is no guarantee what value the read request will return.
* Quorum condition - W + R > N can break if the replica with the new data fails and it is restored with the old data from the other replica and so there will be fewer than W nodes with the latest data.


## Sloppy Quorum
This quorum should be used when the application needs -  
* High write availability
* Low latency
* Eventual consistency
* No single point of failure
* Faster reads and writes
* Reads return stale data

A cluster contains several nodes say M nodes and N is the subset of nodes from the M nodes i.e. N < M. When a network partition occurs some replicas from the N nodes might not be reachable. When the quorum of W and R nodes are not reachable there are two choices -
* The system will not accept any writes and read requests as the no. of write nodes are less than W and the no. of read nodes are less than R
* The system will accept the write requests but those write requests will be written to the nodes that are reachable but are not part of the designated N nodes. Those nodes are outside of N nodes but are present in the cluster. This is called Sloppy Quorum.
E.g of databases that support Sloppy Quorum - Cassandra, Dynamo DB, Voldemort, Riak 

In Sloppy Quorum write requests are temporarily written to some other nodes outside of N nodes as some of the nodes are not reachable but the write and read quorum should satisfy i.e. minimum write requests should be W nodes and minimum read requests should be R nodes. The write and read quorums were not satisfied within the N nodes as only some of the nodes were reachable.

### Hinted Handoff
Once the network partition resolves then the data is copied to all the W nodes within the designated N nodes from the nodes where the data was actually written temporarily.


