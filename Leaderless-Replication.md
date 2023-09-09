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

Case 1 : When fewer than W nodes are available, N = 4, W = 3 but only W = 2 nodes are available
Case 2 : When fewer than R nodes are available, N = 4, R = 2 but only R = 1 node is available  

![Write Request](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-3.drawio.png) 

![Read Request](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-4.drawio.png)

![Read Request](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-5.drawio.png)

In the above case if we allow the write and read requests to be processed even though the no. of nodes are less than the W and R nodes then we might end up reading stale data. In the first read scenario we happen to read from the up-to-date replica but in the second we read from the stale replica.

This quorum condition allow the system to tolerate unavailable nodes as follows -  
* If W < N , system can still process writes if one node is unavailable
* If R < N , system can still process reads if one node is unavailable  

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

## Limitations / Caveats of Quorum
* If Sloppy Quorum is used then W writes may end up in different nodes not on the designated N nodes and the reads might return stale data as there will be no overlap between the W and R nodes.
* If writes happen concurrently then reads might get stale data as we are not sure which write happened first. We can resolve the write conflicts by last write win strategy but there can be loss of data.
* If writes and reads happens concurrently then writes may be replicated in some replicas not all the W replicas and reads might get new or old data.
* If 


