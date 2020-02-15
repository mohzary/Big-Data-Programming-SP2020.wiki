**M1ICP3: Hadoop and MapReduce**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP3

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

## i. Introduction
In this wiki, I explain what I have done in M1ICP3. In this class, we learned how to use the Apache Maven, which used to manage a project's build, reporting, and documentation. In the ICP, we used HDFS to store two text files, each file contains a matrix of numbers. Then, we used Hadoop MapReduce to apply matrix multiplication on the two text files and show the output.

**Matrix Multiplication**, to multiply a matrix (A) of size m×n (m: number of rows, n: number of columns) by a matrix (B) of size n×p (n: number of rows, p: number of columns), the (n)s must be the same,
and the result (product matrix) is an m×p (m: number of rows, p: number of columns) matrix.

To solve this problem, **the Mapper function** will produce (key, values) pairs for each element in A up to the number of columns in B. After that, it will generate (key, values) pairs for each element in B up to the number of rows in A. Finally, it will return a set of (key, values) pairs that each key (m,p) will have a list of values from A and B. 

For each key (m,p),**the Reducer function** will sort values starts with A by m in list A. After that, it will sort all values starts with B by m in list B. Next, it will multiply items A and B for the corresponding m value of each list. Then, it will sum up the multiplication result and return the result.

## ii. Objectives
M1ICP2 objectives are as follows:
1. To load the dataset (text files) in Hadoop HDFS.
2. To use basic Linux and Hadoop commands.
3. To learn how to implement and execute Hadoop MapReduce on Hadoop clusters.
4. To use the Hue interface to visualize the output.

## iii. Approaches/Methods:
First, I used the Intellij IDE to create class files and export the jar file by following the instructions was provided within the source code file. Also, it run the wordcount code on the dataset to check the output.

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




 