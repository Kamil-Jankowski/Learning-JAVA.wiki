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

**Merge all sequences:**

_Write a program that reads several descending sorted sequences of ints and merges them into one sequence. The merged sequence should be also sorted in the same order. Note, a sequence can have identical elements._

Input data format:<br>
_The first line contains the integer number of sequences **N**._

_The followed **N** lines have two parts: the number of elements **M<sub>k</sub>** in a k-sequence and its elements._

Output data format:<br>
_All elements of the merged sequence. The elements should be separated by spaces._

Constraints:<br>
_**1 ≤ N ≤ 100<br>**_
_**1 ≤ M<sub>k</sub> ≤ 50000**_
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