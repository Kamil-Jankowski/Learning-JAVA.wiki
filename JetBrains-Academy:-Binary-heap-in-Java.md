## JetBrains Academy: Binary heap in Java

**Simple heap:**

_You are given queries of the following types:_

* _`+ a` adds an element «a» to the heap;_
* _`-` removes the minimum element from the heap;_
* _`?` prints the current depth of the heap._

Clarification: _There will be no removal queries when the heap is empty._

Input: _In the first line is **n**, that is the number of queries. The following **n** lines contain the queries in the ways mentioned above._

Output: _For each depth query print out the current heap’s depth on the new line._
```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int lines = Integer.parseInt(scanner.nextLine());
        MinBinaryHeap myHeap = new MinBinaryHeap(lines);

        for (int i = 0; i < lines; i++) {
            String commandLine = scanner.nextLine();
            InputUtils.executeOperations(commandLine, myHeap);
        }
    }
}
```
```java
class InputUtils {

    /**
     * Method reads array of arguments, firs of which should be command to execute, latter - element;
     * Then it passes matched command to method run for execution along with rest of arguments.
     *
     * @param commandLine - command line of Strings containing command, element (or just command)
     * @param heap - on which matched command will be executed
     */
    public static void executeOperations(String commandLine, MinBinaryHeap heap) {
        String[] arguments = commandLine.split("\\s+");
        String command = arguments[0];
        Command cmd = Command.getCommandFor(command);
        run(Objects.requireNonNull(cmd), heap, arguments);
    }

    /**
     * Method runs the apply method from enum for provided command
     *
     * @param command to be executed
     * @param heap on which we execute the command
     * @param arguments to use with the command: key, value
     */
    private static void run(Command command, MinBinaryHeap heap, String... arguments) {
        command.apply(heap, arguments);
    }
}
```
```java
enum Command {
    INSERT("+") {
        @Override
        public void apply(MinBinaryHeap heap, String... arguments) {
            int element = Integer.parseInt(arguments[1]);
            heap.insert(element);
        }
    }, EXTRACT_MIN("-") {
        @Override
        public void apply(MinBinaryHeap heap, String... arguments) {
            heap.extractMin();
        }
    }, CHECK_HEAP_DEPTH("?") {
        @Override
        public void apply(MinBinaryHeap heap, String... arguments) {
            System.out.println(heap.depth());
        }
    };

    private final String command;

    Command(String command) {
        this.command = command;
    }

    /**
     *
     * @param symbol of command
     * @return Command object which value matches provided symbol
     * @throws IllegalArgumentException when no symbol matches are found
     */
    public static Command getCommandFor(String symbol) {
        for (Command name : values()) {
            if (name.command.equals(symbol)) {
                return name;
            }
        }
        throw new IllegalArgumentException("Wrong symbol provided: " + symbol + "\n" +
                "Please use following: + / - / ?");
    }

    /**
     *
     * @param heap to be modified by Command object
     * @param arguments command + element to be added or just command
     */
    public abstract void apply(MinBinaryHeap heap, String... arguments);
}
```
```java
class MinBinaryHeap {

    private final int maxSize;
    private int size;
    private final int[] heap;

    public MinBinaryHeap(int maxSize) {
        this.maxSize = maxSize;
        this.size = 0;
        heap = new int[this.maxSize + 1];
        heap[0] = Integer.MIN_VALUE;
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public int depth() {
        int depth = 0;
        for (int i = size; i > 1; i = i / 2) {
            depth++;
        }
        return depth;
    }

    public void insert(int element) throws Overflow {
        int index = ++size;
        if (size > maxSize) {
            throw new Overflow();
        }
        this.heap[index] = element;

        while (heap[index] < heap[index / 2]) {
            swap(index, index / 2);
            index = index / 2;
        }
    }

    public int extractMin() {
        if (isEmpty()) {
            throw new NoSuchElementException("No elements in the heap");
        }
        int popped = heap[1];
        heap[1] = heap[size--];
        minHeapify(1);
        return popped;
    }

    public void convertToMinHeap() {
        for (int pos = size / 2; pos >= 1; pos--) {
            minHeapify(pos);
        }
    }

    private void swap(int fpos, int spos) {
        int tmp = heap[fpos];
        heap[fpos] = heap[spos];
        heap[spos] = tmp;
    }

    /**
     * Method is based on the principle that there is a convenient way of storing binary trees in arrays;
     * where children of the node i will be nodes numbered 2i and 2i+1.
     *
     * @param pos - position of node i in the array
     */
    private void minHeapify(int pos) {
        // if pos is in the middle of the heap array
        if (2 * pos == size) {
            // if element at the pos i is greater than the element at 2i
            if (heap[pos] > heap[2 * pos]) {
                swap(pos, 2 * pos);
                minHeapify(2 * pos);
            }
            return;
        }

        // if pos is in the first half of the heap array
        if (2 * pos <= size) {
            // if element at the pos i is greater than the element at 2i or 2i+1
            if (heap[pos] > heap[2 * pos] || heap[pos] > heap[2 * pos + 1]) {
                // if 21 element is smaller, than it is selected to be swapped with i element on pos index
                if (heap[2 * pos] < heap[2 * pos + 1]) {
                    swap(pos, 2 * pos);
                    minHeapify(2 * pos);
                } else {
                    swap(pos, 2 * pos + 1);
                    minHeapify(2 * pos + 1);
                }
            }
        }
    }

    static class Overflow extends ArrayIndexOutOfBoundsException {
        Overflow() {
            System.out.println("Heap overflow");
        }
    }
}
```
***

**Swaps:**

_Numbers from **1** to **n** are added to `minHeap` in a certain order. For each number find out how many times it changed its position in the `minHeap`. Presume that you use the code that was given in the first part of the lesson._

Clarification: _for addition use method `insert()`, add nodes in the same order as they are in the input._

Input: _In the first line is the number **n**. In the second line, divided by spaces, are **n** numbers from **1** to **n**._

Output: _**n** numbers divided by spaces: **i-th** number indicates the number of position changes of the number **i** in the constructed `minHeap`._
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