### Objectives
[1. Counting the frequency of words in the given input with MapReduce algorithm.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-2#1-counting-the-frequency-of-words-in-the-given-input-with-mapreduce-algorithm)<br>
[2. Counting the frequency of words in given text file that starts with letter ‘a’.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-2#2-counting-the-frequency-of-words-in-given-text-file-that-starts-with-letter-a)<br>
[3. Bonus Question: Determine the prime number in input and print number only once.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-2#3-bonus)<br>
#### Concept
1. We have [mapReduce](https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html) in Hadoop where mapReduce split input files into blocks. By splitting the input files it helps us to process vasts amounts of data in-parallel on large clusters. Usually mapReduce works in key-value pairs and it has Mappers to filter and transform the input data and Reducers to aggregate mappers output as described below in the image.<br>
[https://www.tutorialspoint.com/hadoop/hadoop_mapreduce.htm](https://www.tutorialspoint.com/hadoop/hadoop_mapreduce.htm)<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-2/Documentation/mapReduce.PNG)<br>
2. [Mapper](https://hadoop.apache.org/docs/r2.7.4/api/org/apache/hadoop/mapreduce/Mapper.html) process the input data and creates several small chunks of them.
3. [Reducer](https://hadoop.apache.org/docs/r2.8.0/api/org/apache/hadoop/mapred/Reducer.html) is the combinations of the shuffle and reduce stage. It produces new set of output, which will be stored in the HDFS
### 1. Counting the frequency of words in the given input with MapReduce algorithm
#### Source Code
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-2/Documentation/question-1.PNG)
#### Algorithm<br>
for every key:<br>
   we keep a variable called sum.<br>
   and sum is incremented if the key is repeated.<br>
   At last sum is written to a output file.<br>
#### Output
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-2/Documentation/question-1-output.PNG)
### 2. Counting the frequency of words in given text file that starts with letter ‘a’
#### Source Code
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-2/Documentation/question-2.PNG)
#### Algorithm
for every key:<br>
   we keep a variable called sum.<br>
   and sum is incremented if the key starts with 'a' and is repeated.<br>
   At last sum is written to a output file.<br>
#### Output
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-2/Documentation/question-2-output.PNG)
### 3. Bonus
#### Source Code
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-2/Documentation/question-3.PNG)
#### Algorithm
for every number:<br>
   for variable i in range 2, number/2:<br>
      if number is divisible i<br>
          then number is not a prime<br>
          break<br>
#### Output
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-2/Documentation/question-3-output.PNG)
### References
[1. http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html)<br>
[2. https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html](https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html)<br>
[3. https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/](https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/)<br>
[4. http://bradhedlund.com/2011/09/10/understanding-hadoop-clusters-and-the-network/](http://bradhedlund.com/2011/09/10/understanding-hadoop-clusters-and-the-network/)<br>