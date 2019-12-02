## Contributors
#### Member 1
* Name     : Kavin Kumar Arumugam
* Class Id : 1
#### Member 2
* Name     : Alper Erel
* Class Id : 8
#### Member 3
* Name     : Jayden Tran 
* Class Id : 27

## Table of Contents:
[**1. Objectives:**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-2#1-objectives)<br>
[**2. Approaches/Methods**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-2#2-approachesmethods)<br>
[**3. Datasets**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-2#3-datasets)<br>
[**4. Code Screenshots**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-2#4-code-screenshots)<br>
[**5. Results/Output Screenshots**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-2#5-resultsoutput-screenshots)<br>
[**6. Conclusion**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-2#6-conclusion)<br>

## 1. Objectives
### Question-1: Discovering Facebook basic companions: 
Facebook has a rundown of companions (note that companions are a bi-directional thing on Facebook. In case I'm your companion, you're mine). They additionally have heaps of circle space and they serve a huge number of solicitations consistently. They have decided to pre-figure computations when they can to lessen the handling time of solicitations. One basic handling demand is the "You and Joe share 230 companions for all intents and purpose" include. At the point when you visit somebody's profile, you see a rundown of companions that you share for all intents and purpose. We're going to utilize MapReduce with the goal that we can compute everybody's regular companions once per day and store those outcomes. Later on,it's only a fast query. We have heaps of circle, it's modest.
### Question-2: Spark Data Frames:
a. Make a Spark DataFrame utilizing one of datasets and attempt to utilize all unique StructType.<br>
b. Perform 10 natural inquiries in Dataset (e.g.: design acknowledgment, subject dialog, most significant terms, and so forth.). Utilize your development to thoroughly consider of box. <br>
c. Play out any 5 inquiries in Spark RDD's and Spark Data Frames. Think about the outcomes.( for example Choosing no of times Brazil won the World Cup , Selecting the Argentina WorldCup measurements and so forth)<br>
### Question-3: Spark Streaming TaskPerform:
Word-Count on Twitter Streaming Data utilizing Spark.
### Question-4: Spark Graphx Task:
a.Perform Page Rank<br>
b.State significance of utilizing graphx on the picked dataset.

## 2. Approaches/Methods
### Question-1: Discovering Facebook basic companions: 
Map Reduce calculation is beneficial with regards to process broad quantities of lines of information. It parts input task into tinier and sensible sub-assignments to oversee them in parallel. Guide Reduce calculation essentially sends the handling hub to where the information stands.<br>

**Three Stages of Map Reduce:**<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-04-mapreduce-algorithm.png)<br>

**1) Map Stage**<br> 

Guide Function is the underlying stage in MapReduce Algorithm. 
At Map stage will tackle key and worth sets as info. <br> 
A rundown of information is given to mapper class called mapper 

**Splitting** - Takes input dataset and separate the info dataset into little groups.<br> 
**Mapping** - Takes the splitted dataset and perform required calculation or activity on every one of them. <br> 
**OUTPUT:** set of key and worth combines as <Key, Value>.<br>

![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-06-mapreduce-algorithm.png)

**2) Sort and Shuffle Stage**<br> 

Rearrange and Sort is the second stage in MapReduce Algorithm. <br> 
This Shuffle and Sort is additionally called as "Join Function"<br> 
The yield from the mapper class is taken as information and sort and mix them. <br> 

**Merging** - Find and union all key and worth sets which all have same key.<br> 
**Sorting** - Sort the entirety of the key and worth combines by keys.<br> 
**OUTPUT:** gathering of key and worth matches as <Key, List<Value>><br>

![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-07-mapreduce-algorithm.png)

**3) Reduce Stage**<br> 

Reducer is the last stage in MapReduce Algorithm.<br> 
Takes rundown of arranged sets of <Key, List<Value>><br> 
Subsequent to completing the reducer part the bunch gathers the information and send the information back to hadoop server.<br> 

**OUTPUT:** Result as <Key, Value><br>

![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-08-mapreduce-algorithm.png)
### Question-2: Spark Data Frames:
**DataFrame:**<br>
* A Data Frame is utilized for putting away information in tables. <br>
* It is proportionate to a table in a social database yet with more extravagant streamlining. <br>
* It is an information deliberation and space explicit language (DSL) appropriate to a structure and semi-organized information.<br>* It is an appropriated assortment of information as named section and column. <br>
* It has a grid like structure whose section might be various sorts (numeric, legitimate, factor, or character ).<br>
* we can say information outline has a two-dimensional exhibit like structure where every segment contains the estimation of one variable and line contains one lot of qualities for every segment. <br>
* It joins highlight of rundown and lattices. 

**RDD:**<br>
* RDD is the portrayal of a lot of records, permanent assortment of items with conveyed registering.<br>
* RDD is a huge assortment of information or RDD is a variety of reference for apportioned articles. <br>
* Every single dataset in RDD is consistently divided crosswise over numerous servers with the goal that they can be processed on various hubs of the group. <br>
* RDDs are flaw tolerant for example self-recouped/recomputed on account of disappointment. <br>
* The dataset could be information stacked remotely by the clients which can be as JSON document, CSV record, content document or database through JDBC with no particular information structure.<br>

### Question-3: Spark Streaming TaskPerform:
#### Twitter Streaming to TCP
* These days, information is developing and amassing quicker than at any other time. As of now, around 90% of all information produced in our reality was created distinctly over the most recent two years. Because of this stunning development rate, enormous information stages needed to embrace radical arrangements so as to keep up such immense volumes of information. 
* One of the fundamental wellsprings of information today are interpersonal organizations. Enable me to exhibit a genuine model: Dealing, examining and removing bits of knowledge from informal organization information continuously utilizing one of the most significant large information reverberation arrangements out there—Apache Spark, and Python.
* **Step-1:** In this progression, the best way to manufacture a straightforward customer that will get the tweets from Twitter API utilizing Python and passes them to the Spark Streaming occasion. 
Import the libraries that we'll use as underneath:
* **Step-2:** Furthermore, include the factors that will be utilized in OAuth for interfacing with Twitter as underneath.
* **Step-3:** Presently, we will make another capacity called get_tweets that will call the Twitter API URL and return the reaction for a surge of tweets. 
* **Step-4:** At that point, make a capacity that takes the reaction from the over one and concentrates the tweets' content from the entire tweets' JSON object. From that point forward, it sends each tweet to Spark Streaming occurrence (will be talked about later) through a TCP association. 
* **Step-5:** Presently, we'll make the primary part which will make the application have attachment associations that flash will interface with. We'll design the IP here to be localhost as all will run on a similar machine and the port 9009. At that point we'll call the get_tweets technique, which we made above, for getting the tweets from Twitter and pass its reaction alongside the attachment association with send_tweets_to_spark for sending the tweets to Spark.<br>
#### TCP to Spark Streaming
* **Step-1:** Setting Up Our Apache Spark Streaming Application. We should develop our Spark spilling application that will do ongoing handling for the approaching tweets, separate the hashtags from them, and compute what number of hashtags have been referenced. Initially, we need to make an occurrence of Spark Context sc, at that point we made the Streaming Context ssc from sc with a group interim two seconds that will do the change on all streams got like clockwork. Notice we have set the log level to ERROR so as to incapacitate a large portion of the logs that Spark composes. We characterized a checkpoint here so as to permit occasional RDD checkpointing; this is required to be utilized in our application, as we'll utilize stateful changes (will be talked about later in a similar area). At that point we characterize our fundamental DStream dataStream that will associate with the attachment server we made before on port 9009 and read the tweets from that port. Each record in the DStream will be a tweet.
* **Step-2:** Presently, we'll characterize our change rationale. First we'll part every one of the tweets into words and put them in words RDD. At that point we'll channel just hashtags from all words and guide them to combine of (hashtag, 1) and put them in hashtags RDD. At that point we have to figure how frequently the hashtag has been referenced. We can do that by utilizing the capacity reduceByKey. This capacity will figure how frequently the hashtag has been referenced per each clump, for example it will reset the includes in each cluster. For our situation, we have to compute the tallies over every one of the clusters, so we'll utilize another capacity called updateStateByKey, as this capacity enables you to keep up the province of RDD while refreshing it with new information. Thusly is called Stateful Transformation. Note that so as to utilize updateStateByKey, you must arrange a checkpoint, and that what we have done in the past advance.
* **Step-3:** The updateStateByKey accepts a capacity as a parameter called the update work. It runs on every thing in RDD and does the ideal rationale. For our situation, we've made an update work called aggregate_tags_count that will entirety all the new_values for each hashtag and add them to the total_sum that is the total over every one of the clumps and spare the information into tags_totals RDD. At that point we do handling on tags_totals RDD in each cluster so as to change over it to temp table utilizing Spark SQL Context and afterward play out a select articulation so as to recover the best ten hashtags with their tallies and put them into hashtag_counts_df information outline.

### Question-4: Spark Graphx Task:
GraphX broadens the Spark RDD with a Resilient Distributed Property Graph. 
The property diagram is a coordinated multigraph which can have numerous edges in parallel. Each edge and vertex has client characterized properties related with it. The parallel edges permit different connections between a similar vertices.

## 3. Datasets
### Question-1: Discovering Facebook basic companions: 
* To see the dataset -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/code/question-1/facebook_mutual_friends_dataset_1.txt) to see Facebook Friends Dataset.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/1.PNG)
### Question-2: Spark Data Frames:
* To see the dataset -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/code/question-2/WorldCups.csv) to see WorldCups Dataset.<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/2.PNG)
* To see the dataset -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/code/question-2/WorldCupsMatches.csv) to see WorldCupsMatches Dataset.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/3.PNG)
* To see the dataset -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/code/question-2/WorldCupsPlayers.csv) to see WorldCupsPlayers Dataset.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/4.PNG)

