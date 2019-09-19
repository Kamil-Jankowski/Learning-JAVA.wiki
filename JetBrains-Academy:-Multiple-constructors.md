## JetBrains Academy: Multiple constructors

**Time:**

_Here's a class named `Time` with three fields: `hours`, `minutes` and `seconds`._

_Add three constructors to the class:_
* _The first one takes only hours and initializes this field;_
* _The second one takes hours and minutes and initializes the corresponding fields;_
* _The third one takes hours, minutes and seconds and initializes all fields._
```java
class Time {

    int hours;
    int minutes;
    int seconds;

    public Time(int h){
        this.hours = h;
    }

    public Time(int h, int m){
        this(h);
        this.minutes = m;
    }

    public Time(int h, int m, int s){
        this(h, m);
        this.seconds = s;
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