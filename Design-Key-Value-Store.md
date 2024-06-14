## Definition
* Key Value database or Non Relational DB
* Examples - Amazon Dynamo DB, Redis, Memcached, Cassandra, BigTable etc.

## Functional Requirements
* Concept is similar to caching
* Two APIs -
* put(key, value)
* get(key) - returns value
* key can be of any type (string, hash)
* values can be of any type (string, integer, list, complex type etc.)

## Non Functional Requirements
* Highly Available
* Reliable, Durable
* Scalable
* Fault Tolerant (No single point of failure) - needs replication
* Low Latency
* Eventual Consistent

## Back of the Envelope estimation
* Size of the key value pair ? - large dataset pair (100 MB)
* Read Write ratio = 100:10
* Read req/day = 100, per month = 3000
* Write req/day = 10, per month = 300 = 300 * 100 MB = 30 GB per month
* Storage req. per year = 30 GB * 365 ~ 300 = 9 TB
* Storage req. for 10 years = 9 TB * 10 = 90 TB

## Cons of single server key value store
* Single point of failure
* Not scalable - can't store massive data on a single system, need to split data - sharding
* Not reliable, not available

## Challenges in Distributed key value store
* Availability and Reliability guarantee ?
* Consistency guarantee ?
* How sharding will work ?
* Handle failures ?

## High Level Design


