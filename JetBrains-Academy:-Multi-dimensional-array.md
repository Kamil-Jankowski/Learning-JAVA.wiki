## JetBrains Academy: Multi-dimensional array

**Fill the matrix by numbers:**


```java

```
***

**Rotate a rectangle array:**


```java

```
***

**Swap the columns:**

_Given a two-dimensional array (matrix) and the two numbers: i and j. Swap the columns with indexes i and j within the matrix._

_Input contains matrix dimensions n and m, not exceeding 100, then the elements of the matrix, then the indexes i and j._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int rows = scanner.nextInt();
        int elementsInRow = scanner.nextInt();
        int[][] matrix = new int[rows][elementsInRow];

        for (int i = 0; i < rows; i++){
            for (int j = 0; j < elementsInRow; j++){
                matrix[i][j] = scanner.nextInt();
            }
        }

        int index1 = scanner.nextInt();
        int index2 = scanner.nextInt();

        int[][] newMatrix = new int[rows][elementsInRow];
        for (int i = 0; i < rows; i++){
            for (int j = 0; j < elementsInRow; j++){
                if (j == index1){
                    newMatrix[i][j] = matrix[i][index2];
                } else if (j == index2){
                    newMatrix[i][j] = matrix[i][index1];
                } else {
                    newMatrix[i][j] = matrix[i][j];
                }
                System.out.printf("%d ", newMatrix[i][j]);
            }
            System.out.println();
        }
    }
}
```
***

**The star figure:**


```java

```
***

**Cinema:**


```java

```
***

**Spiral:**


```java

```
***

**Sum of neighbours:**

_Write a program, which inputs the rectangular matrix from a sequence of lines, ending with a line, containing the only word **"end"** (without the quotation marks)._

_The program should output the matrix of the same size, where each element in the position `(i, j)` is equal to the sum of the elements from the first matrix on the positions `(i-1, j)`, `(i+1, j)`, `(i, j-1)`, `(i, j+1)`. Boundary elements have neighbours on the opposite side of the matrix. In the case of one row or column, the element itself may be its neighbour._
```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String data = "";
        int numberOfRows = 0;
        int elementsInTheRow = 0;

        while (scanner.hasNextLine()){
            String tmp = scanner.nextLine();
            if (tmp.contains("end")) {
                break;
            } else {
                data = data.concat(tmp).concat(" ");
            }
            numberOfRows++;
        }
        // creating array of Strings
        String[] array = data.split(" ");
        // creating matrix of ints
        elementsInTheRow = array.length / numberOfRows;
        int[][] matrix = new int[numberOfRows][elementsInTheRow];
        // filling the matrix with input
        for (int i = 0; i < numberOfRows; i++){
            for (int j = 0; j < elementsInTheRow; j++){
                matrix[i][j] = Integer.parseInt(array[j+(i*elementsInTheRow)]);
            }
        }
        // creating new matrix
        int[][] neighbours = new int[numberOfRows][elementsInTheRow];
        // filling neighbours matrix with calculated values
        for (int i = 0; i < numberOfRows; i++){
            for (int j = 0; j < elementsInTheRow; j++){
                neighbours[i][j] =  matrix[i][(j-1) < 0 ? j-1+elementsInTheRow : j-1] +
                                    matrix[i][(j+1) >= elementsInTheRow ? j+1-elementsInTheRow : j+1] +
                                    matrix[(i-1) < 0 ? i-1+numberOfRows : i-1][j] +
                                    matrix[(i+1) >= numberOfRows ? i+1-numberOfRows : i+1][j];
            }
        }

        // printing
        for (int i = 0; i < numberOfRows; i++){
            for (int j = 0; j < elementsInTheRow; j++){
                System.out.printf("%d ",neighbours[i][j]);
            }
            System.out.println();
        }
    }
}
```
***

**Symmetric matrix:**

_Given the number n, not exceeding 10, and a matrix of size n × n._

_Check whether this matrix is symmetric in relation to the main diagonal. Output the word “YES”, if it is symmetric and the word “NO” otherwise._
```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        final int size = scanner.nextInt();
        int[][] matrix = new int[size][size];
        boolean symmetric = true;

        for (int i = 0; i < size; i++){
            for (int j = 0; j < size; j++){
                matrix[i][j] = scanner.nextInt();
            }
        }

        for (int i = 0; i < size; i++){
            for (int j = 0; j < size; j++){
                if (matrix[i][j] != matrix[j][i]){
                    symmetric = false;
                    break;
                }
            }
        }
        System.out.println(symmetric ? "YES" : "NO");
    }
}
```
***

**Maximum element in a matrix:**


```java

```
***

**Check Sudoku:**


```java

```
***

**Pretty looking pattern:**


```java

```
***