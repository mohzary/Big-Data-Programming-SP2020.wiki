**M2ICP3: Apache Spark - Spark SQL and DataFrames**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP3

Task 1 Video Link: 

Task 2 Video Link:

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://spark.apache.org/images/spark-logo-trademark.png)


## i. Introduction

In this wiki, I explain what I have done in M2ICP3. In this class, we learned about Apache Spark SQL and Apache Spark DataFrames. Apache Spark SQL library is used to handle structured data. Apache Spark DataFrames is an immutable distributed collection of data with named columns. Apache Spark DataFrames is designed for processing both structured and semi-structured data. 

Spark Session is the entry point for data frames API, it is used to create data frames, register data frames, and execute SQL queries on data frames.

To create a new data frame we can do that using existing RDD or import data from various data sources such as CSV, TXT, and JSON files using read method. Also, we can infer schema automatically during the importing process to get information about column names, type of data. These would help data frames API controls data and optimizes queries execution.

In the ICP, we used Apache Spark SQL and Data Frames APIs to write a Scala program that performs the following operations:

-  Import the dataset and create data frames

-  Save data Frame to file

-  Check for Duplicate records in the dataset

-  Apply Union operation on the dataset and order the output using orderBy() operation

-  Use groupBy Query to group output based on specific columns

-  Apply the basic SQL queries on the data frames

-  Fetch a specific number of rows using SQL query 

## ii. Objectives

M2ICP3 objectives are as follows:

1. To install Apache Spark.
2. To use IntelliJ IDE to write Scala programs to solve use cases in the lesson plan.
3. To understand transformation and actions operations in Apache Spark DataFrames 
4. To understand how to execute SQL queries on Spark DataFrames

## iii. Approaches/Methods:

**Part(1):**

1. Import the dataset and create data frames

-    Code:
    
     ```Scala
     //To import the dataset and create data frames directly on import
     //I used read method to import and create dataFrame from survey.csv file
     val survey_DF = spark.read
      .format("org.apache.spark.csv")
      .option("header", true) // to automatically columns name from the dataset file
      .option("inferSchema", true) //  to automatically recognize the type of the variable
      .csv("input/survey.csv")

     //To show dataFrame schema and the first 5 rows:
     println("Survey DataFrame Schema:")
     survey_DF.printSchema()
     println("The first 5 rows in the survey dataFrame:")
     survey_DF.show(5)
     ```
-    Screenshot of the code in the IntelliJ IDE:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/code-1.png)

-    Output:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/creating-dataframe-output1.png)

***



**Part(2):**

## References: