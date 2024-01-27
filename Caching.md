# Caching
* temporary storage area which stores frequently access data for some period of time 
* data can be accessed more easily as it do not need to go to the original source

# Benefits of Caching
* Reduced Latency
* Increased Response Time
* Improved System Performance
* Reduced Network load
* Increased Scalability
* Better user experience

# Types of Caching
## 1. In Memory Caching
* stores frequently access data in main memory
* data retrieval is fast as compared to disk
* Types of data can be cached - API responses, session data, web page fragments
* can be implemented using memcached, redis

## 2. Disk Caching
* stores frequently access large data in disk
* data retrieval is slow as compared to memory but fast as compared to remote source
* Types of data can be cached - database queries, File system data

## 3. Database Caching
* stores frequently access data in the database itself, reducing the need to access external storage
* can be implemented using - query cache, result cache, index cache, distributed cache

## 4. Client Caching
* stores frequently access data on the client side
* e.g - Browser cache, Local storage cache, Session storage cache

## 5. Server side or App server Caching
* stores frequently access data in applications
* e.g - Application cache, Distributed cache, API response cache

## 6. CDN Caching
* stores frequently access data (images, videos, static assets) in CDN
* reduces the latency
 
## 7. DNS Caching
* stores DNS queries result in DNS

# Cache Replacement Policies
There are 4 replacement policies

## Least Recently Used (LRU)
* Removes the least recently used item from the cache when it becomes full
* assumes that items that are accessed more recently are more likely to be accessed again in the future

## Least Frequently Used (LFU)
* Removes the least frequently used item from the cache when it becomes full
* assumes that items that are accessed more frequently are more likely to be accessed again in the future

## First in First Out (FIFO)
* Removes the old item from the cache when it becomes full
* assumes that items that are old are less likely to be accessed again in the future

## Random Replacement
* Removes a random item from the cache when it becomes full
* doesn't assume anything

# Cache Invalidation Strategy
There are 4 strategies

## Write Through Cache
* Writes data to the cache and the database at the same time
* Pros are -
* No loss of data as the data is always available in the cache and the database
* Data is always consistent between the cache and the database
* Cons are -
* Every write operation is done twice (cache and database) which increases the latency
* For write heavy application this is not a good choice

## Write Around Cache
* Writes data to the database bypassing the cache and the completion is done immediately to the client once the data is written to the database
* In case of cache miss data will be fetched from the database and will be stored in the cache for future use
* Pros are -
* Cache is not flooded with write operations that will not subsequently be re-read
* Cons are -
* Chances of cache miss if a read request comes for the most recent write operation it will not be present in the cache and data will be fetched from the database
* High latency as data will be fetched from the database if it's not available in the cache

## Write Back Cache
* Writes data to the cache first and the completion is done immediately to the client
* Data is written to the database only when the cache becomes full and it becomes necessary to free up the space
* Pros are -
* Low latency and high throughput as the data is immediately written to the cache only
* Good choice for write heavy applications
* Cons are -
* Risk of data loss in case of crash, power failure as the data is only written to the cache at first
* Data becomes inconsistent between cache and database

## Write Behind Cache
* Similar to Write around cache
* Writes data to the cache first and the completion is done immediately to the client
* Data is written to the database later at specified interval
* Pros are -
* Low latency and high throughput as the data is immediately written to the cache only
* Good choice for write heavy applications
* Cons are -
* Risk of data loss in case of crash, power failure as the data is only written to the cache at first
* Data becomes inconsistent between cache and database

# Cache Invalidation Methods
There are 5 methods

## Purge
* immediately removes the data from the cache
* used when the data is updated or changed in the database
* when the next request comes for the same data it is fetched from the database and then cached

## Refresh
* refresh the data with upto date version from the database
* doesn't remove the data from the cache instead it updates the data with the latest version from the database
* always fetches the data from the database even if it is already present in the cache

## Ban
* immediately removes the data from the cache
* then fetches the data from the database and then updates the cache

## Time to Live (TTL)
* every data in the cache has a ttl value which decides for how long the data is valid
* when a request comes it checks the ttl value for the data in the cache, if it's expired then it becomes stale and no longer valid
* then it fetches data from the database and updates the cache

## Stale while revalidate
* this is used in web browsers and CDN
* it serves the data immediately from the cache while the data is being asynchronously updated in the background
* makes sure the data is return to the client even if it's a stale content

# Cache Read Strategies
There are two strategies

## Read Through Cache
* cache is responsible for retrieving the data from the database and updates it in case of cache miss
* app. first makes a request to the cache if the data is present in the cache it is immediately return else cache will retrieve the data from the database, updates it and return to the app.

## Read Aside Cache
* application is responsible for retrieving the data from the database and updates it in the cache in case of cache miss
* app. first makes a request to the cache if the data is present in the cache it is immediately return else it will retrieve the data from the database, returns it and updates it in the cache

# Cache Coherence
* all cache servers should see the same data if there is any update in the data
* every cache has its own local copy
* there are two ways to achieve cache coherence -

## Write invalidate
* when a cache updates its local copy of the data it broadcasts a message to other caches to invalidate their copies. When another cache requires the data it retrieves it from the cache that made the change

## Write update or Write broadcast
* when a cache updates its local copy of the data it broadcasts a message to other caches to update their copies then other caches update their local copies

# Cache Consistency Models
There are 4 types of consistency models

## Strict Consistency
* any updates to the data is instantly visible to other caches as well
* require significant synchronization overhead and negatively impact the performance

## Sequential Consistency
* all operations on data appear to occur in a specific sequential order across all caches
* slightly better than strict consistency
* require significant synchronization overhead and negatively impact the performance

## Casual Consistency
* casual related operations appear to occur in order across all caches 
* slightly better than sequential consistency
* require significant synchronization overhead and negatively impact the performance

## Eventual Consistency
* data will be eventually propagated to other caches
* there is no specific time or order
* best performance among all the consistency models

# Caching Challenges
Followings are the problems related to caching

## Thundering Herd
* when there is cache miss or the data present in the cache expires then there is a sudden surge in the requests to the origin source of truth
* database becomes overloaded with excessive request
solutions - background updates to refresh the cache before data expires, staggered expiration times, cache locking

## Cache Penetration
* when requests goes to the origin server bypassing the cache
* usually happens for rarely accessed data or non-existent data
* solutions - cache negative response or use bloom filter to check the existence of data before querying the cache

## Big Key
* if you store large data sets it can lead to cache eviction
* solutions - compress large datasets, break large datasets into smaller chunks

## Hot Key
* leads to excessive request to cache, cause unbalanced distribution of load
* solutions - consistent hashing, replicate data across multiple nodes to reduce the load

## Cache Stampede (Dogpile)
* when multiple requests are sent simultaneously for the same data causing excessive load on the cache and the database
* solutions - join multiple requests into a single request for the same set of data and then sent to cache and database

## Cache Pollution
* less frequently access data displaces more frequently access data leading to less cache hit rate
* solutions - use LRU and LFU

## Cache Drift
* inconsistency between cache and database due to update or change in data
* solutions - use good cache invalidation strategy