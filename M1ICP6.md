**M1ICP6: Apache Lucene & Apache Solr**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP6

Video Link: 



| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |


![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQ242AZorJZMFsHdnqtus7PhkjaSUkpP2abXAC6pUapqwRyDYnC)


## i. Introduction
In this wiki, I explain what I have done in M1ICP6. In this class, we learned about Apache Lucene & Apache Solr. Apache Lucene is an open-source library used to search and index data. It provides useful search methods such as synonyms, stopwords using similarity and proximity. It helps to provide search functionality to an application or website since it is a full-text search library. Once we add content to a full-text index. Apache Lucene will allow us to perform queries on this index. It uses an inverted index to achieve fast search responses. Apache Solr is a search server with a REST-like API. We can save documents in it and query it via HTTP GET and receive JSON, XML, CSV or binary results.

In the ICP, we used Apache Solr to generate a new schema, edit schema config xml file, create an instance and collection, store documents and query them. We used Films and Books datasets in the ICP.


## ii. Objectives
M1ICP6 objectives are as follows:
1. To use Apache Solr to generate a new schema.
2. To use Apache Solr to edit schema config xml file.
3. To use Apache Solr to create an instance and collection.
4. To use Apache Solr to store documents and query them using the Solr user-interface.


## iii. Approaches/Methods:

### In Class Exercise - Part(1):

In **exercise 1** we used films dataset to practice the ICP objectives. Films dataset has 6 attributes which are name, directed_by, genre, type, id, and initial_release_date. First, I generate a new schema. After that, I edit the schema config XML file and insert the missing fields into it. Then, I create  films instance and films collection. Finally, I load dataset documents and query them using the Solr user-interface. In the following part I am showing each step with screenshots:

**Step(1):** To to generate a new schema:
 
-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-1.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-11.png)

**Step(2):** To edit schema config xml file.

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-2.png)

-Output: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-3.png)

**Step(3):** To create a new table in MySQL server. I created a new table called books and I inserted 3 records into the table. It has 3 columns which are id, name, and author name.

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-3.png)

**Step(4):** To use Sqoop to import a table from RDBMS to HDFS. I used the books table in MySQL server to perform the importing operation. 

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-4.png)

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-44.png)

**Step(5):** To show the imported table is in HDFS, you can see in the screenshot below the books table is already listed under the HDFS root directory.

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-5.png)

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-55.png)

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-555.png)

**Step(6):** To create a new table in MySQL database in order to export data from HDFS into this new table. I created a new table called export books in the icp5 database.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-6.png)

**Step(7):** To export data from HDFS into the export books table in the MySQL server.

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-7.png)

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-77.png)

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-777.png)