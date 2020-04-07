**M2ICP1: Apache Spark**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP1

Task 1 Video Link: https://youtu.be/u1-RQ1vCMHo

Task 2 Video Link: https://youtu.be/fmeO2lNB-R0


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

-My word count code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/code.png)

In my code I used the following Spark Transformations:

1. FlatMap() Transformation operation within split() methods to split the dataset and return a list of words.

-  FlatMap() method code:
   
   ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/flatMap_transformation.png)


2.  map() transformation operation to create a tuple of key value pairs, where key is the word and the value is number 1. By that we perform the map part on the data.

-   Map() method code:
   
    ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/map_Transformation.png)

3.  I also used reduceBykey() transformation operation to combine values with the same key, by that we perform reduce on the data. Also, I used another transformation methods called sortByKey() to return sorted RDD based on key with large amount of counts.

-   reduceBykey() method code:

    ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/reduceByKey_Transformation.png)

-   sortBykey() method code:

    ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/sortByKeyandSaveAsTextFile.png)

Also, I used the following Actions:

1.   Count() method to return the total number of words in the text file.

-   count() method code:

    ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/count_Action.png)

    ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/NumberofWrods.png)

2.   SaveAsTextFile() method to save RDD into text file inside a output directory with each partitions as separate file.

-    Code and output of saveAsTextFile() method:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/sortByKeyandSaveAsTextFile.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/output2.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/output1.png)

-My Code in the intelliJ IDE:

  ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task1/code3inIntelliJIDE.png)


- Task 1 Source Code:

  https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP1/source/task1

- Task 1 Documentation:

  https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP1/documentation/task1

- Task 1 Dataset:

  https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/source/task1/input/dataset.txt

***

### Task 2:(SSecondary Sorting in Map Reduce):

To write a spark programm that takes an input data and perform Secondary Sorting in Map Reduce.

For task 2 I write spark program using Scala to perform Secondary Sorting. First, I used dataset contains a person’s lastname and firstname. The main goal of this task is to return a records sorted on person’s last name first and then the first name. Also, each output file must contain records with the same last name.

- Dataset file:

  ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task2/Screen%20Shot%202020-04-05%20at%209.36.26%20PM.png)


We know that MapReduce method sort data based on keys not on values. So, to perform secondary sorting we need to create a composite key. We create a new pair RDD from the existing RDD we used map() and split() methods to split data using ",". Then, we map output of split method into key value pairs. After that, we define the number of partitions we want in the reducing function into 2. Next, we group pairs RDD by key and then sort them using value. Finally, we save the output into text files in the output folder.

-   Code in the intelliJ IDE:
    
    ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task2/Screen%20Shot%202020-04-05%20at%209.33.46%20PM.png)


-  output:

   ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task2/Screen%20Shot%202020-04-05%20at%209.33.58%20PM.png)


   ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task2/Screen%20Shot%202020-04-05%20at%209.34.11%20PM.png)

   ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/documentation/task2/Screen%20Shot%202020-04-05%20at%209.34.28%20PM.png)


- Task 2 Source Code:

   https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP1/source/task2/SecondarySorting

- Task 2 Documentation:

  https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP1/documentation/task2

- Task 2 Dataset:

  https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP1/source/task2/SecondarySorting/input/dataset.txt


***


## References:

[1]. Apache Spark: https://spark.apache.org/

[2]. Dataset 1: How to Protect Yourself & Others from Covid-19: https://www.cdc.gov/coronavirus/2019-ncov/prevent-getting-sick/prevention.html 

[3]. Secondary Sorting: https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/

[4]. Dataset 2: https://github.com/stdatalabs/secondarysort/blob/master/dataset/Names.csv