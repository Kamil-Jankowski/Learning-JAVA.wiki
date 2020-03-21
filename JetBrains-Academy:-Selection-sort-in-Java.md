## JetBrains Academy: Selection sort in Java

**Max-min sorting:**

_Let's say that an array is max-min sorted if the first element of the array is the maximum element, the second is the minimum, the third is the second maximum and so on. Modify Selection sort such that it can be used for max-min sorting._ 

Input: _the first line contains a number **n** — the length of an input array. The next line contains **n** numbers — the elements of the array._

Output: _a max-min sorted input array._
```java
import java.util.*;
import java.util.stream.Collectors;

public class Main {
    
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        scanner.nextLine();
        
        int[] array = Arrays.stream(scanner.nextLine().split("\\s+"))
                                  .mapToInt(Integer::parseInt)
                                  .toArray();
                                  
        String outputArray = Arrays.stream(maxMinSort(array))
                                   .mapToObj(Integer::toString)
                                   .collect(Collectors.joining(" "));
        
        System.out.println(outputArray);
        
    }
    
    public static int[] maxMinSort(int[] array) {

        for (int i = 0; i < array.length - 1; i++) {
            int index = i; // the index of the found min / max

            if (i % 2 == 0) {

                /* Iterating over the unsorted subarray to find the max */
                for (int j = i + 1; j < array.length; j++) {
                    if (array[j] > array[index]) {
                        index = j;
                    }
                }

                /* Exchanging the found max and the current element */
                int currentMax = array[index];
                array[index] = array[i];
                array[i] = currentMax;

            } else {

                /* Iterating over the unsorted subarray to find the min */
                for (int j = i + 1; j < array.length; j++) {
                    if (array[j] < array[index]) {
                        index = j;
                    }
                }

                /* Exchanging the found min and the current element */
                int currentMinimum = array[index];
                array[index] = array[i];
                array[i] = currentMinimum;

            }
        }
        return array;
    }
}
```
***

**The number of operations:**

_For different arrays, Selection sort performs a different number of operations. Write a program that for a collection of arrays finds the one for which Selection sort makes the maximum number of operations._

Input: _the first line contains two numbers **n** and **m**. Each of the following **n** lines contains an array: **m** numbers separates by spaces._

Output: _the number of an array for which Selection sort performs the maximum number of operations among all other arrays. Assume that each array needs to be sorted in ascending order. Here, an operation is either a changing of the current minimum or exchanging the current minimum with the current index. If there are several arrays requiring the maximum number of operations, print the number of the first one._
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