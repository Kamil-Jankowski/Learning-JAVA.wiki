## JetBrains Academy: Functional interfaces and lambda expressions

**Max of two integers:**

_Write a lambda expression that accepts two integers arguments and returns max of them._

_Try not to use the Math library._

Solution format: _Submit your lambda expression in **any valid format with ; on the end**._
```java
(x, y) -> x > y ? x : y;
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

_Write a lambda expression that accepts **a list of strings** and returns **new list of distinct strings** (without repeating). The order of elements in the result list may be any (elements will be sorted by the testing system)._

_If the input list doesn't contain any strings then the result list should be empty._

Hints: _it is possible to use sets, maps, lists and so on for helping._

Solution format: _Submit your lambda expression in **any valid format with ; on the end**._
```java
listOfStrings -> {
    List<String> newListOfDistinctStrings = new ArrayList<>();
    for (String word : listOfStrings){
        if (!newListOfDistinctStrings.contains(word)){
            newListOfDistinctStrings.add(word);
        }
    }
    return newListOfDistinctStrings;
};
```
or:
```java
listOfStrings -> {
    Set<String> distinctSet = new HashSet<>(listOfStrings);
    return new ArrayList<>(distinctSet);
};
```
or:
```java
listOfStrings -> new ArrayList<>(new HashSet<>(listOfStrings));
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

_Using closure write a lambda expression that adds **prefix** (before) and **suffix** (after) to its single string argument; prefix and suffix are final variables and will be available in the context during testing._

_All whitespaces on the both ends of the argument must be removed. Do not trim prefix, suffix and the result string._

Solution format: _Submit your lambda expression in **any valid format with ; on the end**._
```java
argument -> prefix + argument.trim() + suffix;
```
***

**A lambda expression with seven arguments:**

_Write a lambda expression that accepts **seven (!) string arguments** and returns a string in uppercase concatenated from all of them (in the order of arguments)._

Solution format: _Submit your lambda expression in **any valid format with ; on the end**._
```java
// with Locale defined:
(a, b, c, d, e, f, g) -> (a+b+c+d+e+f+g).toUpperCase(java.util.Locale.UK);

//without Locale defined:
(a, b, c, d, e, f, g) -> (a+b+c+d+e+f+g).toUpperCase();
```
***

**Ternary predicate:**

_You need to write your own functional interface **(TernaryIntPredicate)** and use it with a lambda expression. The interface must have a single non-static (and non-default) method `test` with **three int arguments** that **returns boolean value**._

_Besides, you need to write a lambda expression with three int arguments using your `TernaryIntPredicate`._

_The lambda expression has to return **true** if all passed values are different otherwise **false**. The name of the instance is `allValuesAreDifferentPredicate`. It should be a **static field**._

Important. _Use the provided template for your solution. Do not change it!_
```java
@FunctionalInterface
public interface TernaryIntPredicate {
    Boolean test(Integer num1, Integer num2, Integer num3);
}

public static final TernaryIntPredicate allValuesAreDifferentPredicate = (a, b, c) -> !a.equals(b) && !b.equals(c) && !a.equals(c);
```
***