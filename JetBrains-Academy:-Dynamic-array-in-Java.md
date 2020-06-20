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

**Advanced list:**

_There is a linear list. The following commands are given:_

* _`add value` – add an element with value ‘value’ at the end of the list;_
* _`remove idx` – remove the element with index ‘idx’;_
* _`size` – return the number of elements in the array;_
* _`isempty` – determine whether the list is empty or not. Print «true» or «false»;_
* _`contains value` – determine if there is at least one element with value ‘value’ in the array. Print «true» or «false»;_
* _`indexof value` – print the index of the first instance of an element with value ‘value’, '-1' otherwise;_
* _`clear` – clear the array._

Input: In the first line **N** is the total number of commands. **0 ≤ N ≤ 100**. In the following **N** are the aforementioned commands. **-1000 ≤ value ≤ 1000**. It is guaranteed that `remove` command will not be called for a non-existing index.

Output: _For each command `size`, `isempty`, `contains` and `indexof` print the answer on a separate line._
```java

```
***

**Sorted list:**

_There is a linear list. The following commands are given:_

* _`add value` adds an element ‘value’ to the list so that it remains sorted;_
* _`remove idx` removes an element with an index 'idx';_
* _`size` returns the number of elements in the array;_
* _`indexOf` value prints the index of the first instance of an element with the value ‘value’, '-1' otherwise._

Input: _In the first line **N** is the total number of commands, where **0 ≤ N ≤ 100**. In the following **N** lines are the aforementioned commands (**-1000 ≤ value ≤ 1000**). It is guaranteed that `remove` command will not be called for a non-existing index._

Output: _For each command `size` or `indexof` print the answer on a separate line._
```java
import java.io.*;
import java.util.*;

class Main {
    public static void main(String[] args) {
        final int lines;
        String commandLine;

        try (BufferedReader reader = new BufferedReader(new InputStreamReader(System.in))) {
            lines = Integer.parseInt(reader.readLine());
            DynamicArray<Integer> array = new DynamicArray<>();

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
            } else if ("indexof".equals(command)) {
                return Command.INDEX_OF;
            } else if ("size".equals(command)) {
                return Command.SIZE;
            } else {
                throw new AssertionError("Unsupported operation: " + command + ", provide: add/remove/indexof/size");
            }
        }

        public static <T extends Comparable<T>> void run(String inputLine, DynamicArray<T> array) {
            String[] entry = inputLine.split("\\s+");
            String command = entry[0];
            String argument = entry.length > 1 ? entry[1] : "";

            Command cmd = analyze(command);
            cmd.apply(argument, array);
        }
    }

    private enum Command {
        ADD {
            @Override
            public <T extends Comparable<T>> void apply(String argument, DynamicArray<T> array) {
                array.add(argument);
            }
        }, REMOVE {
            @Override
            public <T extends Comparable<T>> void apply(String argument, DynamicArray<T> array) {
                int index = Integer.parseInt(argument);
                array.remove(index);
            }
        }, INDEX_OF {
            @Override
            public <T extends Comparable<T>> void apply(String argument, DynamicArray<T> array) {
                System.out.println(array.indexOf((T) argument));
            }
        }, SIZE {
            @Override
            public <T extends Comparable<T>> void apply(String argument, DynamicArray<T> array) {
                System.out.println(array.size());
            }
        };

        public abstract <T extends Comparable<T>> void apply(String argument, DynamicArray<T> array);
    }

    public static class DynamicArray<E extends Comparable<E>> {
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

        public void add(String element) {
            ensureCapacity();
            int value = Integer.parseInt(element);
            int index = findPlace(value);     // index of the first element that is bigger than provided 'element'
            System.arraycopy(arr, index, arr, index + 1, arraySize - index);
            arr[index] = element;
            arraySize++;
        }

        public void remove(int index) {
            if (index < 0 || index >= arraySize) {
                throw new IndexOutOfBoundsException();
            }
            int moveCount = arraySize - index - 1;
            if (moveCount > 0) {
                System.arraycopy(arr, index + 1, arr, index, moveCount);
            }
            arr[--arraySize] = null;
        }

        /**
         *
         * Method allows to find index of element in sorted array using Binary Search algorithm.
         * @param element
         * @return value of the first appearance of element in the list or '-1' if there is no such element
         */
        public int indexOf(E element) {
            for (int i = 0; i < arraySize; i++) {
                if (element.equals(arr[i])) {
                    return i;
                }
            }
            return -1;
        }

        /**
         *
         * Method allows to find index of element in sorted array using Binary Search algorithm.
         * @param element
         * @return value of the first appearance of value that is bigger than provided element
         */
        private int findPlace(Integer element) {
            int left = 0;
            int right = arraySize - 1;
            int index = 0;

            while (left <= right) {
                int mid = left + (right - left) / 2;

                if (element.compareTo(Integer.parseInt((String) arr[mid])) >= 0) {
                    left = mid + 1;
                    index = mid + 1;
                } else if (element.compareTo(Integer.parseInt((String) arr[mid])) < 0) {
                    right = mid - 1;
                }
            }
            return index;
        }

        public int size() {
            return arraySize;
        }
    }
}
```
***

**Allocated memory:**

_Assume that in addition to the scaling factor, there is a factor responsible for deallocating unnecessary memory after removing elements from the list. You will be given two factors: one for increasing and one for reducing the allocated memory. Following that will be queries for abstract addition and removal of clusters of elements._

_Your task is to return the allocated memory for each 'count' query at that moment. Multiplication on a fraction is rounded up, division by a fraction is rounded down. The initially allocated memory is 2._

Input: _In the first line there's a number of queries and both the scaling (**≥ 1.1**) and down-scaling (**≥ 1.1**) factors. Following that are queries of these types:_

* add count;
* remove count;
* count.

Output: _For every 'count' query, write down the amount of allocated memory at the moment._
```java

```
***