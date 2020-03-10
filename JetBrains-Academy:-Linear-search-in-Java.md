## JetBrains Academy: Linear search in Java

**The number of occurrences:**

_Implement a method to count the number of occurrences of a value in an array of int's._
```java
import java.util.Arrays;
import java.util.Scanner;

public class Main {

    public static int count(int[] numbers, int value) {
        // write your code here
        int counter = 0;
        for (int number : numbers) {
            if (number == value) {
                counter++;
            }
        }
        return counter;
    }

    /* Do not change code below */
    @SuppressWarnings("Duplicates")
    public static void main(String[] args) {
        final Scanner scanner = new Scanner(System.in);
        final int[] numbers;
        final int k;
        if (scanner.hasNextInt()) {
            numbers = Arrays.stream(scanner.nextLine().split("\\s+"))
                    .mapToInt(Integer::parseInt)
                    .toArray();
            k = Integer.parseInt(scanner.nextLine());
        } else {
            numbers = new int[0];
            k = 10;
        }
        System.out.println(count(numbers, k));
    }
}
```
***

**Count elements of an array in another one:**

_Implement a method to search the count of occurrence values from the `first` array in the `second` one. The method must return an array of counts with the same size as the first array._

_Both arrays are not empty; values may repeat in arrays._
```java
import java.util.Arrays;
import java.util.Scanner;

public class Main {

    public static int[] countOccurrences(int[] first, int[] second) {
        // write your code here
        for (int i = 0; i < first.length; i++) {
            int counter = 0;
            int value = first[i];
            
            for (int number : second) {
                if (number == value) {
                    counter++;
                }
            }
            
            first[i] = counter;
        }
        return first;
    }

    /* Do not change code below */
    public static void main(String[] args) {
        final Scanner scanner = new Scanner(System.in);
        final int[] first = Arrays.stream(scanner.nextLine().split("\\s+"))
                .mapToInt(Integer::parseInt)
                .toArray();
        final int[] second = Arrays.stream(scanner.nextLine().split("\\s+"))
                .mapToInt(Integer::parseInt)
                .toArray();
        final String result = Arrays.toString(countOccurrences(first, second))
                .replace(", ", " ")
                .replace("[", "")
                .replace("]", "");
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