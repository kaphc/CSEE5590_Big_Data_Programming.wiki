## Objectives
**[1. INSTALLATION: Verifying Sqoop and MySQL installation](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#1-verifying-sqoop-and-mysql-installation)**<br>
To see commands alone -> [Click Here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Source/verfiying_sqoop_and_mysql_installation.txt)<br>
**[2. Use Sqoop to import and export mySQL Tables to HDFS.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#2-use-sqoop-to-import-and-export-mysql-tables-to-hdfs)**<br>
To see commands alone -> [Click Here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Source/question1.txt)<br>
**[3. Create Hive Tables, Use Sqoop to import and export tables to Relational Databases.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#3-create-hive-tables-use-sqoop-to-import-and-export-tables-to-relational-databases)**<br>
To see commands alone -> [Click Here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Source/question2.txt)<br>
**[4. Perform three queries from databases.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#4-perform-three-queries-from-database)**<br>
To see commands alone -> [Click Here](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Source/question3.txt)<br>
**[5. References](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#5-references)**<br>
## 1. Verifying Sqoop and MySQL installation
#### 1. Sqoop Verification<br>
```
[cloudera@quickstart ~]$ sudo service mysqld start
[cloudera@quickstart ~]$ myql -uroot -pcloudera
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/00.PNG)
#### 2. MySQL Verification<br>
```
[cloudera@quickstart ~]$ sqoop-version
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/01.PNG)
## 1. Use Sqoop to import and export mySQL Tables to HDFS.
#### Import MySQL tables into HDFS: Create a new table and import it to HDFS using sqoop.
#### Step 1: List databases already in MySQL:
```
mysql> show databases;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/02.PNG)
#### Step 2: Create a new database named ICP_5:
```
mysql> create database ICP_5;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/03.PNG)
#### Step 3: Set the created database as your current database:
```
mysql> use ICP_5;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/04.PNG)
#### Step 4: Create a new table called student:
``` 
mysql> create table student 
(studentId INT NOT NULL,
studentName VARCHAR(20),
major VARCHAR(20),
gpa FLOAT,
tutorId INT,
PRIMARY KEY(studentId)); 
``` 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/10.PNG)
#### Step 5: Insert some data into the student table:
NOTE: you will get error if you repeat the studentId because studentId is the primary key and it can't be null.
```
mysql> insert into student values(1,'Albert','PHY',2.9,100);
mysql> insert into student values(2,'David','CS',3.3,100);
mysql> insert into student values(3,'Tom','CS',3.23,101);
mysql> insert into student values(4,'Jerry','CHEM',3.74,102);
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/11.PNG)
#### Step 6: Print the table and make sure the values are inserted:
```
mysql> select * from student;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/12.PNG)
#### Step 7: We have our table in mysql and now, we need to push it to the hdfs using [sqoop](https://sqoop.apache.org/) :
```
[cloudera@quickstart ~]$ sqoop import -- connect jdbc:mysql://localhost/ICP_5 
--username root --password cloudera 
--table student --m 1
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/13.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/14.PNG)
#### Step 8: Check in the pushed folder in hdfs:
```
[cloudera@quickstart ~]$ hadoop fs -ls
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/15.PNG)
```
[cloudera@quickstart ~]$ hadoop fs -ls student/
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/16.PNG)
#### Step 9: Print the content inside the pushed file: 
```
[cloudera@quickstart ~]$ hadoop fs -cat student/*
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/17.PNG)
#### Export tables in HDFS to MySQL: Create a new table and export data in HDFS into MySQL using sqoop.
#### Step 10: Create a new table called student_exported_from_hadoop: 
```
mysql> use ICP_5;
mysql> create table student_exported_from_hadoop
(studentId INT NOT NULL,
studentName VARCHAR(20),
major VARCHAR(20),
gpa FLOAT,
tutorId INT,
PRIMARY KEY(studentId)); 
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/18.PNG)
#### Step 11: Export data from HDFS into MySQL:
```
[cloudera@quickstart ~]$ sqoop export -- connect jdbc:mysql://localhost/ICP_5 
--username root --password cloudera 
--table student_exported_from_hadoop --m 1
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/110.PNG)
#### Step 12: Verify whether the hdfs data is successfully  exported to newly created table in MySQL:
```
mysql> use ICP_5;
mysql> show tables;
mysql> select * from student_exported_from_hadoop;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/111.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/112.PNG)
## 3. Create Hive Tables, Use Sqoop to import and export tables to Relational Databases
#### Create a table in HIVE
#### Step 1: List existing tables in HIVE:
```
hive> show tables;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/201.PNG)
#### Step 2: Create a new table called stocks:
```
hive> create table stocks
(date STRING,
val1 FLOAT,
val2 FLOAT,
val3 FLOAT,
val4 FLOAT,
total FLOAT,
val5 FLOAT)
row format delimited fields terminated by ',' stored as textfile;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/204.PNG)
#### Step 3: Verify whether table has been created:
```
hive> show tables;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/205.PNG)
#### Step 4: Load data from local csv file to the created hive table:
```
hive> load data local inpath '/home/cloudera/Downloads/stocks.csv' into table stocks;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/206.PNG)
#### Step 5: Verify whether the data has been imported:
```
hive> select * from stocks limit 10;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/207.PNG)
#### Step 6: Verify the table inside HDFS:
```
[cloudera@quickstart ~]$ hadoop fs -ls /user/hive/warehouse/
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/208.PNG)
#### Create a table in MySQL
#### Step 7: Create a table in MySQL:
```
mysql> create table stocks
(date VARCHAR(100),
val1 FLOAT,
val2 FLOAT,
val3 FLOAT,
val4 FLOAT,
total FLOAT,
val5 FLOAT,
PRIMARY KEY(date));
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/209.PNG)
#### Export hive table into MySQL
#### Step 8: Export hive table into created MySQL table using [sqoop](https://sqoop.apache.org/):
```
[cloudera@quickstart ~]$ sqoop export -- connect jdbc:mysql://localhost/ICP_5 
--username root --password cloudera 
--table stocks --m 1 
--exported-dir /user/hive/warehouse/stocks
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/210.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/211.PNG)
#### Step 9: Verify the exported data from HDFS in MySQL:
```
mysql> select * from stocks limit 10;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/212.PNG)
## 4. Perform three queries from database
### Query-1: Statistics Queries:
#### What is Statistics?
Statistics is the discipline that concerns the collection, organization, displaying, analysis, interpretation and presentation of data. In applying statistics to a scientific, industrial, or social problem, it is conventional to begin with a statistical population or a statistical model to be studied.
#### Statistics Query Example: To select months where the standard deviation of stocks are less than 1.5M.
```
SELECT month, 
       standard_deviation 
