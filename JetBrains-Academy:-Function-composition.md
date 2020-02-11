## JetBrains Academy: Function composition

**Composing predicates:**

_Write the `disjunctAll` method that accepts a list of `IntPredicate`'s and returns a single `IntPredicate`. The result predicate is a disjunction of all input predicates._

_If the input list is empty then the result predicate should return false for any integer value (always false)._
```java
TBD

/**
 * The method represents a disjunct operator for a list of predicates.
 * For an empty list it returns the always false predicate.
 */
public static IntPredicate disjunctAll(List<IntPredicate> predicates) {
    return predicates.stream()
                     .map(x -> x)
                     .reduce(initialValue -> false, IntPredicate::or);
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