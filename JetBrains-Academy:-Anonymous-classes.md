## JetBrains Academy: Anonymous classes

**An anonymous class with a single method:**


```java

```
***

**An anonymous class with three methods:**

_There is an interface:_
```
interface ThreeMethodsInterface {
    void do1();
    void do2();
    void do3();
}
```
_You should create an anonymous class that implements the given interface and assign the instance to the variable `instance`. The anonymous class must override all methods. The overridden methods `do1`, `do2`, `do3` must output strings "**Implemented do1**", "**Implemented do2**", "**Implemented do3**" respectively to the standard output. The case is important. Each output should be on a new line._
```java
ThreeMethodsInterface instance = new ThreeMethodsInterface(){
    @Override
    public void do1(){
        System.out.println("Implemented do1");
    }

    @Override
    public void do2(){
        System.out.println("Implemented do2");
    }

    @Override
    public void do3(){
        System.out.println("Implemented do3");
    }
};
```
***

**Calculator:**


```java

```
***

**String reverser:**


```java

```
***

**A long process:**


```java

```
***

**Iterations:**

_There are two static methods:_

_1. `static void performIterationsWithCallback(int numberOfIterations, LoopCallback callback)`_<br>
_2. `static void startIterations(int numberOfIterations)`_

_The first method takes a number of iterations for a loop and a callback that is called on each iteration. The second method takes a number of iterations, creates a callback and passes them to the first method._

_The `LoopCallback` interface has a single method:_

```
interface LoopCallback {
    void onNewIteration(int iteration);
}
```
_You should implement the second method. It must create an instance of an anonymous class that implements `LoopCallback` and passes it to the first method. The overridden method `onNewIteration` should output the number of iteration to the standard output on a separate line._
```java
static void performIterationsWithCallback(int numberOfIterations, LoopCallback callback) {
    for (int i = 0; i < numberOfIterations; i++) {
        callback.onNewIteration(i);
    }
}

static void startIterations(int numberOfIterations) {
    performIterationsWithCallback(numberOfIterations, new LoopCallback(){
        @Override
        public void onNewIteration(int number){
            System.out.println("Iteration: " + number);
        }
    });
}
```
***

**Returning values from an anonymous class:**


```java

```
***

**Returning from a method:**

_Java has a standard interface named `java.lang.Runnable` with the single method `run()`. The method has no arguments and returns nothing._

_You should implement the given method `createRunnable` that takes two arguments: `text` and `repeats`. The method must return an instance of an anonymous class implementing `java.lang.Runnable`. The overridden method of the anonymous class should print the `text` to the standard output a specified number of times (`repeats`)._

_Use the provided code template, do not write the standard interface `java.lang.Runnable`._
```java
public static Runnable createRunnable(String text, int repeats) {
    return new Runnable(){
        @Override
        public void run(){
            for (int i = 0; i < repeats; i++){
                System.out.println(text);
            }
        }
    };
}
```
***

**Output names of the methods:**


```java

```
***