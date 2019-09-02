## JetBrains Academy: Defining methods

**Calculating factorials:**

```java

```
***

**Composite numbers:**

```java

```
***

**Division:**

```java

```
***

**Find the max of three numbers:**

_Given the method named `getNumberOfMaxParam` that takes three integer numbers. It should return the number of the first max in the order of the method parameters._

_The first parameter has the number 1, the second one is 2, the third one is 3._

_Write a body of the method._
```java
public static int getNumberOfMaxParam(int a, int b, int c) {
    int max = 0;
    if (a >= b && a >= c){ 
        max = 1;
    } else if (b > a && b >= c){
        max = 2;
    } else if (c > a && c > b){
        max = 3;
    }
    return max;
}
```
***

**Integer part of a number:**

_Given the method named `extractInt` that takes a double value and returns an integer value._

_Write a body of the method. It should return only the integer part of the given value._
```java
import java.util.Scanner;

public class Main {

    public static int extractInt(double d) {
        int i = (int) d;
        return i;
    }

    /* Do not change code below */
    public static void main(String args[]) {
        final Scanner scanner = new Scanner(System.in);
        final double d = scanner.nextDouble();
        System.out.println(extractInt(d));
    }
}
```
***

**Raise to the power:**

```java

```
***

**Sum of numbers in the range:**

```java

```
***

**The sign of a number:**

```java

```
***

**Reversing strings:**

```java

```
***

**Sorting numbers:**

```java

```
***

**Vowel or not:**

_Implement a method for checking the given English letter is a vowel or not. The input may be in any case._

_Do not consider the letter 'y' as a vowel._
```java
import java.util.*;

public class Main {

    public static boolean isVowel(char ch) {
        List<Character> vowels = Arrays.asList('a', 'e', 'i', 'o', 'u');
        ch = Character.toLowerCase(ch);
        return vowels.contains(ch);
    }

    /* Do not change code below */
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        char letter = scanner.nextLine().charAt(0);
        System.out.println(isVowel(letter) ? "YES" : "NO");
    }
}
```
***