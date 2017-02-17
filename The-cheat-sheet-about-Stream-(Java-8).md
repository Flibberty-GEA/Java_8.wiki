(Note: In all future examples, we assume that the factory methods of the Collectors class are statically imported using import static java.util.stream.Collectors.*.)

the code reads closer to the problem statement.

This new way of writing code is very different from how you would process collections before Java SE 8. However, it has many benefits. First, the Streams API makes use of several techniques such as laziness and short-circuiting to optimize your data processing queries. Second, streams can be parallelized automatically to leverage multicore architectures. 

In the first part of this series, you saw that streams let you process collections with database-like operations.

The Java API designers are updating the API with a new abstraction called Stream that lets you process data in a declarative way. 

## Hierarchy

![java_util_stream](https://lh3.googleusercontent.com/-V4sp3zNtVJU/VqWNTQCqjII/AAAAAAAAAvA/Rdfq6fmwsGI/java_util_stream_thumb%25255B2%25255D.png?imgmax=800)

To understand Java stream processing, we need to understand 4 stream interfaces(Stream<T>,IntStream,LongStream and DoubleStream), 1 Collecor interface and 1 Collectors class. 

The above only has most important components for understanding package java.util.stream.  

Stream provide operations on every element in the stream, then reduce the element to final result. 

On the above diagram, we can see the four most important stream interfaces in pink. They can again be divided into 2 groups, streams for numbers and stream for other non-number object. You can roughly think streams for number, IntStream/LongStream/DoubleStream, are special cases for Stream<T>, by set Generic Type T to Integer/Long/Double and add special methods for number manipulation like average(), sum().

All 4 streams has collect(supplier, accumulator, combiner) method. Method collect() provides the most general way to finally do the reduce. In order to make collect(Collector<? super T,A,R> collector) easy to use, JDK provides the helper class Collectors with a bunch of static methods to create instance of Collector as input argument.

Further more, there's also reduce() methods for all stream, you can think them like simplified version of collect().

Besides many out-of-box functions for reduction, you can also use Collector and Collectors for more generic reduction operation.

For number streams, in most cases, we don't need to use collect() at all, JDK provides shortcut methods, like average(),sum(),max(),min(), are good enough.


## Collectors

The main purpose of class Collectors is to create Collector instance as input argument of stream's collect() method just like previous example. 

JDK provides class Collectors to make create Collector instance easily, so usually you don't play with Collector interface directly. But to better understand the stream process, you need at least know what a collector really does. 



You might say, “Wait a minute; I can already do that with other stream methods, such as reduce(), max(), and min(), so why are you showing me this?” You will see later that we can combine collectors to build more-complex queries (for example, grouping plus averaging), so it is handy to know about these built-in collectors as well. 

You can see that the Stream API is really expressive; we are now building some really interesting queries that can be written concisely. Can you imagine going back to processing a collection iteratively?
