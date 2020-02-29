**M1ICP2: Hadoop Distributed File System (HDFS)/ MapReduce and Big Data Applications**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP2

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |


![](https://banner2.cleanpng.com/20180811/ie/kisspng-apache-hadoop-logo-hadoop-distributed-file-system-big-data-weekly-quiz-getindata-5b6e73c46d0f95.0828181915339652524467.jpg)

## i. Introduction
In this wiki, I explain what I have done in M1ICP2. In this class, we learned two of the Hadoop Eco-system components which are Hadoop Distributed File System (HDFS) and Hadoop MapReduce. Hadoop Distributed File System (HDFS) is the data storage system used in Hadoop Eco-system. So, dataset files in HDFS can be accessed by other Hadoop applications such as MapReduce, Hive, and Apache Pig. In HDFS, data is distributed and replicated over multiple data nodes (machines) in the cluster. HDFS uses master/slave architecture and it consists of one NameNode (aka master server) and multiple DataNodes. NameNode is responsible for opening, closing, and renaming files and directories. DataNodes perform other operations like read and write requests from the clients. 

Hadoop MapReduce is a framework to process huge amounts of data stored in the HDFS, in parallel, on large clusters of nodes. Hadoop MapReduce framework performs two tasks Map and Reduce. The MapReduce algorithm contains two important tasks, namely Map and Reduce. Map function converts the input dataset into another set of data that is broken down into key/value pairs. Reduce function takes the output from a map to Shuffle and combine them into a smaller set of key/value pairs. Hadoop MapReduce architecture is identical to HDFS architecture. Hadoop MapReduce has single MasterNode and many worker nodes. When a client sends a job to MasterNode, MasterNode divides each job into tasks and assigns tasks to worker nodes.

In the ICP, we used HDFS to store the provided text files. Then, we used Hadoop MapReduce to count the frequency of words in the given text files. 

## ii. Objectives
M1ICP2 objectives are as follows:
1. To load the dataset (text files) in Hadoop HDFS.
2. To use basic Linux and Hadoop commands.
3. To learn how to implement and execute Hadoop MapReduce on Hadoop clusters.
4. To use the Hue interface to visualize the output.

## iii. Approaches/Methods:
First, I used the Intellij IDE to create class files and export the jar file by following the instructions was provided within the source code file. Also, i run the wordcount code on the dataset to check the output.

-WordCount running on Intellij IDE:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP2/screenshots/1.png)

-Frequency of word in the dataset file:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP2/screenshots/2.png)

-Sample of code i used to return the frequency of word that start with letter 'a':

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP2/screenshots/3.png)

- Output of the previous code, it shows all words start with letter "a":

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP2/screenshots/4.png)

The ICP use case aims to use Hadoop MapReduce to show the count of word frequency. So, I download the given datasets sample.txt file and store it in the HDFS. I used the following commands in the terminal to do that:

-To create a new directory in the HDFS:

`hadoop fs -mkdir /user/cloudera/input`

-To load the text file into HDFS:

`hadoop fs -put /home/cloudera/Desktop/dataset1/sample.txt input/`

Now, I used the WordCount jar file to run the MapReduce job on the data file stored in the HDFS. I used the following command:

- To run the MapReduce job:

 `hadoop jar /home/cloudera/WordCount.jar org.myorg.WordCount /user/cloudera/input/sample.txt /user/cloudera/output`

-To list the files in the output directory:

`hadoop fs -ls /user/cloudera/output`

- The output of first task in Hue:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP2/screenshots/5.png)


The second use case in the ICP2 aims to count the frequency of words start with letter ‘a’. To do that, I update the word count java file by changing the Map fnction to perform the required task. I used the following code in the Map function:
` public static class TokenizerMapper
            extends Mapper<Object, Text, Text, IntWritable> {

        private final static IntWritable one = new IntWritable(1);
        private Text word = new Text();

        public void map(Object key, Text value, Context context
        ) throws IOException, InterruptedException {
            StringTokenizer itr = new StringTokenizer(value.toString());
            while (itr.hasMoreTokens()) {
                String token = itr.nextToken();
                if(token.startsWith("a")){
                    word.set(token);
                    context.write(word, one);
                }
            }
        }
    }`

-The output of second task:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP2/screenshots/6.png)

## iv. Datasets
One dataset is provided within the lesson plan. The file is called sample.txt. As requested in the lesson plan, I used the same dataset to perform both use cases.

## v. Conclusion
In this class, I learned how to deal with the Cloudera platform and Hadoop Data File System (HDFS). Also, I learned the Hadoop MapReduce concept by using it to solve the given use cases. 


## References:
[1]. Hadoop with Cloudera VM (the Word Count Example): https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Hadoop-with-Cloudera-VM-(the-Word-Count-Example)

[2]. HDFS Commands Guide: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html




 