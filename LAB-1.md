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
[1. Objectives](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-1#objectives)<br>
[2. Approaches/Methods](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-1#approachesmethods)<br>
[3. Datasets](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-1#datasets)<br>
[4. Code Screenshots](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-1#code-screenshots)<br>
[5. Results/Output Screenshots](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-1#resultsoutput-screenshots)<br>
[6. Conclusion](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/LAB-1#conclusion)<br>


## Objectives:

* ### Question-1: Use Case: Hadoop Map-Reduce Algorithm: <br>
**Finding  Facebook  common  friends:** Facebook  has an archive  of  friends  (Consider that if "A" is a friend of "B", that means "B" is a friend of "A"). Assume disk space is not a constraint because they execute potentially thousands of requests everyday.  They want  to  do the calculations beforehand so that the processing time for the future requests will be significantly decreased.  One  of the most common  processing demand  is  the feature that shows number of mutual friends.  When  you  look at  somebody's profile, you see the list for the mutual friends. We will be using the Map-Reduce algorithm so that we will have the data for mutual friends at the beginning of each day and have the results ready. Afterwards, it's just a rapid search.

* ### Question-2: Use Case: Use Map-Reduce algorithm to analyze You Tube data set given.<br>
**Task 1:** Determine the top 5 categories that has the maximum number of videos.<br>
**Task 2:** Determine the top 10 high-rated videos on You tube.<br>

* ### Question-3: Use Case: Hive and Solr<br>
**1. Hive Usecase**<br>
a. Create a new Hive Table and also include Complex Data Types.<br>
b. Use built-in functions from Hive.<br>
c. Perform 10 queries on the dataset.<br>
**2. Solr Usecase**<br>
a. Create a new Solr Collection.<br>
b. Perform 10 queries on the created collection.<br>
c. Record the execution time for the created 10 queries.<br>


## Approaches/Methods:

* ### Question 1 & 2:<br>
Map-Reduce algorithm is very advantageous when it comes to process extensive numbers of lines of data. It splits input task into littler and reasonable sub-assignments to manage them in parallel. Map-Reduce algorithm basically sends the processing node to where the data stands.<br>

**Map-Reduce Process Consists of 3 Stages:**<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-04-mapreduce-algorithm.png)<br>

**1) Map Stage**<br>
Map Function is the initial phase in MapReduce Algorithm. 
At Map stage will take a shot at key and value sets as ianput. <br>
A list of data is given to mapper class called mapper
**Splitting** - Takes input dataset and divide the input dataset into small groups.<br>
**Mapping** - Takes the splitted dataset and perform required computation or action on each of them. <br>

**OUTPUT:** set of key and value pairs as <Key, Value>.<br>

![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-06-mapreduce-algorithm.png)

**2) Sort & Shuffle Stage**<br>
Shuffle and Sort is the second phase in MapReduce Algorithm. <br>
This Shuffle and Sort is also called as “Combine Function”<br>
The output from the mapper class is taken as input and sort and shuffle them. <br>
**Merging** - Find and merge all key and value pairs which all have same key.<br>
**Sorting** - Sort all of the key and value pairs by keys.<br>

**OUTPUT:** group of key and value pairs as <Key, List<Value>><br>

![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-07-mapreduce-algorithm.png)

**3) Reduce Stage**<br>
Reducer is the final stage in MapReduce Algorithm.<br>
Takes list of sorted pairs of <Key, List<Value>><br>
After finishing the reducer part the cluster collects the data and send the data back to hadoop server.<br>

**OUTPUT:** Result as <Key, Value><br>

![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-08-mapreduce-algorithm.png)

* ### Question 3:<br>

1. Hive Usecase<br>
* Create a new table in hive.<br>
* Use built-in hive functions.<br>
* Create 10 queries<br>
2. Solr Usecase<br>
* Create a new Solr Collection.<br>
* Make 10 queries.<br>
* Record execution time for the queries.<br>


## Datasets:
* For Question-1: [Facebook Dataset-1](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/data/question-1/facebook_mutual_friends_dataset_1.txt), [Facebook Dataset - 2](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/data/question-1/facebook_mutual_friends_2.txt)<br>
* For Question-2: [Youtube Dataset-before pre-processing](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/data/question-2/youtubedata.csv),
[Youtube Dataset-after pre-processing](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/data/question-2/youtubedata.txt)<br>
* For Question-3: [Zomato Dataset](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/data/question-3/zomato.csv)<br>


## Code Screenshots:
* ### Question-1:
#### Map Reduce Diagram:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-1.png)
#### 1. Mapper (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-1/FacebookMutualFriends.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-01-mapper.PNG)
#### 2. Reducer (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-1/FacebookMutualFriends.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-02-reducer.PNG)
#### 3. Main Class (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-1/FacebookMutualFriends.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-03-main-class.PNG)

* ### Question-2:
#### Part-1
#### 1. Mapper (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-2/top5cata.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-1.PNG)
#### 2. Reducer (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-2/top5cata.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-2.PNG)
#### 3. Main Class (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-2/top5cata.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-3.PNG)

#### Part-2
#### 1. Mapper (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-2/videoRating.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-4.PNG)
#### 2. Reducer (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-2/videoRating.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-5.PNG)
#### 3. Main Class (To see the code -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Source/code/question-2/videoRating.java))
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-6.PNG)

* ### Question-3:
#### Part-1
#### Start Hive and Create a new table called Zomato.
#### Command: create table Zomato (restaurant_id INT, restaurant_name STRING, restaurant_location STRUCT<country_code:SMALLINT, city:STRING, address:STRING, locality:STRING, locality_verbose: STRING, longitude: FLOAT, latitude: FLOAT>, cuisines array<STRING>, average_cost INT, currency STRING, table_booking BOOLEAN, online_delivery BOOLEAN, delivery_now BOOLEAN, order_me BOOLEAN, price_range TINYINT, aggregate_rating FLOAT, rating_color STRING, rating_text STRING) row format delimited fields terminated by ',' collection items terminated by '$' stored as textfile;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/1.PNG)<br>
#### Load the csv file into the created table.
#### Command: load data local inpath '/home/cloudera/Downloads/zomato.csv' into table zomato;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/2.PNG)<br>
#### To verify the data insertion.
#### Command: select * from zomato limit 3;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/3.PNG)<br>
#### To describe the created table.
#### Command: select restaurant_location.city, count(*) from zomato group by restaurant_location.city;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/4.PNG)<br>

#### Part-2
#### Data Insertion in solr.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/15.PNG)

## Results/Output Screenshots:

* ### Question-1:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-o1.PNG)<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q1-o2.PNG)<br>

* ### Question-2:
### Part-1
#### Command: Hadoop jar top5.jar youtubedata.txt output1<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-o1.PNG)<br>
#### Command: Hadoop fs -cat /output1/part-r-00000|sort -n -k2 -r|head -n<br> 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-o2.PNG)<br>

### Part-2
#### Command: Hadoop jar top10.jar youtubedata.txt output2<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-o1.PNG)<br>
#### Command: Hadoop fs -cat output2/part-r-00000 |sort -n -k2 -r|head -n10<br> 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/q2-o2.PNG)<br>

#### Explaination
#### **Hadoop fs -cat /output1/part-r-00000 **
* fs: specify an operation related to Hadoop
* -cat: use to view the content
* /output1/part-r-00000 : directory to the output file stored
#### **sort -n -k2 -r|head -n **
* sort: sort the data
* -n: sort by numerically
* -k2: second column
* -r : recursive operation 
* head -n5 : take the first 5 values after sorting.

* ### Question-3:
### Part-1
#### Query-1: Find number of restaurants in each city.
#### Command: select restaurant_location.city, count(*) from zomato group by restaurant_location.city;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/5.PNG)
#### Query-2: Print restaurant names from chennai.
#### Command: select restaurant_name, restaurant_location.city from zomato where upper(restaurant_location.city) like "%CHENNAI%";
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/6.PNG)
#### Query-3: Concat restaurant name with address, latitude, and longitude.
#### Command: select concat(restaurant_name,"   -    ", restaurant_location.city,":",restaurant_location.address,":",restaurant_location.longitude,":",restaurant_ ocation.latitude) from zomato limit 10;

