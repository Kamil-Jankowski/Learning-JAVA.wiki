## JetBrains Academy: Finding max and min in arrays

**Find the max in an array:**

_Implement a method to find the max in an array of ints. The input arrays always contain at least one number._
```java
public static int findMax(int[] numbers) {
    int max = numbers[0];
        
    for (int i = 1; i < numbers.length; i++) {
        if (numbers[i] > max) {
            max = numbers[i];
        }
    }
        
    return max;
}
```
***

**Find the index of K min in an array:**

_Implement a method that finds the index of the **K-th** element equal to the **minimum** in an array of ints. If no such element can be found, return `-1`. The input array can be empty, `K > 0`._
```java
public static int findIndexOfKMin(int[] numbers, int k) {
    if (numbers.length == 0) {
        return -1;
    }
        
    int min = numbers[0];
    int indexOfKMin = -1;
    int counter = 0;
        
    //finding minimum value of the array
    for (int i = 1; i < numbers.length; i++) {
        if (numbers[i] < min) {
            min = numbers[i];
        }
    }
    
    //finding minimum k-th element in the array
    for (int i = 0; i < numbers.length; i++) {
        if (numbers[i] == min) {
            counter++;
            if (counter == k) {
                indexOfKMin = i;
                break;
            }
        }
    }             
      
    return indexOfKMin;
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