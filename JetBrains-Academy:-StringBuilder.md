## JetBrains Academy: StringBuilder

**Concat all strings without digits:**

_Implement a method to concatenate all strings from the given array to a single long string. You must skip all digits inside the input strings._

_Use `StringBuilder` to solve the problem, because the input array can contain a huge number of strings._
```java
import java.util.Scanner;
import java.util.stream.Stream;

class ConcatenateStringsProblem {

    public static String concatenateStringsWithoutDigits(String[] strings) {
        // write your code with StringBuilder here
        StringBuilder concatenated = new StringBuilder();
        
        for (String elem : strings) {
            concatenated.append(elem);
        }
        
        for (int i = 0; i < concatenated.length(); i++) {
            char currentCharacter = concatenated.charAt(i);
            if (Character.isDigit(currentCharacter)) {
                concatenated.deleteCharAt(i);
                i--;
            }
        }
        
        return concatenated.toString();
        
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String[] strings = Stream
                .of(scanner.nextLine().split("\\s+"))
                .toArray(String[]::new);

        String result = concatenateStringsWithoutDigits(strings);

        System.out.println(result);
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