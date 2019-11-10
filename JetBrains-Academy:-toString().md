## JetBrains Academy: toString()

**Users as strings:**

_You are given a class named `User`. It has three string fields: `login`, `firstName`, `lastName`. Override the method `toString()` in the class to return string representations of users._

_The overridden method must return a string including all field-value pairs separated by commas._

_Here is an example: **"login=javagod,firstName=James,lastName=Gosling"**._
```java
class User {

    private String login;
    private String firstName;
    private String lastName;

    public User(String login, String firstName, String lastName) {
        this.login = login;
        this.firstName = firstName;
        this.lastName = lastName;
    }

    @Override
    public String toString(){
        return String.format("login=%s,firstName=%s,lastName=%s", login, firstName, lastName);
    }
}
```
***

**Time as a string:**

_You are given a class named `Time`. It has three int fields: `hours`, `minutes` and `seconds`. Override the method `toString()` in the class to return a string representation of an object._

_The overridden method must return a string with hours, minutes and seconds separated by colons. If a number contains only a single digit, add a zero first._

_Here are some examples: **"23:59:59"**, **"11:08:05"**, **"01:01:01"**._
```java
class Time {

    private int hours;
    private int minutes;
    private int seconds;

    public Time(int hours, int minutes, int seconds) {
        this.hours = hours;
        this.minutes = minutes;
        this.seconds = seconds;
    }

    @Override
    public String toString(){
        return String.format("%02d:%02d:%02d", hours, minutes, seconds);
    }
}
```
***

**Books as strings:**

_Here's a class named `Book`. It has three fields: string field `title`, int field `yearOfPublishing` and an array of strings `authors`. Override the method `toString()` in the class to return string representations of books._

_The overridden method must return a string including all field-value pairs separated by commas. An array of authors always includes at least one author. Do not add a comma after the last author._

_Here is an example: **"title=Java 8 & 9 in Action,yearOfPublishing=2017,authors=[Mario Fusco,Alan Mycroft]"**._
```java
class Book {

    private String title;
    private int yearOfPublishing;
    private String[] authors;

    public Book(String title, int yearOfPublishing, String[] authors) {
        this.title = title;
        this.yearOfPublishing = yearOfPublishing;
        this.authors = authors;
    }

   @Override
   public String toString(){
       String fromArray = java.util.Arrays.toString(authors).replace(", ",  ",");
       return "title="+title+",yearOfPublishing="+yearOfPublishing+",authors="+ fromArray;
   }
}
```
***

**Task:**


```java

```
***