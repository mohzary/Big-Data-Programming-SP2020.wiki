**M2ICP4: Apache Spark - Spark Streaming**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP4

Video Link: 


| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://spark.apache.org/images/spark-logo-trademark.png)


## i. Introduction

In this wiki, I explain what I have done in M2ICP4. In this class, we learned about Spark Streaming. Spark Streaming provides scalable processing for real-time analytics. Real-time streaming data can be ingested from multiple sources like Kafka, Flume, Kinesis, or TCP sockets.

Discretized streaming or DStream is Spark Stream abstraction which represents a continuous stream of data (a sequence of RDDs). Spark Streaming has APIs for Scala, Java, and Python. In this is ICP we used Python to implement two tasks provided in the lesson plan. We used PySpark library in order to have access to Spark functionalities. 

Streaming Context is the entry point (interface) to Spark streaming capabilities. When we define a new streaming context instance we can determine the streaming batch interval time.

In the ICP, we used Apache Spark to write three Python programs that perform the following operations: 
*  **Part 1**:

1.    Write a Python program to create 30 files one by one in each 5 seconds interval. These files will store content dynamically from 'lorem.txt'.

2.    Write a Python program that creates streaming of text from logs files. This spark streaming will execute every 3 seconds and it will perform words count operation on each log file.

*  **Part 2**:

1.   Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

## ii. Objectives

M2ICP3 objectives are as follows:

1. To install Apache Spark.
2. To use PyCharm IDE to write Python programs to solve use cases in the lesson plan.
3. To understand how to create a DStream that represents streaming data 
4. To understand transformation and actions operations in Spark Streaming 
 

## iii. Approaches/Methods:

**Part(1):**

***

**Part(2):**

##Referances:

[1].

[2].

[3].

