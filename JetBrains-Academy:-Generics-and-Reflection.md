## JetBrains Academy: Generics and Reflection

**A talanted baker:**

_Pie company is looking for a talanted baker and you are invited to implement one. The baker's duty is to get orders for bakery and it's varieties and produces it. Class definition and method's backbone follows:_
```
class Paper {}
 
class Bakery {}
 
class Cake extends Bakery {}
 
class ReflexiveBaker {
  
  /**
   * Create bakery of the provided class.
   * 
   * @param order class of bakery to create
   * @return bakery object
   */
  public Object bake(Class order) {
    // Add implementation here
  }
  
}
```
_The task is to redesign method signature types if needed and to add implementation. The bake method should conform to the following:_

* _Create objects of class Bakery or any subclass of it according to class argument_
* _Flag compile-time error if order argument is not Bakery or any subclass of it (e.g. if it is Paper or Object)_

_It's guaranteed that all subclasses of Bakery will have a public parameterless constructor._
```java
/**
 * Class to implement
 */
 
class ReflexiveBaker {

    /**
     * Create bakery of the provided class.
     * 
     * @param order class of bakery to create
     * @return bakery object
     */
    public <T extends Bakery> T bake(Class<T> order) {
        try {
            return order.getDeclaredConstructor().newInstance();
        } catch (NoSuchMethodException | InstantiationException | IllegalAccessException | InvocationTargetException e) {
            throw new AssertionError("Class could not be instantiated.", e);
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