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