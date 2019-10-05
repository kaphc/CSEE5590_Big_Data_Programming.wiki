### Introduction
### Table of Contents
1. Objectives
2. Approaches/Methods
3. Workflow
4. Datasets
5. Parameters
6. Evaluation and Discussion
7. Conclusion
### Objectives
1. Hadoop MapReduce Algorithm: <br>
**Finding  Facebook  common  friends:** Facebook  has  a  list  of  friends  (note  that  friends  are  a  bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and  they  serve  hundreds  of  millions  of  requests every  day.  They've  decided  to  pre-compute calculations  when  they  can  to  reduce  the  processing  time  of  requests.  One  common  processing request  is  the  "You  and  Joe  have  230  friends  in  common"  feature.  When  you  visit  someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on it's just a quick lookup. We've got lots of disk, it's cheap.
**Example (What is the Key/Value Pair?)**
Assume  the  friends  are  stored  as  Person -> [Listof Friends], our friends list is then:A -> B C DB -> A C D EC -> A B D ED -> A B C EE -> B C DThe result after reduction is:(A B) -> (C D)(A C) -> (B D)(A D) -> (B C)(B C) -> (A D E)(B D) -> (A C E)(B E) -> (C D)(C D) -> (A B E)(C E) -> (B D)(D E) -> (B C)When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E).
### Approaches/Methods
### Workflow
### Datasets
### Parameters
### Evaluation and Discussion
### Conclusion