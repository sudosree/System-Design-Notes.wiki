## Requirements
### Functional Requirements
* Users can post a tweet. Tweets will have text, links, images, videos.
* Users can like and comments on a particular tweet.
* Users can follow other users.
* Users can view their Home Timeline. It should contain the tweets made by all the other users that are followed by this user.
* Users can view their own timeline (User Timeline). It contains their own tweets in their profile page.
* Images and videos are stored in Object Storage (e.g - Google Cloud Storage, Amazon S3)
* Two types of users - Normal users and Celebrity users

### Non Functional Requirements (Design Goals)
* System should be highly available and scalable
* System should be Read heavy
* Fault Tolerant
* Eventual Consistent
* System should have low latency 
* Home Timeline should render fast and it should have low latency

## Back of the envelope estimation (Traffic and Storage estimation)
### Assumptions
* 500 million total users
* 200 million DAU (daily active users)
* Tweet has maximum 140 characters
* Read requests -
* Each user can read 100 tweets per day
* Total no. of tweets read per day = 200 M * 100 = 20 billion tweets
* Write requests -
* Total no. tweets posts per day = 50 million tweets
* Size per tweet - 1 KB (including only texts and links)
* Size per tweet - 1 MB (including images, videos) (1 MB is maximum it can be 10 KB as well, depends on your assumption)
* No. of tweets size read per day = 20 B * 1 MB = 20 PB tweets (huge data)
* Storage required to store tweets per day = 50 M * 1 MB = 50 TB tweets
* Tweets should be stored for 5 years 
* Storage required = 50 TB * 30 days * 12 months * 5 = 90 PB tweets (huge data)
* Each normal user can have 100 followers on average
* Whenever a normal user creates any tweet it should be visible to the home timeline of all its followers
* For a single tweet total fanout / writes will be 100
* Total fanout / writes per day = 100 * 50 M = 5 billion tweets writes
* Home and User Timelines should show 50 recent tweets / posts
* Timeline storage for a single user = 50 * 1 MB = 50 MB
* Timeline storage for all users = 50 MB * 200 M = 10 PB (huge data)

## API Design
### 1. Create a Tweet
createTweet(userId, text, links, images, videos) - returns the following information
* TweetId
* CreatedTimestamp
* UserId
* Text
* Links
* Images (Url)
* Videos (Url)
### 2. Follow a user
followUser(userId, followeeId)
### 3. View the Home Timeline of a user
viewHomeTimeline(userId) - returns an array of the following information
* TweetId
* CreatedTimestamp
* UserId
* Text
* Links
* Images (Url)
* Videos (Url)
### 4. View the User Timeline of a user
viewUserTimeline(userId) - returns an array of the following information
* TweetId
* CreatedTimestamp
* UserId
* Text
* Links
* Images (Url)
* Videos (Url)
### 5. Like a particular tweet
likeTweet(tweetId, userId, reaction) - which userId has liked the tweetId
### 6. Comment on a particular tweet
commentTweet(tweetId, userId, text) - which userId has commented on the tweetId

## Data Model
Schemas of different entities
### 1. Tweet Table
* tweetId
* userId (who created this tweet)
* createdAtTimestamp
* content/text
* likeIds
* commentIds
* imageUrls
* videoUrls
### 2. User Table
* userId
* Name
* Email
### 3. Follower Table (user or follower who follows other users or followees)
* userId
* followeeId
### 4. Followee Table (user or followee who has followers)
* userId
* followerId
### 5. Comment Table
* commentId
* content
* tweetId
### 6. Like Table
* likeId
* reaction
* tweetId

### What type of database you should choose ?
* As we will be storing huge amount of data (90 PB of data for 5 years) we should go for NoSQL
* NoSQL is easier to scale and huge amount of data can be stored
* We can store the followers and followee relationship in a Graph based database like Neo4j
* Cassandra can be used as NoSQL database

