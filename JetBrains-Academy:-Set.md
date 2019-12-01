## JetBrains Academy: Set

**Creating a set:**

_Create TreeSet by name set in any way known to you and fill it with the following three strings "Gamma", "Alpha", "Omega" ._

_The code for displaying the set is already written._
```java
import java.util.*;

public class Main {

    public static void main(String[] args) {

        TreeSet<String> set = new TreeSet<>();
        set.add("Gamma");
        set.add("Alpha");
        set.add("Omega");

        System.out.println(set);
    }
}

```
***

**Output elements:**

_The set of strings is given._

_`Set<String> nameSet = new TreeSet<>(Arrays.asList("Mr.Green", "Mr.Yellow", "Mr.Red"));`_

_Output each its element in the loop with a new line._
```java
import java.util.*;

public class Main {

    public static void main(String[] args) {

        Set<String> nameSet = new TreeSet<>(Arrays.asList("Mr.Green", "Mr.Yellow", "Mr.Red"));

        for(String name : nameSet){
            System.out.println(name);
        }
    }
}
```
***

**Symmetric difference:**

_Implement a method for finding the symmetric difference of two given sets. Elements in the resulting set can be in any order._
```java

```
***

**Processing sets:**

_Implement two methods._
_The first method should create a set from a string of numbers separated by a space._
_The second method should remove all numbers greater than 10 from the given set._
```java
import java.util.*;

class SetUtils {

    public static Set<Integer> getSetFromString(String str) {
        String[] input = str.split(" ");
        SortedSet<Integer> numbers = new TreeSet<>();
        for (String s : input) {
            numbers.add(Integer.parseInt(String.valueOf(s)));
        }
        return numbers;
    }

    public static void removeAllNumbersGreaterThan10(Set<Integer> set) {
        set.removeIf((Integer element) -> element > 10);
    }

}

/* Do not change code below */
public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String numbers = scanner.nextLine();
        Set<Integer> set = SetUtils.getSetFromString(numbers);
        SetUtils.removeAllNumbersGreaterThan10(set);
        set.forEach(e -> System.out.print(e + " "));
    }
}
```
***

**Removing duplicates and sorting:**

_Write a program that reads a sequence of strings from the standard input and displays them in a lexicographic order without duplicates._

_Try to write your solution using a set._

Input data format:<br>
_The first line contains the size of a string sequence. Next lines contain strings._

Output data format:<br>
_A sorted sequence of strings without duplicates. Each string must be in a new line._
```java

```
***