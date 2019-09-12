## JetBrains Academy: Exception handling

**String to double conversion:**

_Consider a method that takes a string and converts it to a double. If the input string happen to be null or of an unsuitable format, a runtime exception occurs and the program fails._

_Fix the method so it would catch any exceptions and return the default value 0 (zero) if an exception occurred._
```java
public static double convertStringToDouble(String s) {
    double d = 0.0;
    try {
        d = Double.parseDouble(s);
    } catch (RuntimeException e){
        d = 0.0;
    }
    return d;
}
```
***

**Catching exceptions of the specified types:**

_Consider the two methods: `methodThrowingExceptions` and `methodCatchingSomeExceptions`._

_The first one throws unchecked exceptions of different types._

_Your task is to implement the second method. It must call the first method and catch two types of exceptions:_
* _`ArrayIndexOutOfBoundsException`_
* _`NumberFormatException`_

_Inside the catch block (or blocks) you should print the name of the handled exception class (only name, without packages) to the standard output._

_Other types of exceptions must not be caught by the `methodCatchingSomeExceptions`._
```java
public static void methodCatchingSomeExceptions() {
    try {
        methodThrowingExceptions();
    } catch (ArrayIndexOutOfBoundsException e){
        System.out.println("ArrayIndexOutOfBoundsException");
    } catch (NumberFormatException e){
        System.out.println("NumberFormatException");
    }
}
```
***

**Converting a sequence of numbers:**

_Your task is to write a program that reads a sequence of strings and converts them to integer numbers, multiplying by 10. Some input strings may have an invalid format, for instance: "abc". The sequence is ended by the 0 (zero)._

_If a string can be converted to an integer number, output the number multiplied by 10. Otherwise, output the string "**Invalid user input: X**" where X is the input string. To better understand see examples below._

_To implement this logic, use the exception handling mechanism._

_**Input data format** is a sequence of integer numbers and other strings, each in a new line._

_**Output data format** is a sequence of integer numbers and warnings, each in a new line._
```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String temp = scanner.nextLine();
	String inputs = "";
		
        while (!"0".equals(temp)){
	    inputs += temp + " ";
            temp = scanner.nextLine();
        }
	String[] elements = inputs.split(" ");
		
	for (String i : elements){
	    try {
		System.out.println(Integer.parseInt(i) * 10);
	    } catch (Exception e){
		System.out.printf("Invalid user input: %s\n", i);
	    }
	}
    }
}
```
***