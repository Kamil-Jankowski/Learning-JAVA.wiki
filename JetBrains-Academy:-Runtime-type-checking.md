## JetBrains Academy: Runtime type checking

**Who is who:**

_You are given a class hierarchy consisting of three classes. The base class is `Employee`. The first subclass is `Developer`, the second subclass is `DataAnalyst`._

_Implement a method `determineWhoIsWho`. The method takes an array of employees. Each element belongs to one of the listed classes. The method should output the type (**DEV**, **EMP** or **DA**) of each element in a new line._

_Use the provided template for your method._
```java
public static void determineWhoIsWho(Employee[] employees) {
    for (Employee employee : employees) {
        if (employee.getClass() == Developer.class){
            System.out.println("DEV");
        } else if(employee.getClass() == DataAnalyst.class){
            System.out.println("DA");
        } else {
            System.out.println("EMP");
        }
    }
}
```
***

**Sort out the classes:**

_You are given 4 classes — `Shape`, `Polygon`, `Square`, `Circle`._

_Classes `Polygon` and `Circle` both extend the class `Shape`, the class `Square` extends the class `Polygon`._

_You need to implement a method that takes `Shape` array and adds every element to one of the provided Lists based on their class._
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