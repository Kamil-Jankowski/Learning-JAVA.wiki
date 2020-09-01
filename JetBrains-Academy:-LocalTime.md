## JetBrains Academy: LocalTime

**Seconds since start of a day:**

_Write a program that reads a number of seconds from the start of a day and prints the current time._

_If the resulting time has zero seconds, do not output them._
```java
import java.util.Scanner;
import java.time.LocalTime;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int seconds = Integer.parseInt(scanner.nextLine());
        LocalTime time = LocalTime.ofSecondOfDay(seconds);
        System.out.println(time);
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

**Task:**


```java

```
***