## JetBrains Academy: Reading files

**Find the greatest number in a file:**

_There is a [file](https://github.com/Kamil-Jankowski/Learnig-JAVA/blob/Kamil-Jankowski-adding_files_to_read/files/dataset_91007.txt) containing a sequence of integers separated by spaces._

_Download it and write a Java program that finds the greatest number in this file._
```java
import java.util.Scanner;
import java.io.*;

public class FindMax {
    public static void main (String[] args){
	long max = 0;
	String pathToFiles = "(...)\\dataset_91007.txt";
	File plik = new File(pathToFiles);

	try (Scanner scanner = new Scanner(plik)){
	    while (scanner.hasNext()){
	        long temp = scanner.nextLong();
		max = temp > max ? temp : max;
	    }
	} catch (FileNotFoundException e){
	    System.out.println("File not found");
	}
	System.out.println(max);
    }
}
```
***

**Count numbers in a file:**

_There is a [file](https://github.com/Kamil-Jankowski/Learnig-JAVA/blob/Kamil-Jankowski-adding_files_to_read/files/dataset_91022.txt) containing a sequence of integers separated by spaces._

_Download it and write a Java program and count numbers which are greater than or equal to 9999._
```java
import java.util.*;
import java.io.*;

public class FileReadingCounter{
    public static void main(String[] args){
	int counter = 0;
	String pathToFile = "(...)\\dataset_91022.txt";
	File file = new File(pathToFile);
		
	try (Scanner scanner = new Scanner(file)){
	    while (scanner.hasNext()){
		counter += scanner.nextInt() >= 9999 ? 1 : 0;
	    }
	} catch (FileNotFoundException e){
	    System.out.println(e.getMessage());
	}
	System.out.println(counter);
    }
}
```
***

**Count even numbers:**

_There is a [file](https://github.com/Kamil-Jankowski/Learnig-JAVA/blob/Kamil-Jankowski-adding_files_to_read/files/dataset_91065.txt) containing a sequence of integers. Each number starts with a new line._

_Download the file and write a Java program to count the number of even numbers in this file. You should stop counting if you get 0 or the last number is reached._
```java
import java.util.*;
import java.io.*;

public class CountEven {
    public static void main(String[] args){
        int evenCounter = 0;
        String pathToFile = "E:\\Documents\\_PROGRAMOWANIE_\\Java\\JetBrains\\cwiczenia\\pliki\\dataset_91065.txt";
        File file = new File(pathToFile);

        try (Scanner scanner = new Scanner(file)){
            int temp = scanner.nextInt();
            while (scanner.hasNext() && temp != 0){
                evenCounter += temp % 2 == 0 ? 1 : 0;
                temp = scanner.nextInt();
            }
        } catch (Exception e){
            System.out.println(e.getMessage());
        }
        System.out.println(evenCounter);
    }
}
```
***

**The sum of numbers in a file:**

_There is a [file](https://github.com/Kamil-Jankowski/Learnig-JAVA/blob/Kamil-Jankowski-adding_files_to_read/files/dataset_91033.txt) containing a sequence of integers. Each number starts with a new line._

_Download it and write a Java program to find the sum of these numbers._
```java

```
***

**Task:**


```java

```
***