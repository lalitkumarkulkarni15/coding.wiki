1. What is immutability? Why is it important? Where can we use immutable objects in real life projects? What is a Record? In which version was it introduced? What is the benefit of a Record? How to create our own immutable class?
2. How to achieve asynchronous processing in Java? What is Completable Future? what are its benefits?
3. What are sealed classes? What are its benefits? Where can we use Sealed classes?
4. What are the enhancements done in switch case in the latest versions of Java?
5. When to use Abstract classes and interfaces after Java 8?
6. Difference between Synchronous Map, Concurrent Hashmap and Hashtable? Performance?
7. How to make an Arraylist threadsafe? Explain copyOnWriteArrayList?
8. Difference between StringBuffer and StringBuilder? When to use which one?
9. Explain some of the methods of object class? 
10. Explain various rules of method overriding and method overloading? 
11. Explain what are the changes done in the java collections after java 8 version?
12. Explain what are the changes done in the jvm memory after java 8 ( including java 8 )?
13. Explain the responsibilities of Stack, native method Stack, method area, heap, String constant pool, metaspace, permgen?
14. Explain the class loader hierarchy Bootstrap, extension and system / application class loader and its responsibilities?
15. Explain the garbage collection cycles and functioning? Refer this [blog](https://www.linkedin.com/posts/alexxubyte_systemdesign-coding-interviewtips-activity-7228789241680404483-jFJh?utm_source=share&utm_medium=member_desktop)
16. Explain how the diamond problem arises in Java? How to resolve it?
17. Explain the significance of serial version uuid during Serialization? What happens if the serial version uuid of the serialised object is different than the deserialised object?
18. Explain wild card mapping in Java Generics?
19. What do you mean by Encapsulation, Abstraction, Polymorphism and Inheritance? With Examples?
20. Difference between Spliterator and iterator and list iterator?
21. Explain the concept of fail safe and fail fast? Examples?
23. Difference between immutable list and unmodifiable list?
24. Explain and list down the features which are added in Java after Java 8 until Java 22?
25. Explain static block, static method and static variables? What is the execution sequence with psvm?
26. Explain the internal working of Collectors.groupingBy() and counting() with an example?
27. Explain the internal working of Collectors.PartitionBy() with an example?
28. Explain the internal working of HashMap, Concurrent HashMap and Synchronised HashMap?
29. Explain the internal working of stream.sorted(Comparator.comparing()) with an example?
30. Explain IntStream.range() working?
31. List down the inbuilt functional interfaces in Java 8? Explain the working of Function, Predicate, Producer, Supplier?

32. What are various intermediate operations of streams in java?
    1. filter(Predicate<? super T> predicate)
    2. map(Function<? super T, ? extends R> mapper)
    3. flatMap(Function<? super T, ? extends Stream<? extends R>> mapper)
    4. distinct()
    5. sorted()
    6. sorted(Comparator<? super T> comparator)
    7. peek(Consumer<? super T> action)
    8. limit(long maxSize)
    9. skip(long n)
    10. mapToInt(ToIntFunction<? super T> mapper), mapToLong(ToLongFunction<? super T> mapper), mapToDouble(ToDoubleFunction<? super T> mapper)
    

33. List down various types of collectors available in built ( terminal operations )? Explain how we can create our own collector?

    1. Collectors.teeing()
    2. Collectors.partitioningBy()
    3. Collectors.groupingBy()
    4. Collectors.maxBy()/minBy()
    5. Collectors.summingDouble/Long/Int() 
    6. Collectors.averagingDouble/Long/Int()
    7. Collectors.summarizingDouble/Long/Int()
    8. Collectors.counting()
    9. Collectors.joining()
    10. Collectors.collectingAndThen()
    11. Collectors.toUnmodifiableMap()
    12. Collectors.toMap()
    13. Collectors.toCollection()
    14. Collectors.toUnmodifiableSet()
    15. Collectors.toSet()
    16. Collectors.toUnmodifiableList()
    17. Collectors.toList()

34. What are parallel streams? What is the default nature of streams? Parallel or Sequential?
35. What is a blocking queue? What are various implementations of blocking queue? Explain working of LinkedBlockingQueue in detail?
36. What is a thread local? when to use it?
37. What is atomic int? When to use it?
38. What is a deadlock? How to prevent it?
39. What is the difference between a deadlock and a race condition?
40. What is a critical section?
41. What is a synchronised block?
42. What is a semaphore?
43. What is a navigable map?
44. What is Immutable List? Difference between unmodifiable list and immutable list?
45. What happen when we write String str = "abc"; internally ?
46. What is Meta space?
47. Explain various encryption algorithms / API available in Java to encrypt data at rest? And how about data in transit?
48. What is the difference between Serialisable and Externalizable interface? When to use which interface?
49. What if we want to serialise transient and static variables in java?

