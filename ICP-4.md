### Objectives
1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.<br>
Dataset: [https://umkc.app.box.com/s/7umnwj8u6rhtmegrqg13vgf1qs4qdtw0](https://umkc.app.box.com/s/7umnwj8u6rhtmegrqg13vgf1qs4qdtw0)<br>
2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.<br>
Dataset: [https://umkc.box.com/s/f918eea7k6mw6h7qiwj4b8im97c6hy84
](https://umkc.box.com/s/f918eea7k6mw6h7qiwj4b8im97c6hy84
)<br>
3. Create Hive Tables and Perform Queries for Use Case based on Movielens dataset which has 3 datasets as movies, users and ratings.<br>
Dataset: [https://umkc.app.box.com/s/m3i7oabkj00boxuiskv5d4aoklh85w3x](https://umkc.app.box.com/s/m3i7oabkj00boxuiskv5d4aoklh85w3x)<br>
### 1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.<br>
#### Step 1: Dataset used: Petrol.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/1.PNG)
#### Step 2: Start hive from command shell.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/2.PNG)
#### Step 3: Create table using the following command:<br>
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/3.PNG)
#### Step 4: To verify table has been created.<br>
show tables;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/0.PNG)
#### Step 5: Load petrol data into the created table using the following command:<br>
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/4.PNG)
#### Step 6: To verify whether data has been loaded.<br>
select * from petrol limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/00.PNG)
#### Step 7: Executing queries: 
#### 1) In real life what is the total amount  of petrol in volume  sold by every distributor?
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/5.PNG)
#### 2) Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/6.PNG)
#### 3) Find real life 10 distributor name who sold petrol in the least amount.
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/7.PNG)
#### 4) List all distributors who have 400 as difference, along with the year and the difference which they have in that year.
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/8.PNG)



### 2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.<br>
#### Step 1: Dataset used: Petrol.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/9.PNG)
#### Step 2: Start hive from command shell.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/2.PNG)
#### Step 3: Create table using the following command:<br>
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/10.PNG)
#### Step 4: To verify table has been created.<br>
show tables;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/12.PNG)
#### Step 5: Load petrol data into the created table using the following command:<br>
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/11.PNG)
#### Step 6: To verify whether data has been loaded.<br>
select * from olymbic limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/13.PNG)
#### Step 7: Executing queries: 
#### 1)  Using the dataset list the total number of medals won by each country in swimming.
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/14.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/15.PNG)
#### 2) Display real life number of medals India won year wise.select year,SUM(total) from olympicwhere country = “India” GROUP BY year
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/16.PNG)
#### 3) Find the total number of medals each country won display the name along with total medals.
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/17.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/18.PNG)
#### 4) Find the real life number of gold medals each country won.select country,SUM(gold) from olympic GROUP BY country;
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/20.PNG)
#### 4) Find the real life number of gold medals each country won.select country,SUM(gold) from olympic GROUP BY country;
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/20.PNG)
#### 5) Which country got medals for Shooting, year wise classification?
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/21.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/22.PNG)

### 3. Perform the following tasks:<br>
#### Step 1: Start hive from command shell.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/2.PNG)
#### Step 3: Create table using the following command:<br>
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/23.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/24.PNG)
#### Step 4: To verify table has been created.<br>
show tables;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/25.PNG)
#### Step 5: Load data into the created table using the following command:<br>
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/26.PNG)
#### Step 6: To verify whether data has been loaded.<br>
select * from movies limit 10;
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/13.PNG)
#### Step 7: Executing queries: 
#### 1)  Using the dataset list the total number of medals won by each country in swimming.
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/14.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/15.PNG)
#### 2) Display real life number of medals India won year wise.select year,SUM(total) from olympicwhere country = “India” GROUP BY year
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/16.PNG)
#### 3) Find the total number of medals each country won display the name along with total medals.
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/17.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/18.PNG)
#### 4) Find the real life number of gold medals each country won.select country,SUM(gold) from olympic GROUP BY country;
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/20.PNG)
#### 4) Find the real life number of gold medals each country won.select country,SUM(gold) from olympic GROUP BY country;
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/20.PNG)
#### 5) Which country got medals for Shooting, year wise classification?
=> fill
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/21.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-4/Documentation/22.PNG)

### References
1. Hadoop 2009: [http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs](http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs)
2. Facebook Data Team: [http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation](http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation)
3. Hive  Examples: [https://umkc.box.com/s/1dcugk08caqzitgqvrthiqe5n6sgznd5](https://umkc.box.com/s/1dcugk08caqzitgqvrthiqe5n6sgznd5)