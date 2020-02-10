## JetBrains Academy: Stream pipelines

**The sum of odd numbers:**

_Write a method for calculating **the sum of odd numbers in the given interval (inclusively)** using Stream API._
```java
/**
 * The method calculates the sum of odd numbers in the given range
 *
 * @param start of a range, start >= 0
 * @param end of a range (inclusive), end >= start
 *
 * @return sum of odd numbers
 */
public static long sumOfOddNumbersInRange(long start, long end) {
    return LongStream.rangeClosed(start, end)
                     .filter(num -> num % 2 != 0)
                     .reduce(0, (sum, number) -> sum + number);
}
```
***

**The total sum of canceled transactions:**

_You have two classes:_

* _**Transaction**: uuid: String,  state: State (CANCELED, FINISHED, PROCESSING), sum: Long, created: Date_
* _**Account**: number: String, balance: Long, transactions: List<Transaction>_

_Both classes have getters for all fields with the corresponding names (getState(), getSum(), getTransactions() and so on)._

_Write a method using Stream API that calculates **the total sum of canceled transactions** for all non-empty accounts (**balance > 0**). Perhaps, flatMap method can help you to implement it._
```java
/**
 * Calculates the general sum of canceled transactions for all non empty accounts in the list
 */
 
public static long calcSumOfCanceledTransOnNonEmptyAccounts(List<Account> accounts) {
    return accounts.stream()
                   .filter(account -> account.getBalance() > 0)
                   .flatMap(account -> account.getTransactions().stream())
                   .filter(transaction -> transaction.getState().equals(State.CANCELED))
                   .map(transaction -> transaction.getSum())
                   .mapToLong(x -> x)
                   .sum();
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