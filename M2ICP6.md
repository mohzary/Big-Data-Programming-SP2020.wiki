**M2ICP6: Apache Spark - Spark GraphX**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP6

Video Link: https://youtu.be/tetPWQuddro

Execution Video link: https://youtu.be/Y-w9EKB1nMM


| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://spark.apache.org/images/spark-logo-trademark.png)


## i. Introduction

In this wiki, I explain what I have done in M2ICP6. In this class, we learned about Graph Frames and GraphX. Spark GraphX is Spark API for graphs and graphs-parallel computation. In Spark GraphX edge RDD consists of the source vertex, destination vertex, and edge attribute. GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs.

In the ICP, we used Apache Spark to write Scala programs that perform the following operations:

**Part 1:**
1. Import the dataset as a CSV file and create data frames directly on import then create a graph out of the data frame created. 
2. Triangle Count
3. Find Shortest Paths w.r.t. Landmarks
4. Apply the Page Rank algorithm on the dataset.
5. Save graphs generated to a file.

**Bonus:**
1. Apply Label Propagation Algorithm
2. Apply the BFS algorithm

## ii. Objectives

M2ICP6 objectives are as follows:

1. To install Apache Spark.
2. To use IntelliJ IDE to write Scala programs to solve use cases in the lesson plan.
3. To understand how to create a Graph out of data frames
4. To understand how to analyze graph data
5. To apply basic graph operation such as shortest path algorithm

## iii. Approaches/Methods:

1. Import the dataset as a CSV file and create data frames directly on import then create a graph out of the data frame created. 

-Code: 

To import data and create data frames:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task1-code1.png)

To create the Graph from edges and vertices that I extracted from data frames using SQL

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task1-code2.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task1-output1.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task1-output2.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task1-output3.png)

2.Triangle Count:
We want to compute the number of triangles passing through each vertex, it returns vertex id and the number of triangles it forms.

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task2-code.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task2-output.png)

3. Find Shortest Paths w.r.t. Landmarks
In this task, I used BFS instead of the shortest path method because the shortest path returns an error and it is not executed.

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/Task3-code.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/Task3-output.png)

4. To apply the Page Rank algorithm on the dataset. It returns page-rank for each vertex and weight for each edge.

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task4-code.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task4-output1.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task4-output2.png)

5. To save graphs generated to a file

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task5-code.png)

-Output:

-Vertices output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task5-output2.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task5-output4.png)

-Edges output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task5-output1.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/task5-output3.png)

**Bonus:** 

1. To apply the Label Propagation Algorithm, it aims to detect communities in a graph, it will return vertex id with class label of the community the vertex belongs to.

2. To apply the BFS algorithm to find the shortest path between source and destination vertex.

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/bonus-code.png)

-Output:

Result of Label Propagation Algorithm

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/Bonus-output1.png)

Shortest path using the BFS algorithm

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP6/Documention/BFS2.png)


## References:

[1]. graph-analytics-with-graphx: http://ampcamp.berkeley.edu/big-data-mini-course/graph-analytics-with-graphx.html

[2]. GraphFrames user guide - Scala: https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html

[3]. GraphFrames Overview: https://graphframes.github.io/graphframes/docs/_site/index.html