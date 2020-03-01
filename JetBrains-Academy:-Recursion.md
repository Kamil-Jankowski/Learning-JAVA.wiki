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
import java.util.Scanner;

public class Main {

    public static double pow(double a, long n) {
        // write your code here
        if (n == 0) {
            return 1;
        } else if (n % 2 == 0) {
            return pow(a * a, n / 2);
        } else {
            return a * pow(a, n - 1);
        }
    }

    /* Do not change code below */
    public static void main(String[] args) {
        final Scanner scanner = new Scanner(System.in);
        final double a = Double.parseDouble(scanner.nextLine());
        final int n = Integer.parseInt(scanner.nextLine());
        System.out.println(pow(a, n));
    }
}
```
***

**Alternating Fibonacci numbers:**

_Given the small integer **n (0 <= n <= 40)** you need to find the **n-th** number of the **alternating Fibonacci sequence**._

_The sequence starts with `0, 1, -1, 2, -3, 5, -8, 13, -21, ...`_

So, `fib(0) = 0, fib(1) = 1 => fib(2) = -1`.

_Think of the recurrence relation and implement the method named `fib` in a recursive way. It's not efficient in the general but works well for small **n**._
```java
import java.util.Scanner;

public class Main {

    public static long fib(long n) {
        long fibbonacciNumber = 0;
        if (n % 2 == 0) {
            fibbonacciNumber = -fibHelper(n);
        } else {
            fibbonacciNumber = fibHelper(n);
        }
        return fibbonacciNumber;
    }
    
    private static long fibHelper(long n) {
        if (n <= 1) {
            return n;
        } else {
            return fibHelper(n - 1) + fibHelper(n - 2);
        }
    }

    /* Do not change code below */
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int n = scanner.nextInt();
        System.out.println(fib(n));
    }
}
```
***

**Task:**


```java

```
***