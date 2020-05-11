**M2ICP7: Apache Spark - Spark MLlib**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M2ICP7

Video Link: 


| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://spark.apache.org/images/spark-logo-trademark.png)


## i. Introduction

In this wiki, I explain what I have done in M2ICP7. In this class, we learned about Spark’s machine learning (ML) library. Spark MLlib is a component of Apache Spark for machine learning that provides a variety of tools such as collaborative filtering for recommender systems, supervised learning using classification algorithms, and unsupervised learning using clustering algorithms.

Apache Spark MLlib designed for parallel processing on the cluster. It provides APIs for Java, Scala, and Python.

In the ICP, we used Apache Spark to write python programs that perform the following operations:

**Part 1: Classification** to use Naïve Bayes, Decision Tree, and Random Forest supervised algorithms to sort the input into different categories.

**Part 2: Clustering** to use KMeans unsupervised algorithm to organize a collection of data into groups.

**Part 3: Regression** to use linear regression and logistic regression to predict responses based on some independent variables in the datasets.

## ii. Objectives

M2ICP6 objectives are as follows:

1. To install Apache Spark.
2. To use pyspark to write python programs to solve use cases in the lesson plan.
3. To understand how to import datasets
4. To understand how to split the dataset into training and testing datasets
5. To understand how to build the model and train it on the training dataset
6. To understand how to evaluate the model on the testing dataset and show the accuracy 

## iii. Approaches/Methods:

**Part 1: Classification** 

_**1. Naïve Bayes**_

In this part, we used the Adult Data Set to predict the income. [Dataset link](https://archive.ics.uci.edu/ml/datasets/Adult)

-Step 1: To load the dataset

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/1-to-import-dataset.png)

-Step 2: To get numeric features that we are going to use in our model

-Code and Output: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/2-to-get-numeric-features.png)

-Step 3: to create a new column called label from the income attribute

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/3-to-create-label.png)

-Step 4: To change numeric features data type into integer and generate the vector assembler for numeric features, I choose the first five columns.

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/4-to-generate-features.png)

-Step 5: To get the label and features vector and split the model dataset into training and testing datasets, 80% for training and 20% for testing

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/5-to-split-dataset.png)

-Step 6: To train the model on the training dataset using the Naïve Bayes model, perform testing on the test dataset, and evaluate the model and compute accuracy on the test set

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/6-NaiveBayes-model.png)

_**2. Decision Tree**_

-Step 7: To train the Decision Tree model, perform testing on the test dataset, and evaluate the model and compute accuracy on the test set

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/7-DecisionTree-model.png)

_**3. Random Forest**_

-Step 8: To train the Random Forest model, perform testing on the test dataset, and evaluate the model and compute accuracy on the test set

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/classification/8-RandomForest-Model.png)


**Part 2: Clustering**

In this part, we used the Diabetes 130-US hospitals for the years 1999-2008 Data Set. [Dataset link](https://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008)

-Step 1: To load the dataset

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Clustering/1-to-import-data-set.png)

-Step 2: To get numeric features that we are going to use in our model

-Code and Output: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Clustering/2-to-select-numeric-values.png)

-Step 3: To change numeric features data type into integer and generate the vector assembler for numeric features, I choose the first five columns.

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Clustering/3-to-generate-feature-vector.png)

-Step 4: To get the label and features vector and split the model dataset into training and testing datasets, 80% for training and 20% for testing

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Clustering/4-to-split-dataset.png)

-Step 5: To train the model on the training dataset using the KMeans model, perform testing on the test dataset, and evaluate the model

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Clustering/5-kmeans-model.png)



**Part 3: Regression** 

In this part, we used the Automobile Data Set. [Dataset link](https://archive.ics.uci.edu/ml/datasets/Automobile)

_**1.Linear Regression**_

-Step 1: To load the dataset

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part1-loaddata.png)

-Step 2: To get numeric features that we are going to use in our model

-Code and Output: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part1-select-numericdata.png)

-Step 3: To change numeric features data type into integer and remove null values.

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part1-changedatatype.png)

-Step 4: To get the correlation between features and show the output

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part1-find-corr.png)

-Step 5: To generate the vector assembler for numeric features

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part1-generatevector.png)

-Step 6: To get the label and features vector 

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part1-gettraningdata.png)

-Step 7: To train the model on the training dataset using the linear regression model and evaluate the model 

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part1-model.png)

_**2.Logistic Regression**_

-Step 1: To load the dataset

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part2-loaddata.png)

-Step 2: To get numeric features that we are going to use in our model

-Code and Output: 

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part2-selectvarables.png)

-Step 3: To change numeric features data type into integer and remove null values.

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part2-changetointeger.png)

-Step 4: To select columns we  are going to use in our model

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part2-determainvaribles.png)

-Step 5: To generate the vector assembler for numeric features

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part2-parperdata.png)

-Step 6: To get the label and features vector

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part2-modeldata.png)


-Step 7: To train the model on the training dataset using the logistic regression model and evaluate the model 

-Code and Output:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M2ICP7/Documentation/Regression/part2-model.png)

## iv. Discussion:

I use Naïve Bayes, Decision Tree, and Random Forest supervised algorithms to predict income, I have found that Decision Tree Classifier performs better than Naïve Bayes on this use case with accuracy 0.82. Also, I used the KMeans algorithm on Diabetes dataset to group patients into groups, the model squared euclidean distance is 0.36 when I define the number of clusters to be 10.

For linear regression, I find out the most correlated features to the price, after that, I used linear regression to determine is a linear relationship between price and other independent variables. The model r^2 is 0.826704.

For logistic regression, I used the Automobile dataset in order to predict num_of_cylinders using other features such as engine_size, curb_weight, width, length, horsepower, city_mpg, and highway_mpg. Theses are some findings after I evaluate the model: 

-Accuracy: 0.7889447236180904
-FPR: 0.7889447236180904
-TPR: 0.7889447236180904
-F-measure: 0.6958669753260686
-Precision: 0.6224337769248252
-Recall: 0.7889447236180904


## References:

[1]. Machine Learning Library (MLlib) Guide: https://spark.apache.org/docs/latest/ml-guide.html

[2]. Classification and regression: https://spark.apache.org/docs/latest/ml-classification-regression.html

[3]. Clustering: https://spark.apache.org/docs/latest/ml-clustering.html