## JetBrains Academy: Function composition

**Composing predicates:**

_Write the `disjunctAll` method that accepts a list of `IntPredicate`'s and returns a single `IntPredicate`. The result predicate is a disjunction of all input predicates._

_If the input list is empty then the result predicate should return false for any integer value (always false)._
```java
/**
 * The method represents a disjunct operator for a list of predicates.
 * For an empty list it returns the always false predicate.
 */
public static IntPredicate disjunctAll(List<IntPredicate> predicates) {
    return predicates.stream()
                     .reduce(initialValue -> false, IntPredicate::or);
}
```
***

**The chain of responsibility:**

Overview:

_The chain of responsibility pattern is a object-oriented design pattern that processes a request through a series of handlers (a chain). The request (or something else) is sent from one handler to another and processed by one or all of these handlers in the chain._

_In more detail: https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern_

_Usually, to implement this design pattern follow classes and method are created:_

* _**a general handler** is an abstract class or interface with a method **handle/process/etc** and a method to set a next handler_
* _one or more **concrete handlers** that implement the general handler_

_Using functional style we can implement it more simple. Instead of writing all concrete handlers we can write lambda expressions (or method references). For setting next handler it's possible to use function composition in similar to functions way._

Problem:

_There is a class **Request(data: String)** for representing some XML requests in a payment system. The class has a getter method `getData()` and a constructor with one argument (`data`). See below._

_Typically, the value of `data` looks like shown below (in a human-readable format, in processing it's a single line string)._
```
<request>
  <transaction>
    <type>payment</type>
    <sum>100000</sum>
    <order_id>e94dc619-6172-4ffe-aae8-63112c551570</order>
    <desc>We'd like to buy an elephant</desc>
  </transaction>
  <digest>CZVMYTgc3iiOdJjFP+6dhQ==</digest>
</request>
```
_You should to write the chain of responsibility pattern in functional style for stage-by-stage request creating._

_For this:_
1. _write a functional interface RequestHandler with a single abstract method handle and a default method; the first is needed for using lambda expressions and should accept a Request and returns new Request with changed data, the second is for combining several handlers into the one._
2. _create a commonRequestHandler combined from three existing handlers: wrapInTransactionTag, createDigest and wrapInRequestTag._

_Important. Use the provided template for your solution. Do not change it and read comments in the code. The template is long enough, scroll it to the bottom. All comments where your code is expected start with !!!_

_In the next step, you can read how the requests should be created. Keep in mind, all handlers with logic are already implemented and available for you. You need to write only a suitable functional interface and compose all existing handlers as functions into one commonRequestHandler to follow the described algorithm._

The algorithm for creating a XML request:

﻿0) Initial request data looks like shown below (it contains only business data).

<type>payment</type><sum>100000</sum><order_id>e94dc619-6172-4ffe-aae8-63112c551570</order><desc>We'd like to buy an elephant</desc>
1) First, a tag <transaction>...</transaction> is added as border of the data (data is wrapped in the tag). The result:

<transaction><type>payment</type><sum>100000</sum><order_id>e94dc619-6172-4ffe-aae8-63112c551570</order><desc>We'd like to buy an elephant</desc></transaction>
2) Then, a digest (MD5) is calculated for entire data created on the previous stage and added as a new tag. The result:

<transaction><type>payment</type><sum>100000</sum><order_id>e94dc619-6172-4ffe-aae8-63112c551570</order><desc>We'd like to buy an elephant</desc></transaction><digest>CZVMYTgc3iiOdJjFP+6dhQ==</digest>
3) After that, the data is wrapped in a tag <request>...</request> as shown below. The request is completed.

<request><transaction><type>payment</type><sum>100000</sum><order_id>e94dc619-6172-4ffe-aae8-
63112c551570</order><desc>We'd like to buy an elephant</desc></transaction>
<digest>CZVMYTgc3iiOdJjFP+6dhQ==</digest></request>
So, if you have a request data as shown in stage 0, the algorithm should to generate the result as shown in stage 3.

Note, each stage is already implemented for you in a specific RequestHandler.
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