![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/7.PNG)
#### Query-4: To print size of cuisines with number of restaurants with that cuisines.
#### Command: select size(cuisines), count(*) from zomato group by size(cuisines);
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/8.PNG)
#### Query-5: Creating a new views in a database can hide personal information and users who have access to the view will not be able to view other hidden messages.
#### Command: create view if not exists zomato_filtered as select restaurant_id, restaurant_name, price_range, currency, table_booking from zomato;
#### select * from zomato_filtered limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/9.PNG)
#### Query-6: Categorize the restaurants by their rating as "Good", "Average", "Bad", and "Very Bad".
#### Command: select restaurant_name, case when aggregate_rating > 4 then 'Good' when aggregate_rating > 3 then 'Average' when aggregate_rating > 2 then 'Bad' when aggregate_rating > 0 then 'Very Bad' else 'N/A' end as rating from zomato limit 20;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/10.PNG)
#### Query-7: To print restaurants with highest prices and bad rating.
#### Command: select restaurant_id, restaurant_name, price_range, rating_text from zomato where price_range >= '4' and rating_text = 'Poor';
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/11.PNG)
#### Query-8: To count number of restaurants using dollars as their currency.
#### Command: select count(restaurant_id) from zomato where currency like "%$%";
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/12.PNG)
#### Query-9: To find restaurants with two or more locations.
#### Command: select restaurant_name, count from (select count(restaurant_id) as count, restaurant_name from zomato group by restaurant_name) as filtered_table  where count>1 limit 20;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/13.PNG)
#### Query-10: To print restaurant with best customer satisfaction.
#### Command: select restaurant_id, restaurant_name, price_range, rating_text from zomato where table_booking = True and online_delivery = True and delivery_now = True and rating_text = 'Excellent';
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/14.PNG)

### Part-2
#### Query-1: To print names where color is blue from top 1000 records and print them in asc order of name and in json.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/16.PNG)
#### Query-2: Print name, gender and color from the table and print them as csv, in desc order of name and select from top 100 records.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/17.PNG)
#### Query-3: Select name, height and gender as csv from top 10000 records where height is between 200 and 400 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/18.PNG)
#### Query-4: To print name, color, height and gender as json where height is exactly equal to 180.0.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/19.PNG)
#### Query-5: To do proximity search on words "Captain" and "Marvel" and print name, color from top 500 records.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/20.PNG)
#### Query-6: To print all the records from 0 to 1000 where name is "Captain Marvel" and color is "blue" (using AND operator). Print as csv.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/21.PNG)
#### Query-7: Boost queries: To find publisher as Marvel and alignment is good. Print in asc order of name and in json.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/22.PNG)
#### Query-8: To do fuzzy search on the word "Captian" and print in asc of name and in json.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/23.PNG)
#### Query-9: To do proximity search on the words "Captain" and "Marvel" with distance as 2. Print in csv format and asc order of name.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/24.PNG)
#### Query-10: To find number of Males.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/25.PNG)<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/LAB-1/Documentation/26.PNG)<br>


## Conclusion
In this Lab Assignment we were able to revise ICP-1 to ICP-7 from module-1. This lab assignment made us to understand Hive, Solr and MapReduce concepts.