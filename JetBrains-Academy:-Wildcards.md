## JetBrains Academy: Wildcards

**List multiplicator:**

_You are provided with the backbone of ListMultiplicator class that has multiple methods that take list and multiplies its content specified number of times. The original list content should be changed after method returns. The task is to add implementation to the method without changing its signature._

_You are guaranteed that:_

* list _is not null_
* n _equals or greater than zero_

n _stands for the number of times the original list repeated in the result. So if n equals zero the resulting list should be empty._
```java
/**
    Class to modify
*/

class ListMultiplicator {

    /**
        Multiplies original list provided number of times

        @param list list to multiply
        @param n times to multiply, should be zero or greater
    */
	public static void multiply(List<?> list, int n) {
        multiplyHelper(list, n);
	}
    
    private static <T> void multiplyHelper(List<T> list, int n) {
        final List<T> temp = list;
        List<T> additions = new ArrayList<>();
        if (n > 1) {
            for (int i = 1; i < n; i++) {
                temp.forEach(elem -> additions.add(elem));                
            }
            list.addAll(additions);
        } else if (n == 0) {
            list.clear();
        }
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