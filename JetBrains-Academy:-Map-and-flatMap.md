## JetBrains Academy: Map and flatMap

**Sorting the absolute values:**

_For a given array, output the sorted array of absolute values. You should sort the array in the ascending order._
_Try not to use the for loop, but use Stream API._
```java
import java.util.*;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
          Arrays.stream(scanner.nextLine().split("\\s+"))
                .map(Integer::parseInt)
                .map(Math::abs)
                .sorted()
                .forEach(n -> System.out.print(n + " "));
    }
}
```
***

**Maximum of the absolute values:**

_For a given array, output the maximum of absolute values in the array._
_Try not to use the for loop, but use Stream API._

_Use `.getAsInt()` to convert from `OptionalInt` (returned by `.max()` ) to int._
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