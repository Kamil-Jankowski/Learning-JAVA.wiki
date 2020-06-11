## JetBrains Academy: Dynamic array in Java

**Simple list:**

_There is a linear list. The following commands are given:_

* _`add value` – add an element with the value ‘value’ at the end of the list;_
* _`remove` – remove the last element;_
* _`size` – return the number of elements in the array._

Input: _In the first line **N** is the total number of commands. **0 ≤ N ≤ 100**. In the following **N** are aforementioned commands. **-1000 ≤ value ≤ 1000**. It is guaranteed that `remove` command will not be called for an empty array._

Output: _for each size command on new lines print the answer._
```java
import java.io.*;
import java.util.*;

class Main {
    public static void main(String[] args) {
        final int lines;
        String commandLine;

        try (BufferedReader reader = new BufferedReader(new InputStreamReader(System.in))) {
            lines = Integer.parseInt(reader.readLine());
            DynamicArray<String> array = new DynamicArray<>();

            for (int i = 0; i < lines; i++) {
                commandLine = reader.readLine();
                InputUtils.run(commandLine, array);
            }


        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static class InputUtils {
        private static Command analyze(String command) {
            if ("add".equals(command)) {
                return Command.ADD;
            } else if ("remove".equals(command)) {
                return Command.REMOVE;
            } else if ("size".equals(command)) {
                return Command.SIZE;
            } else {
                throw new AssertionError("Unsupported operation: " + command + ", provide: put / get / remove");
            }
        }

        public static <T> void run(String inputLine, DynamicArray<T> array) {
            String[] entry = inputLine.split("\\s+");
            String command = entry[0];
            T value = (T) (entry.length > 1 ? entry[1] : "");

            Command cmd = analyze(command);
            cmd.apply(value, array);
        }
    }

    private enum Command {
        ADD {
            @Override
            public <T> void apply(T value, DynamicArray<T> array) {
                array.add(value);
            }
        }, REMOVE {
            @Override
            public <T> void apply(T value, DynamicArray<T> array) {
                array.remove();
            }
        }, SIZE {
            @Override
            public <T> void apply(T value, DynamicArray<T> array) {
                System.out.println(array.size());
            }
        };

        public abstract <T> void apply(T value, DynamicArray<T> array);
    }

    public static class DynamicArray<E> {
        private Object[] arr;
        private int arraySize;

        private static final int DEFAULT_CAPACITY = 10;
        private static final double SCALING_FACTOR = 1.5;

        public DynamicArray() {
            this.arr = new Object[DEFAULT_CAPACITY];
            this.arraySize = 0;
        }

        private void ensureCapacity() {
            if (arr.length == arraySize) {
                arr = Arrays.copyOf(arr, (int) (arr.length * SCALING_FACTOR));
            }
        }

        public void add(E value) {
            ensureCapacity();
            arr[arraySize++] = value;
        }

        public void remove() {
            arr[--arraySize] = null;
        }

        public int size() {
            return arraySize;
        }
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