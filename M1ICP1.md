**M1ICP1: Cloudera**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP1

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fxrds.acm.org%2Farticle.cfm%3Faid%3D2331054&psig=AOvVaw3Igsiaz4HIFsrOG4ZnWINx&ust=1583033717499000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCJj48MHq9ecCFQAAAAAdAAAAABAJ)

## i. Introduction
In this wiki, I explain what I have done in M1ICP1. In this class, we learned about Cloudera which is an open-source platform for integrating and processing big data. Also, we learned about Hadoop framework and Hadoop Eco-system components. Hadoop framework is designed to allow for the distributed processing of big data using clusters of computers. Hadoop Eco-system consists of several tools that help process large datasets. Examples of the Hadoop Eco-system components are like Hadoop Data File System (HDFS), MapReduce, Hive, Apache Pig, and Sqoop. In addition, we learned how to use Cloudera and store the given datasets in HDFS. First, I download and install VM and Cloudera on my PC. Then I used the given datasets to learn some Hadoop basic commands. Then, I used Cloudera platform to store the given datasets in HDFS and visualize their contents using Hue. I illustrate my work with some screenshots.

## ii. Objectives
M1ICP1 objectives are as follows:
1. To install Cloudera and Virtual machine.
2. To load the dataset in Hadoop HDFS.
3. To learn basic Linux and Hadoop commands.
4. To use the Hue interface to visualize datasets.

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







 
