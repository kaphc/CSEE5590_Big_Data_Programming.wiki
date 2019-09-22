## Objectives
[INSTALLATION: Verifying Sqoop and MySQL installation](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#verifying-sqoop-and-mysql-installation)
1. [Use Sqoop to import and export mySQL Tables to HDFS.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#1use-sqoop-to-import-and-export-mysql-tables-to-hdfs)
2. [Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#2create-hive-tables-through-hql-script--use-sqoop-to-import-and-export-tables-to-relational-databases)
3. [Perform three queries from databases.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#3perform-three-queries-from-database)<br>
4. [References](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-5#references)
## Verifying Sqoop and MySQL installation
## 1. Sqoop Verification<br>
```
[cloudera@quickstart ~]$ sudo service mysqld start
[cloudera@quickstart ~]$ myql -uroot -pcloudera
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/00.PNG)
## 2. MySQL Verification<br>
```
[cloudera@quickstart ~]$ sqoop-version
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/01.PNG)
## 1. Use Sqoop to import and export mySQL Tables to HDFS.
## Import MySQL tables into HDFS: Create a new table and import it to HDFS using sqoop.
## Step 1: List databases already in MySQL:
```
mysql> show databases;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/02.PNG)
## Step 2: Create a new database named ICP_5:
```
mysql> create database ICP_5;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/03.PNG)
## Step 3: Set the created database as your current database:
```
mysql> use ICP_5;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/04.PNG)
## Step 4: Create a new table called student:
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
## Step 5: Insert some data into the student table:
NOTE: you will get error if you repeat the studentId because studentId is the primary key and it can't be null.
```
mysql> insert into student values(1,'Albert','PHY',2.9,100);
mysql> insert into student values(2,'David','CS',3.3,100);
mysql> insert into student values(3,'Tom','CS',3.23,101);
mysql> insert into student values(4,'Jerry','CHEM',3.74,102);
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/11.PNG)
## Step 6: Print the table and make sure the values are inserted:
```
mysql> select * from student;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/12.PNG)
## Step 7: We have our table in mysql and now, we need to push it to the hdfs using [sqoop](https://sqoop.apache.org/) :
```
[cloudera@quickstart ~]$ sqoop import -- connect jdbc:mysql://localhost/ICP_5 
--username root --password cloudera 
--table student --m 1
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/13.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/14.PNG)
## Step 8: Check in the pushed folder in hdfs:
```
[cloudera@quickstart ~]$ hadoop fs -ls
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/15.PNG)
```
[cloudera@quickstart ~]$ hadoop fs -ls student/
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/16.PNG)
## Step 9: Print the content inside the pushed file: 
```
[cloudera@quickstart ~]$ hadoop fs -cat student/*
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/17.PNG)
## Export tables in HDFS to MySQL: Create a new table and export data in HDFS into MySQL using sqoop.
## Step 10: Create a new table called student_exported_from_hadoop: 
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
## Step 11: Export data from HDFS into MySQL:
```
[cloudera@quickstart ~]$ sqoop export -- connect jdbc:mysql://localhost/ICP_5 
--username root --password cloudera 
--table student_exported_from_hadoop --m 1
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/19.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/110.PNG)
## Step 12: Verify whether the hdfs data is successfully  exported to newly created table in MySQL:
```
mysql> use ICP_5;
mysql> show tables;
mysql> select * from student_exported_from_hadoop;
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/111.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/112.PNG)




## Step :
```
[cloudera@quickstart ~]$ hadoop fs -ls
```
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-5/Documentation/15.PNG)



## 2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
## 3. Perform three queries from database
## 4. References
1. [http://sqoop.apache.org/](http://sqoop.apache.org/)
2. [https://www.tutorialspoint.com/sqoop/index.htm](https://www.tutorialspoint.com/sqoop/index.htm)
3. [https://hortonworks.com/apache/sqoop/#section_1](https://hortonworks.com/apache/sqoop/#section_1)
