## JetBrains Academy: Currying

**Curried function - 1:**

_Write a curried form of the function **f(x, y, z) = x + y * y + z * z * z** using lambda expressions in Java 8 style. The result and x, y, z must be integer numbers._
```java
x -> y -> z -> x + y * y + z * z * z;
```
***

**Curried function - 2:**

_Write a curried function (using lambdas) that accepts four string arguments and concatenated all in one string following the rules:_

* _**String cases:** in the result string, first and second arguments must be in lower cases and third and fourth in upper cases._
* _**Order of arguments concatenation:** first, third, second, fourth._
```java
x -> y -> z -> u -> x.toLowerCase() + z.toUpperCase() + y.toLowerCase() + u.toUpperCase();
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