**M2ICP4: Apache Spark - Spark Streaming**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP4

Video Link: https://youtu.be/4X7BOSKtoR4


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

1. Write a Python program to create 30 files one by one in each 5 seconds interval. These files will store content dynamically from 'lorem.txt'.
2. Write a Python program that creates streaming of text from logs files. This spark streaming will execute every 3 seconds and it will perform words count operation on each log file.

*  **Part 2**:

1.   Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

## ii. Objectives

M2ICP4 objectives are as follows:

1. To install Apache Spark.
2. To use PyCharm IDE to write Python programs to solve use cases in the lesson plan.
3. To understand how to create a DStream that represents streaming data using different methods
4. To understand transformation and actions operations in Spark Streaming 
 

## iii. Approaches/Methods:

**Part(1):**

_**Step(1):**_  I used source code provided with the lesson plan to create 30 files one by one in each 5 seconds interval. These files will store content dynamically from 'lorem.txt'.

-Source Code running in the PyCharm IDE:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/part1-step1-1.png) 

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/part1-step1-2.png)

-Output: (You can see we have created 30 logs files)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/Part1-step1-4.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/Part1-step1-3.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/part1-step1-5.png)


I type python files.py in the terminal to execute the code. In another terminal window, I run the streaming code to perform the word count on the logs files.

_**Step(2):**_ I used source code provided with the lesson plan to creates streaming of text from logs files. This spark streaming will execute every 3 seconds and it will perform words count operation on each log file.

- Source code running in PyCharm IDE:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/Part1-step2-1.png)

- Streaming cod, you can see that we used textFileStream() method to create DStream from logs files. We set the batch interval to be 3 seconds in the streaming context new instance. Then we used Spark Transformations and Actions such as map and reduceByKey to perform some operations on the DStream. Also, we used ssc.start() method to start the streaming process.

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/Part2-step2-2.png)

- Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part1/Part1-step2-3.png)
***

**Part(2):**

_**Step(1):**_ I Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket. After I run the program it will be listening for data coming from the server, I used localhost with port number 9999. 

-Code running in PyCharm IDE: you can see that we used socketTextStream() method to create DStream that represents streaming data from a TCP source, specified as hostname localhost and port 9999. We set the batch interval to be 3 seconds in the streaming context new instance. Then we used Spark Transformations and Actions such as map and reduceByKey to perform some operations on the DStream. Also, we used ssc.start() method to start the streaming process.

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part2/Part2-1.png)

- Programm is running in the terminal:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part2/Part2-2.png)

_**Step(2):**_ We used NetCat, it is a networking tool to read and write data across network connections, using the TCP/IP protocol. I run NetCat using the following command:

-Netcat command to send a text from lorem.txt file through the network:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part2/part2-3.png)

- Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP4/Documentation/Part2/part2-4.png)
 
## References:

[1]. Spark Streaming Programming Guide: https://spark.apache.org/docs/latest/streaming-programming-guide.html

[2]. Netcat Cheat Sheet: https://www.sans.org/security-resources/sec560/netcat_cheat_sheet_v1.pdf

[3]. PySpark: https://spark.apache.org/docs/latest/api/python/index.html

