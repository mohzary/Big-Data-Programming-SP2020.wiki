**M1ICP2: Hadoop Distributed File System (HDFS)/ MapReduce and Big Data Applications**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP2

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

## i. Introduction
In this wiki, I explain what I have done in M1ICP2. In this class, we learned two of the Hadoop Eco-system components which are Hadoop Distributed File System (HDFS) and Hadoop MapReduce. Hadoop Distributed File System (HDFS) is the data storage system used in Hadoop Eco-system. So, dataset files in HDFS can be accessed by other Hadoop applications such as MapReduce, Hive, and Apache Pig. In HDFS, data is distributed and replicated over multiple data nodes (machines) in the cluster. HDFS uses master/slave architecture and it consists of one NameNode (aka master server) and multiple DataNodes. NameNode is responsible for opening, closing, and renaming files and directories. DataNodes perform other operations like read and write requests from the clients. 

Hadoop MapReduce is a framework to process huge amounts of data stored in the HDFS, in parallel, on large clusters of nodes. Hadoop MapReduce framework performs two tasks Map and Reduce. The MapReduce algorithm contains two important tasks, namely Map and Reduce. Map function converts the input dataset into another set of data that is broken down into key/value pairs. Reduce function takes the output from a map to Shuffle and combine them into a smaller set of key/value pairs. Hadoop MapReduce architecture is identical to HDFS architecture. Hadoop MapReduce has single MasterNode and many worker nodes. When a client sends a job to MasterNode, MasterNode divides each job into tasks and assigns tasks to worker nodes.

In the ICP, we used HDFS to store the provided text files. Then, we used Hadoop MapReduce to count the frequency of words in the given text files. I illustrate my work with some screenshots.

## ii. Objectives
M1ICP2 objectives are as follows:
1. To load the dataset (text files) in Hadoop HDFS.
2. To use basic Linux and Hadoop commands.
3. To learn how to implement and execute Hadoop MapReduce on Hadoop clusters.
4. To use the Hue interface to visualize the output.

## iii. Approaches/Methods:
First, I install Oracle Virtual Box on my PC. After that, I install Cloudera Platform and run it using Oracle Virtual Box.

- Oracle Virtual Box:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/ovb.png)

- Cloudera Platform running on my PC:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/Cloudera.png)

Next, I download the given datasets Shakespeare.txt and wordlist.txt files.

- Datasets files in the dataset folder:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/datasets.png)

Then, I used the terminal to create a new directory in Cloudera with my last name and load Shakespeare.txt file in HDFS. I use the following commands:

`hadoop fs -ls /user/cloudera`
  
`hadoop fs -mkdir /user/cloudera/mohzary`

`hadoop fs -put /home/cloudera/Desktop/dataset1/Shakespeare.txt`


- Loading dataset in HDFS:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/1.png)


Next, I use the wordlist.txt file to append it to the Shakespeare.txt file which is already in HDFS. I use the following command:

`hadoop fs -appendToFile /home/cloudera/Desktop/dataset1/wordlist.txt /user/cloudera/mohzary/Shakespeare.txt`

- To show how I add wordlist.txt file to Shakespeare.txt file:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/3.png)



I used Hue to visualize files:

- Hue userinterface showing our dataset file:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/4.png) 

As requested in the ICP1, I show the first and last 5 lines of the merged dataset using the following HDFS commands:

- To show the first 5 lines

`hdfs dfs -cat /user/cloudera/mohzary/Shakespeare.txt | head -n 5`

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/7.png)

- To show the last 5 lines

`hdfs dfs -cat /user/cloudera/mohzary/Shakespeare.txt | tail -n 5`

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/8.png)

Finally, I create a new empty text file, I load it into HDFS and append all three datasets.

- To show the new file in HDFS:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/9.png)

- To show how I append other files into the new file:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP1/screenshots/10.png)

## iv. Datasets
Two datasets are provided within the lesson plan. The first file is called Shakespeare.txt, it contains the complete works of William Shakespeare. The second dataset is wordlist.txt, it contains the Moby Word II text by Grady Ward. 

## v. Conclusion
In this class, I learned how to deal with the Cloudera platform and Hadoop Data File System (HDFS). Also, I learned some Hadoop commands to load dataset in HDFS and append another dataset to it. I learned how to use Hue to access datasets file in HDFS and visualize their contents.  







 