FROM   (SELECT Substr(date, 1, 7) AS month, 
               Stddev(total)      AS standard_deviation 
        FROM   stocks 
        GROUP  BY Substr(date, 1, 7)) AS grouped_table 
WHERE  standard_deviation < 1500000; 
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/q1.PNG)
### Query-2: WordCount Queries:
#### What are WordCount Queries?
If you want to get the number of words in a column like:
1. count the length of the column
2. count the spaces in column
#### WordCount Query Example: Find months in the year between 1984 and 1986 where several stocks in that month are not recorded for all the days.
```
SELECT month, 
       month_count 
FROM   ( 
                SELECT   Substr(date, 1, 7) AS MONTH, 
                         Count(total)       AS month_count 
                FROM     stocks 
                WHERE    Substr(date, 1, 4) BETWEEN 1984 AND      1986 
                GROUP BY Substr(date, 1, 7)) AS filtered_table 
WHERE  (( 
                     Substr(month, 6, 7) = 01 
                            || Substr(month, 6, 7) = 03 
                            || Substr(month, 6, 7) = 05 
                            || Substr(month, 6, 7) = 07 
                            || Substr(month, 6, 7) = 08 
                            || Substr(month, 6, 7) = 10 
                            || Substr(month, 6, 7) = 12) && month_count < 31) 
              || ((Substr(month, 6, 7) = 02 
              || Substr(month, 6, 7) = 04 
              || Substr(month, 6, 7) = 06 
              || Substr(month, 6, 7) = 09 
              || Substr(month, 6, 7) = 11) && month_count < 30) ;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/q2.PNG)
### Query-3: Identifying Pattern Queries:
#### What are Identifying Pattern Queries?
SQL pattern matching allows you to search for patterns in data if you don't know the exact word or phrase you are seeking. This kind of SQL query uses wildcard characters to match a pattern, rather than specifying it exactly. For example, you can use the wildcard "C%" to match any string beginning with a capital C.
#### Identifying Pattern Query Example: To find years in the 21st century where the average of stocks is exactly 10M.
```
SELECT year, 
       average 
FROM   (SELECT Substr(date, 1, 4) AS year, 
               Avg(total)         AS average 
        FROM   stocks 
        WHERE  date LIKE "20%" 
        GROUP  BY Substr(date, 1, 4)) AS filtered_table 
WHERE  average LIKE "10______.%"; 
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/q3.PNG)
## 5. References
1. [http://sqoop.apache.org/](http://sqoop.apache.org/)
2. [https://www.tutorialspoint.com/sqoop/index.htm](https://www.tutorialspoint.com/sqoop/index.htm)
3. [https://hortonworks.com/apache/sqoop/#section_1](https://hortonworks.com/apache/sqoop/#section_1)
