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

**Task:**


```java

```
***

**Task:**


```java

```
***