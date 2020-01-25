## JetBrains Academy: Filtering elements

**Omitting long strings:**

_Implement the `omitLongStrings` method that must omit all string with more than or equal to 4._

_Please, use streams to solve the problem._

_Example: `["a", "bbb", "cccc", "dddddd"]` → `["a", "bbb"]`_
```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.*;
import java.util.stream.*;

public class Main {
    // implement method
    private static List<String> omitLongStrings(List<String> strings) {
        strings = strings.stream().filter(word -> word.length() < 4).collect(Collectors.toList());
        return strings;
    }

    public static void main(String[] args) throws IOException {
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        String str = reader.readLine();
        List<String> list = new ArrayList<>(Arrays.asList(str.split(" ")));
        omitLongStrings(list).forEach(System.out::println);
    }
}
```
***

**Numbers filtering:**

_You have two `IntStream`. The first stream contains even numbers and the second stream contains odd numbers. Create the third stream that contains numbers from both streams which is divisible by 3 and 5. After calling `collect(Collectors.toList())` the stream should return sorted list (ascending) of these numbers. Two first suitable numbers in the sorted list must be skipped._
```java
public static IntStream createFilteringStream(IntStream evenStream, IntStream oddStream) {
    return IntStream.concat(evenStream, oddStream)
            .filter(x -> x %3 == 0)
            .filter(x -> x %5 == 0)
            .sorted()
            .skip(2);
}
```
***

**Bad words detecting:**

_You need to implement a method that returns a prepared stream for detecting bad words. The method has two parameters:_

* _a text in which all words are divided by single whitespaces;_
* _a list of bad words._

_After calling `collect(Collectors.toList())` the prepared stream must return the list of bad words found in the text. The result should be dictionary ordered (i.e. sorted lexicographically) and bad words shouldn't repeat._
```java
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Scanner;
import java.util.stream.*;

class BadWordsDetector {
    // implement method
    private static Stream<String> createBadWordsDetectingStream(String text, List<String> badWords) {
        return badWords.stream().filter(n -> text.contains(n)).sorted();
    }

    /* Do not change the code below */
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String[] parts = scanner.nextLine().split(";");

        // the first part is a text
        String text = parts[0];

        // the second part is a bad words dictionary
        List<String> dict = parts.length > 1 ?
                Arrays.asList(parts[1].split(" ")) :
                Collections.singletonList("");

        System.out.println(createBadWordsDetectingStream(text, dict).collect(Collectors.toList()));
    }

}
```
***

**Task:**


```java

```
***