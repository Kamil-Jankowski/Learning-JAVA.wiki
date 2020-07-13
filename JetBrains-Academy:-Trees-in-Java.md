## JetBrains Academy: Trees in Java

**The height of a tree (v1):**

_One more way to represent a tree in computer memory is to store it as an array of parents. For example, an array of parents is as follows:_
```
NODE  |  0  |  1  |  2  |  3  |  4  |  5  |  6  |
PARENT|  1  | -1  |  5  |  1  |  0  |  1  |  5  |
```
_The node's **3** parent is **1**, thus **parent[3] = 1**. The node **1** is a root, hence **parent[1] = -1**._

_Your task here is to write a program that finds the height of a tree represented in the described format. The expected time complexity of your algorithm is **O(k<sup>2</sup>)**, where **k** is the number of nodes in a tree._

Input: _The first line contains an integer **k** — the number of nodes of a tree. The next line contains **k** integers corresponding to an array of parents. It is guaranteed that an array represents a correct tree._

Output: _The height of the input tree._
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int size = Integer.parseInt(scanner.nextLine());
        String[] input = scanner.nextLine().split("\\s+");
        int[] parents = new int[size];
        for (int i = 0; i < size; i++) {
            parents[i] = Integer.parseInt(input[i]);
        }

        System.out.println(TreeUtils.checkHeight(parents));
    }
}

class TreeUtils {
    private static int nodeDepth = 1;

    /**
     * Method checks depth/height of a tree from provided array of parents;
     * For example:
     * The node's 3 parent is 1, thus parent[3] = 1
     * The node 1 is a root, hence parent[1] = -1.
     *
     * @param parents - array of ints with number of parent node for each index of array
     * @return height of tree
     */
    public static int checkHeight(int[] parents) {
        int treeDepth = 0;
        for (int parent : parents) {
            checkParent(parent, parents);
            treeDepth = Math.max(nodeDepth, treeDepth);
            resetNodeDepth();
        }

        return treeDepth;
    }

    /**
     * Method checks parent of provided node in parents array 
     * 
     * @param node of with parent we are checking
     * @param parents - array of parents
     * @return parent of the node
     */
    private static int checkParent(int node, int[] parents) {
        if (node == -1) {
            return node;
        }
        nodeDepth++;
        return checkParent(parents[node], parents);
    }

    /**
     * Method resets node depth to default value.
     */
    private static void resetNodeDepth() {
        nodeDepth = 1;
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

**Task:**


```java

```
***