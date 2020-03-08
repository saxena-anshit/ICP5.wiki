# **Introduction**

This ICP is about how to find out TF-IDF scores from sentences.

## Objectives

1. Generate the output (changes or transformations in the data) manually when the following tasks are applied to the input text. Show your output in detail.

Input: 5 Abstracts saved in separate files

Tasks:

a. Find out the top TF-IDF words for the above input.

b. Find out the top TF-IDF words for the lemmatized input. 

c. Find out the top TF-IDF words for the n-gram based input.

2. Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words. 

a. Try without NLP.

b. Try with Lemmatization

c. Try with NGrams

### Installing Spark:

Command: pip install pyspark

## Question 1
### TF-IDF

![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/1.1c1.JPG)
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/1.1c2.JPG)

Output: 
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/1.1o.JPG)

### TF-IDF with lemmatization

![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/1.2c1.JPG)

Output: 
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/1.2c2o.JPG)

### TF-IDF with ngrams - bigrams

![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/1.3c.JPG)

Output: 
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/1.3o.JPG)


## Question 2

### TWord2Vec to find the synonyms

![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/word2vec1.PNG)

Output: 
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/word2vec2.PNG)

### TF-IDF

![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/2.1c.png)

Output: 
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/2.1o.png)

### TF-IDF with lemmatization

![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/2.2c.png)

Output: 
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/2.2o.png)

### TF-IDF with ngrams - bigrams

![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/2.3c1.png)
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/2.3c2.png)


Output: 
![](https://github.com/saxena-anshit/ICP5/blob/master/ICP5/2.3o.png)