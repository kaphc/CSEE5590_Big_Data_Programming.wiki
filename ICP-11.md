## Table of Contents:
* #### [Spark Streaming using Log File Generator:](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-11#spark-streaming-using-log-file-generator-1)<br>
Spark Streaming using log file generator. Use the instructions in the slides
* #### [Spark Streaming for TCP Socket:](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-11#spark-streaming-for-tcp-socket) <br>
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
* #### [**Bonus:** Spark Streaming for Character Frequency using TCP Socket](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-11#bonus-spark-streaming-for-character-frequency-using-tcp-socket-1)
## Spark Streaming using Log File Generator
## a. Log File Generator
#### Step-1: Importing necessary libraries.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/1.PNG)
#### Step-2: Creating log files from "lorem.txt.txt" and write them into logs folder.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/2.PNG)
#### Step-3: Output of logs folder.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/3.PNG)
## b. Spark Streaming from Log Files.
#### Step-1: Importing necessary libraries.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/5.PNG)
#### Step-2: Creating spark context and spark streaming context.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/6.PNG)
#### Step-3: Reading the log files from the "logs" folder to spark streaming context.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/7.PNG)
#### Step-4: Splitting each line by " " and map the split words as (x,1) and finally reduce all the map and keys by adding them.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/8.PNG)
#### Step-5: Printing the reduced data.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/9.PNG)
#### Step-6: Output of the above code.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/10.PNG)
## Spark Streaming for TCP Socket
## a. Creating TCP streaming
#### Step-1: Importing necessary libraries.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/11.PNG)
#### Step-2: Setting up the TCP connection on port number "5555".
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/12.PNG)
#### Step-3: Reading "lorem.txt.txt" and sending the read data into TCP connection.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/13.PNG)
## b. Creating TCP streaming
#### Step-1: Importing necessary libraries.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/14.PNG)
#### Step-2: Creating spark context and spark streaming context. Listening to port number "5555".
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/15.PNG)
#### Step-3: 
* Using flatMap -> Split each word by " ".
* Using map -> make it to (word,1).
* Using reduceByKey -> x, y: x+y. 
* Using map -> Each word to len(word), word
* Using groupByKey -> mapValues(list)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/16.PNG)
## **Bonus:** Spark Streaming for Character Frequency using TCP Socket
#### Step-1: Importing necessary libraries.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/17.PNG)
#### Step-2: Creating spark context and spark streaming context. 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/18.PNG)
#### Step-3: Reading the log files from the "logs" folder to spark streaming context.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/19.PNG)
#### Step-4: 
* Using flatMap -> Split each word by " ".
* Using map -> Each word to len(word), word
* Using groupByKey -> mapValues(list)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/20.PNG)
#### Step-5: Printing the reduced data.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/21.PNG)
#### Step-6: Output of the above code.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-11/documentation/22.PNG)
