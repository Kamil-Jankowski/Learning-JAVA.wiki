## JetBrains Academy: Recursion

**Fix the method to print strings in the reverse order:**

_Given a recursive method which should print an input string in the reverse order._

_Now the method prints the string in the same order. Fix the method._

_After your fix, the method must be recursive._
```java
import java.util.Scanner;

public class Main {

    /* Fix this method */
    public static void printReverseCharByChar(String s) {
        if (s.length() > 0) {
            int last = s.length() - 1;
            System.out.print(s.charAt(last));
            printReverseCharByChar(s.substring(0, last));
        }
    }

    /* Do not change code below */
    public static void main(String[] args) {
        final Scanner scanner = new Scanner(System.in);
        printReverseCharByChar(scanner.nextLine());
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