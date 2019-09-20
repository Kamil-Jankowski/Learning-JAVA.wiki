## JetBrains Academy: Interfaces

**Mutable geometric shapes:**

_Suppose, you are writing a geometric engine. Now it includes classes and interfaces `Circle`, `Rectangle`, `Movable` and `Scalable`._

_**You need:**_
1. _to write a new interface `MutableShape` that extends both existing interfaces;_
2. _to implement the new interface by each class;_
3. _to override methods `move` and `scale` in both classes:_
    * _`scale` should multiply the `radius` of a circle by the specified `factor`;_
    * _`scale` should multiply `width` and `height` of a rectangle by the specified `factor`;_
    * _`move` should add `dx` and `dy` to the center of a circle;_
    * _`move` should add `dx` and `dy` to the upper-left corner of a rectangle._

_See the provided code and read comments to understand your task better. Now the code is not compiled._

_**Note:**_
* _do not remove existing classes and their members (including getters and constructors)._
* _do not make your classes and interfaces `public`._

_After your changes, the following code should be compiled:_

```
MutableShape circle = new Circle(2.0f, 3.5f, 10.1f);
 
circle.move(10.1f, 20.2f);
circle.scale(2.2f);
 
((Circle) circle).getRadius();
```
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