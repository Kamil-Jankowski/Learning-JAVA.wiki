## JetBrains Academy: Rabin-Karp algorithm in Java

**The number of distinct substrings:**

_Given a string **s**. Write a program that counts the number of distinct substrings in **s**. In this problem for a polynomial hash with constants **a = 53** and **m = 10<sup>9</sup> + 9**. It is guaranteed that if hash values for two substrings are equal, then the strings are equal as well._

NB: _Remember about the empty string._
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String text = scanner.nextLine();
        
        int result = RabinKarpClass.countDistinctSubstrings(text);
        System.out.println(result);
    }
}

class RabinKarpClass {
    public static long charToLong(char ch) {
        return (long) (ch - 'A' + 1);            // ch - 65 + 1
    }

    public static int countDistinctSubstrings(String text) {
        int a = 53;
        long m = 1_000_000_000 + 9;
        Set<Long> hashValues = new HashSet<>();
        hashValues.add(-1L);                    // adding emptyString

        for (int i = 0; i < text.length(); i++) {
            String substring = text.substring(i);
            long hash = 0;
            long pow = 1;

            for (int j = 0; j < substring.length(); j++) {
                hash += charToLong(substring.charAt(j)) * pow;
                hash %= m;

                if (j != substring.length() - 1) {
                    pow = pow * a % m;
                }
                hashValues.add(hash);
            }
        }
        return hashValues.size();
    }
}
```
***

**The number of equal substring pairs:**

_Given a string **s** and a set of pairs, where each element represents the starting and the ending position of a substring of **s**. Write a program that counts the number of pairs of equal substrings._

Input: _the first line contains a string **s**. The second line contains an integer **t**. Each of the following **t** lines contains 4 integers **i**, **j**, **k**, and **n** separated by space, such that **0 ≤ i < j ≤ ∣s∣**, **0 ≤ k < n ≤ ∣s∣**._

Output: _the number of pairs, such that **s[i:j]** is equal to **s[k:n]**._

_In this problem for a polynomial hash with constants **a = 53** and **m = 10<sup>9</sup> + 9**. It is guaranteed that if hash values for two substrings are equal, then the strings are equal as well._
```java
import java.io.*;
import java.util.*;

public class Main {

    public static void main(String[] args) {
        String text;
        int lines;
        int counter = 0;

        try (BufferedReader reader = new BufferedReader(new InputStreamReader(System.in))) {
            text = reader.readLine();
            lines = Integer.parseInt(reader.readLine());

            for (int i = 0; i < lines; i++) {
                int[] line = Arrays.stream(reader.readLine().split("\\s+")).mapToInt(Integer::parseInt).toArray();

                String substring_ij = text.substring(line[0], line[1]);
                String substring_kn = text.substring(line[2], line[3]);
                long hash_ij = hash(substring_ij);
                long hash_kn = hash(substring_kn);

                if (hash_ij == hash_kn) {
                    counter ++;
                }
            }

            System.out.println(counter);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

class RabinKarpClass {
    public static long charToLong(char ch) {
        return (long) (ch - 'A' + 1);            // ch - 65 + 1
    }

    public static long hash(String s) {
        int a = 53;
        long m = 1_000_000_000 + 9;

        long hash = 0;
        long pow = 1;

        for (int i = 0; i < s.length(); i++) {
            hash += charToLong(s.charAt(i)) * pow;
            hash %= m;

            if (i != s.length() - 1) {
                pow = pow * a % m;
            }
        }
        return hash;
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