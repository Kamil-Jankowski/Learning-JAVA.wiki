## JetBrains Academy: Standard functional interfaces

**Accounts:**

_You have a class `Account(String number, Long balance, boolean isLocked)`, the list **accounts** of type `List<Account>` and the method `filter(List<T> elems, Predicate<T> predicate)` for filtering the given list of type T by the predicate._

_The class `Account` has the next methods: `getNumber()`, `getBalance()`, `isLocked()` for getting the values of the corresponding fields._

_Write code for filtering the **accounts** list in two ways:_

1. _get list with **all non-empty** accounts (balance > 0) and save it to the variable `nonEmptyAccounts`_
2. _get **all non-locked** accounts **with too much money** (balance >= 100 000 000) and save it to the variable `accountsWithTooMuchMoney`_
_The class `Account`, the list `accounts (List<Account>)` and the method `filter(...)` will be available during testing._

Important: _Use the given code template for your solution. Do not change it!_

Example of use the filter method: _The code below gets only even number from the list._
```
List<Integer> numbers = ...List<Integer> evenNumbers = filter(numbers, number -> number % 2 == 0);
```
PS: _it's often called behaviour parametrization because behaviour of the method filter is dependent of the given predicate._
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

**Task:**


```java

```
***