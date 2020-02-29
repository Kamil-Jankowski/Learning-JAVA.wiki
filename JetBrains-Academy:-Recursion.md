## JetBrains Academy: Recursion

**Fix the method to print strings in the reverse order:**

_Given a recursive method which should print an input string in the reverse order._

_Now the method prints the string in the same order. Fix the method._

_After your fix, the method must be recursive._
```java
import java.util.Scanner;

public class Main {

    /* Fixed method */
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

**N-th power:**

_It is possible to find a **n-th** power much quicker than by making **n** multiplications!_

_To do this you need to use the following recurrence relations:_

**a<sup>n</sup> = (a<sup>2</sup>)<sup>n/2</sup>** _for even n,_

**a<sup>n</sup> = a * a<sup>n-1</sup>** _for odd n._

_Implement the algorithm of quick exponentiating using a recursion method._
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