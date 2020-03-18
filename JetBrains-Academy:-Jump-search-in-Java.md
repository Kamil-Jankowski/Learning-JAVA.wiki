## JetBrains Academy: Jump search in Java

**Print comparisons:**

_If you have an array of size **N**, how many comparisons do you need to perform to find each element of this array using jump search?_

_Given a number **N**, you should output **N** numbers - a number of comparisons you need to perform if the element you search for happens to be on this place._
```java
import java.util.*;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int size = scanner.nextInt();
        
        System.out.println(printComparisons(size));
        
    }
    
    public static String printComparisons(int size) {
        int jump = (int) Math.sqrt(size);
        int[] array = new int[size];

        // jumping search steps:
        for (int i = 0; i < size; i++) {
            // comparisons at jump indexes
            if (i % jump == 0) {
                array[i] = 1 + i / jump;
            // comparison at the last index (if last jump block is smaller than jump size)
            } else if (i == size - 1) {
                array[i] = 1 + i / jump + 1;
            }
        }

        int rightBorder = 0;
        // backward linear search steps:
        for (int i = 0; i < size; i++) {
            // for normal jump blocks
            if (i % jump == 0 && i != 0) {
                rightBorder = array[i];
                for (int j = 1; j < jump; j++) {
                    array[i - j] = rightBorder + j;
                }
            // for last jump block
            } else if (i == size - 1) {
                rightBorder = array[i];
                int lastJump = (size - 1) % jump;
                for (int j = 1; j < lastJump; j++) {
                    array[i - j] = rightBorder + j;
                }
            }
        }

        return Arrays.stream(array)
                     .mapToObj(Integer::toString)
                     .collect(Collectors.joining(" "));
    }
}
```
***

**Find a block that may contain the target value:**

_Write a program that reads an ascending sorted array of integers and a single value. The program should find the first suitable block for this value according to the values of block borders._

We consider only a possibility to have the element according to its value and the values of block borders. We do not check the block actually contain the element.

_Your algorithm should use principles of the **jump search**._

_As a block size use the optimal value. The last block can have the smaller size._

Input data format:<br>
_The first line contains the length of an input array, the second one consists of array elements, the last one has the target value._

Output data format:<br>
_The program must output the left and the right indexes of the found block separated by space. If no any block could contain the value, output the string "**-1**"._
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