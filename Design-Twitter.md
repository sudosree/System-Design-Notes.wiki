## Requirements
### Functional Requirements
* Users can post a tweet. Tweets will have text, links, images, videos.
* Users can like and comments on a particular tweet.
* Users can follow other users.
* Users can view their Home Timeline. It should contain the tweets made by all the other users that are followed by this user.
* Users can view their own tweets in its profile page. It is called User Timeline.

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
* Home and User Timelines should show 50 tweets / posts
* Timeline storage for a single user = 50 * 1 MB = 50 MB
* Timeline storage for all users = 50 MB * 200 M = 10 PB (huge data)

## API Design
