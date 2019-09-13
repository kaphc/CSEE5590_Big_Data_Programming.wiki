### Objectives<br>
1. Virtual box and Cloudera installation<br>
2. Use the given dataset<br>
3. Load it in Hadoop hdfs<br>
4. Use the second file<br>
5. Append it to the first file<br>
6. Visualize file with Hue<br>
7. View the first and last lines(approximately 5) of a merged dataset using appropriate hdfs commands.<br>
8. Create a new text file and load it into hdfs and try to append all three datasets.<br>
### Cloudera Installation
#### Cloudera<br>
1. A software platform for data engineering,datawarehousing,machinelearning and analytics that runs in the cloud or on premises.<br>
2. Cloudera started as a hybrid open-source Apache Hadoop distribution, CDH(ClouderaDistributionIncludingApacheHadoop), that targeted enterprise-classdeployments of that technology.<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-1/Documentation/01.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-1/Documentation/02.PNG)
### Loading and Appending Files<br>
#### [cloudera@quickstart ~]$ hadoop fs -mkdir /user/cloudera/bdp/icp1<br>
Creating a directory in Hadoop<br>
#### [cloudera@quickstart ~]$ hadoop fs -ls /user/cloudera/bdp/icp1<br>
Listing the files in a directory, no files present.<br>
#### [cloudera@quickstart ~]$ hadoop fs -put word_list.txt /user/cloudera/bdp/icp1<br>
Putting the file from local system to the Hadoop ICP1 folder.<br>
#### [cloudera@quickstart ~]$ hadoop fs -ls ltr /user/cloudera/bdp/icp1<br>
Listing the files in a directory, one file present.<br>
#### [cloudera@quickstart ~]$ hadoop fs -appendToFile shakespeare.txt /user/cloudera/bdp/icp1/word_list.txt<br>
Appending the shakespeare.txt file to the existing word_list.txt which is present in the Hadoop.<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-1/Documentation/1.png)
### Viewing output file HUE
#### Hue(Hadoop User Interface):
1. Hue is ano pen-source Web interface that supports Apache Hadoop and its ecosystem, licensed under the Apache v2 license.<br>
2. Hue is an open source Analytics Workbench for browsing, querying and visualizing data.<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-1/Documentation/2.png)