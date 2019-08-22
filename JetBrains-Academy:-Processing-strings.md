## JetBrains Academy: Processing strings

**Alphabetical order:**

_Write a program that reads a string and output "true" only when the letters of the String are in alphabetical order, otherwise, "false"._

_Assume the empty string is in alphabetical order._

_Note, string can contain only a single character._
```java
import java.util.Scanner;

class Alphabetical {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String letters = scanner.next();
        boolean ordered = true;

        for (int i = 0; i < (letters.length()-1); i++){
            char ch = letters.charAt(i);
            char nextCh = letters.charAt(i+1);
            if (ch <= nextCh){
                continue;
            } else {
                ordered = false;
            }
        }
        System.out.println(ordered);
    }
}
```
***

**Compression algorithm:**

_Upon learning that DNA is not a random string, freshmen of the Bioinformatics Institute from the informatics group suggested using a compression algorithm that compresses repeated characters in a string._

_Encoding is performed as follows:_
_The string **"aaaabbсaa"** is converted into **"a4b2с1a2"**, that is, the groups of the same characters of the input string are replaced by the symbol and the number of its repetitions in this string._

_Write a program, which reads the string, encodes it by this algorithm and outputs the encoded sequence. The encoding must be case sensitive._

_Note, string can be empty or contain only a single character._
```java
import java.util.*;

class Dna {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String dna = scanner.nextLine();
        int counter = 1;

        for(int i = 0; i < (dna.length()-1); i++){
            if(dna.charAt(i) == dna.charAt(i+1)){
                counter++;
            } else {
                System.out.print(dna.charAt(i) +""+ counter);
                counter = 1;
            }
        }
        if (!dna.isEmpty()){
            System.out.print(dna.charAt(dna.length()-1) +""+ counter);
        }else{
            System.out.println("0");
        }
    }
}
```
***

**The (un)-ordered sequence:**

```java

```
***

**The integer barrier:**

```java

```
***

**The Sequence:**

```java

```
***