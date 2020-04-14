**M2ICP3: Apache Spark - Spark SQL and DataFrames**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP3

Video Link: https://youtu.be/ZRgLynThCww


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

1.Import the dataset and create data frames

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

2. To save data Frame to file

-    Code:
    
     ```Scala


     //Save dataFrame to file
     survey_DF.write.format("com.databricks.spark.csv").save("output/survey_DF/survey_DF.csv")
     
     ```

-    Screenshot of the code in the IntelliJ IDE:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-2-code.png)

-    Output:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-2-output1.png)
     
     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-2-output2.png)

***

3.To check for duplicate records in the dataset, I used dropDuplicates() to remove duplicate records:

-    Code:
    
     ```Scala
       //Check for Duplicate records in the dataset, I used dropDuplicates() to remove duplicate records:
     val survey_DF_noDup = survey_DF.select("Timestamp", "Age", "Gender", "Country", 
     "state").dropDuplicates()
     println("Number of rows before removing duplicates")
     //To show number of records before and after removing duplicate records, I used count() 
     action method to 
     return number of records
     println(survey_DF.count())
     println("Number of rows after removing duplicates")
     println(survey_DF_noDup.count())

     ```

-    Output:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-3-output.png)

***

4. To apply Union operation on the dataset and order the output by CountryName alphabetically.
-    Code:
    
     ```Scala
    //Apply Union operation on the dataset and order the output by CountryName alphabetically.
    //First, I split survey_df, I used randomSplit() method
    val survey_DF_Split = survey_DF.randomSplit(Array(1,1))
    val survey_DF_Split1 =  survey_DF_Split(0)
    val survey_DF_Split2 = survey_DF_Split(1)

    //Second, I apply union operation on dataframes
    val survey_DF_Union = survey_DF_Split1.union(survey_DF_Split2)

    //Third, I used orderBy() method to order the output by country Name alphabetically
    val survey_DF_Union_OrderBy =  survey_DF_Union.orderBy("Country")
    println("The output ordered by CountryName alphabetically: ")
    survey_DF_Union_OrderBy.show(20)

    //Finally, I save output into new file
    survey_DF_Union_OrderBy.write.format("com.databricks.spark.csv").save("output/Union-orderBy- 
     Country/union.csv")

     ```

-    Output:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-4-output1.png)
    
     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-4-output2.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-4-output3.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part-1-4-output4.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part-1-4-output5.png)

*** 

5. To use the groupBy query based on treatment column

-    Code:
    
     ```Scala
     //Use groupBy Query based on treatment
    //First, I create a new view from dataframe, to execute SQL queries
    survey_DF.createOrReplaceTempView("survey")
    val query1_DF = spark.sql("SELECT treatment, COUNT(treatment) AS numberOfResponses from survey GROUP BY treatment")

    println("Use groupBy Query based on treatment result:")
    query1_DF.show(10)

     ```
-    Screenshot of the code in the IntelliJ IDE:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part1-5-code.png)

-    Output:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part-1-5-output1.png)

***



**Part(2):**

1. To apply the basic queries related to Joins and aggregate functions(at least 2)

-    Code:
    
     ```Scala

      val query2_DF = spark.sql("SELECT Country, MAX(Age) AS maxAge FROM survey GROUP BY Country ORDER BY maxAge DESC")

    println("Maximum age of participants per country")

    query2_DF.show()

    //I save output into new file

    query2_DF.write.format("com.databricks.spark.csv").save("output/queries/query2.csv")

    val query3_DF = spark.sql("SELECT state, Age, COUNT(Age) as numberOfCasesPerAge FROM survey WHERE " +
      "(Gender=='Female' OR Gender=='F' OR Gender=='female' OR Gender=='f') AND (seek_help=='Yes') " +
      "GROUP BY state, Age ORDER BY numberOfCasesPerAge DESC")

    println("Number of cases seeking for help per Age and State")
    query3_DF.show()

    //I save output into new file

    query3_DF.write.format("com.databricks.spark.csv").save("output/queries/query3.csv")

     ```

-    Screenshot of the code in the IntelliJ IDE:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part-2-1-code.png)

-    Output:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part2-1-output1.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part2-1-output2.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part2-1-output3.png)
 
     
***

2. To write a query to fetch 13th Row in the dataset
-    Code:
    
     ```Scala
     //Write a query to fetch 13th Row in the dataset. 
     val query4_DF = spark.sql("SELECT * FROM survey LIMIT 13")
     println("To return 13th Rows from the dataset")
     query4_DF.show()
     //I save output into new file
     query4_DF.write.format("com.databricks.spark.csv").save("output/queries/query4.csv")

     ```
-    Screenshot of the code in the IntelliJ IDE:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part2-2-code.png)

-    Output:

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/part2-2-output1.png)

     ![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP3/Documentation/par2-2-output2.png)

***

## References:

[1]. Spark SQl & DataFrame: https://spark.apache.org/sql/

[2]. Apache Spark SQL Data Frame Tutorial: https://data-flair.training/blogs/apache-spark-sql-dataframe-tutorial/

[3]. To load data from CSV file in Spark SQL: https://www.youtube.com/watch?v=W5uSo29ZhrE