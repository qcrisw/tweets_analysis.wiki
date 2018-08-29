Version: 0.1

## Stockholders:
* Dr Kareem Darwish
* Dr Mohammed Mokbel

## Purpose:
Building an interactive web-based application that enable users to search in various type of data and see the  analysis in a friendly way. The analysis should allow the user to prepare a report of specific topic. The web app should give results in high performance and updated data up to 24 hours. 

## Scope:
Initially this project will cover the analysis of the big data of twitter data, it goes deeply in the tweets data and extract the most possible information from them. 

## User interfaces analysis:

  *  **Search field**:

User can search using hashtag, user mention or keyword. 
Eg. #qatar , @TamimBinHamad ‏ or “Qatar siege” as a keyword

  * **Time period**
By default we will return results for past week, but the user has the privilege to choose the period of time he wants to see the results for.
So we have 2 date pickers fields From and To.. 


* **Histogram**
User expects to see the histogram for the search results per days/weeks.

* **Total of posts**
Displaying total number of posts (replies and retweets) related to the search criteria. 
    • Total number or original post and retweets if it has retweets
    • for replies if it has hashtag then count it, if no then no. 


* **Total of users engaged**
We need to count the total number of all users who tweet with this hashtag, keyword or user mention, all users who reply to this tweet and all users who retweet this post.
The total number of these users will be the engaged users.


* **Total of users mentions**
we need to count all users mentions within the posts for all search results. 
Eg.

for user mention “@tamimBinHamad “ search filter we should count 2 users mentions here. 

* **Total of links  (done in bg)**
Count all urls appear in (original posts, replies and retweeted)  related to specific search filter
          count =  original posts + retweets + replies if they repeat the link

* **Total of retweets**
Count all retweeted posts for specific search filter.. 
	Eg. if user look for #qatar then we should go for all posts with #qatar, and count the 	retweeted posts for  this hashtag for all posts. 

* **Reach**
Count the reach of this hashtag, user mention, or keyword for specific period and display the number of it.

* **Top posts**
Show top 5 posts that have the biggest retweet, display user name, image, text of the tweet, total number of retweet and the date of post.  User can click on link to view all posts related to this search result.

* **All posts**
If user search by a keyword then we will retrieve the top 1000 posts related to this keyword, but If user search by user mention or hashtag we will return ALL the related data.
1. The data table that shows the data should have the following info. 
1. User name + image  
1. Post full text
1. Date
1. Total retweets for this post
1. Relevance between hashtags, how many hashtags occur with each others.
user can order the tweets by retweets number, relevance factor and date both asc and desc.

* **Most used hashtags**
The most used hashtags when user look for keyword, hashtag or user mention should be counted and display the top 100 keywords related to this search. 
All these hashtags are clickable, when user click on it, the full analysis should be done for these hashtags as well. 

* **Top sites**
We should provide the Urls that appear when user search for specific hashtag, user mention or keyword in either original post, retweet or replies
Top 10 URLs will be viewed in bar chart diagram to display their counts, also all clickable links should be provided as well.

* **Most mentioned accounts** 
	Showing the most mentioned accounts when user search for hashtag or user 	mention or keyword, this user may/not is influencer, but his account has been 	mentioned a lot by people

* **Top users  ( v2)**
The top users who tweet regarding specific topic  and have the biggest number of retweets and replies for their posts will be ranked as top influencers. 
User has the ability to click a link to view all users who engaged with specific topic. 

* **All users**
If user search be a keyword then we will retrieve the top 1000 posts related to this keyword, but If user search by user mention or hashtag we will return ALL the related data.
The data table that shows the data should have the following info:
1. user image, name and username
1. Total number of posts
1. Total followers
1. Total followings
1. Average of engagement (total of retweeted accounts who retweet his tweets for specific hashtag, keyword or user mention).
1. His bio
	Also it’s clickable to open his account on twitter. 


* **Top media**
View the media that occur the most in the search results, view images and videos and the total count of their occurrence. User should be able to run the videos as well.

* **Top trending hashtags for the full data set**
Displaying the full trending hashtags for the full data set for last week/day, all these hashtags are clickable, once the user click on it, the full analysis should be done to it too.

* **Related keywords**
	Getting top 100 popular keywords that repeated with specific search results

* **Related topics**
	Getting top 100 related topics that repeated for specific search results

* **Contributors by gender**
	Displaying the audience demographic who engaged with the filtered hashtag, 	user mention or keyword by showing percentages for each gender. 

* **Contributors by age**
Displaying audience by age to figure out the count for each age group who  engaged with the search filter. 
We have the following groups of age:
        ◦ 18-20
        ◦ 21-24
        ◦ 25-34
        ◦ 35-44
        ◦ 44-54
        ◦ 55- 64
        ◦ 65+

* **Audience dialect**
Showing percentages of the dialect for users who engaged with specific hashtags, users mentions or keyword.

* **Geolocation posts**
Displaying tweets on a map to figure out where is the places that talk more about specific topic. We can display markers or coloring the map in various colors to figure out the intensity of tweets per places.   

* **Post source**
This feature will allow the user to know the source of the tweet, whether the user user iphone, android, web, ipad, wordpress  or others.. 

* **Share of posts**
	This feature allows the user to know percentages of posts, how many posts are 	original, retweets or replies.



## User requirements to be reviewed and approved

![Initial, revised requiements](https://image.ibb.co/hzCTLp/Screenshot_from_2018_08_13_09_55_28.png)