### Question-3: Spark Streaming TaskPerform:
We haven't used any specific dataset to perform Spark Streaming we did this from the Streaming Context.
### Question-4: Spark Graphx Task:
Used World Game Dataset
To see the dataset -> [click here](https://www.kaggle.com/anneloes/wordgame)

## 4. Code Screenshots
### Question-1: Discovering Facebook basic companions: 
#### Map Reduce Diagram:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-1.png)
#### 1. Mapper (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/code/question-1/FacebookMutualFriends.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-01-mapper.PNG)
#### 2. Reducer (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/code/question-1/FacebookMutualFriends.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-02-reducer.PNG)
#### 3. Main Class (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/code/question-1/FacebookMutualFriends.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-03-main-class.PNG)

### Question-2: Spark Data Frames:
#### Step-1: Importing Libraries:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/5.PNG)
#### Step-2: Creating Spark Session:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/6.PNG)
#### Step-3: Creating Spark Dataframe:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/7.PNG)
#### Step-4: Verifying Spark Dataframe:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/8.PNG)
#### Query-1: Renaming Column Names.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/9.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/10.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/11.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/12.PNG)
#### Query-2: Changing Datatypes of Dataframe.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/13.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/14.PNG)
#### Query-3: Select year from the dataframe.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/15.PNG) 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/16.PNG)
#### Query-4: Print number of matches where Czechoslovakia and Italy played for finals and semi-finals.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/17.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/18.PNG)
#### Query-5: Print top 10 matches played in the year of 2014 and 2013.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/20.PNG)
#### Query-6: Number of matches played in the year of 2014 and 2013.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/21.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/22.PNG)
#### Query-7: Number of matches played in each city.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/23.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/24.PNG)
#### Query-8: Maximum number of goals scored by the Home Team.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/25.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/26.PNG)
#### Query-9: Order by sum of away team goals.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/27.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/28.PNG)
#### Query-10: CrossTab on the columns Year, Home_Team and Stage.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/29.PNG) 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/30.PNG)
#### Creating SparkContext for WorldCups
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/31.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/32.PNG)
#### Changing the Schema
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/33.PNG)
#### Query-1: Order by goals scored by each country.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/34.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/35.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/36.PNG)
#### Query-2: Details of years starting from 2010.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/37.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/38.PNG)
#### Query-3: Select year, country and place where the place is third and order by year.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/39.PNG) 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/40.PNG)
#### Query-4: Max number of goals scored.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/41.PNG) 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/42.PNG)
#### Query-5: 2010 World cup statistics.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/43.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/44.PNG)

