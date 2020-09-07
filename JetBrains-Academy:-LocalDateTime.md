## JetBrains Academy: LocalDateTime

**Add 11 hours and print the date:**

_Write a program that reads date-time, adds 11 hours to it and then prints out the resulting date._

_The input date-time format should be, for example, `2017-12-31T22:30`. The resulting date then must be `2018-01-01`._
```java
import java.util.Scanner;
import java.time.LocalDateTime;
import java.time.LocalDate;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        LocalDateTime dateTime = LocalDateTime.parse(scanner.nextLine());
        LocalDate date = dateTime.plusHours(11).toLocalDate();
        
        System.out.println(date);
    }
}
```
***

**Merging date-time instances:**

_Implement a method that takes two instances of LocalDateTime class and merges them into one object by choosing the largest value of each component for the target object. Consider the following components: years, months, days of months, hours, minutes and seconds._

_Output the resulting `LocalDateTime` object._
```java
import java.time.LocalDateTime;
import java.util.Scanner;

public class Main {

    public static LocalDateTime merge(LocalDateTime dateTime1, LocalDateTime dateTime2) {
        // compare year
        int year1 = dateTime1.getYear();
        int year2 = dateTime2.getYear();
        int year = Math.max(year1, year2);
        // compare month
        int m1 = dateTime1.getMonthValue();
        int m2 = dateTime2.getMonthValue();
        int month = Math.max(m1, m2);
        // compare day
        int d1 = dateTime1.getDayOfMonth();
        int d2 = dateTime2.getDayOfMonth();
        int day = Math.max(d1, d2);
        // compare hours
        int h1 = dateTime1.getHour();
        int h2 = dateTime2.getHour();
        int hour = Math.max(h1, h2);
        // compare minutes
        int min1 = dateTime1.getMinute();
        int min2 = dateTime2.getMinute();
        int minute = Math.max(min1, min2);
        // compare seconds
        int s1 = dateTime1.getSecond();
        int s2 = dateTime2.getSecond();
        int sec = Math.max(s1, s2);
        // compare milliseconds
        int millis1 = dateTime1.getNano();
        int millis2 = dateTime2.getNano();
        int millis = Math.max(millis1, millis2);

        return LocalDateTime.of(year, month, day, hour, minute, sec, millis);
    }

    /* Do not change code below */
    public static void main(String[] args) {
        final Scanner scanner = new Scanner(System.in);
        final LocalDateTime firstDateTime = LocalDateTime.parse(scanner.nextLine());
        final LocalDateTime secondDateTime = LocalDateTime.parse(scanner.nextLine());
        System.out.println(merge(firstDateTime, secondDateTime));
    }
}
```
***

**The passed hours since the beginning of year:**

_Write a program that reads a date-time pair and calculates how many hours have passed since the beginning of the year (1st January, 00:00)._

Input data format<br>
_The first line contains a date-time pair in the format **year-month-dayThour:minute:second**._

Output data format<br>
_The line containing an integer number._
```java
import java.util.Scanner;
import java.time.LocalDateTime;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        LocalDateTime dateTime = LocalDateTime.parse(scanner.nextLine());
        
        System.out.println(countHours(dateTime));
    }
    
    public static int countHours(LocalDateTime dateTime) {
        int day = dateTime.getDayOfYear() - 1;
        int h = dateTime.getHour();
        return h + 24 * day;
    }
}
```
***

**Add days and subtract hours:**


```java

```
***

**Adding N minutes:**


```java

```
***

**Subtracting hours and adding minutes:**


```java

```
***

**Whole hours between two date-time pairs:**


```java

```
***