### Objectives
[Create a Map-Reduce Program to perform the task of matrix multiplication]()<br>
### Algorithm
#### 1. Concept:<br>
Let us say we have matrix A (pxq) and matrix B (qxr). A X B is summation of product of ith row in matrix A and ith column in matrix B.<br> 
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/01.PNG)<br>
#### 2. Mapper
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/02.PNG)<br>
a. First step is to map all the elements in the matrix. To do that we take the matrix name and row, column information as key. <br>
Format: (matrix name, row number, column number)<br>
b. Second step is to store the matrix value as key.<br>
Therefore key-value pair looks like this<br>
((matrix name, row number, column number), matrix value)<br>
Example: ((M, 0, 0), 1.0), ((M, 2, 1), 3.0)<br>
#### Mapper Code
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/1.PNG)<br>
#### 3. Reducer
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/03.PNG)
Coming to reducer part, this is where we are going to calculate the product matrix.<br>
a. before multiply the matrix we need to change the order because order might be changed and we also dont know what has to be multiplied with what.<br>
For Example: we have key-value pair like this for 3x2 and 2x3 matrices.<br>
((A,0,0),1.0); ((A,0,1),2.0); ((A,0,2),2.0); ((B,0,0),1.0); ((B,1,0),2.0);<br>
Now we dont what has to be multiplied.
b. so we change the matrix like this.<br>
((A,0,0),1.0); ((A,0,1),2.0); ((A,0,2),2.0); ((B,0,0),1.0); ((B,1,0),2.0); ((B,2,0),0.0);<br> 
is changed to<br>
((A,1),1.0); ((A,2),2.0); ((A,3),2.0); ((B,1),1.0); ((B,2),2.0); ((B,3),0.0);<br> 
c. Now we can multiply the value where key is same for A and B.<br>
#### Reducer Code
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/2.PNG)<br>
#### 4. Job and Configuration Setup
a. number of arguments should be exactly 2. one for input and one for output. if it is not of 2 then we can say it is error.<br>
b. configuration setup: set number of rows and number of columns in both the matrices to configuration.<br>
c. set job instance.<br>
d. set mapper class and reducer class.<br>
e. set input and output formats.<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/3.PNG)<br>
#### 5. Run by parameters
by setting configuration in run setup.<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/4.PNG)<br>
OUTPUT<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/5.PNG)<br>
#### 6. By creating jar file and using HDFS
a. create jar file<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/6.PNG)<br>
b. pushing the input file to HDFS.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/7.PNG)<br>
c. Run the jar file with hdfs file location as its parameter.
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/8.PNG)<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/9.PNG)<br>
OUTPUT:<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-3/Documentation/10.PNG)<br>