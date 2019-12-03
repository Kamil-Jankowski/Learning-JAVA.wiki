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