## JetBrains Academy: Factory method

**Burger store:**

_In this task, you'll be asked to write almost a full working code by yourself. However, you can find some tips in the correct output and in parts of the code._

_Let's create the `BurgerStore`. We will stick to the good old classic and simply create a burger with Bun, Cutlet and Sauce._

**_Sample Output 1:_**
```
Making a Chinese Burger
Putting bun
Putting cutlet
Putting sauce
Done a Chinese Burger

Making a American Burger
Putting bun
Putting cutlet
Putting sauce
Done a American Burger

Making a Russian Burger
Putting bun
Putting cutlet
Putting sauce
Done a Russian Burger
```
_Do not forget that `FactoryMethod` does not include details, it only knows the general creation process._
```java
class TestDrive {
    public static void main(String[] args) throws InterruptedException {
        BurgerStore kamilsBurgers = new BurgerStore();
        kamilsBurgers.orderBurger("Chinese");
        kamilsBurgers.orderBurger("American");
        kamilsBurgers.orderBurger("Russian");
    }
}

abstract class BurgerFactory {

    abstract Burger createBurger(String type);

    Burger orderBurger(String type) throws InterruptedException {
        Burger burger = createBurger(type);
        if (burger == null) {
            System.out.println("Sorry, we are not able to create this kind of burger\n");
            return null;
        }
        System.out.println("Making a " + burger.getName());
        burger.putBun();
        burger.putCutlet();
        burger.putSauce();
        Thread.sleep(1500L);
        System.out.println("Done a " + burger.getName() + "\n");
        return burger;
    }
}

class BurgerStore extends BurgerFactory {
    @Override
    Burger createBurger(String type) {
        switch (type) {
            case "Chinese":
                return new ChineseBurger("Chinese Burger");
            case "American":
                return new AmericanBurger("American Burger");
            case "Russian":
                return new RussianBurger("Russian Burger");
            default:
                return null;
        }
    }
}

abstract class Burger {
    private String name;

    Burger(String name) {
        this.name = name;
    }

    String getName() {
        return name;
    }

    void putBun() {
        System.out.println("Putting bun");
    }

    void putCutlet() {
        System.out.println("Putting cutlet");
    }

    void putSauce() {
        System.out.println("Putting sauce");
    }

}

class ChineseBurger extends Burger {
    ChineseBurger(String name){
        super(name);
    }
}

class AmericanBurger extends Burger {
    AmericanBurger(String name){
        super(name);
    }
}

class RussianBurger extends Burger {
    RussianBurger(String name){
        super(name);
    }
}
```
***

**Clocks:**


```java

```
***

**Laptop store:**


```java

```
***

**Motors:**


```java

```
***

**Phone store:**


```java

```
***

**Robot:**


```java

```
***

**Robot factory:**


```java

```
***