### Objectives
To see queries alone -> [click here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/tree/master/ICP-4/Source/queries)
1. [Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-4#1-create-hive-tables-and-perform-queries-for-use-case-based-on-petrol-data-see-the-slides-for-details)<br>
Dataset: [https://umkc.app.box.com/s/7umnwj8u6rhtmegrqg13vgf1qs4qdtw0](https://umkc.app.box.com/s/7umnwj8u6rhtmegrqg13vgf1qs4qdtw0)<br>
2. [Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-4#2-create-hive-tables-and-perform-queries-for-use-case-based-on-olympics-data-see-the-slides-for-details)<br>
Dataset: [https://umkc.box.com/s/f918eea7k6mw6h7qiwj4b8im97c6hy84
](https://umkc.box.com/s/f918eea7k6mw6h7qiwj4b8im97c6hy84
)<br>
3. [Create Hive Tables and Perform Queries for Use Case based on Movielens dataset which has 3 datasets as movies, users and ratings.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-4#3-perform-the-following-tasks)<br>
Dataset: [https://umkc.app.box.com/s/m3i7oabkj00boxuiskv5d4aoklh85w3x](https://umkc.app.box.com/s/m3i7oabkj00boxuiskv5d4aoklh85w3x)<br>
4. [BONUS Question](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-4#bonus)
5. [References](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-4#references)
### 1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.<br>
#### Step 1: Dataset used: Petrol.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/1.PNG)
#### Step 2: Start hive from command shell.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/2.PNG)
#### Step 3: Create table using the following command:<br>    
#### create table petrol (distributer_id STRING, distributer_name STRING, amt_IN STRING, amt_OUT STRING, vol_IN INT, vol_OUT INT, year INT) row format delimited fields terminated by ',' stored as textfile;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/3.PNG)
#### Step 4: To verify table has been created.<br>
#### show tables;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/0.PNG)
#### Step 5: Load petrol data into the created table using the following command:<br>
#### load data local inpath '/home/cloudera/Downloads/ICP-4/petrol.txt' into table petrol;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/4.PNG)
#### Step 6: To verify whether data has been loaded.<br>
#### select * from petrol limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/00.PNG)
#### Step 7: Executing queries: 
#### 1) In real life what is the total amount  of petrol in volume  sold by every distributor?
#### select distributer_name, sum(vol_OUT) from petrol group by distributer_name;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/5.PNG)
#### 2) Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
#### select distributer_id, vol_OUT from petrol order by vol_OUT desc limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/6.PNG)
#### 3) Find real life 10 distributor name who sold petrol in the least amount.
#### select distributer_id, vol_OUT from petrol order by vol_OUT limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/7.PNG)
#### 4) List all distributors who have 400 as difference, along with the year and the difference which they have in that year.
#### select distributer_name, year from petrol where (vol_in - vol_out)>400;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/8.PNG)
### 2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.<br>
#### Step 1: Dataset used: Petrol.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/9.PNG)
#### Step 2: Start hive from command shell.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/2.PNG)
#### Step 3: Create table using the following command:<br>
#### create table olymbic (athelete STRING, age INT, country STRING, year STRING, closing STRING, sport STRING, gold INT, silver INT, bronze INT, total INT) row format delimited fields terminated by '\t' stored as textfile;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/10.PNG)
#### Step 4: To verify table has been created.<br>
#### show tables;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/12.PNG)
#### Step 5: Load petrol data into the created table using the following command:<br>
#### load data local inpath '/home/cloudera/Downloads/ICP-4/petrol.txt' into table petrol;  
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/11.PNG)
#### Step 6: To verify whether data has been loaded.<br>
#### select * from olymbic limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/13.PNG)
#### Step 7: Executing queries: 
#### 1)  Using the dataset list the total number of medals won by each country in swimming.
#### select country, sum(total) from olymbic where sport="Swimming" group by country;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/14.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/15.PNG)
#### 2) Display real life number of medals India won year wise.select year,SUM(total) from olympicwhere country = “India” GROUP BY year
#### select country, sum(total) from olymbic where sport="Swimming" group by country;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/16.PNG)
#### 3) Find the total number of medals each country won display the name along with total medals.
#### select country, sum(total) from olymbic group by country;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/17.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/18.PNG)
#### 4) Find the real life number of gold medals each country won.select country,SUM(gold) from olympic GROUP BY country;
#### select country, sum(gold) from olymbic group by country;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/20.PNG)
#### 5) Find the real life number of gold medals each country won.select country,SUM(gold) from olympic GROUP BY country;
#### select distinct(country), year from olymbic where total>0 and sport="Shooting" order by year;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/20.PNG)
#### 5) Which country got medals for Shooting, year wise classification?
#### select distinct(country), year from olymbic where total>0 and sport="Shooting" group by year;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/21.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/22.PNG)
### 3. Perform the following tasks:<br>
#### Step 1: Dataset used: movies.csv, ratings.csv, and users.txt
#### Step 2: Start hive from command shell.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/2.PNG)
#### Step 3: Create table using the following command:<br>
#### create table movies (movieId INT, title STRING, genres STRING) row format delimited fields terminated by ',' stored as textfile;
#### create table ratings (userId INT, movieId INT, rating INT, timestamp INT) row format delimited fields terminated by ',' stored as textfile;
#### create table users (user_id INT, gender STRING, occupation INT, zip_code INT) row format delimited fields terminated by ',' stored as textfile;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/23.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/24.PNG)
#### Step 4: To verify table has been created.<br>
#### show tables;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/25.PNG)
#### Step 5: Load data into the created table using the following command:<br>
#### load data local inpath '/home/cloudera/Downloads/ICP-4/users.txt' into table users;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/26.PNG)
#### Step 6: To verify whether data has been loaded.<br>
#### select * from movies limit 10;
#### select * from ratings limit 10;
#### select * from users limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/27.PNG)
#### Step 7: Executing queries: 
#### 1)  List all movies with genre of movie is “Action” and “Drama”.
#### select title from movies where genres like "%Action%" and genres like "%Drama%";
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/28.PNG)
#### 2) List movie ids of all movies with rating equal to 5.
#### select movieId, rating from ratings where rating=5 limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/29.PNG)
#### 3) Find top 11 average rated "Action" movies with descending order of rating.
#### select * from (select movies.movieId, Avg(ratings.rating) as average from movies, ratings where movies.movieId = ratings.movieId and movies.genres like "%Action%" group by movies.movieId) as d order by average desc limit 11;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/30.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/31.PNG)
## BONUS
#### List all the movies with its genre where the movie genre is Action or Drama and the average movie rating is in between 4.4 -4.9 and only the male users rate the movie.
#### select * from (select title,avg(rating) as average from movies,ratings,users where ratings.userId=users.user_id and users.gender='M' and movies.movieId=ratings.movieId and (genres like '%Action%' or genres like '%Drama%') group by title) as filtered where filtered.average between 4.4 AND 4.9 order by filtered.average desc;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/32.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/33.PNG)
### References
1. Hadoop 2009: [http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs](http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs)
2. Facebook Data Team: [http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation](http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation)
3. Hive  Examples: [https://umkc.box.com/s/1dcugk08caqzitgqvrthiqe5n6sgznd5](https://umkc.box.com/s/1dcugk08caqzitgqvrthiqe5n6sgznd5)