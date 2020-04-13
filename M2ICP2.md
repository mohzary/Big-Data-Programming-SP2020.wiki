**M2ICP2: Apache Spark - Transformation and Actions**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP2

Task 1 Video Link: 

Task 2 Video Link:

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://spark.apache.org/images/spark-logo-trademark.png)


## i. Introduction

In this wiki, I explain what I have done in M2ICP2. In this class, we learned about Apache Spark. Apache Spark is an open-source analytics engine built on top of Hadoop MapReduce and designed for large-scale data processing. Apache Spark supports a distributed cluster computing framework and provides an efficient and fast in-memory computations for large datasets. It supports multiple programming languages such as Java, Python, R, and Scala. Apache Spark components are Spark Core which is the execution engine for spark platform, Spark SQL, Spark Streaming, MLlib (Machine Learning Library), and GraphX.

Resilient Distributed Datasets (RDD) is the main data structure in Apache Spark. Resilient means Apache Spark has the ability to withstand failures. Distributed means dataset is spanning across multiple machines. Dataset is a collection of partitioned data.

There are to types of RDD operations, first, RDD transformation operations which help to modify RDD contents and create a new RDDs from RDD. Example of transformation operations are Map(), filter(), and FlatMap(). Second, RDD action operations which help to perform some computation on the RDDs. Example of action operations are collect(), count(), and take(int number).

In the ICP, we used Apache Spark to write a MapReduce program to perform Merge-Sort Algorithm in Spark using Scala. Also, we write a program that takes graph information like vertices and edges and performs the Depth First Search graph traversal algorithm. 
  
## ii. Objectives

M2ICP2 objectives are as follows:

1. To install Apache Spark.
2. To use IntelliJ IDE to write Scala programs to solve use cases in the lesson plan.
3. To understand transformation and actions operations in Apache Spark 


## iii. Approaches/Methods:


### Task 1:(Merge-Sort Algorithm):

To create a MapReduce program to perform Merge-Sort Algorithm in Spark. The program accepts a list of numbers and returns a list of sorted numbers. Merge Sort algorithm divides the input list into two halves, calls itself for the two halves and then merges the two sorted halves. Then, the merge() method used to merge two halves. 

So, I write a program that, first, finds the middle point to divide the list of numbers into two halves. Next, it performs a Merge-Sort Algorithm for the first half. Then, again perform Merge-Sort Algorithm for the second half. Finally, it merges the two halves that already sorted. It is a divide and conquer approach.

-Merge-Sort Code:



![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP2/Documentation/task1/Merge-sort-code.png)


- Code running in the intelliJ IDE:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP2/Documentation/task1/code-intellij-ide.png)

- Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP2/Documentation/task1/output1.png)


Task 1 Source Code: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP2/source/Task1/MergeSort

Task 1 Documentation: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP2/Documentation/task1


***

### Task 2:(Depth First Search):
To write a program to perform the Depth First Search (DFS) Algorithm in Spark. The program accepts graph information such as vertices and edges as an input, I used map data structure to store vertices and list of neighbor vertices for each vertex. Map stores data in the form of key and value pairs where every key is unique.

DFS helps determine whether two vertices have an edge between them, it traverses the graph by looking at all children of the starting vertex. It discovers all vertices until it reaches the end.

- The graph I used as input:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP2/Documentation/task2/graph.png)

- DFS code:

```Scala


object DFSTraversal{

  def main(args: Array[String]): Unit = {

    //to define variables V for nodes, and graph of type  map to store a list of key value pairs where the key is the node and
    // value is a list of neighbors
    type V = Int
    type graph = Map[V, List[V]]

    // my usecase graph info
    val graphInfo : graph = Map(1 -> List(2, 4, 7), 2 -> List(5,6), 3 ->List(), 4 -> List(), 5 -> List(7), 6 -> List(3), 7 -> List ())

    //To create a function to compute DFS, takes node V as the start node and graph nodes and edges
    def DepthFirstSearch(start: V, graphInfo:graph): List[V] = {

      //to call dfs() on all vertices
      def DepthFirstSearch_0(v:V, visited: List[V]):List[V] = {

        //to check if the node is already visited, if it is not visited we take all neighbors that are not visited
        if (visited.contains(v))
          visited
        else{
          val adjacent_Vs: List[V] = graphInfo(v) filterNot visited.contains
          adjacent_Vs.foldLeft(v :: visited)((b,a) => DepthFirstSearch_0(a,b))
        }
      }
      DepthFirstSearch_0(start, List()).reverse
    }
    // To call DFS function and print result
    val DFSResult = DepthFirstSearch(1, graphInfo)
    println("DFS Result For This Graph IS:")
    println(DFSResult.mkString(","))

  }
}

```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP2/Documentation/task2/code.png)

- The output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP2/Documentation/task2/Screen%20Shot%202020-04-05%20at%2010.29.13%20PM.png)

Task 2 Source Code: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP2/source/Task2/DFSTraversal

Task 2 Documentation: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP2/Documentation/task2

***

## References:

[1]. Apache Spark: https://spark.apache.org/

[2]. Deep Dive Through A Graph: DFS Traversal: https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13

[3]. Merge Sort: https://www.geeksforgeeks.org/merge-sort/