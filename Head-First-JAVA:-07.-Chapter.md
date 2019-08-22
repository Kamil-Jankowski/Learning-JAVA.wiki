## Head First JAVA: 7. Chapter

Potwory:
```java
class Potwor{
	boolean strasz(int x){
	System.out.println("ałłuuuuu");
	return false;
	}
}
```

```java
class Smok extends Potwor{
	boolean strasz(int stopien){
	System.out.println("zioń ogniem");
	return true;
	}
}
```

```java
class Wampir extends Potwor{
	boolean strasz(int x){
	System.out.println("można gryza?");
	return true;
	}
}
```

```java
public class PotworTester {
	public static void main(String[] args){
		Potwor[] ptw = new Potwor[3];
		ptw[0]=new Wampir();
		ptw[1]=new Smok();
		ptw[2]=new Potwor();
		for (int x=0; x<3; x++){
			ptw[x].strasz(x);
		}
	}
}
```
***