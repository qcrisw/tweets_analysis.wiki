# System Architecture Desing
![System architecture design](https://image.ibb.co/fOvn39/Screenshot_from_2018_08_16_09_18_45.png)

Social analytics system works on analyzing data (tweets data, instagram posts, newspapers articles, youtube videos ..)

MVP1 for this system  works on analyzing twitter API


# MVP1 System components
## Tweets crawlers
Tweet Crawler automatically collects tweet data from the Twitter Streaming API, some crawlers are set up as system crawlers to collect data for specific topics (e.g. "programming", "qatar", "world cup", etc.),  tweets from specific locations (e.g. San Francisco, New York, etc.), or just listen to a sample of all the tweets in a given language (e.g. English, Arabic, etc.).

## Message Queue
This layer provides an asynchronous communications protocol that enable the crawlers to push data into the message queue, which enables the crawlers to be so fast and not losing tweets from Twitter APIs. Tweets last in Message queue until a worker is available to get these tweets and do specific processing on them. 


## Server Annotators
This server is responsible for all pre-computing processing on tweets that bas collected from Twitter APIs and queued in the message queue. This server is responsible on lunching workers that get tweets from the message queue and apply some annotators on them. After processing the tweets, the server annotators is responsible on storing the tweets and the results we get from the annotators in the database. 

## Annotators
We have 2 type of annotators, pre-built annotators by QCRI departments and new annotators we will build to apply the users requirements.
  
## Database
We store all the collected tweets in the database in Day format, a new table is created at 12 am that store all the tweets coming for this specific day. This concept enable us to have by default index by days, and then make text indexing over whatever data we want. 

## APIs
This layer is responsible to get all pre-computed analysis for specific hashtag, user mention or keyword from the database and return in to the user interfaces. This APIs will be lunched when users interact with the user interfaces.
Also the API layer is responsible for lunching new crawlers to start collecting data for new topics, areas or languages that is not exist in our data storage at that moment. 
Also it's responsible to connect to twitter APIs to get the latest data for retweets and user profile info.


## User interfaces
This is where the end user interact, it provides a search field to let the user search for specific hashtag, user mention or keyword and then launch APIs to get the results for this search filter. This interface should be interactive and quick as much as we could. 

# Physical view
The end user basically interact with user interfaces. He search for keywords and expect the interfaces to show him results directly. In some cases the user needs to come back and search for same keyword in the dashboard again after couple of hours.. 

# logical views
To be continued...

# Technologies 
* Tweets crawlers: Written in Python
* Message Queue: We use Redis
* Server Annotators: Written in Java using Apache thrift
* Annotators: Written in different languages some are java and others are just binary files
* Database: Currently it's mongodb
* APIs: Node js, Express framework
* User interfaces: html5, CSS3, Bootstrap, jQuery



# Software team

* Hussam: Technical lead
* Ummar: Project manager
* Khalid: Tweets crawlers, message queue and mange the database
* Fadel: Server annotators and database 
* Alaa: APIs and user interfaces

# loggin technology
To be continued...

# User stories
To be continued...