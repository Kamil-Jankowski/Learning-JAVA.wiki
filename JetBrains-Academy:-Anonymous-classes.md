## JetBrains Academy: Anonymous classes

**An anonymous class with a single method:**

_There is an interface:_
```
interface SingleMethodInterface {
    void doSomething();
}
```
_You should create an anonymous class that implements the given interface and assign the instance to the variable `instance`. The anonymous class must override the method `doSomething()` so that it outputs "**The anonymous class does something**" to the standard output._
```java
SingleMethodInterface instance = new SingleMethodInterface(){
    @Override
    public void doSomething(){
        System.out.println("The anonymous class does something");
    }
};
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

_There is an abstract class `Calculator`:_
```
abstract class Calculator {
    public abstract long sum(long val1, long val2);
    public abstract long subtraction(long val1, long val2);
}
```
_You should create an anonymous class that extends the given class and assign the instance to the variable `anonymousCalculator`._

_The anonymous class must override both abstract methods of the class. The method `sum` should return the sum of its arguments. The method `subtraction` should return the difference between the first and second argument._
```java
Calculator anonymousCalculator = new Calculator(){
    @Override
    public long sum(long val1, long val2){
        return val1 + val2;
    }

    @Override
    public long subtraction(long val1, long val2){
        return val1 - val2;
    }
};
```
***

**String reverser:**

_There is an interface `StringReverser`:_
```
interface StringReverser {
    String reverse(String str);
}
```
_You should create an anonymous class that implements the interface and assign the instance to the variable `reverser`. The anonymous class must override the method `reverse` of the interface. It should return the reversed input string._
```java
StringReverser reverser = new StringReverser(){
    @Override
    public String reverse(String str){
        char[] strings = str.toCharArray();
        char[] reversed = new char[strings.length];
        for (int i = 0; i < strings.length; i++){
            reversed[strings.length-1 - i] = strings[i];
        }
        return String.valueOf(reversed);
    }
};
```
or:
```java
StringReverser reverser = new StringReverser() {
    @Override
    public String reverse(String str) {
        return new StringBuilder(str).reverse().toString();
    }
};
```
***

**A long process:**

_A program system manages a long process. To start the process you should invoke the static method `startLongProcess` that takes a callback. Here is the declaration of this method:_<br>
_`public static void startLongProcess(Callback callback)`_

_The Callback interface has three methods:_
```
interface Callback {
    void onStarted();
    void onStopped(String cause);
    void onFinished(int code);
}
```
_You should create an anonymous class that implements the `Callback` interface and pass the instance to the method `startLongProcess` as an argument. The method will call the passed callbacks at different stages of the process._

_The anonymous class must override all methods of the `Callback` interface (otherwise the code won't be compiled)._

* _The method `onStarted` must print the message "**The process started**" in the standard output._
* _The method `onStopped` takes a cause and print it to the standard output._
* _The method `onFinished` takes a code of the process completion. It should print "**The process successfully finished**" if the process is finished with the code 0, otherwise, the method should print the text "**The process is finished with error: **" plus the given code (for example, "**The process is finished with error: 43**")._
_All strings must be printed without quotes. Each message should be in a new line._

_If the instance (`callback`) of your anonymous class is created correctly, after calling the following code:_
```
callback.onStarted();
callback.onFinished(0);
```
_you will get the following output:_
```
The process started
The process successfully finished
```
_Use the provided code template, do not copy the given class and the method._
```java
startLongProcess(new Callback(){
    @Override
    public void onStarted(){
        System.out.println("The process started");
    }

    @Override
    public void onStopped(String cause){
        System.out.println(cause);
    }

    @Override
    public void onFinished(int code){
        System.out.println(code == 0 ? "The process successfully finished" : "The process is finished with error: " + code);
    }
});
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

_There is an interface `Returner`:_
```
interface Returner {
    public String returnString();
    public int returnInt();
}
```
_You should create an anonymous class that implements the interface and assign the instance to the variable `returner`. The anonymous class must override both methods of the interface. The method `returnString` should capture the string variable `str` from the context and return it, the second method should capture the integer variable `number` from the context and return it. These variables will be accessible during testing._
```java
Returner returner = new Returner(){
    @Override
    public String returnString(){
        return str;
    }

    @Override
    public int returnInt(){
        return number;
    }
};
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

_There is an abstract class:_
```
abstract class SuperClass {    
    public static void method1() { }    
    public void method2() { }    
    public abstract void method3();
}
```
_You should create an anonymous class that extends this abstract class and assign it to the instance variable. The anonymous class should override methods which can be overridden. Each overridden method must print its name to the standard output on a separate line without parentheses "()"._
```java
SuperClass instance = new SuperClass(){
    @Override    
    public void method2(){
        System.out.println("method2");
    }
    
    @Override
    public void method3(){
        System.out.println("method3");
    }
};
```
***