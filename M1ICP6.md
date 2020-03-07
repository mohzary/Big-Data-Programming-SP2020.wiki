**M1ICP6: Apache Lucene & Apache Solr**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP6

Video Link: https://youtu.be/kSnNwwcazQs



| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |


![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQ242AZorJZMFsHdnqtus7PhkjaSUkpP2abXAC6pUapqwRyDYnC)


## i. Introduction
In this wiki, I explain what I have done in M1ICP6. In this class, we learned about Apache Lucene & Apache Solr. Apache Lucene is an open-source library used to search and index data. It provides useful search methods such as synonyms, stopwords using similarity and proximity. It helps to provide search functionality to an application or website since it is a full-text search library. Once we add content to a full-text index. Apache Lucene will allow us to perform queries on this index. It uses an inverted index to achieve fast search responses. Apache Solr is a search server with a REST-like API. We can save documents in it and query it via HTTP GET and receive JSON, XML, CSV or binary results.

In the ICP, we used Apache Solr to generate a new schema, edit schema config XML file, create an instance and collection, store documents and query them. We used Films and Books datasets in the ICP.


## ii. Objectives
M1ICP6 objectives are as follows:
1. To use Apache Solr to generate a new schema.
2. To use Apache Solr to edit the schema config XML file.
3. To use Apache Solr to create an instance and collection.
4. To use Apache Solr to store documents and query them using the Solr user-interface.


## iii. Approaches/Methods:

### In-Class Exercise - Part(1):

In **exercise 1** we used film dataset to practice the ICP objectives. Films dataset has 6 attributes which are name, directed_by, genre, type, id, and initial_release_date. First, I generate a new schema. After that, I edit the schema config XML file and insert the missing fields into it. Then, I create a film instance and film collection. Finally, I load dataset documents and query them using the Solr user-interface. In the following part I am showing each step with screenshots:

**Step(1):** To to generate a new schema:
 
-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-1.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-11.png)

**Step(2):** To edit schema config XML file.

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-2.png)

-Output: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-3.png)

**Step(3):** To create Films instance and collection.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-4.png)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-44.png)

**Step(4):** To to load dataset documents via Solr user-interface

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-5.png)


**Step(5):** To perform 5 different queries on the films dataset using Solr user-interface:

**Query(1):** To perform Fuzzy search query to search for words that are similar in spelling to dog

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/p1-6-1.png)

**Query(2):** To perform proximity search to find phrases and terms that are similar to word (potter)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-6-2.png)

**Query(3):**  To use OR operator to find films that are in drama or comedy categories.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-6-3.png)

**Query(4):** To perform single term query using genre column to return films in the Horror category

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/p1-6-4.png)

**Query(5):** To perform AND operator query on two columns using director name and genre columns

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part1-6-5.png)

### In-Class Exercise - Part(2):

In **exercise 2** we used the books dataset, it consists of  9 attributes which are id, cat, name, price, in stock, author, series_t, sequence_i, andgenre_s. Similar to what I have done in part 1, I follow the same steps to conduct part 2. First, I generate a new schema called books. After that, I edit its schema config XML file and insert the missing fields into it. Then, I create a book instance and book collection. Finally, I load dataset documents and query them using the Solr user-interface. 

**Step(1):** To to generate a new schema:
 
-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-1.png)


**Step(2):** To edit schema config XML file.

-Output:


![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-2.png)


**Step(3):** To create books instance and collection.

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-3.png)


**Step(4):** To to load dataset documents via Solr user-interface

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-4.png)

-Output:
![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-44.png)


**Step(5):** To perform 5 different queries on the Books dataset using Solr user-interface:

**Query(1):** To use AND operator and range query to search for fantasy books which prices are less than 10.00:

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-5-1.png)

**Query(2):** To use OR operator and a multi-term query to search for books that are scientific and available in stock

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-5-2.png)

**Query(3):**  To use Fuzzy search to find  words that are similar in spelling to (king)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-5-3.png)

**Query(4):** To use proximity search to search for phrases that are similar to (Game)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-5-4.png)

**Query(5):** To use single term query to search for books with a series name (The Game of Thrones)

-Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP6/Documentation/part2-5-5.png)

## iv. Conclusion

In the ICP, we used Apache Solr to generate a new schema, edit schema config XML file, create an instance and collection, store documents and query them. We used Films and Books datasets in the ICP. Solr's user-interface is very easy to use and much better than dealing with data through the command line.


## References:

[1]. Apache Lucene: https://lucene.apache.org/

[2]. Lucene basic Concept: http://www.lucenetutorial.com/basic-concepts.html

[3]. Solr Tutorial: https://lucene.apache.org/solr/guide/8_4/solr-tutorial.html

