## JetBrains Academy: Edit distance in Java

**Edit distance with a scoring matrix:**

_Earlier, we defined edit distance as the minimal number of insertions, deletions and substitutions required to transform one string into another. But the metric can also be formulated in another way. We may assign some cost to each operation and say that edit distance is a sequence of transformations converting one string into the other having the minimal cost._

_For example, we may say that each of the described operations costs 1. In this case, there is no difference between the two formulations. But sometimes it is convenient to assign costs in another way._

_Assume we are working on a system for correction of spelling mistakes. Our algorithm is the following: we get a user's request, find the most similar word in a correct word database using edit distance metric, chose the most similar one and use it instead of the initial word._

_Suppose we get a request "flaq". In this case, we have at least two words having the edit distance equal to 1 with the initial string: "flaw" and "flat". So, which one should we use? On the one hand, there is no difference. But on the other hand, the word "flaw" is more similar to the word "flaq", because the letters "q" and "w" are closer on a keyboard than "w" and "t" and it's more likely that the user wanted to write "flaw" and not "flat"._

_To process such cases correctly, one may use a so-called scoring matrix. A scoring matrix is a table **m** where **m[s<sub>1</sub>][s<sub>2</sub>]** is a cost of a substitution of a symbol **s<sub>1</sub>** by a symbol **s<sub>2</sub>**. For example, to solve the previous problem, we can use a matrix that assigns lower costs for symbols that are close on a keyboard and bigger costs for symbols that are far from each other._

_So, your task here is to implement a simple system for correction of spelling mistakes. For convenience, we will use a shortened version of the alphabet._

Input: _The first line contains a string **s** — a user's request. The second line contains an integer **k** — the size of a database. Each of the next **k** lines contains a string — a correct word. Each string consists of only letters **a, s, d, b, n, m**._

Output: _The first line should contain the edit distance **d<sub>E</sub>(s,t)** where **t** is a word having the minimal edit distance with **s** among all other words from the database. The second line should contain a word **t** itself. If there are several words with the minimal edit distance, print the one that occurs first in the database._

_Consider the cost of an insertion and a deletion to be equal to 11. To calculate the cost of a substitution, use the following scoring matrix:_
```java
  a s d b n m
a 0 1 2 5 6 7
s 1 0 1 5 6 7
d 2 1 0 5 6 7
b 5 6 7 0 1 2
n 5 6 7 1 0 1
m 5 6 7 2 1 0
```
```java

```
***

**Task:**


```java

```
***

**Task:**


```java

```
***

**Task:**


```java

```
***