## High Level Design
![Twitter High Level Design](https://github.com/sudosree/System-Design-Notes/blob/main/Read-Write-Quorum-1-Page-6-Page-7.drawio.png)

## Understand the System Flow

### Tweet Creation Flow
* Tweets contains text, links, images and videos. Text and links are stored in database and images and videos will be stored in Object Storage like Amazon S3 or Google Cloud Storage
* When a user creates a tweet the system first calculates the partition key or shard key from it's userId 
* Then it goes to the Load Balancer then to the Application Server 
* From the application server it goes to the particular partition or database replica based on the partition key. The database will be NoSQL as we will be storing huge amount of tweets. 
* After the tweet gets saved in the database it will be saved in cache (we can use Redis as a cache). It will be an LRU cache. We can store the tweets of all users given there is enough space. Format will look like - 
user_id -> <tweet_id_1, tweet_id_2, tweet_id_3, .... >  
tweet_id_1 -> tweet text  
tweet_id_2 -> tweet text  
.....  
.....  
* There will be two types of cache for storing the tweets.
* User Timeline Cache - It contains the information of all tweets made by the normal users except the celebrity users.
* Celebrity or Hot User cache - stores all the tweets made by the celebrity users.
* Consider for each user we can store at most 10 tweets in the cache. When the 11th request will come the least recently used tweet will be evicted from the cache and the 11th request will be stored in the cache.
* As the read requests will be more compared to write requests we need multiple read replicas to reduce the read latency.
* There will be multiple read replicas of a single partition.

#### Why there is a need to partition the database ?
Single database server can't store all the tweets made by all the users as the amount of tweets will be huge. So we need to partition the database. There will be multiple replicas (read replicas) of those partitions.

#### How to partition the database ?
There are two ways to partition it -
1. Based on UserId
* If we shard or partition based on userId then all the tweets, likes, comments, followers and followee information will be stored in a single partition.
* The data for a particular user will not be scattered among multiple partitions. We will know that for a particular user we need to go to a particular partition to get all the information.
* But the drawback of this approach is if a particular user is a Celebrity then it will have lots of tweets and the partition storing this celebrity user's data will quickly become hotspot or skewed or unbalanced as it will have more data and all the read and write requests for that user will come to that partition only.

#### How to handle the tweets made by a Celebrity Users ?
* As the tweets generated by a celebrity will be much more compared to normal user we cannot store all the tweets made by a Celebrity users in the same partition, we again have to redistribute or re-partition the data. We can use Consistent Hashing.
* In order to reduce the latency to fetch the tweets made by any celebrity users we can cache some of the celebrity user's tweets in a separate cache called Celebrity or Hot user cache.

#### How to generate Home Timeline based on the above approach ?
* You need to get all the followees of a user. You can get this information from the database or from User Follower cache. The information will be stored like -   
user_id -> <followee_id_1, followee_id_2, followee_id_3, ... >
* You need to fetch all the tweets made by a particular followee from the User Timeline cache or from the database (from different partitions if the tweets are not present in cache) and combine the result and order it by timestamp and return it. If the followee is a celebrity then fetch all the tweets from the Celebrity cache. This approach is not good as it will increase the latency. 
* We will look at different approach in the Home Timeline Generation Flow.

2. Based on TweetId
* If we partition based on TweetId then every tweet will go to different partitions and we won't know which partition contains all the tweets of a particular user.
* All the tweets of a particular user will be spread across multiple partitions.
* In order to get all the tweets of a particular user we have to tap all the partitions and get all the tweets for a user from every partition and combine then and then return it. This approach is not good as it will increase the latency.

### User Follow Flow
* When a user(follower) makes a request to follow a user(followee) it goes to the database and also it updates the User Follower cache. It updates two information - Followee and Follower
* If the followee is a normal user not a celebrity then it updates the Home Timeline cache of the follower with all the latest tweets.
* If the followee is a celebrity then it won't update the Home Timeline cache of the follower until the follower makes a request to fetch it's Home Timeline.

### User Timeline Generation Flow or Tweet Read Flow
* When there is a read request to read all the tweets of a particular user the system first generates the partition key from the userId
* The system first tries to read from the User Timeline cache if it's a normal user. 
* If it's a celebrity user it tries to read from the Celebrity or Hot user cache.
* If the tweet is not present in the cache it will retrieve it from the corresponding partition based on the partition key and then store it in the cache.
* It will read the tweets from the read replica.

### Home Timeline Generation Flow
* The approach discussed in How to generate Home Timeline based on the above approach will not work as it will increase the latency.
* Whenever any user posts a tweet we have to make sure that this tweet should be available in the Home Timeline of all the users who follow this user
* Home Timeline should be pregenerated so that when any requests comes for the Home Timeline of a user it will be available beforehand.
* There are three approaches to generate the Home Timeline -

1. Push Model
* Whenever any user posts a tweet it will be pushed to the home timeline of all the users who follow this user or to the followers.
* When a user posts a tweet or creates a tweet the tweet will be saved in the database or to the User Timeline cache or to the Celebrity cache.
* Once the tweet is saved in the database or in the cache the application server will send a request to the database or to the User Follower cache to get the information about all the followers of the user. This cache will store two type of information - Followers and Followees.  
This is the followee infomration -  
<user_id or followee_id> - <follower_id_1, follower_id_2, .... >  
This is the follower infomration -  
<user_id or follower_id> - <followee_id_1, followee_id_2, .... >
* Once it gets all the followers it then send out the tweet to the Home Timeline cache of all the followers. 
* This approach will work if a user has few thousands followers i.e the user is a normal user.
* If the user is a Celebrity it will have millions of followers and updating the Home Timeline of millions of followers doesn't make sense. It will increase the latency.
* To handle this case there is another approach called Pull Model.

#### Cons of this approach -
* Latency will increase when we try to update the Home Timeline of all the followers of a Celebrity. As the no. of followers are huge of a celebrity and updating the Home Timeline will take time and increase the latency.

#### How does the Home Timeline cache of all the followers gets updated with a tweet ?
* Whenever any user posts a tweet it goes to the Application Server and then the app server publish all the tweets to Kafka
* There is a consumer called Tweet Processor that will continuously consume all the Tweets from the Kafka and then update the Home Timeline cache of all the followers with the tweet.

2. Pull Model
* When a user requests for Home Timeline it fetches the information of all his/her followees from the User Follower cache. This information is stored in this way -  
<user_id or follower_id> - <followee_id_1, followee_id_2, .... >  
* It will fetch all the latest tweets made by all the followees from the User Timeline cache or from the Celebrity cache
* If it's a normal user it will go to User Timeline cache and if it's a celebrity user it will go to Celebrity cache
* It will combine all the tweets and arrange it based on timestamp and return it

#### Cons of this approach -
* It will take time as we are generating the Home Timeline on the fly by combining the tweets from all the followees and arranging them before returning it to the user.
* Latency will increase

3. Push and Pull Model
* There are cons in both the approaches but if we combine both the approaches it will reduce the latency.
* We can use Push model for the normal users then the Home Timeline of all its followers will be cached.
* We can use Pull model for the celebrity users then whenever any of its followers request for Home Timeline then the system will retrieve the list of its followees and will fetch the latest tweets made by all the followees and combine them with the existing tweets in the Home Timeline cache
* We will generate the Home Timeline of all the followers of a normal user before hand and for the celebrity user it will be on demand.

### Use of CDN
* Images and videos are stored in Object storage. As these are static content it can be cached in CDN
* When a user wants to read a tweet it can read it from the database or cache and it can read the corresponding images and videos from the CDN.
* If the image or video is not present in the CDN then it query the Object storage and store it in CDN for future use and returns it.

### Common Problems
* How to handle read requests ?
* Can we store huge amount of tweets in a single database instance ?
* Why there is a need to partition the database ?
* How to partition the database ?
* How will you store all the tweets made by a Celebrity User ?
