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