## JetBrains Academy: Multiple constructors

**Movie:**

_You are given a class named `Movie`. Write two constructors for the class._

_The first constructor should take three arguments (`title`, `desc`, `year`) and initialize the corresponding fields._

_The second one should take only two arguments (`title`, `year`) and initialize name and year. In this case, the field desc should have a value **"empty"**._
```java
class Movie {
    private String title;
    private String desc;
    private int year;

    public Movie(String title, int year){
        this.title = title;
        this.desc = "empty";
        this.year = year;
    }
    
    public Movie(String title, String desc, int year){
        this.title = title;
        this.desc = desc;
        this.year = year;
    }

    public String getTitle() {
        return title;
    }

    public String getDesc() {
        return desc;
    }

    public int getYear() {
        return year;
    }
}
```
***

**Time:**

_Here's a class named `Time` with three fields: `hours`, `minutes` and `seconds`._

_Add three constructors to the class:_
* _The first one takes only `hours`and initializes this field;_
* _The second one takes `hours` and `minutes` and initializes the corresponding fields;_
* _The third one takes `hours`, `minutes` and `seconds` and initializes all fields._
```java
class Time {

    int hours;
    int minutes;
    int seconds;

    public Time(int h){
        this.hours = h;
    }

    public Time(int h, int m){
        this(h);
        this.minutes = m;
    }

    public Time(int h, int m, int s){
        this(h, m);
        this.seconds = s;
    }
}
```
***

**Employee:**

_Here's a class named `Employee` with three fields: `name`, `salary`, `address`._

_Add three constructors to the class:_
* _the first one is the no-argument constructor, it should initialize string fields with the value "**unknown**"﻿, the `salary` is 0;_
* _the second one takes `name` and `salary`, and then initializes the corresponding fields, the address is "**unknown**";_
* _the third one takes `name`, `salary`, `address` and initializes all fields._
```java
class Employee {

    String name;
    int salary;
    String address;

    public Employee(){
        this.name = "unknown";
        this.salary = 0;
        this.address = "unknown";
    }

    public Employee(String name, int salary){
        this.name = name;
        this.salary = salary;
        this.address = "unknown";
    }

    public Employee(String name, int salary, String address){
        this.name = name;
        this.salary = salary;
        this.address = address;
    }
}
```
***

**Phone:**

_Below is a class named `Phone`. It has four fields: `ownerName`, `countryCode`, `cityCode` and `number`._

_Add two constructor to the class:_
* _the first one takes `ownerName` and `number` and initializes the corresponding fields;_
* _the second one takes `ownerName`, `countryCode`, `cityCode`, `number` and initializes all fields._
```java
class Phone {

    String ownerName;
    String countryCode;
    String cityCode;
    String number;

    public Phone(String ownerName, String number){
        this.ownerName = ownerName;
        this.number = number;
    }

    public Phone(String ownerName, String countryCode, String cityCode, String number){
        this.ownerName = ownerName;
        this.countryCode = countryCode;
        this.cityCode = cityCode;
        this.number = number;
    }
}
```
***