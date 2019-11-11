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

**Account:**

_There is a class named `Account`. It includes three fields: `id`, `code` and `balance`._

_Override the method `toString()` in this class. The method should return a string representation of an instance of the `Account`._

_Do not make the class public._
```java
class Account {

    private long id;
    private String code;
    private Long balance;

    public Account(long id, String code, Long balance) {
        this.id = id;
        this.code = code;
        this.balance = balance;
    }

    @Override
    public String toString(){
        return String.format("Account{id=%d, code='%s', balance=%d}", id, code, balance);
    }
}
```
***

**Convert persons and patients to string:**

_Here are two classes `Person` and `Patient`. The second class extends the first one._

_Override `toString()` in both classes to return a string representation of persons and patients._

_If an object is `Person`, the overridden method `toString()` must return something like:_

_`Person{name=Case Maxwell,age=30}`_

_If an object is `Patient`, the overridden method `toString()` must return something like:_

_`Patient{name=John Purcell,age=30,height=182}`_
```java
class Person {

    protected String name;
    protected int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString(){
        return String.format("Person{name=%s,age=%d}", name, age);
    }
}

class Patient extends Person {

    protected int height;

    public Patient(String name, int age, int height) {
        super(name, age);
        this.height = height;
    }

    @Override
    public String toString(){
        return String.format("Patient{name=%s,age=%d,height=%d}", name, age, height);
    }
}
```
***

**Convert vehicles and cars to string:**

_There are two classes `Vehicle` and `Car`. The second class extends the first one._

_Override `toString()` in both classes to return a string representation of vehicles and cars._

_If an object is `Vehicle`, the overridden method `toString()` must return something like:_

_`Vehicle{licensePlate=ABC123}`_

_If an object is `Car`, the overridden method `toString()` must return something like:_

_`Car{licensePlate=ABC123,numberOfSeats=4}`_
```java
class Vehicle {

    protected String licensePlate;

    public Vehicle(String licensePlate) {
        this.licensePlate = licensePlate;
    }

    @Override
    public String toString(){
        return String.format("Vehicle{licensePlate=%s}", licensePlate);
    }
}

class Car extends Vehicle {

    protected int numberOfSeats;

    public Car(String licensePlate, int numberOfSeats) {
        super(licensePlate);
        this.numberOfSeats = numberOfSeats;
    }

    @Override
    public String toString(){
        return String.format("Car{licensePlate=%s,numberOfSeats=%d}", licensePlate, numberOfSeats);
    }
}
```
***