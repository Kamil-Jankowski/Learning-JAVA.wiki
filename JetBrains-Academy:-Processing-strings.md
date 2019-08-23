## JetBrains Academy: Processing strings

**Create a euphonious word:**

_All the letters of the English alphabet are divided into vowels and consonants._

* _The vowels are: a, e, i, o, u, y._
* _The remaining letters are consonants._

_A word is considered euphonious if it has not three or more vowels or consonants in a row. Otherwise, it is considered discordant._

_Your task is to create euphonious words from discordant. You can insert any letters inside word. You should output the minimum number of characters needed to create a euphonious word from a given word._

_For example, word "schedule" is considered discordant because it has three consonants in a row - "sch". To create a euphonious word you need to add any vowel between 's' and 'c' or between 'c' and 'h'._
```java
import java.util.*;

public class Euphonius {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String input = scanner.nextLine();
        String[] word = input.split("");
        int counter = 0;
        ArrayList<String> vowels = new ArrayList<>(Arrays.asList(new String[] {"a", "e", "i", "o", "u", "y"}));
                
        for (int i = 0; i < word.length; i++){
            if (word.length - i > 2){
                if(vowels.contains(word[i]) && vowels.contains(word[i+1]) && vowels.contains(word[i+2])){
                    counter++;
                    i++;
                } else if(!vowels.contains(word[i]) && !vowels.contains(word[i+1]) && !vowels.contains(word[i+2])){
                    counter++;
                    i++;
                }
            } else {
                break;
            }
        }
        System.out.println(counter);
    }
}
```
***

**Generating passwords:**

_The password is hard to crack if it contains at least A uppercase letters, at least B lowercase letters, at least C digits and includes exactly N symbols. Also, a password cannot contain two or more same characters coming one after another. For a given numbers A, B, C, N you should output password that matches these requirements._

`3 4 1 8` > `PaSsw0rD`
```java

```
***

**Maximum sequence of the same characters:**

```java

```
***

**Parse URL:**

_You want to hack a website and get all available parameters. Print them "**key : value**". If you find the password (parameter **pass**), you should print it after all parameters. If a parameter doesn't have value print "**not found**"._

_Note: The order of parameters should like as in the url. If a url does not contain parameter **pass**, do not print anything after parameters:
`https://target.com/index.html?pass=12345&port=8080&cookie=&host=localhost`_
```java
import java.util.*;

class UrlParse {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String url = scanner.nextLine();
        String password = null;
                
        String[] websiteAndParameters = url.split("\\?");
        String parameters = websiteAndParameters[1];
        String[] parameter = parameters.split("&");

        for (String p : parameter){
            String[] keyValue = p.split("=");
            if (keyValue.length == 1){
                System.out.println(keyValue[0] + " : not found");
            } else {
                System.out.println(keyValue[0] + " : " + keyValue[1]);
            }
            if (keyValue[0].equals("pass") && keyValue.length > 1){
                password = keyValue[1];
            }
        }
        if (password != null){
            System.out.println("password : " + password);
        }
    }
}
```
***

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

**Convert a date:**

```java

```
***

**Count the number of times "ab" occur in a string:**

_Write a program that reads a string from the standard input and outputs the number of times that "ab" occurs in the string._
```java
import java.util.*;

class AbCounter {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String letters = scanner.nextLine();
        int counter = 0;

        for (int i = 0; i < letters.length()-1; i++){
            if (letters.charAt(i) == 'a'){
                if (letters.charAt(i+1) == 'b'){
                    counter++;
                }
            }
        }
        System.out.println(counter);
    }
}
```
***

**Cutting out the middle of a string:**

_Write a program that reads a string, and then outputs the string without its middle character when the length is odd, and without the middle 2 characters when the length is even._
```java
import java.util.*;

class MiddleOut {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String word = scanner.nextLine();

        if(word.length() % 2 == 0){
            String start = word.substring(0, word.length()/2-1);
            String end = word.substring(word.length()/2+1);
            word = start.concat(end);
        } else {
            String start = word.substring(0, word.length()/2);
            String end = word.substring(word.length()/2+1);
            word = start.concat(end);
        }
        System.out.println(word);
    }
}
```
***

**Double characters:**

_Write a program that reads a string and then output another string with doubled characters._
```java
import java.util.*;

class Double {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String word = scanner.nextLine();
        String wordDouble = "";

        for (int i = 0; i < word.length(); i++){
            char temp = word.charAt(i);
            wordDouble = wordDouble.concat(temp + "" + temp);
        }
        System.out.println(wordDouble);
    }
}
```
***

**Find the first occurrence of the word "the":**

```java

```
***

**Move the first N characters:**

```java

```
***

**Number of occurrences - 1:**

```java

```
***

**Number of occurrences - 2:**

```java

```
***

**Palindrome:**

```java

```
***

**The longest word:**

_In the given string find the first longest word and output it._

_Given a string in a single line. Words in the string are separated by a single space._

_Output the longest word. If there are several such words, you should output the one, which occurs earlier._
```java
import java.util.*;

class Longest {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String sentence = scanner.nextLine();
        String[] words = sentence.split(" ");
        String longest = words[0];

        for (int i = 0; i < words.length-1; i++){
            if (longest.length() < words[i+1].length()){
                longest = words[i+1];
            }
        }
        System.out.println(longest);
    }
}
```
***

**The lucky ticket:**

```java

```
***

**The number of times two chars occur in a string - 1:**

```java

```
***

**The number of times two chars occur in a string - 2:**

```java

```
***

**The percentage of G and C characters:**

```java

```
***