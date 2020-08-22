## JetBrains Academy: Math library

**Heron's formula:**

_Many years ago when Paul went to school, he did not like the Heron's formula to calculate the area of a triangle, because he considered it very complex. Once he decided to help all school students: to write and distribute the program, calculating the area of a triangle by its three sides._

_However, there was a problem: as Paul did not like the formula, he did not memorize it. Help him finish this act of kindness and write the program, calculating the area of a triangle by the transferred length of its sides, in accordance with the Heron's formula:_

**S = &radic; <span style="text-decoration: overline;">p(p−a)(p−b)(p−c)</span>**
 
_where_ **p = <sup>a+b+c</sup>/<sub>2</sub>** _– half-perimeter of the triangle. On the input, the program has integers, and the output should be a real number corresponding to the area of the triangle._
```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int a = scanner.nextInt();
        int b = scanner.nextInt();
        int c = scanner.nextInt();

        double area = calculateArea(a, b, c);
        System.out.printf("%f", area);
    }

    public static double calculateArea(int a, int b, int c) {
        if (a + b <= c || a + c <= b || b + c <= a) {
            return 0.0;
        } else {
            double p = (a + b + c) / 2.0;
            return Math.sqrt(p * (p - a) * (p - b) * (p - c));
        }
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