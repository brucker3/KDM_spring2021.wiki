*note because there are so many screenshots in this ICP I decided to list them last I thought this would make it easier for the reader. 

a. Description of the ICP

This ICP was about using spark to run TF-IDF on a small data set of 5 unique examples. TF-IDF stands for term frequency-inverse document frequency, it is a numerical value that is assigned to words of a documented that show how important the word is. the main focus of this ICP was to run TF-IDF against different types of input sets like the raw text or a lemmatization and ngram version of it and see if there are any major differences.

b. Objectives

problem 1 was to Find out the top 10  TF-IDF words for the chose input text. then to repeat this task for both a lemmatized input and the n-gram input. 
problem 2 was to use the original input to create a word to vec for words that are highly similar. Then try repeating that task but without using NPL. As well as creating a word to vec with lemmatized and n-gram. 
 

d. video link 
https://www.youtube.com/watch?v=z_DrQy8jWgw


e. Conclusion 
the most interesting thing I learned from this ICP was the TF-IDF while this was a challenging piece of code to implement and I'm not totally sure I did it correctly I still found it very interesting with a lot of potential practical application. 

During this ICP one of the biggest challenges I face was knowing if my outputs were correct or not. I would often get the output I thought was correct only to go back later and notices that they were not. I think this challenge basically comes down to the fact I'm still learning what good output for the NPL process looks like. 



c. Design/ implementation (include screenshots with explanations)
screen shot of imported files for problem set up 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.07%20PM.png)

This is a screenshot of Colab set up with package imports and setting up Spark to run in Colab as well as creating the spark session. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-5/screenshots/Screen%20Shot%202021-02-22%20at%206.25.14%20PM.png)

