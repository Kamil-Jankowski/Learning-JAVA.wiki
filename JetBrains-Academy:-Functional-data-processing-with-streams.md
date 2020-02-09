## JetBrains Academy: Functional data processing with streams

**Finding max and min elements:**

_Implement a method for finding min and max elements of a stream in accordance with a given comparator._

_The found elements pass to minMaxConsumer in the following way:_

_`minMaxConsumer.accept(min, max);`_

_If the stream doesn't contain any elements, invoke:_

_`minMaxConsumer.accept(null, null);`_
```java
public static <T> void findMinMax(
        Stream<? extends T> stream,
        Comparator<? super T> order,
        BiConsumer<? super T, ? super T> minMaxConsumer) {
    
    // your implementation here
    Deque<T> sortedElements = stream.sorted(order).collect(Collectors.toCollection(ArrayDeque::new));
    
    if (sortedElements.isEmpty()) {
        minMaxConsumer.accept(null, null);
    } else {
        T min = sortedElements.pollFirst();
        T max = sortedElements.pollLast();
    
        minMaxConsumer.accept(min, max);
    }
```
or
```java
public static <T> void findMinMax(
        Stream<? extends T> stream,
        Comparator<? super T> order,
        BiConsumer<? super T, ? super T> minMaxConsumer) {

    // your implementation here
    List<T> fromStream = stream.collect(Collectors.toList());

    if (fromStream.isEmpty()) {
        minMaxConsumer.accept(null, null);
    } else {
        T min = fromStream.stream().min(order).get();
        T max = fromStream.stream().max(order).get();

        minMaxConsumer.accept(min, max);
    }
    
}
```
***