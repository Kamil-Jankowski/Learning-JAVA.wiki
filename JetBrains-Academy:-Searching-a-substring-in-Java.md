## JetBrains Academy: Searching a substring in Java

**The first occurrence:**

_Given two strings, a pattern and a text. Write a program that prints the first index in which the pattern occurs in the text, or -1 if there are no occurrences._

NB: _the empty string is a substring for any string._
```java
import java.util.*;

public class Main {    
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String pattern = scanner.nextLine();
        String text = scanner.nextLine();
        int firstOccurrence = Substring.findFirstOccurrence(pattern, text);
        
        System.out.println(firstOccurrence);
    }
}

class Substring {
    public static int findFirstOccurrence(String pattern, String text) {
        if (text.length() < pattern.length()) {
            return -1;
        }

        for (int i = 0; i < text.length() - pattern.length() + 1; i++) {
            boolean patternIsFound = true;

            for (int j = 0; j < pattern.length(); j++) {
                if (text.charAt(i + j) != pattern.charAt(j)) {
                    patternIsFound = false;
                    break;
                }
            }

            if (patternIsFound) {
                return i;
            }
        }
        return -1;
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