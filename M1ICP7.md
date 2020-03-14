**M1ICP7: Apache Cassandra**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP7

Video Link: https://youtu.be/kZQ9jxBo7yg



| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |


![](https://zdnet4.cbsistatic.com/hub/i/r/2018/12/17/7e4a3f0e-5082-4516-8de2-260a72a2b81a/resize/370xauto/193ae1c14d785f69cbaf3541773d166e/cassandra-logo.gif)


## i. Introduction

In this wiki, I explain what I have done in M1ICP7. In this class, we learned about Apache Cassandra. Apache Cassandra is an open-source distributed database management system. It is designed to manage massive amounts of data. It is a type of NoSQL database which means it is schema-free and it can support data replication across many commodity servers. Apache Cassandra is scalable, fault-tolerant, and consistent. Also, it is created to run on inexpensive commodity hardware to perform fast writes.

Users can interact with Apache Cassandra via Cassandra query language shell (cqlsh) in order to define a schema,
load data, and execute a query.

In the ICP, we used Apache Cassandra to create a new keyspace, define our replication strategy and a replication factor in order to determine the number of replicas. Also, we create two tables for two different datasets. We load data into two tables. Then, we perform queries using cqlsh.

## ii. Objectives

M1ICP7 objectives are as follows:

1. To install Apache Cassandra.
2. To use cqlsh to create a new keyspace.
3. To use cqlsh to create tables.
4. To use cqlsh to load data into our space and perform queries.

## iii. Approaches/Methods:

**Apache Cassandra Installation**: 

I used the following commands to install Apache Cassandra on my PC:

```shell

echo "deb https://downloads.apache.org/cassandra/debian 36x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list

curl https://downloads.apache.org/cassandra/KEYS | sudo apt-key add -

sudo apt-get update

sudo apt-get install Cassandra

```

-Output: Apache Cassandra installed on my Ubuntu machine:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/installation-ubuntu.png)

-Output: Apache Cassandra installed on my Mac machine:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/installation-macOS.png)

**Creating a new Keyspace**: 

I created a new KeySpace called icp7 using cqlsh, I define the replication strategy to be simple and the replication factor to be 1. After that, I used (use) command to select icp7 to be my keyspace.

```SQL
cqlsh

CREATE KEYSPACE icp7 WITH REPLICATION = {'class' : 'SimpleStrategy' , 'replication_factor' : 1 };

use icp7;
```

-Output: creating icp7 keyspace

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/create-keyspace-icp7.png)

-Output: using icp7 as my keyspace

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/use-keyspace-icp7.png)

**To create employees table and load data**: 

After I created the keyspace, I created a new table called employees. It has 8 columns to represent employees' information. After that, I load data into using the employees' dataset that was provided within the lesson plan.

```SQL
create table icp7.employees (employee_id int PRIMARY KEY, department text, lastname text, year_with_company int, hiredate text, jobtitle text, salary int, managerid int);

copy employees (employee_id, department, lastname, year_with_company, hiredate, jobtitle, salary, managerid) from '/home/mohzary/employee_entries.csv' with DELIMITER='|' AND HEADER=TRUE;

select * from employees;

```

-Output: creating employees table

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/create-table-employees.png)

-Output: Loading data into employees table, and show the employees information in the table

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/load-data.png)

**To perform 5 queries on the employees' table**: 

**Query (1):** To list the employee id, employee last name, job title, and hire date of employees from the employees' table

```SQL
      select employee_id, lastname, jobtitle, hiredate from employees;    
```

-Output:  

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/query1.png) 
 
**Query (2):** To list the name, and salary of the employees who are clerks.

```SQL

    select lastname, salary from employees where jobtitle = 'manager' ALLOW FILTERING;

```

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/query2.png)
  
**Query (3):** To list the name, job, salary of every employee joined on February 18, 2000

```SQL

   select lastname, jobtitle, salary from employees where hiredate='2000-02-18' ALLOW FILTERING;

```
 
-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/query3.png)

 
**Query (4):** To list the name and annual salary of all the employees.

```SQL

   select lastname, salary from employees;

```

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/query4.png)
  
**Query (5):** To display employees’ names, salary and manager values of those employees whose salary is 45000 from employees table using SELECT statement.

```SQL

   select lastname, salary, managerid from employees where salary=45000 ALLOW FILTERING;

```

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/query5.png)

**Bonus:**

**Query (6):** To write a query that displays last names with first letter capitalized and all other letters in lowercase and length of last names whose last names start with J, G or S.

first, I create an index using last name column to perform this query:

```SQL

    create custom index fnprefix on employees (lastname) using 'org.apache.cassandra.index.sasi.SASIIndex';
    select * from employees where (lastname LIKE 'J%');
    select * from employees where (lastname LIKE 'S%');
    select * from employees where (lastname LIKE 'G%');

``` 

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/query6.png)

**Importing a new datset**: 
  
I used COVID-19 dataset for this part. John Hopkins University in Baltimore has created a dataset showing the confirmed coronavirus cases worldwide.


**Creating a new Keyspace**: 

I created a new KeySpace called covid19 using cqlsh, I define the replication strategy to be simple and the replication factor to be 3. After that, I used (use) command to select covid19 to be my keyspace.

```SQL

cqlsh

CREATE KEYSPACE covid19 WITH REPLICATION = {'class' : 'SimpleStrategy' , 'replication_factor' : 3 };

use covid19;

``` 
-Output: creating covid19 keyspace

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/case2-create-keyspace.png)

-Output: Using covid19 keyspace

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/case2-use-keyspace.png)

**To create covid19 cases table:** I created a new table called cases, it consists of 9 attributes which are id, province or state name, country or region name, last update time, number of confirmed cases, number of deaths, number of recovered cases, and geographic information of the province such as latitude and longitude.

```SQL
create table covid19.cases (id int PRIMARY KEY, ProvinceORState text, CountryOrRegion text, LastUpdate text, Confirmed int, Deaths int, Recovered int, Latitude float, Longitude float);
``` 
-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/case2-create-table.png)

**To load data from local file**

```SQL

copy cases (id, ProvinceORState, CountryOrRegion, LastUpdate, Confirmed, Deaths, Recovered, Latitude, Longitude) from '/home/mohzary/covid19.csv' with DELIMITER=',' AND HEADER=TRUE;

select * from cases;

``` 

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/case2-load-data.png)


**Query (1):** I perform one query to show the country name, last update time, number of confirmed, deaths, and recovered cases in Saudi Arabia from the cases table.

```SQL

 select CountryOrRegion, LastUpdate, Confirmed, Deaths, Recovered from cases where CountryOrRegion = 'Saudi Arabia' ALLOW FILTERING;    

``` 

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP7/Documentation/case2-query1.png)

## iv. Conclusion

In the ICP, we used Apache Cassandra to create a new keyspace, define our replication strategy and a replication factor in order to determine the number of replicas. Also, we create two tables for two different datasets. We load data into two tables. Then, we perform queries using cqlsh. I used employees and COVID-19 datasets to complete the ICP tasks.


## References:

[1] What is Cassandra: http://cassandra.apache.org/

[2] The Cassandra Query Language (CQL): http://cassandra.apache.org/doc/latest/cql/index.html

[3] COVID-19 Dataset: https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_daily_reports/03-13-2020.csv