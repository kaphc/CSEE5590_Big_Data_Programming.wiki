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
a.Perform Page Rank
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
### Question-4: Spark Graphx Task:

## 3. Datasets
### Question-1: Discovering Facebook basic companions: 
### Question-2: Spark Data Frames:
### Question-3: Spark Streaming TaskPerform:
### Question-4: Spark Graphx Task:

## 4. Code Screenshots
### Question-1: Discovering Facebook basic companions: 
### Question-2: Spark Data Frames:
### Question-3: Spark Streaming TaskPerform:
### Question-4: Spark Graphx Task:

## 5. Results/Output Screenshots
### Question-1: Discovering Facebook basic companions: 
### Question-2: Spark Data Frames:
### Question-3: Spark Streaming TaskPerform:
### Question-4: Spark Graphx Task:

## 6. Conclusion