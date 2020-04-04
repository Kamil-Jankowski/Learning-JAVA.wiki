## JetBrains Academy: Merge sort in Java

**Count the number of merge operations:**

_Given an array of integers. Output the number of merge operations to solve the array using the standard top-down merge sort._

_The first line of the input contains **N** - a number of elements in the array. The second line contains array you need to sort_.
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int size = Integer.parseInt(scanner.nextLine());
        int[] array = Arrays.stream(scanner.nextLine().split("\\s+"))
                            .mapToInt(Integer::parseInt)
                            .toArray();
        int mergeCount = size - 1;
        
        System.out.println(mergeCount);
    }
}
```
or
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        System.out.println(new Scanner(System.in).nextInt() - 1);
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