### Question-3: Spark Streaming TaskPerform:
#### Twitter Streaming to TCP:
#### Getting tweets from twitter streaming.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/45.PNG)
#### Sending tweets to Spark:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/46.PNG)
#### Streaming to TCP:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/47.PNG)
#### TCP to Spark Streaming:
#### Creating SparkContext and SparkStreamingContext:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/48.PNG)
#### Aggregating the tags count:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/49.PNG)
#### Getting SQL context instance:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/50.PNG)
#### Processing each RDD:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/51.PNG)

### Question-4: Spark Graphx Task:
#### Creating spark dataframe for world game.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/52.PNG)

## 5. Results/Output Screenshots
### Question-1: Discovering Facebook basic companions: 
![](https://raw.githubusercontent.com/kaphc/CSEE5590_Big_Data_Programming/master/LAB-1/Documentation/q1-o2.PNG)
### Question-2: Spark Data Frames:
RESULTS ARE SHOWN ABOVE
### Question-3: Spark Streaming TaskPerform:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/55.PNG)
### Question-4: Spark Graphx Task:
#### Page Rank Vertices.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/53.PNG)
#### Page Rank Edges.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-2/documentation/54.PNG)

## 6. Conclusion
In this Lab Assignment we were able to revise ICP-1 to ICP-7 from module-2. This lab assignment made us to understand
* Spark Programming with RDD and Dataframe and SQL
* Spark Streaming and Data Analysis
* Spark GraphX and Graph Analysis
* Spark GraphX Algorithms
