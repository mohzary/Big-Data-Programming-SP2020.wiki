**M1ICP7: Apache Cassandra**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP1

Video Link: 


| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://spark.apache.org/images/spark-logo-trademark.png)


## i. Introduction

In this wiki, I explain what I have done in M2ICP1. In this class, we learned about Apache Spark. Apache Spark is an open-source analytics engine built on top of Hadoop MapReduce and designed for large-scale data processing. Apache Spark supports distributed cluster computing framework and provides efficient and fast in-memory computations for large datasets. It support multiple programming language such as Java, Python, R, and Scala. Apache Spark components are Spark Core which is the execution engine for spark platform, Spark SQL, Spark Streaming, MLlib (Machine Learning Library), and GraphX.

Resilient Distributed Datasets (RDD) is the main data structure in Apache Spark. Resilient means Apache Spark has the ability to withstand failures. Distributed means dataset is spanning across multiple machines. Dataset is a a collection of partitioned data.

There are to types of RDD operations, first, RDD transformation operations which help to modify RDD contents and create a new RDDs from RDD. Example of transformation operations are Map(), flter(), and FlatMap(). Second, RDD actions operations which help to perform some computation on the RDDs. Example of action operations are collect(), count(), and take(int nummber).

In the ICP, we used Apache Spark to write word count program using Scala programming language. The Word Count programm has at least two Spark Transformations and two Spark Actions. Also, we write a program that takes any input and performs secondary sorting on the data. More information about each problem will be provided in section three.
  
## ii. Objectives

M2ICP1 objectives are as follows:

1. To install Apache Spark.
2. To use IntelliJ IDE to write Scala programs to solve use cases in the lesson plan.
3. To to understand transformation and actions operations in Apache Spark 


## iii. Approaches/Methods:


### Task 1:(Spark Programming):

To Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.

For task 1 I write spark program using Scala to perform word count on text data. First, I retrieved text data from Centers for Disease Control and Prevention agency website about Covid-19 and how we can protect ourselves from getting sick.

-Dataset file:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/datasetfile.png)

After that, I write a program to perform word count. I created spark context which is considered as an entry point to spark and it help connecting to spark cluster. After that, I used textFile() method to load data into spark and create distributed collection of data.

- My word count code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/code.png)

## iv. Conclusion

## References:
