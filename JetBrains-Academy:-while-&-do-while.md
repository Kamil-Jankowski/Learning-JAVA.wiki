## JetBrains Academy: while & do-while

**Collatz conjecture:**

_Given natural number **n**. Generate a sequence of integers, described in the Collatz conjecture:_

_If **n** is an even number, divide it in half, if it is odd, multiply it by **3** and add **1**. Repeat this operation until we get the number 1 as a result._

```java
import java.util.*;

class CollatzConjecture {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int n = scanner.nextInt();

        while (n>0){
            System.out.println(n);
            if(n % 2 == 0 && n != 1){
                n = n/2;
            } else if (n % 2 != 0 && n != 1){
                n = n * 3 + 1;
            } else {
                n--;
            }
        }
    }
}
```

***