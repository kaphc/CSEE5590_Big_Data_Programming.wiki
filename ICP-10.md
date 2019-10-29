## Objectives:
### Part –1:
* [Import the dataset and create data frames directly on import.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#import-the-dataset-and-create-data-frames-directly-on-import)
* [Save data to file.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#save-data-to-file)
* [Check for Duplicate records in the dataset.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#check-for-duplicate-records-in-the-dataset)
* [Apply Union operation on the dataset and order the output by Country Name alphabetically.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#apply-union-operation-on-the-dataset-and-order-the-output-by-country-name-alphabetically)
* [Use Groupby Query based on treatment.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#use-groupby-query-based-on-treatment)
### Part –2:
* [Apply the basic queries related to Joins and aggregate functions (at least 2)](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#apply-the-basic-queries-related-to-joins-and-aggregate-functions-at-least-2)
* [Write a query to fetch 13th Row in the dataset.](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#apply-the-basic-queries-related-to-joins-and-aggregate-functions-at-least-2)
### Bonus Question:
* [Bonus Question:](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-10#bonus)
## Part-1
### Import the dataset and create data frames directly on import.
* Code:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/1.PNG)
* Output:<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/2.PNG)
### Save data to file.
* Code:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/3.PNG)
* Output:<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/4.PNG)
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/5.PNG)
### Check for Duplicate records in the dataset.
* Code:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/6.PNG)
* SQL Query: 
```
SELECT Age, Gender, comments, COUNT(*) 
FROM survey 
GROUP BY Timestamp, Age, Gender, comments 
HAVING COUNT(*) > 1
```
* Output:<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/7.PNG)
### Apply Union operation on the dataset and order the output by Country Name alphabetically.
* Code:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/8.PNG)
* SQL Query: 
```
SELECT * FROM femaleSurvey
UNION
SELECT * FROM maleSurvey
ORDER BY Country
```
* Output:<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/9.PNG)
### Use Groupby Query based on treatment.
* Code:
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/10.PNG)
* Query:
```
SELECT treatment, count(*) 
FROM survey 
GROUP BY treatment
```
* Output:<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/11.PNG)
## Part-2
### Apply the basic queries related to Joins and aggregate functions (at least 2)
* Code
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/12.PNG)
* QUERY
```
SELECT us.Age, us.Gender, us.Timestamp
FROM us JOIN canada
ON us.Age = canada.Age
```
* Output<br>
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Documentation/13.PNG)
## Bonus
[https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Code/Bonus%20Question.ipynb](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-10/Code/Bonus%20Question.ipynb)