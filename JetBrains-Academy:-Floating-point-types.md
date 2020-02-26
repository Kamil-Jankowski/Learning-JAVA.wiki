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

_Write a program that reads four double values **a**, **b**, **c**, **d** and then evaluates the following expression:_
```
a * 10.5 + b * 4.4 + (c + d) / 2.2
```
_The program should output the result._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double a = scanner.nextDouble();
        double b = scanner.nextDouble();
        double c = scanner.nextDouble();
        double d = scanner.nextDouble();
        
        double result = a * 10.5 + b * 4.4 + (c + d) / 2.2;
        System.out.println(result);
    }
}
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

_Write a program that reads the **density of a liquid** and the **height of a column**, and calculates the **liquid pressure**._

* _We suppose the **gravity** is 9.8 m/s² (Earth)._
* _Do not format the result._

Some explanations:<br>
_When a person swims under the water, water pressure is felt acting on the person's eardrums. The deeper that person swims, the greater the pressure. The pressure felt is due to the weight of the water above the person. As someone swims deeper, there is more water above the person and therefore greater pressure. The pressure a liquid exerts depends on its depth._

_Liquid pressure also depends on the density of the liquid. If someone was submerged in a liquid more dense than water, the pressure would be correspondingly greater. Thus we can say that the depth, density and liquid pressure are directly proportionate. The pressure due to a liquid in liquid columns of constant density or at a depth within a substance is represented by the following formula:_

_**p = ρgh**_

_where:_

_**p** is liquid pressure,_

_**g** is gravity at the surface of overlaying material,_

_**ρ** is density of liquid,_

_**h** is height of liquid column._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double liquidDensity = scanner.nextDouble();
        double columnHeight = scanner.nextDouble();
        double gravity = 9.8;
        
        double liquidPressure = liquidDensity * gravity * columnHeight;
        System.out.println(liquidPressure);
    }
}
```
***