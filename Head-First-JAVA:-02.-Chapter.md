## Head First JAVA: 2. Chapter

Pies:
```java
import java.io.*;

class Pies implements Serializable {
	int wielkosc;
	String rasa;
	String imie;

	void szczekaj() {
	    if (wielkosc < 10 ) {
		System.out.println("Hau! Hau! Hau! Hau! Hau! Hau! Hau! Hau! Hau!");
	    } else if (wielkosc > 50) {
		System.out.println("Woof! Woof! Woof!");
	    } else {
		System.out.println("Hau! Hau! Hauuuu!");
	    }
        }
}
```

```java
class PiesTester {
	public static void main (String[] args) {
		Pies p = new Pies();
		p.wielkosc = 8;
		p.szczekaj();
		p.wielkosc = 40;
		p.szczekaj();
		p.wielkosc = 60;
		p.szczekaj();
	}
}
```

***
Gra:
```java
class StarterGry {
    public static void main (String[] args) {
        Zgadywanka gra = new Zgadywanka();
        gra.rozpocznijGre();
    }
}
```

```java

```

```java
class Gracz {
    int liczba = 0; // tu jest zapisywana typowana liczba

    public void zgaduj() {
        liczba = (int) (Math.random() * 10);
        System.out.println("Typuj liczbę: " + liczba);
    }
}
```