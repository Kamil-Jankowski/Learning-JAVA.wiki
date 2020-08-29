## JetBrains Academy: LocalDate

**Convert numbers to days:**

_Write a program that reads a year and three days of this year (by their numbers) from the standard input and output all dates corresponding to these numbers in the same order._
```java
import java.util.*;
import java.time.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int year = Integer.parseInt(scanner.nextLine());
        int day1 = Integer.parseInt(scanner.nextLine());
        int day2 = Integer.parseInt(scanner.nextLine());
        int day3 = Integer.parseInt(scanner.nextLine());

        LocalDate date1 = convertNumberToDate(year, day1);
        LocalDate date2 = convertNumberToDate(year, day2);
        LocalDate date3 = convertNumberToDate(year, day3);
        
        System.out.println(date1);
        System.out.println(date2);
        System.out.println(date3);
    }
    
    public static LocalDate convertNumberToDate(int year, int day) {
        return LocalDate.ofYearDay(year, day);
    }
}
```
***

**10 days before:**

_Write a program that reads a date from the standard input and prints a date that is 10 days before._
```java
import java.util.*;
import java.time.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        LocalDate date = LocalDate.parse(scanner.nextLine());

        System.out.println(earlier10Days(date));
    }
    
    public static LocalDate earlier10Days(LocalDate date) {
        return date.minusDays(10);
    }
}
```
***

**The first day of a month or not:**

_We are used to talking about days in relation to their position in a month, for example, February 22. But as we've already mentioned, there's another way to address a day: to give an order number to each day in a year. Then we could say, for example, "53rd day of the year"._

_Write a program that reads a year and the order number of a day, and checks if this day is the first day of a month or not._

_The program must output either "**true**" or "**false**"._
```java
import java.time.*;
import java.util.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String[] data = scanner.nextLine().split("\\s+");

        final int year = Integer.parseInt(data[0]);
        final int dayOfYear = Integer.parseInt(data[1]);
        
        LocalDate date = LocalDate.ofYearDay(year, dayOfYear);
        System.out.println(isFirstDayOfTheMonth(date));
    }
    
    public static boolean isFirstDayOfTheMonth(LocalDate date) {
        return date.getDayOfMonth() == 1;
    }
}
```
***

**30 years before and after:**

_Write a program that reads a date from the standard input and prints two dates: 30 years before and after compared to the given date._
```java
import java.time.*;
import java.util.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        LocalDate date = LocalDate.parse(scanner.nextLine());
        
        System.out.println(get30YearsBefore(date));
        System.out.println(get30YearsAfter(date));
    }
    
    public static LocalDate get30YearsBefore(LocalDate date) {
        return date.minusYears(30);
    }

    public static LocalDate get30YearsAfter(LocalDate date) {
        return date.plusYears(30);
    }
}
```
***

**2 weeks after:**

_Write a program that reads a date from the standard input and prints a date that is 2 weeks after._
```java
import java.util.Scanner;
import java.time.LocalDate;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String line = scanner.nextLine();
        LocalDate date = LocalDate.parse(line);

        LocalDate twoWeeksAfter = twoWeeksAfter(date);
        System.out.println(twoWeeksAfter);
    }
    
    public static LocalDate twoWeeksAfter(LocalDate date) {
        return date.plusWeeks(2);
    }
}
```
***

**Getting information on a day:**

_Write a program that reads a date from the standard input and output the following information on it:_

_1. number of the day in the year;_

_2. the number of the day in the month._
```java
import java.util.Scanner;
import java.time.LocalDate;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String line = scanner.nextLine();
        LocalDate date = LocalDate.parse(line);

        String dayInfo = getDayInfo(date);
        System.out.println(dayInfo);
    }
    
    public static String getDayInfo(LocalDate date) {
        int dayOfYear = date.getDayOfYear();
        int dayOfMonth = date.getDayOfMonth();
        return dayOfYear + " " + dayOfMonth;
    }
}
```
***

**The first and the last day of a month:**

Write a program that reads a year and a month and outputs the first and the last day of this month.

 Report a typo
Sample Input 1:

2017
1
Sample Output 1:

2017-01-01 2017-01-31
```java

```
***

**The last day of a month:**

We normally speak of a day by addressing a month, for example, August 30. Another way to indicate a day is to give an order number to each day in a year. Then we could say, for example, "242nd day of the year".

Write a program that reads a year and the number of a day in this year, and checks if the day is the last day of a month or not.

The program must output either "true" or "false".

 Report a typo
Sample Input 1:

2017 31
Sample Output 1:

true
```java

```
***

**The n-th day from the end of a month:**

Write a program that prints the n-th day from the end of a month.

The program must read a year, a month and an offset from the end of the month and output the date.

 Report a typo
Sample Input 1:

2017 1 1
Sample Output 1:

2017-01-31
```java

```
***

**Print dates of a year with an offset:**

Write a program that prints all dates of the given year with a specified offset applied.

It should read a starting date and a value of an offset (in days).

In the output, dates should be printed in ascending order with the starting date included. Do not output the dates from the next year.

 Report a typo
Sample Input 1:

2017-12-19
4
Sample Output 1:

2017-12-19
2017-12-23
2017-12-27
2017-12-31
Sample Input 2:

2017-09-22
100
Sample Output 2:

2017-09-22
2017-12-31
```java

```
***

**Find all mondays:**

Write a program that reads a year and the number of a month (1-12) and prints dates of all Mondays of this month in the correct order (from the first to the last).

 Report a typo
Sample Input 1:

2017 1
Sample Output 1:

2017-01-02
2017-01-09
2017-01-16
2017-01-23
2017-01-30
```java

```
***