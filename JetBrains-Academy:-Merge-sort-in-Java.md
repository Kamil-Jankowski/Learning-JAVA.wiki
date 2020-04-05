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
import java.util.*;
import java.util.stream.Collectors;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        StringBuilder builder = new StringBuilder();
        String numbers;
        int arraysCount = Integer.parseInt(scanner.nextLine());
        int size = 0;
        
        for (int i = 0; i < arraysCount; i++) {
            size += Integer.parseInt(scanner.next());
            builder.append(scanner.nextLine().trim() + " ");
        }
        numbers = builder.toString();

        int[] array = Arrays.stream(numbers.split("\\s+"))
                            .mapToInt(Integer::parseInt)
                            .toArray();
                            
        mergeSort(array, 0, size);                    
                            
        String sorted = Arrays.stream(array)
                              .mapToObj(Integer::toString)
                              .collect(Collectors.joining(" "));
                              
        System.out.println(sorted);
    }
    
    public static void mergeSort(int[] array, int leftIncl, int rightExcl) {
        // the base case: if subarray contains <= 1 items, stop dividing because it's sorted
        if (rightExcl <= leftIncl + 1) {
            return;
        }

        /* divide: calculate the index of the middle element */
        int middle = leftIncl + (rightExcl - leftIncl) / 2;

        mergeSort(array, leftIncl, middle);  // conquer: sort the left subarray
        mergeSort(array, middle, rightExcl); // conquer: sort the right subarray

        /* combine: merge both sorted subarrays into sorted one */
        merge(array, leftIncl, middle, rightExcl);

    }

    private static void merge(int[] array, int left, int middle, int right) {
            int i = left;   // index for the left subarray
            int j = middle; // index for the right subarray
            int k = 0;      // index for the temp subarray

        int[] temp = new int[right - left]; // temporary array for merging

    /* get the next lesser element from one of two subarrays
       and then insert it in the array until one of the subarrays is empty */
        while (i < middle && j < right) {
            if (array[i] >= array[j]) {
                temp[k] = array[i];
                i++;
            } else {
                temp[k] = array[j];
                j++;
            }
            k++;
        }

        /* insert all the remaining elements of the left subarray in the array */
        for (; i < middle; i++, k++) {
            temp[k] = array[i];
        }

        /* insert all the remaining elements of the right subarray in the array */
        for (; j < right; j++, k++) {
            temp[k] = array[j];
        }

        /* effective copying elements from temp to array */
        System.arraycopy(temp, 0, array, left, temp.length);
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