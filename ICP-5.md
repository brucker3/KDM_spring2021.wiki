a. Description of the ICP

This ICP was about using spark to run TF-IDF on a small data set of 5 unique examples. TF-IDF stands for term frequency-inverse document frequency, it is a numerical value that is assigned to words of a documented that show how important the word is. the main focus of this ICP was to run TF-IDF against different types of input sets like the raw text or a lemmatization and ngram version of it and see if there are any major differences.

b. Objectives

problem 1 was to Find out the top 10  TF-IDF words for the chose input text. then to repeat this task for both a lemmatized input and the n-gram input. 
problem 2 was to use the original input to create a word to vec for words that are highly similar. Then try repeating that task but without using NPL. As well as creating a word to vec with lemmatized and n-gram. 
 
c. Design/ implementation (include screenshots with explanations)
screen shot of imported files for problem set up 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.07%20PM.png)

This is a screenshot of Colab set up with package imports and setting up Spark to run in Colab as well as creating the spark session. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.14%20PM.png)

this screenshot is the setup of how I imported my data and moved it into a data frame. there were other functions to do this. But I figured with such a small data set this way worked well. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.25%20PM.png)

this is a continuation of my data import and set up. one advantage of this method was I was easily able to creat two data set for problem 1 and 2 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.33%20PM.png)

this is the tokenization of my first data set with output 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.38%20PM.png)

this screenshot shows my TF-IDF function implementation. I tried to base it off the exmaple from class. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.43%20PM.png)

Here is the output from runing the TF function aganist my first datafream. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.48%20PM.png)

Here is my limitizaiton code I used a nested loop structure to lemmatizatze each word. also shows is the ouput from the TF fuction on the lemmatizated word set. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.26.09%20PM.png)

use the original dataset to create an n-gram with n =2 and then ran the TF function on it the output is also shown here.
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.26.19%20PM.png)

used my second data frame to run a word to vec partial output is shown here. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.26.29%20PM.png)

Used lemmatization and then re-ran word 2 vec to look for changes in the outputs 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.26.35%20PM.png)

used n-gram on word second data frame and then ran word to vec code. output are shown in the next screen shot  
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.26.44%20PM.png)

ouput from n gram word 2 vec 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.26.49%20PM.png)


d. video link 
https://www.youtube.com/watch?v=8tcmoZOVuVs&t=4s


e. Conclusion 
the most interesting thing I learned from this ICP was the TF-IDF while this was a challenging piece of code to implement and I'm not totally sure I did it correctly I still found it very interesting with a lot of potential practical application. 

During this ICP one of the biggest challenges I face was knowing if my outputs were correct or not. I would often get the output I thought was correct only to go back later and notices that they were not. I think this challenge basically comes down to the fact I'm still learning what good output for the NPL process looks like. 


