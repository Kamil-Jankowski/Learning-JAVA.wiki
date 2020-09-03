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