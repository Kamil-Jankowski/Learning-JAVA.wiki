## JetBrains Academy: Collectors

**Palindrome or not:**

_Write a collector that partitions all words in a stream into two groups: **palindromes (true)** and **usual words (false)**. The collector should return **Map<Boolean, List<String>>**. All input words will be in the same case (lower)._

_Let's remind, a palindrome is a word or phrase which reads the same backward or forward, such as noon or level. In our case, a palindrome is always a word._
```java
partitioningBy(word -> {
    String reverse = new StringBuilder(word).reverse().substring(0);
    return word.equals(reverse);
})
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