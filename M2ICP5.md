**M2ICP5: Apache Spark - Spark GraphX**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP5

Video Link: https://youtu.be/nG_tSKZkG-Q


| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://spark.apache.org/images/spark-logo-trademark.png)


## i. Introduction

In this wiki, I explain what I have done in M2ICP5. In this class, we learned about Graph Frames and GraphX. Spark GraphX is Spark API for graphs and graphs-parallel computation. In Spark GraphX edge RDD consists of the source vertex, destination vertex, and edge attribute.

In the ICP, we used Apache Spark to write Scala programs that perform the following operations:

**Part 1:**

1. Import the dataset as a CSV file and create data frames directly on import then create a graph out of the data frame created.

2. Concatenate chunks into list & convert to DataFrame

3. Remove duplicates

4. Re-name Columns

5. Output DataFrame

6. Create vertices

7. Show some vertices

8. Show some edges

9. Vertex in-Degree

10. Vertex out-Degree

11. Apply the motif findings.

## ii. Objectives

M2ICP5 objectives are as follows:

1. To install Apache Spark.
2. To use IntelliJ IDE to write Scala programs to solve use cases in the lesson plan.
3. To understand how to create a Graph out of data frames
4. To understand how to analyze graph data

## iii. Approaches/Methods:

To solve icp5 use cases I used Spark with Scala programming language. In this part, I am going to show code and output for each task.

1. Import the dataset as a CSV file and create data frames directly on import then create a graph out of the data frame created.

-Code:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-1-code.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-1-output1.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-1-output2.pnghttps://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-1-output2.png)

2. To concatenate chunks into a list & convert to DataFrame.

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/Part1-2-code.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-2-output.png)

3. Remove duplicates

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-3-code.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-3-output.png)

For (4) and (5) I Re-name Columns after that show dataFrames:

-Code:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-45-code.png)

-Output:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-45-output.png)

For (6), (7), and (8) I select columns that I want to use in both edges and vertices data frames in order to create vertices and edges data frame that includes id, source, destination, and the relationship between two vertices (edge). After that, I generate RDD from data frames to use in the future with Graph method. However, in this use case, I used the graph frame() method to create a graph out of data frames.

-Code:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-678-code.png)

-Output:

-Vertices:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/vertices.png)

-Edges: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/edges.png)

For (9) and (10) we want to return Vertex in-Degree and out-Degree. So, after we created the graph we can call inDegrees to show vertex with its input degree and outDegrees to show vertex with its output degree.

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part1-910-code.png)

-Output:

-inDegree:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/inDegree.png)

-outDegree:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/outDegree.png)

11. To apply the motif findings in order to find some pattern inside the graph using specific expreesion.

-Code:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/part-11-code.png)

-Output: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP5/Documentation/output%2011.png)

## References:

[1]. graph-analytics-with-graphx: http://ampcamp.berkeley.edu/big-data-mini-course/graph-analytics-with-graphx.html

[2]. GraphFrames user guide - Scala: https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html

[3]. Motif findings: https://www.waitingforcode.com/apache-spark-graphframes/motifs-finding-graphframes/read
