## JetBrains Academy: Floating-point types

**Distance:**

_Write a program that reads the distance between the two cities in miles and the travel time by bus in hours, and outputs the average speed of the bus._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double distance = scanner.nextDouble();
        double travelTime = scanner.nextDouble();
        
        double avgSpeed = distance / travelTime;
        System.out.println(avgSpeed);
    }
}
```
***

**Evaluate an expression - 1:**

_Write a program which reads a double value xx and evaluates the result of **x<sup>3</sup> + x<sup>2</sup> + x + 1**_
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double x = scanner.nextDouble();
        
        double result = Math.pow(x, 3) + Math.pow(x, 2) + x + 1;
        
        System.out.println(result); 
    }
}
```
***

**Celsius to Fahrenheit:**

_Write a program that reads a temperature in Celsius (°C) and shows its equivalent in Fahrenheit temperature (°F)._

_Use the following formula:_
```
F = C * 1.8 + 32
```
_Where C is a temperature in Celsius, F - is a temperature in Fahrenheit._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double celsius = scanner.nextDouble();
        
        double fahrnheit = celsius * 1.8 + 32;
        
        System.out.println(fahrnheit);
    }
}
```
***

**Difference between two doubles:**

_Write a program that read two double values and prints the difference between the second and the first one._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double first = scanner.nextDouble();
        double second = scanner.nextDouble();
        
        double difference = second - first;
        System.out.println(difference);
    }
}
```
***

**Find X:**

_Write a program that reads three double values **a**, **b**, **c**, and then solving the simplest equation:_
```
a * x + b = c
```
_The program should output the value of **x**._

_It's guaranteed, **a** is not 0._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double a = scanner.nextDouble();
        double b = scanner.nextDouble();
        double c = scanner.nextDouble();
        
        double x = c / a - b / a;
        
        System.out.println(x);
    }
}
```
***

**Evaluate an expression - 2:**


```java

```
***

**Area of a circle:**

_Given the radius ﻿of the circle, you need to find an area of that circle. Use this formula:_

_**S = π R<sup>2</sup>**_

_Where **S** - an area of a circle, **π** - `Math.PI` constant, **R** - radius of the circle._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in); 
        double radius = scanner.nextDouble();
        
        double area = Math.PI * Math.pow(radius, 2);
        
        System.out.println(area);
    }
}
```
***

**Liquid pressure:**


```java

```
***