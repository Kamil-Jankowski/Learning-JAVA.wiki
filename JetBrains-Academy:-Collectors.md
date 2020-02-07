## JetBrains Academy: Collectors

**Palindrome or not:**

_Write a collector that partitions all words in a stream into two groups: **palindromes (true)** and **usual words (false)**. The collector should return **Map<Boolean, List<String>>**. All input words will be in the same case (lower)._

_Let's remind, a palindrome is a word or phrase which reads the same backward or forward, such as noon or level. In our case, a palindrome is always a word._
```java
partitioningBy(word -> {
    String reverse = new StringBuilder(word).reverse().toString();
    return word.equals(reverse);
})
```
***

**Counting clicks:**

_There is a `LogEntry` class for monitoring user activity on your site. The class has three fields:_

* _**created: Date** - the date of creating log entry_
* _**login: String** - a user login_
* _**url: String** - a url that the user clicked_

_The class have getters for all fields with the corresponding names (getCreated(), getLogin(), getUrl())._

_Write a collector that calculates how many times was each url clicked by users. The collector will be applied to a stream of log entries for creating a map: **url -> click count**._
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