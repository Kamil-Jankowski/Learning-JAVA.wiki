## JetBrains Academy: Map

**Creating a map:**

_Create **TreeMap** by name map in any way known to you and fill it with the following three key - value pairs:_
```
Omega - 24
Alpha - 1
Gamma - 3
```
_where strings - keys and numbers - values._
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        SortedMap<String, Integer> map = new TreeMap<>();
        map.put("Omega", 24);
        map.put("Alpha", 1);
        map.put("Gamma", 3);

        System.out.println(map);
    }
}
```
***

**Processing maps - 2:**

_Modify and return the given map as follows:_
_if the first key % 2 != 0 return sub-map from First Key inclusive to FirstKey+4 inclusive in descending order_
_else return sub-map from LastKey-4 inclusive to the Last Key inclusive in descending order_

Sample Input 1:<br>
`1:one 2:two 3:three 4:four 5:five 6:six 7:seven`

Sample Output 1:<br>
* _5 : five_
* _4 : four_
* _3 : three_
* _2 : two_
* _1 : one_
```java
import java.util.*;

class MapUtils {

    public static NavigableMap<Integer, String> getSubMap(NavigableMap<Integer, String> map){
        if(map.firstKey() % 2 != 0){
            int upperBound = map.firstKey()+5;
            SortedMap<Integer, String> variant1 = map.headMap(upperBound);
            return ((NavigableMap<Integer, String>)variant1).descendingMap();
        } else {
            int lowerBound = map.lastKey()-4;
            SortedMap<Integer, String> variant2 = map.tailMap(lowerBound);
            return ((NavigableMap<Integer, String>)variant2).descendingMap();
        }
    }
}

/* Do not modify code below */
public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        TreeMap<Integer, String> map = new TreeMap<>();
        Arrays.stream(scanner.nextLine().split("\\s")).forEach(s -> {
            String[] pair = s.split(":");
            map.put(Integer.parseInt(pair[0]),pair[1]);
        });
        NavigableMap<Integer, String> res = MapUtils.getSubMap(map);
        res.forEach((k, v) -> System.out.println(k + " : " + v));
    }
}
```
***

**Sherlock Holmes - 2:**

_For this problem, imagine that you are Sherlock Holmes. You've deduced that the clues are somehow hidden within the pairs of words that contain only the same letters with the same frequencies. To crack the case, you now need to find out how many characters must be deleted to get such words (character sequences) from the given ones._

_For example: for two words "case" and "seal" you'll need to remove characters "c" and "l" respectively to get "ase" and "sea". In this case, the answer is 2 ("c" and "l")._

_Remember: these "words" are case-insensitive._
```java

```
***

**Spell checker:**

_The simplest spell checker is based on a list of known words. Every word in the checked text is searched for in this list and, if such a word was not found, it is marked as erroneous._

_Write this spell checker._

_The first line of the input contains **d** – number of records in the list of known word. Next go **d** lines contain one known word per line, next — the number **l** of lines of the text, after which — **l** lines of the text._

_Write a program that outputs those words from the text, which are not found in the dictionary (i.e. erroneous). Your spell checker should be case insensitive. The words are entered in an arbitrary order. Words, which are not found in the dictionary, should not be duplicated in the output._
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int dictionaryLines = Integer.parseInt(scanner.nextLine());
        SortedMap<String, Integer> dictionary = new TreeMap<>();
        for(int i = 1; i <= dictionaryLines; i++){
            dictionary.put(scanner.nextLine().toLowerCase(), i);
        }

        int inputLines = Integer.parseInt(scanner.nextLine());
        Set<String> text = new HashSet<>();
        for(int i = 0; i < inputLines; i++){
            text.addAll(Arrays.asList(scanner.nextLine().toLowerCase().split(" ")));
        }

        // check if map dictionary contains key equal to provided words
        for (String word : text) {
            if (!dictionary.containsKey(word)){
                System.out.println(word);
            }
        }
    }
}
```
***

**Displaying pairs:**

_The map is given. Output each its key-value pair in the loop with a new line._

_Each line must be in form of key=value (for example, Gamma=3)._
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> map = new TreeMap<>();
        map.put("Gamma",  3);
        map.put("Omega", 24);
        map.put("Alpha",  1);

        Set<String> keys = map.keySet();
        for (String key : keys){
            System.out.println(String.format("%s=%d", key, map.get(key)));
        }
    }
}
```
***

**Task:**


```java

```
***