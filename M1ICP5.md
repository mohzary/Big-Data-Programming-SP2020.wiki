**M1ICP4: Apache Sqoop**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP5

Video Link: https://youtu.be/270Duca6Q0Q



| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |


![](https://images.g2crowd.com/uploads/product/image/social_landscape/social_landscape_333fc3110d557923e1d6d487738d1f57/apache-sqoop.jpg)


## i. Introduction
In this wiki, I explain what I have done in M1ICP5. In this class, we learned how to use the Apache Sqoop.Sqoop is a tool designed to transfer structured data between Hadoop and relational database servers such as MySQL and Oracle. It is an ETL tool that helps to extract data from non-Hadoop data stores, transform the data into a form usable by Hadoop, and then load the data into HDFS. In the ICP, we used Sqoop to import data from MySQL server into HDFS, and export tables from HDFS to MySQL. Also, we learn how to use Sqoop to import data from MySQL server into Hive tables, and export tables from Hive to MySQL.


## ii. Objectives
M1ICP2 objectives are as follows:
1. To use Sqoop to import data from MySQL server into HDFS.
2. To use Sqoop to export tables from HDFS to MySQL.
3. To use Sqoop to import data from MySQL server into Hive tables.
4. To use Sqoop to export tables from Hive to MySQL.


## iii. Approaches/Methods:

### In Class Exercise - Part(1):

In **exercise 1** we performed two tasks. First, we create a table in MySQL server and import it into HDFS via Sqoop. Second, we export an existing table in HDFS to a new table in the MySQL server.

**Step(1):** To start the MySQL service and access MySQL shell:

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-1.png)

**Step(2):** To list databases if already existing, create a new database and use it for ICP5 exercises. I created a new database called icp5 for this purpose.

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part1-2.png)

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

### In-Class Exercise - Part(2):

In **exercise 2** we create a table in Apache Hive and export its content into target table in MySQL server database via Sqoop.

**Step(1):** To start I created a new table called employees, and I loaded data into it from a local text file.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part2-1.png)

**Step(2):** To check Hive table location, so I list Hive warehouse contents using Hadoop commands. In the screenshot below, you can see the employees table and the text file in the Hive warehouse.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part2-2.png)

**Step(3):** To create a target table in the MySQL server database to receive the exported data, I created a new table called employees as well.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part2-3.png)

**Step(4):** To export table from the Apache Hive database to the MySQL database table. I used Sqoop to export employees table from Hive to MySQL server.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part2-4.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part2-44.png)

**Step(5):** To show the output in MySQL server, as shown in the screenshot below, exporting data from Hive to MySQL was completed successfully.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part2-5.png)

### In Class Exercise - Part(3):

In **exercise 3** I choose Shakespeare dataset to create a new table in MySQL server and import data into Hive table. 

**Step(1):** I create a new table called Shakespeare in MySQL server, after that I load the data into it from Shakespeare text file that is provided within the class plan. 

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-3-1.png)

**Step(2):** To import data from a table in MySQL to hive. So, I import data into a new table called import Shakespear.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-3-2.png)
 
-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-3-22.png)

-Output: imported table is in the Hive warehouse:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-3-222.png)


**Step(3):** To perform 3 different queries on imported data in Hive:

* **Query 1** Statistics query to show some information about table in Hive:

-Output: we can see in the result number of files, rows, and data size in import_shakespeare table.

```SQL

Analyze table import_sakespeare compute statistics;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part-3-44.png) 

* **Query 2** To perform wordcount on import_shakespeare table text columns and show the result, I used the following query to do that:

```SQL

SELECT word, COUNT(1) as count FROM(SELECT EXPLODE(SPLIT(article, '\\s')) AS word FROM import_shakespeare) w GROUP BY word;
```
-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-5.png)

-output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-55.png)

-Output:
 
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-555.png)

* **Query 3** To perform an identifying pattern query on import_shakespeare table, for this task I used regexp_replace to replace the word (Gentleman) by (Hello world form Hive).

```SQL

SELECT regexp_replace(article,"Gentleman","Hello world form Hive") FROM import_shakespeare;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-66.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP5/Documentation/part3-6.png)

## iv. Conclusion

In the ICP, we used Sqoop to import data from MySQL server into HDFS, and export tables from HDFS to MySQL. Also, we learn how to use Sqoop to import data from MySQL server into Hive tables, and export tables from Hive to MySQL.

## References:

[1]. Sqoop - Import: https://www.tutorialspoint.com/sqoop/sqoop_import.htm

[2]. Sqoop - Export: https://www.tutorialspoint.com/sqoop/sqoop_export.htm

[3]. REGEXP_replace: https://www.revisitclass.com/hadoop/string-replace-functions-in-apache-hive-with-examples/

[4]. REGEXP_REPLACE 2: https://docs.oracle.com/cd/B19306_01/server.102/b14200/functions130.htm