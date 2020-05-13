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

**A substring of the maximal length:**

_Given a string **s**. Write a program that finds a substring of the maximal length that appears in **s** at least twice._
```java
import java.io.*;

public class Main {
    public static void main(String[] args) {
        String text;

        try (BufferedReader reader = new BufferedReader(new InputStreamReader(System.in))) {
            text = reader.readLine();

            int longestRepeatedSubstring = RabinKarpClass.longestRepeatedSubstring(text);

            System.out.println(longestRepeatedSubstring);
            
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

class RabinKarpClass {
    
    public static int longestRepeatedSubstring(String text) {
        int length = text.length();
        String[] suffixes = new String[length];

        for (int i = 0; i < length; i++) {
            suffixes[i] = text.substring(i);
        }

        MergeSort.sortString(suffixes, 0, length);

        String lrs = "";

        for (int i = 0; i < length - 1; i++) {
            String common = longestCommonPrefix(suffixes[i], suffixes[i + 1]);
            if (common.length() > lrs.length()) {
                lrs = common;
            }
        }
        return lrs.length();
    }

    public static String longestCommonPrefix(String s, String t) {
        int n = Math.min(s.length(), t.length());
        for (int i = 0; i < n; i++) {
            if (s.charAt(i) != t.charAt(i)) {
                return s.substring(0, i);
            }
        }
        return s.substring(0, n);
    }
}

class MergeSort {
    
    public static void sortString(String[] array, int leftIncl, int rightExcl) {
        // the base case: if subarray contains <= 1 items, stop dividing because it's sorted
        if (rightExcl <= leftIncl + 1) {
            return;
        }

        /* divide: calculate the index of the middle element */
        int middle = leftIncl + (rightExcl - leftIncl) / 2;

        sortString(array, leftIncl, middle);  // conquer: sort the left subarray
        sortString(array, middle, rightExcl); // conquer: sort the right subarray

        /* combine: merge both sorted subarrays into sorted one */
        combine(array, leftIncl, middle, rightExcl);
    }

    private static void combine(String[] array, int left, int middle, int right) {
        int i = left;   // index for the left subarray
        int j = middle; // index for the right subarray
        int k = 0;      // index for the temp subarray

        String[] temp = new String[right - left]; // temporary array for merging

        /* get the next lesser element from one of two subarrays
        and then insert it in the array until one of the subarrays is empty */
        while (i < middle && j < right) {
            if (array[i].compareTo(array[j]) > 0) {
                temp[k] = array[j];
                j++;
            } else {
                temp[k] = array[i];
                i++;
            }
            k++;
        }

        /* insert all the remaining elements of the left subarray in the array */
        for (;i < middle; i++, k++) {
            temp[k] = array[i];
        }

        /* insert all the remaining elements of the right subarray in the array */
        for (;j < right; j++, k++) {
            temp[k] = array[j];
        }

        /* effective copying elements from temp to array */
        System.arraycopy(temp, 0, array, left, temp.length);
    }
}
```
or
```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) {
        String text;

        try (BufferedReader reader = new BufferedReader(new InputStreamReader(System.in))) {
            text = reader.readLine();

            int longestRepeatedSubstring = RabinKarpClass.longestRepeatedSubstringHashed(text);

            System.out.println(longestRepeatedSubstring);
            
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

class RabinKarpClass {
    
    private static long charToLong(char ch) {
        return (long)(ch - 'A' + 1);    // ch - 65 + 1
    }
    
    private static long hash(String s) {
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

    private static long hash2(String s) {
        int a = 97;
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
    
    static int longestRepeatedSubstringHashed(String text) {
        int lrsLength = 0;
        boolean matchFound = false;
        // binary search of number from 1 to text.length() which will be the length of the longest substring
        int left = 0;
        int right = text.length() - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;
            Map<Long, List<Long>> doubleHashed = new HashMap<>();
            // hashing values of substrings of length currently being checked, placing them inside the HashMap,
            for (int i = 0; i <= text.length() - mid; i++) {
                String substring = text.substring(i, i + mid);
                long key = hash(substring);
                long value = hash2(substring);

                if (doubleHashed.containsKey(key)){
                    // if match is found ie. object is already in the Map save it to lrs and its length to lrsLength
                    if (doubleHashed.get(key).contains(value)) {
                        //match found
                        lrsLength = mid;
                        matchFound = true;
                        break;
                    } else {
                        doubleHashed.get(key).add(value);
                        matchFound = false;
                    }
                } else {
                    List<Long> temp = new ArrayList<>();
                    temp.add(value);
                    doubleHashed.put(key, temp);
                    matchFound = false;
                }
            }

            if (matchFound) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return lrsLength;
    }
}
```
or
```java

```
***

**Calculating a substring hash:**


```java

```
***