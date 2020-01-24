## JetBrains Academy: Standard functional interfaces

**Accounts:**

_You have a class `Account(String number, Long balance, boolean isLocked)`, the list **accounts** of type `List<Account>` and the method `filter(List<T> elems, Predicate<T> predicate)` for filtering the given list of type T by the predicate._

_The class `Account` has the next methods: `getNumber()`, `getBalance()`, `isLocked()` for getting the values of the corresponding fields._

_Write code for filtering the **accounts** list in two ways:_

1. _get list with **all non-empty** accounts (balance > 0) and save it to the variable `nonEmptyAccounts`_
2. _get **all non-locked** accounts **with too much money** (balance >= 100 000 000) and save it to the variable `accountsWithTooMuchMoney`_
_The class `Account`, the list `accounts (List<Account>)` and the method `filter(...)` will be available during testing._

Example of use the filter method: _The code below gets only even number from the list._
```
List<Integer> numbers = ...
List<Integer> evenNumbers = filter(numbers, number -> number % 2 == 0);
```
PS: _it's often called **behaviour parametrization** because behaviour of the method `filter` is dependent of the given predicate._
```java
List<Account> nonEmptyAccounts = filter(accounts, acc -> acc.getBalance() > 0);

List<Account> accountsWithTooMuchMoney = filter(accounts, acc -> !acc.isLocked() && acc.getBalance() >= 100000000);
```
***

**Ternary operator:**

_Let's combine function to build more complex functions using standard functional interfaces._

_Given the predicate `condition` and two functions `ifTrue` and `ifFalse`. Implement a method `ternaryOperator` which builds a new function returning the result of invoking `ifTrue`, if the predicate is true and otherwise - the result of invoking `ifFalse`._

_Here is an example:_
```
Predicate<Object> condition = Objects::isNull;
Function<Object, Integer> ifTrue = obj -> 0;
Function<CharSequence, Integer> ifFalse = CharSequence::length;
Function<String, Integer> safeStringLength = ternaryOperator(condition, ifTrue, ifFalse);
```
_In the example above, the resulting function returns the length of a string if the reference to the string is not null, otherwise, it returns 0._

Note: _it can be collapsed into a single line, but for clarity, additional variables are used._
```java
public static <T, U> Function<T, U> ternaryOperator(
        Predicate<? super T> condition,
        Function<? super T, ? extends U> ifTrue,
        Function<? super T, ? extends U> ifFalse) {

    return x -> condition.test(x) ? (U) ifTrue.apply(x) : (U) ifFalse.apply(x);

}
```
***

**An infinite numbers supplier:**

_Create a supplier that return integer values from 0 to infinity._

_After first `get()` invocation supplier must return 0. After second - 1, next - 2, 3 etc._
```
Supplier<Integer> sup = getInfiniteRange();
for(int i = 0; i < 5; i++) {
    System.out.print(sup.get() + " ");
}
```
_So this code should print "0 1 2 3 4 "._

_Also it should be possible to use separate suppliers simultaneously._
```
Supplier<Integer> sup1 = getInfiniteRange();
Supplier<Integer> sup2 = getInfiniteRange();
 
for(int i = 0; i < 5; i++) {
    System.out.print(sup1.get() + " " + sup2.get() + " ");
}
```
_For example, this code should print "0 0 1 1 2 2 3 3 4 4 "._
```java
import java.util.function.*;

class FunctionUtils {

    public static Supplier<Integer> getInfiniteRange() {
        Integer[] numbers = {0};
        return () -> numbers[0]++;

        // or:
        // return IntStream.iterate(0, i -> i + 1).iterator()::next;
    }
}
```
***