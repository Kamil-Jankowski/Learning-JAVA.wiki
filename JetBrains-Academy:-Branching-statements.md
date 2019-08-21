## JetBrains Academy: Branching statements

**Even or odd:**

_Given a sequence of natural numbers. For each number of the sequence output "even" if the number is even, otherwise, "odd". If the number is equal to 0, the program must stop reading and processing numbers._
```java
import java.util.*;

class EvenOrOdd {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int input = scanner.nextInt();

        while (input != 0){
            if(input % 2 == 0){
                System.out.println("even");
            } else {
                System.out.println("odd");
            }
            input = scanner.nextInt();
        }
    }
}
```
***

**Bus tour:**

_A bus tour of Europe has been very successful. Due to an increase in the number of people that want to go on a tour, the tour company decided to increase the height of the bus. The new height of the bus is exactly N centimeters._

_But the tour’s route runs under a lot of bridges, and there is a chance that the bus will crash into one of these bridges. Can you find out if this will happen?_

_The first line of the input contains the height of the bus and number of bridges under which the bus passes. The second line contains heights of these bridges._

_You should output "Will not crash" if everything will be all right; otherwise, output "Will crash on bridge i" (where i is a number of a bridge) into which the bus will crash. If the height of a bridge equals the height of the bus, the bus will crash._
```java
import java.util.*;

public class BusTour {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int busHeight = scanner.nextInt();
        int amountOfBridges = scanner.nextInt();

        for (int i = 0; i < amountOfBridges; i++){
            int bridgeHeight = scanner.nextInt();
            int bridgeNumber = i+1;
            if (busHeight >= bridgeHeight){
                System.out.println("Will crash on bridge " + bridgeNumber);
                break;
            } else {
                if (i == amountOfBridges-1){
                    System.out.println("Will not crash");
                }
            }
        }
    }
}
```
***

**The (un)-ordered sequence:**

_Write a program that reads a sequence of integer numbers and outputs **true** if the sequence is ordered (in ascending or descending order), otherwise, **false**. Keep in mind, if a number has the same value as the following number, it does not break the order._

_The sequence ends with 0. Do not consider this number as a part of the sequence. The sequence always has at least one number (excluding 0)._
```java

```
***

**Squares of natural numbers:**


```java

```
***

**The length of the sequence:**


```java

```
***

**The sequence -1:**


```java

```
***

**The smallest value:**


```java

```
***

**The sum of elements:**


```java

```
***