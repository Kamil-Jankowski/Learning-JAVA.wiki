## JetBrains Academy: Command-line arguments

**Parameters and their values:**

_Write a program that takes command-line arguments in the format: `parameter1 value1 parameter2 value2 ...`_

_and outputs them in the standard output in the format:_

**parameter1=value1**<br>
**parameter2=value2**<br>
**...**


_It is guaranteed, that each parameter is followed by a value._
```java
class Problem {

    public static void main(String[] args) {
        for (int i = 0; i < args.length; i+=2){
            System.out.println(args[i]+"="+args[i+1]);
        }
    }
}
```
***

**The index of an argument:**

_Write a program that searches the argument equal to "test" (without quotes), and then outputs its index in the array args. If it is not found, the program must output "-1"._
```java
class Problem {

    public static void main(String[] args) {
        int index = -1;
        for (int i = 0; i < args.length; i++){
            if (args[i].equals("test")){
                index = i;
                break;
            }
        }
        System.out.println(index);
    }
}
```
***

**Calculator - 1:**


```java

```
***

**Calculator - 2:**

_Write a program that takes an operator ("MAX", "MIN", "SUM") and a sequence of numbers as the command-line arguments and then outputs the result of the operator in the standard output._

_The description of the operators:_
* _"MAX" finds the max value of a sequence of numbers;_
* _"MIN" find the min value of a sequence of numbers;_
* _"SUM" calculates the sum of a sequence of numbers._

_It is guaranteed that a correct operation and at least one number passed._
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

**Task:**


```java

```
***

**Task:**


```java

```
***