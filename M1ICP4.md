**M1ICP4: Hive**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP4
Video Link:

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

## i. Introduction
In this wiki, I explain what I have done in M1ICP4. In this class, we learned how to use the Apache Hive. Hive is developed by Facebook as a data warehouse software built on top of Apache Hadoop for providing data query and analysis. Hive provides a HiveQL query language to do MapReduce operations. It stores schema in a database and processed data into HDFS. Hive data is organized into: 

(1). Database

(2). Tables

(3). Partitions: Each Table can have one or more partition Keys which determines how the data is stored.

(4). Buckets (or Clusters): Data in each partition may be divided into Buckets based on the value of some column of the Table.

In the ICP, we used Hive to create Hive tables and perform queries for Use Cases based on Petrol, Olympics, and Movielens datasets. 

## ii. Objectives
M1ICP2 objectives are as follows:
1. To use Hive to create tables and load datasets into tables.
2. To learn how to implement and execute HiveQL.
3. To learn how to join several tables and proform som complex queries using HiveQL.

## iii. Approaches/Methods:

### Use Case (1): Petrol Dataset

**Query(1):** Creation of table in Hive and loading of data:

-To create a table:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t1-2.png)

-To load data into the table:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t1-3.png)

**Query(2):** In real life what is the total amount of petrol in volume sold by every distributor?

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t1-4.png)

**Query(3):** Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t1-5.png)

**Query(4):** Find real-life 10 distributor name who sold petrol in the least amount.

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t1-6.png)

**Query(5):** The constraint to this query is the difference between volumeIN and volumeOuT is illegal in real life if greater than 500. As we see all distributors are receiving patrols on every next cycle.

List all distributors who have this difference, along with the year and the difference which they have in that year.

```
select distributer_name, year, (volume_in - volume_out) from petrol where (volume_in - volume_out) > 500; 
```


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t1-7.png)

-The result shows no records for such illegal activities, so I changed the limit to 350 and I got this result:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t1-77.png)



### Use Case (2): Olympics Dataset

**Query(1):** Creation of table in Hive and loading of data

- To create a table:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-1.png)

- To load data:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-11.png)

**Query(2):** Using the dataset list the total number of medals won by each country in swimming.

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-2.png)

**Query(3):** Display real-life number of medals India won year wise.

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-3.png)

**Query(4):** Find the total number of medals each country won display the name along with total medals.

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-4.png)

**Query(5):** Find the real-life number of gold medals each country won.

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-5.png)

**Query(6):** Which country got medals for Shooting, year-wise classification?

```
select country, year, SUM(total) from olympic where sport="Shooting", group by year, country; 
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-6.png)

### Use Case (3): Movielens Dataset

**Query(1):** Create 3 tables called movies, ratings, and users. Load the data into tables.

- To create movies table and load data into it:

```
create table movies (movie_id INT, title STRING, genres STRING) row format delimited fields terminated by "," stored as textfile;

load data local inpath "/home/cloudera/desktop/movies.csv" into table movies;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-1.png)

- To create ratings table and load data into it:

```
create table ratings (user_id INT, movie_id INT, rating FLOAT, timestamp STRING) row format delimited fields terminated by "," stored as textfile;

load data local inpath "/home/cloudera/desktop/ratings.csv" into table ratings;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-2.png)

- To create users table and load data into it:

```
create table users (user_id INT, gender STRING, occupation INT, zip_code INT) row format delimited fields terminated by "," stored as textfile;

load data local inpath "/home/cloudera/desktop/users.text" into table users;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-3.png)

**Query(2):** For movies table: List all movies with a genre of movie is “Action” and “Drama”.

```SQL
select title, genres from movies where genres="Action|Drama";

```
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-4.png)



**Query(3): ** For Ratings table: List movie ids of all movies with a rating equal to 5.

```SQL
select movie_id, rating from ratings where rating=5.0;

```
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-55.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-5.png)

**Query(4):**



**Query(1):**


