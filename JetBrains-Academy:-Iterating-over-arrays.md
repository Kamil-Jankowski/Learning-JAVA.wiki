## JetBrains Academy: Iterating over arrays

**Count how many times a number occurs:**

_Write a program that read an array of ints and an integer number **n**._

_The program must check how many times **n** occurs in the array._

Input data format:

_The first line contains the size of the input array._<br>
_The second line contains elements of the array separated by spaces._<br>
_The third line contains **n**._

Output data format:

_The result is only a single non-negative integer number._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int size = scanner.nextInt();
        int[] numbers = new int[size];
        for (int i = 0; i < size; i++){
            numbers[i] = scanner.nextInt();
        }
        int counter = 0;
        int num = scanner.nextInt();
        
        for(int n : numbers){
            if (n == num){
                counter++;
            }
        }
        System.out.println(counter);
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