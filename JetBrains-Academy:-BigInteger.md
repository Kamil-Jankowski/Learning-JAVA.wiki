## JetBrains Academy: BigInteger

**An expression with large numbers:**

_Write a program that reads four large integers (**a**, **b**, **c**, **d**) and outputs the result of the expression:_

_`(-a) * b + c - d`_

Input data format: _a single line containing four numbers separated by spaces._

Output data format: _a single line containing the result._
```java
import java.util.*;
import java.math.BigInteger;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String[] numbers = scanner.nextLine().split("\\s+");
        
        // -a * b + c - d
        BigInteger aNeg = new BigInteger(numbers[0]).negate();
        BigInteger b = new BigInteger(numbers[1]);
        BigInteger c = new BigInteger(numbers[2]);
        BigInteger d = new BigInteger(numbers[3]);
        BigInteger result = aNeg.multiply(b).add(c).subtract(d);
        
        System.out.println(result);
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