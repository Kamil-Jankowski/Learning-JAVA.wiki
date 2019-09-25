## JetBrains Academy: Encapsulating object creation

**Clock factory:**

_There is a hierarchy of clocks with the base interface `Clock` and the class `ClockFactory` to produces instances._

_Implement the method `produce` of the factory. It should return a clock according to the specified type string:_
* _"SAND" - `SandClock`;_
* _"DIGITAL" - `DigitalClock`;_
* _"MECH" - `MechanicalClock`._

_The single constructor of the factory takes the boolean parameter `produceToyClock`. It determines what the factory does when an unsuitable type of clock is passed. If it is `true`, the factory should produce an instance of `ToyClock`, otherwise, return `null`._
```java
class ClockFactory {
    Locale localePl = new Locale.Builder().setLanguage("pl").setRegion("PL").build();

    private boolean produceToyClock;

    public ClockFactory(boolean produceToyClock) {
        this.produceToyClock = produceToyClock;
    }

    /**
     * It produces a clock according to a specified type: SAND, DIGITAL or MECH.
     * If some other type is passed, the method produces ToyClock.
     */
    public Clock produce(String type) {
        type = type.toUpperCase(localePl);
        
        switch(type){
            case "SAND":
                return new SandClock();
            case "DIGITAL":
                return new DigitalClock();
            case "MECH":
                return new MechanicalClock();
            default:
                return produceToyClock ? new ToyClock() : null;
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