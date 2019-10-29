## JetBrains Academy: Switch statement

**Harry Potter:**

_Harry Potter needs help identifying what each house means._

_Read a string representing a house and output the following:_
* _if it is "**gryffindor**", output "**bravery**";_
* _if it is "**hufflepuff**", output "**loyalty**";_
* _if it is "**slytherin**", output "**cunning**";_
* _if it is "**ravenclaw**", output "**intellect**";_
* _otherwise, output "not a valid house"._

The problem was taken from the course [ Introduction to JavaScript and React](https://stepik.org/course/3050/promo) by [Ken McGrady](https://stepik.org/users/32110397) and adapted for Hyperskill.
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Locale localePL = new Locale.Builder().setLanguage("pl").setRegion("PL").build();
        Scanner scanner = new Scanner(System.in);
        String house = scanner.nextLine().toLowerCase(localePL);
        String values;
        
        switch (house){
            case "gryffindor":
                values = "bravery";
                break;
            case "hufflepuff":
                values = "loyalty";
                break;
            case "slytherin":
                values = "cunning";
                break;
            case "ravenclaw":
                values = "intellect";
                break;
            default:
                values= "not a valid house";
                break;
        }
        System.out.println(values);
    }
}
```
***

**Direction:**

_Write a program, which reads the number of direction (1 – up, 2 – down, 3 – left, 4 – right, 0 – stay) and outputs the text `move up` (or `move down`, or `move left`, or `move right`, or `do not move` depending on the entered number). If it is a number that does not belong to any of the listed directions, the program should output: `error!`_
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int direction = scanner.nextInt();

        switch (direction){
            case 1:
                System.out.println("move up");
                break;
            case 2:
                System.out.println("move down");
                break;
            case 3:
                System.out.println("move left");
                break;
            case 4:
                System.out.println("move right");
                break;
            case 0:
                System.out.println("do not move");
                break;
            default:
                System.out.println("error!");
                break;
        }
    }
}
```
***

**Floor-space of the room:**

_Residents of the country of Malevia often experiment with the plan of their rooms. Rooms can be triangular, rectangular, and round._
 
_To quickly calculate the floorage it is required **to write a program that gets the type of the room shape and the relevant parameters as input**. The program should output the area of the resulting room._

_The value of 3.14 is used instead of the number π in Malevia._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String roomShape = scanner.nextLine();
        double floorage = 0.0;

        switch (roomShape){
            case "triangle":
                double a = scanner.nextDouble();
                double b = scanner.nextDouble();
                double c = scanner.nextDouble();
                double heron = (a+b+c)/2;
                floorage = Math.sqrt(heron*(heron-a)*(heron-b)*(heron-c));
                break;
            case "rectangle":
                double sideA = scanner.nextDouble();
                double sideB = scanner.nextDouble();
                floorage = sideA * sideB;
                break;
            case "circle":
                double r = scanner.nextDouble();
                floorage = 3.14 * Math.pow(r, 2);
                break;
            default:
                System.out.println("Unrecognizable shape");
                return;
        }
        System.out.println(floorage);
    }
}
```
***

**Task:**


```java

```
***