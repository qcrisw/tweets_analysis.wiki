Version: 0.1

## Stockholders:
* Dr Kareem Darwish
* Dr Mohammed Mokbel

## Purpose:
Building an interactive web-based application that enable users to search in various type of data and see the  analysis in a friendly way. The analysis should allow the user to prepare a report of specific topic. The web app should give results in high performance and updated data up to 24 hours. 

## Scope:
Initially this project will cover the analysis of the big data of twitter data, it goes deeply in the tweets data and extract the most possible information from them. 

## User requirements:

  *  **Search field**:

User can search using hashtag, user mention or keyword. 
Eg. #qatar , @TamimBinHamad ‏ or “Qatar siege” as a keyword

  * **Time period**
The application must return results for the past week or any selected period the user define.
 

* **Histogram**
The application should display a histogram for the search results per days/weeks.

* **Total of posts**
The application must display total number of posts (replies and retweets) related to the search criteria. 
    • Total posts will be the total number or original posts and retweets if it has retweets and replies if they have the search criteria ( hashtag, user mention or related keyword)
 


* **Total of users engaged**
The application must count the total number of all users who tweet with this hashtag, keyword or user mention, all users who reply to this tweet and all users who retweet this post.
The total number of these users will be the engaged users.


* **Total of users mentions**
The application must count all users mentions within the posts,replies for any search criteria. 


* **Total of links  (done in bg)**
The application must count all urls appear in (original posts, replies and retweeted)  related to specific search filter
          count =  original posts + retweets + replies if they repeat the link

* **Total of retweets**
The application must count all retweeted posts for specific search filter.. 
	Eg. if user look for #qatar then we should go for all posts with #qatar, and count the 	retweeted posts for  this hashtag for all posts. 

* **Reach**
In this version the application haven't to Count the reach of this hashtag, user mention, or keyword for specific period and display the number of it.

* **Top posts**
The application must Show top 5 posts that have the biggest retweet, display user name, image, text of the tweet, total number of retweet and the date of post.  User can click on link to view all posts related to this search result.

* **All posts**
The application must provide a way to view all related posts, if user search by a keyword then we will retrieve the top 1000 posts related to this keyword, but If user search by user mention or hashtag we will return ALL the related data.
1. The data table that shows the data should have the following info. 
1. User name + image  
1. Post full text
1. Date
1. Total retweets for this post
1. Relevance between hashtags, how many hashtags occur with each others.
user can order the tweets by retweets number, relevance factor and date both asc and desc.

* **Most used hashtags**
The application must display the top 100 famous hashtags for related search criteria.
All these hashtags are clickable, when user click on it, the full analysis should be done for these hashtags as well. 

* **Top sites**
The application must display the top Urls that appear when user search for specific hashtag, user mention or keyword in either original post, retweet or replies
Top 10 URLs will be viewed in a chart diagram to visualize their counts, also all clickable links should be provided as well.

* **Most mentioned accounts** 
The application must display the most mentioned accounts when user search for hashtag or user mention or keyword, this user may/not is an influencer, but his account has been mentioned a lot by people

* **Top users  ( v2)**
In this version the application haven't to display the top users (influencers) who tweet regarding specific topic  and have the biggest number of retweets and replies for their posts. 
 

* **All mentioned users**
The application should display all users engaged in specific search criteria.
The returned data should have the following info:
1. user image, name and username
1. Total number of posts
1. Total followers
1. Total followings
1. Average of engagement (total of retweeted accounts who retweet his tweets for specific hashtag, keyword or user mention).
1. His bio
	Also it’s clickable to open his account on twitter. 

* **Top media**
The application must display the media that occur the most in the search results, view images and videos and the total count of their occurrence. User must be able to run the videos as well.

* **Top trending hashtags for the full data set**
In this version the application haven't to display the full trending hashtags for the full data set for last week/day, all these hashtags are clickable, once the user click on it, the full analysis should be done to it too.

* **Related keywords**
In this version the application haven't to display top 100 popular keywords that repeated with specific search results

* **Related topics**
In this version the application haven't to display  related topics that repeated for specific search results

* **Contributors by gender**
In this version the application haven't to display the audience demographic who engaged with the filtered hashtag, user mention or keyword by showing percentages for each gender. 

* **Contributors by age**
In this version the application haven't to display audience by age to figure out the count for each age group who  engaged with the search filter. 
We have the following groups of age:
        ◦ 18-20
        ◦ 21-24
        ◦ 25-34
        ◦ 35-44
        ◦ 44-54
        ◦ 55- 64
        ◦ 65+

* **Audience dialect**
In this version the application haven't to display percentages of the dialect for users who engaged with specific hashtags, users mentions or keyword.

* **Geolocation posts**
In this version the application haven't to display tweets on a map to figure out where is the places that talk more about specific topic. 

* **Post source**
In this version the application haven't to display the source of the tweet, whether the user user iphone, android, web, ipad, wordpress  or others.. 

* **Share of posts**
In this version the application haven't to display the share of the posts, how many posts are original, retweets or replies.



## User requirements to be reviewed and approved

![Initial, revised requiements](https://image.ibb.co/hzCTLp/Screenshot_from_2018_08_13_09_55_28.png)

