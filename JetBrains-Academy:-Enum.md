## JetBrains Academy: Enum

**Currencies:**

_Declare an enum `Currency`._

_It should include the following currency codes (according to ISO 4217):_

_**USD** — United States dollar_<br>
_**EUR** — Euro_<br>
_**GBP** — Pound sterling_<br>
_**RUB** — Russian ruble_<br>
_**UAH** — Ukrainian hryvnia_<br>
_**KZT** — Kazakhstani tenge_<br>
_**CAD** — Canadian dollar_<br>
_**JPY** — Japanese yen_<br>
_**CNY** — Chinese yuan_

_You must include all of the codes presented above and nothing else. The constants in the enum can be declared in any order._
```java
public enum Currency{
    USD, EUR, GBP, RUB, UAH, KZT, CAD, JPY, CNY;
}
```
***

**Danger levels:**

_You are given an enum named `DangerLevel`._

_Add an integer field to store danger levels and match the number with each constant:_

_**HIGH** — 3_<br>
_**MEDIUM** — 2_<br>
_**LOW** — 1_

_You should also add the instance method `getLevel` that returns the associated integer number._
```java
enum DangerLevel {
    HIGH(3),
    MEDIUM(2),
    LOW(1);

    private int level;

    DangerLevel(int danger){
        this.level = danger;
    }

    public int getLevel(){
        return level;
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