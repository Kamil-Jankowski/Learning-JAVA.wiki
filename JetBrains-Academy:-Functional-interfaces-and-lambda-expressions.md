## JetBrains Academy: Functional interfaces and lambda expressions

**Max of two integers:**


```java

```
***

**Next even number:**

_Write a lambda expression that accepts a long value and returns a next even number._

_It is guaranteed **an input number is non-negative**._

Solution format: _Submit your lambda expression in **any valid format with ; on the end**._
```java
val -> val %2 == 0 ? val+2 : val+1;
```
***

**Production of all numbers in the range:**

_Write a lambda expression that accepts two long arguments as a range borders and calculates (returns) product of all numbers in this range (inclusively). It's guaranteed that **0 <= left border <= right border**.<br>
If **left border == right border** then **the result is any border**._

Solution format: _Submit your lambda expression in **any valid format with ; on the end**._
```java
(leftBorder, rightBorder) -> {
    long result = 1;
    for (int i = 0; i <= rightBorder-leftBorder; i++){
        result = result * (leftBorder+i);
    }
    return result;
};
```
***

**Getting distinct strings:**


```java

```
***

**Closures - 1:**

_Using closure write a lambda expression that calculates **a*x<sup>2</sup> + b*x + c** where a, b, c are context final variables. They will be available in the context during testing. Note, the result is double._

Solution format: _Submit your lambda expression in **any valid format with ; on the end**._
```java
x -> a * Math.pow(x, 2) + b * x + c;
```
***

**Closures - 2:**


```java

```
***

**A lambda expression with seven arguments:**


```java

```
***

**Ternary predicate:**


```java

```
***