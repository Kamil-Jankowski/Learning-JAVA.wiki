## JetBrains Academy: Topological sort in Java

**DAG checker:**

_Determine if the given graph is a DAG._

Input: _The first line contains two numbers n and m – the number of nodes in the graph and the number of edges. The next m lines describe edges by their starting point and their endpoint in the graph._

Output: _YES, if the given graph is DAG, and NO, if it is not._
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int nodes = scanner.nextInt();
        int edges = scanner.nextInt();
        Graph graph = new Graph(nodes);

        for (int i = 0; i < edges; i++) {
            int a = scanner.nextInt();
            int b = scanner.nextInt();
            graph.addEdge(a, b);
        }

        String answer = graph.isDAG() ? "YES" : "NO";
        System.out.println(answer);
    }
}

class Graph {
    private final int size;
    private final List<Integer>[] adjList;
    private List<Integer> topSort;
    private boolean[] visited;

    public Graph(int n) {
        this.size = n;
        adjList = new ArrayList[n + 1];
        topSort = new ArrayList<>();
        visited = new boolean[n + 1];

        for (int i = 1; i <= size; i++) {
            adjList[i] = new ArrayList<>();
        }
    }

    public int getSize() {
        return this.size;
    }

    public void addEdge(int a, int b) {
        adjList[a].add(b);
    }

    private void dfs(int node) {
        visited[node] = true;
        for (Integer next : adjList[node]) {
            if (!visited[next]) {
                dfs(next);
            }
        }
        topSort.add(node);
    }

    public List<Integer> topologicalSort() {
        for (int i = 1; i <= size; i++) {
            visited[i] = false;
        }
        topSort.clear();

        for (int i = 1; i <= size; i++) {
            if (!visited[i]) {
                dfs(i);
            }
        }
        Collections.reverse(topSort);
        return topSort;
    }

    public boolean isDAG() {
        topologicalSort();

        for (int i = 0; i < size; i++) {
            for (int j = 0; j <= i; j++) {
                if (adjList[topSort.get(i)].contains(topSort.get(j))) {
                    return false;
                }
            }
        }

        return true;
    }
}
```
***

**Variables and constraints:**

_You are given several variables. There are a few constraints for those variables. Determine if the constraints conflict with each other. In case they don’t, print the number of variables that can take the smallest values._

Input: _The first line contains two numbers **n** – the number of variables, and **m** - the number of constraints. Next **n** lines have names of variables in Latin. The length of a variable name is less than 11. The next **m** lines describe constraints: `{name1} < {name2}` or `{name1} > {name2}`._

Output: _NO, if constraints contradict each other. Otherwise print the number of variables that can take the smallest values._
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