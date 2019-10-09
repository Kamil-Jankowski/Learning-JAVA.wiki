## JetBrains Academy: Iterating over arrays

**Check if an array contains two numbers:**

_Write a program that reads an unsorted array of integers and two numbers **n** and **m**. The program must check if **n** and **m** occur next to each other in the array (in any order)._

Input data format:<br>
_The first line contains the size of an array.<br>
The second line contains elements of the array.<br>
The third line contains two integer numbers **n** and **m**.<br>
All numbers in the same line are separated by the space character._

Output data format:<br>
_Only a single value: **true** or **false**._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        boolean ifContains = false;
        int arraySize = scanner.nextInt();
        
        int[] array = new int[arraySize];
        for (int i = 0; i < arraySize; i++){
            array[i] = scanner.nextInt();
        }
        
        int n = scanner.nextInt();
        int m = scanner.nextInt();

        for (int i = 1; i < arraySize; i++){
            if (array[i] == n && array[i-1] == m || array[i] == m && array[i-1] == n){
                ifContains = true;
                break;
            }
        }
        System.out.println(ifContains);
    }
}
```
***

**Two numbers never occur to each other:**


```java

```
***

**Does ab array contain N?:**


```java

```
***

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

**The sum of array elements:**


```java

```
***

**Sum array elements greater than a value:**


```java

```
***

**The minimum value of an array:**


```java

```
***

**The index of the first max in an array:**


```java

```
***

**The maximum pairwise product:**


```java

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

**Alphabetical order:**


```java

```
***

**Check if an array is sorted ascending:**


```java

```
***

**Triples:**


```java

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

**Right rotation:**


```java

```
***

**Individual taxes:**


```java

```
***