## Objectives
### 1. Film Dataset:
**Dataset Used:** [films.csv](https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv)<br>
**ICP question:** [Execute any 5 queries on the given dataset](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#1-execute-5-queries-on-the-film-dataset)<br><br>
|  [**Query-1**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-1-using-or-operator)  |  [**Query-2**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-2-range-queries)  |  [**Query-3**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-3-boost-queries)  |  [**Query-4**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-4-fuzzy-search)  |  [**Query-5**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-5-proximity-search)  |
### 2. Books Dataset:
Dataset Used: [books.csv](https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv)<br>
**ICP question: [Execute any 5 queries on the given dataset](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#2-execute-5-queries-on-the-books-dataset)**<br><br>
|  [**Query-1**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-1-using-and-operator)  |  [**Query-2**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-2-range-queries-1)  |  [**Query-3**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-3-boost-queries-1)  |  [**Query-4**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-4-fuzzy-search-1)  |  [**Query-5**](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#query-5-proximity-search-1)  |
### 3. [References](https://github.com/kaphc/CSEE5590_Big_Data_Programming/wiki/ICP-6#3-references)
## 1. Execute 5 queries on the Films Dataset:
## Films Dataset
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/00.PNG)
## Query 1: Using OR operator
### To print movie name, director and release date where genre is bollywood or thriller from top 750 records and print in ascending order of movie name.<br>
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/111.PNG)
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/112.PNG)
## Query 2: Range queries
### To select the movie name, director and release date which got released before 2006-11-30.
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/121.PNG)
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/122.PNG)
## Query 3: Boost queries
### To select the movie name, director and release date from top 650 records where series contains "Lee".
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/131.PNG)
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/132.PNG)
## Query 4: Fuzzy search
### To do fuzzy search on the word "khjgjvh".<br>
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/141.PNG)<br>
### To do fuzzy search on the word "Earnhradt".<br>
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/142.PNG)<br>
### Screen Shot - 3
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/143.PNG)
## Query 5: Proximity search
### A proximity search looks for documents where two or more separately matching term occurrences are within a specified distance<br>
### To do proximity search on the words "Crimson" and "Apocalypse" with 1 as distance.<br>
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/151.PNG)<br>
### To do proximity search on the words "Crimson" and "Apocalypse" with 10 as distance.<br>
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/152.PNG)<br>
### Screen Shot - 3
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/153.PNG)<br>
## 2. Execute 5 queries on the Books Dataset:
## Books Dataset
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/01.PNG)
## Query 1: Using AND operator
### To print book name, author name, genre, and price of fantasy books written by George R. R. Martin from the first 5 records and print it in ascending order.<br>
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/211.PNG)
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/212.PNG)
## Query 2: Range queries
### To select the book name, price, and author where its price is between 5$ and 7$.
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/221.PNG)
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/222.PNG)
## Query 3: Boost queries
### To select books from top 10 records where series contains "Chronicles".
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/231.PNG)
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/232.PNG)
## Query 4: Fuzzy search
### To do fuzzy search on the word "hdsin".<br>
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/240.PNG)<br>
### To do fuzzy search on the word "Georeg".<br>
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/241.PNG)<br>
### Screen Shot - 3
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/242.PNG)
## Query 5: Proximity search
### A proximity search looks for documents where two or more separately matching term occurrences are within a specified distance<br>
### To do proximity search on the words "Nine" and "Amber" with 1 as distance.<br>
### Screen Shot - 1
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/250.PNG)<br>
### To do proximity search on the words "Nine" and "Amber" with 2 as distance.<br>
### Screen Shot - 2
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/251.PNG)<br>
### Screen Shot - 3
![](https://github.com/kaphc/CSEE5590_Big_Data_Programming/blob/master/ICP-6/Documentation/252.PNG)<br>
## 3. References:
1. [http://www.lucenetutorial.com/lucene-vs-solr.html](http://www.lucenetutorial.com/lucene-vs-solr.html)<br>
2. [https://lucene.apache.org/solr/](https://lucene.apache.org/solr/)<br>
3. [https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html](https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html)<br>
***

***

***

***

***
