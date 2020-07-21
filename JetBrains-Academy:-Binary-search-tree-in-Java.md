## JetBrains Academy: Binary search tree in Java

**The height of the tree:**

_There is an empty binary search tree and one operation on it – node addition. A sequence of keys is given. What will be the height of the tree after adding all the keys in that order?_

Input: _On the first line – the number of nodes n. On the second line are keys that you need to add to the tree, divided by spaces. It is guaranteed that all the keys are different._

Output: _On the first line print one number: the height of the resulting tree._
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Integer.parseInt(scanner.nextLine());
        String[] keys = scanner.nextLine().split("\\s+");
        BinarySearchTree tree = new BinarySearchTree();
        
        for (String k : keys) {
            int key = Integer.parseInt(k);
            int defaultValue = key;
            tree.insert(key, defaultValue);
        }
        
        int rootLevel = 1;
        System.out.println(tree.height() - rootLevel);
    }
}

class BinarySearchTree {

    private Node root;

    Node insert(Node t, Node parent, int key, int value) {
        if (t == null) {
            t = new Node(key, value, parent);
        } else {
            if (key < t.key) {
                t.left = insert(t.left, t, key, value);
            } else {
                t.right = insert(t.right, t, key, value);
            }
        }
        return t;
    }

    public void insert(int key, int value) {
        root = insert(root, null, key, value);
    }

    private int height(Node n) {
        if (n == null) {
            return 0;
        }

        return findMax(height(n.left), height(n.right)) + 1;
    }
    
    public int height() {
        Node n = root;
        return height(n);
    }

    private int findMax(int a, int b) {
        if (a >= b) {
            return a;
        } else {
            return b;
        }
    }

    static class Node {
        int key;
        int value;
        Node left;
        Node right;
        Node parent;

        public Node(int key, int value, Node parent) {
            this.key = key;
            this.value = value;
            this.parent = parent;
        }
    }
}
```
***

**The in-order traversal:**

_There is an empty binary tree and three operations on it:_

* _`+ x value`: add a node with the key ‘x’ and the value ‘value’;_
* _`- x`: delete the node with the key ‘x’;_
* _`! x new`: change the value of the node with the key ‘x’ to ‘new’._

_Print values of the resulting tree in-order._

Input: _On the first line – the number of queries **n**. On the following **n** lines there are queries of three types: `+ x value`, `- x` and `! x new`._

Output: _On the first line print the values of the resulted tree in-order, divided by spaces._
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