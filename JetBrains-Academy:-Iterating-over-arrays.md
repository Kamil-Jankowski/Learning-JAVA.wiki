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

**Cyclically shifting elements:**

_Write a program that reads an array of ints named `A` and cyclically shift the elements of the array to the right: `A[0]` goes to the place of `A[1]`, `A[1]` - to the place of `A[2]`, ..., and the last element goes to the place of `A[0]`)._

Input data format:

_The first line of the input contains the number of elements in the array._<br>
_The second line – the elements of the array._

Output data format:

_The single line contains all shifted elements of the array. Elements must be separated by the space character._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int size = scanner.nextInt();
        int[] array = new int[size];
        for (int i = 0; i < size; i++){
            array[i] = scanner.nextInt();
        }

        int temp = array[size-1];
        for (int i = size-1; i >= 0; i--){
            if (i == 0){
                array[i] = temp;
            } else {
                array[i] = array[i-1];
            }
        }
        
        for (int i : array){
            System.out.print(i + " ");
        }
    }
}
```
***

**The longest ascending sequence:**

_Write a program that reads an array of ints and outputs the length of the longest sequence in ascending order. Elements of the sequence must go one after another._

Input data format:

_The first line contains the size of an array._<br>
_The second line contains elements of the array separated by spaces._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int size = scanner.nextInt();
        int[] array = new int[size];
        for (int i = 0; i < array.length; i++){
            array[i] = scanner.nextInt();
        }

        int counter = 1;
        int tempCounter = 1;
        for (int i = 1; i < size; i++){
            if (array[i-1] < array[i]){
                tempCounter++;
                if (i == size-1){
                    counter = tempCounter > counter ? tempCounter : counter;
                }
            } else {
                counter = tempCounter > counter ? tempCounter : counter;
                tempCounter = 1;
            }
        }
        System.out.println(counter);
    }
}
```
***
or:
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int size = scanner.nextInt();
        int[] array = new int[size];
        for (int i = 0; i < array.length; i++){
            array[i] = scanner.nextInt();
        }

        int counter = 1;
        
        for (int i = 1; i < size; i++){
            int tempCounter = 1;
            while (i < size && array[i-1] < array[i]){
                tempCounter++;
                i++;
            }
            counter = tempCounter > counter ? tempCounter : counter;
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