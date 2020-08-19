## JetBrains Academy: Input streams

**Convert to bytes:**

_Read an input text from the console and print it as a sequence of bytes._

_Use `System.in` as input stream directly. Avoid using `Scanner`._
```java
import java.io.InputStream;

class Main {
    public static void main(String[] args) throws Exception {
        InputStream inputStream = System.in;
        int current = inputStream.read();
        
        while (current != -1) {
            System.out.print(current);
            current = inputStream.read();
        }
        
        inputStream.close();
    }
}
```
***

**Reverse input text:**

_Read an input text from the console and print its characters in reversed order._

_Use `Reader` for collecting characters._

_In this task, the input is limited by 50 characters. However, you are welcome to find a solution that does not depend on the input size, which may require some extra knowledge._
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