*note because there are so many screenshots in this ICP I decided to list them last I thought this would make it easier for the reader. 

a. Description of the ICP

the three hyperparameters I chose for this ICP were num_topics, eta passes. I did most of my reading about the model and the hyperparameters at the link listed below. 
https://radimrehurek.com/gensim/models/ldamodel.html

coherence score = 0.423 lists in the assignment sheet.  

run 1:
originally I was not going to include this run because it was the same setup as the in-class example but my finding came out differently enough that I decide to keep it in. 
coherence score = 0.465 num_topics = 7  passes = 15  eta = 0.61

run 2: 
I was trying to see the lower limtes of num topics 
coherence score = 0.340 num_topics = 3  passes = 20  eta = 0.21

run 3: 
this is the lowest run were I got over lap in my graph. 
coherence score = 0.420 num_topics = 4  passes = 20  eta = 0.45

run 4: 
looking for a higher bound for num_topices and if bring the pass down by half will have a dramatic effect 
coherence score = 0.426 num_topics = 9  passes = 10  eta = 0.55

run 5: 
I want to see the lowest possible limit for num topics this causes an error in the graph. While the coherence score is very low I was expecting it to actually be lower given the single topic  
coherence score = 0.247 num_topics = 1  passes = 25  eta = 0.75

run 6: 
I was trying to find an optimal range for the eta .85 sense a bit too high tho. Also for being in a good range for the number of topics the graphs show a lot of overlap 
coherence score = 0.478 num_topics = 6  passes = 20  eta = 0.85

run 7: 
I just wanted to see if topics would cause another error at such a low number. keep the eta the same the coherence score stayed very close to run 6 
coherence score = 0.427 num_topics = 2  passes = 18  eta = 0.85

run 8: 
push topics and passes much higher than anything I have tried before. The graph had a lot of overlap. 
coherence score = 0.40 num_topics = 15  passes = 30  eta = 0.51

run 9: 
First time testing eta in the 90. returned topics to a normal level but left pass pretty high. Got one of the highest coherence scores I had seen. probably would have been high if I bough down eta.
coherence score = 0.500 num_topics = 6  passes = 30  eta = 0.95

run 10: 
This run had low passes and eta but relatively high topics. came out with a pretty bad coherence score. 
coherence score = 0.37 num_topics = 10  passes = 10  eta = 0.15

run 11: 
I want to see if I could agjust pass and eta for better results. It worked fairly well.  
coherence score = 0.419 num_topics = 10  passes = 22  eta = 0.45

run 12: 
Trying to find the sweet spot of these three hyperparameters. I was surprised this score came out so low. Both passes and eta are to hight. 
coherence score = 0.39 num_topics = 7  passes = 32  eta = 0.65

run 13:
I brought both pass and eta down. however the score just returned to the low 40's 
coherence score = 0.41 num_topics = 7  passes = 22  eta = 0.35

run 14: 
Interesting results here. looks like lower topics workes a bit better with a higher pass.  
coherence score = 0.44 num_topics = 5  passes = 28  eta = 0.55

run 15: 
After so many runs I did not expect the score to be this high. but the model seems to come out with a lot of scores in the low 40
coherence score = 0.416 num_topics = 15  passes = 38  eta = 0.85


b. Objectives

use the input data set and the LDA model to run multiple simulations with different hyperparameters.
 

d. video link 
https://www.youtube.com/watch?v=z_DrQy8jWgw


e. Conclusion 
While this ICP was not like the other. it was very interesting. I still think I have a good deal to learn about the LDA model and think If I could have used more hyperparameters I might have been able to get higher scores. I was also surprised how even runs that were fairly similar would render graphs that was very different. So I also need to learn more about how to read the visual output of the LDA model. 



c. Design/ implementation (include screenshots with explanations)
This first set of screenshots is the initial setup followed by the first run that is the same as the in-class example. I decide to keep this run because I'm model built very differently than the in-class example which I found interesting 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.43.41%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.43.41%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.43.47%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.43.54%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.43.59%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.44.07%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.44.14%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.44.19%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.44.35%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.44.43%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.45.03%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%203.45.11%20PM.png)

end of batch 1. every other simulation will be in groups of 3 or 4 screenshots. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.36.13%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.36.22%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.36.34%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.36.59%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.38.39%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.38.49%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.38.57%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.39.14%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.40.49%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.41.13%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.41.20%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.41.43%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.42.56%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.43.09%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.43.22%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.43.42%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.46.17%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.46.29%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.46.46%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.48.32%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.48.42%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.48.50%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.49.07%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.51.40%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.51.52%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.52.13%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.54.34%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.54.47%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.55.08%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.56.40%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.56.58%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%204.57.21%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.00.39%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.00.55%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.01.09%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.03.28%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.03.41%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.03.54%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.05.31%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.05.37%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.05.53%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.07.57%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.08.19%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.08.40%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.11.04%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.11.12%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.11.17%20PM.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-6/ICP6%20screen%20shots/Screen%20Shot%202021-03-01%20at%205.11.34%20PM.png)


