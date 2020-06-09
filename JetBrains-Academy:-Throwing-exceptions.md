## JetBrains Academy: Throwing exceptions

**The root of a number:**

_Implement the `sqrt` method that counts the square root of a given number. If the negative number is passed the method should throw the `java.lang.IllegalArgumentException` with the message `"Expected non-negative number, got ?"`, where `?` is the passed negative number._
```java
import java.util.*;

public class Main {

    public static double sqrt(double x) {
        // write your code here
        if (x < 0) {
            throw new IllegalArgumentException("Expected non-negative number, got " + x);
        }
        return Math.sqrt(x);
    }

    /* Do not change code below */
    public static void main(String[] args) {
        String value = new Scanner(System.in).nextLine();
        try {
            double res = sqrt(Double.parseDouble(value));
            System.out.println(res);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```
***

**Throw an unchecked exception:**

_Modify the given method._

_It should throw an unchecked exception._
```java
public class Main {

    public static void method() {
        // write your code here
        throw new RuntimeException();
    }

    /* Do not change code below */
    public static void main(String[] args) {
        try {
            method();
        } catch (RuntimeException e) {
            System.out.println("RuntimeException");
        } catch (Exception e) {
            System.out.println("Exception");
        }
    }
}
```
***

**Throw a checked exception:**

_Modify the given method. It should throw a checked exception._
```java
public class Main {

    // modify given method
    public static void method() throws Exception {
        throw new Exception();
    }

    /* Do not change code below */
    public static void main(String[] args) {
        try {
            method();
        } catch (RuntimeException e) {
            System.out.println("RuntimeException");
        } catch (Exception e) {
            System.out.println("Exception");
        }
    }
}
```
***

**Throw an IOException:**

_Modify the given method. It should throw an `IOException`._
```java
import java.io.IOException;

public class Main {

    // change this method
    public static void method() throws IOException {
        throw new IOException();
    }

    /* Do not change code below */
    public static void main(String[] args) {
        try {
            method();
        } catch (Exception e) {
            System.out.println(e.getClass());
        }
    }
}
```
***

**Days of the week:**

_Your task is to implement the `getDayOfWeekName` method that converts the number of the day of the week to its short name. If the given number is incorrect, the method should throw `IllegalArgumentException`._

_Let's assume that a week starts from Monday:_

* _1 → "Mon";_
* _2 → "Tue";_
* _3 → "Wed";_
* _4 → "Thu";_
* _5 → "Fri";_
* _6 → "Sat";_
* _7 → "Sun"._
```java
import java.util.*;

public class Main {

    public static String getDayOfWeekName(int number) {
        // write your code here
        switch (number) {
            case 1:
                return "Mon";
            case 2:
                return "Tue";
            case 3:
                return "Wed";
            case 4:
                return "Thu";
            case 5:
                return "Fri";
            case 6:
                return "Sat";
            case 7:
                return "Sun";
            default:
                throw new IllegalArgumentException();
        }
    }

    /* Do not change code below */
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int dayNumber = scanner.nextInt();
        try {
            System.out.println(getDayOfWeekName(dayNumber));
        } catch (Exception e) {
            System.out.println(e.getClass().getName());
        }
    }
}
```
***