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

**All occurrences:**

_Given two strings, a pattern and a text. Write a program that counts the number of times the pattern occurs in the text and prints indexes of all occurrences._

Input: _two strings, a pattern and a text, each is on a separate line._

Output: _the first line should contain the number of times the pattern occurs in the text. The second line should contain all indexes of occurrences separated by space._

Hint: _an empty string is a substring for any string. The second test sample shows the output format in case a pattern is an empty string._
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