**M1ICP4: Apache Sqoop**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP5

Video Link: 



| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

## i. Introduction
In this wiki, I explain what I have done in M1ICP5. In this class, we learned how to use the Apache Sqoop.Sqoop is a tool designed to transfer structured data between Hadoop and relational database servers such as MySQL and Oracle. It is an ETL tool that helps to extract data from non-Hadoop data stores, transform the data into a form usable by Hadoop, and then load the data into HDFS. In the ICP, we used Sqoop to import data from MySQL server into HDFS, and export tables from HDFS to MySQL. Also, we learn how to use Sqoop to import data from MySQL server into Hive tables, and export tables from Hive to MySQL.


## ii. Objectives
M1ICP2 objectives are as follows:
1. To use Sqoop to import data from MySQL server into HDFS.
2. To use Sqoop to export tables from HDFS to MySQL.
3. To use Sqoop to import data from MySQL server into Hive tables.
4. To use Sqoop to export tables from Hive to MySQL.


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

```SQL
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

```SQL
select country, year, SUM(total) from olympic where sport="Shooting", group by year, country; 
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t2-6.png)

### Use Case (3): Movielens Dataset

**Query(1):** Create 3 tables called movies, ratings, and users. Load the data into tables.

- To create movies table and load data into it:

```SQL
create table movies (movie_id INT, title STRING, genres STRING) row format delimited fields terminated by "," stored as textfile;

load data local inpath "/home/cloudera/desktop/movies.csv" into table movies;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-1.png)

- To create ratings table and load data into it:

```SQL
create table ratings (user_id INT, movie_id INT, rating FLOAT, timestamp STRING) row format delimited fields terminated by "," stored as textfile;

load data local inpath "/home/cloudera/desktop/ratings.csv" into table ratings;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-2.png)

- To create users table and load data into it:

```SQL
create table users (user_id INT, gender STRING, occupation INT, zip_code INT) row format delimited fields terminated by "," stored as textfile;

load data local inpath "/home/cloudera/desktop/users.text" into table users;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-3.png)

**Query(2):** For movies table: List all movies with a genre of movie is “Action” and “Drama”.

```SQL
select title, genres from movies where genres="Action|Drama";

```
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-4.png)



**Query(3):**  For Ratings table: List movie ids of all movies with a rating equal to 5.

```SQL
select movie_id, rating from ratings where rating=5.0;

```
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-55.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-5.png)

**Query(4):**  Find top 11 average rated "Action" movies with descending order of rating.

```SQL
select movies.movie_id, movies.title, AVG(ratings.rating) average_rating from movies as movies join ratings as ratings on (movies.movies_id = ratings.movies_id) where movies.genres="Action" group by movies.movie_id, movies.title order by average_rating DESC LIMIT 11;
```

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-6.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/t3-66.png)

**Query(5): Bonus** List all the movies with its genre where the movie genre is Action or Drama and the average movie rating is in between 4.4 -4.9 and only the male users rate the movie.

```SQL
select movies.title, movies.genres,  AVG(ratings.rating) average_rating, users.gender from movies as movies join ratings as ratings on (movies.movies_id = ratings.movies_id) join users as users on (ratings.user_id = users.user_id) where( (movies.genres="Action" or movies.genres="Drama") and((ratings.rating>4.4) and (ratings.rating<4.9)) and (users.gender = "M"))  group by movies.movie_id, movies.title, movies.genres, users.gender;
```
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/bonus.png)
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP4/documentation/bonus2.png)


## iv. Datasets
Three datasets are provided within the lesson plan. The first dataset is the Petrol dataset which has 7 columns: distributer id, distributor name, amount in,amount out, volume in, volume out and year.

The second dataset is the Olympic dataset which has 10 columns: athlete name, age, country, year, closing date,sport, gold medals, silver medals, bronze medals,and total medals.

The third dataset is MovieLens which includes three tables movies, ratings, and users.

## v. Conclusion
In this class, I learned how to use Apache Hive. Also, I learned the HiveQL and how to use it to analyze different datasets.

## References:

[1]. APACHE HIVE: https://hive.apache.org/

[2]. Apache Hive: https://cwiki.apache.org/confluence/display/Hive#Home-ApacheHive

[3]. WHAT IS APACHE HIVE?: https://mapr.com/products/apache-hive/

[4]. Hive - Introduction: https://www.tutorialspoint.com/hive/hive_introduction.htm