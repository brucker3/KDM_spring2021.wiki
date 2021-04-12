a. Description of the ICP

For this ICP we needed to use the notebook from class to set up the model and then from there change multiple hyperparameters to see how it affects the model and compare the results. 

note* because of the number of screenshots for this ICP part c will be listed last for ease of reading. 


b. Objectives

change the train/test ratio and compare your findings with original 
Change the number of layers in the model by adding a layer and dropping a layer
Change the dropout ratio in the model and compare results with 
Reduce the sampling of negative and neutral tweets and train the model again
Change the batch size and report the difference in model performance if any. 


d. video link

https://www.youtube.com/watch?v=aKha8Q8BYB4

e. Conclusion

This was a pretty interesting ICP. after the initial setup and running of the model in the original form. I started modifying certain hyperparameters that had a greater effect than others. For example, changing the batch size or the drop rate did not have that great an effect. But changing the sampling of negative and neutral tweets had a pretty large effect. I was also surprised that adding or dropping a layer did not have that great of an effect on accuracy. I also suspected that it would affect the runtime but it did not.  

c. Design/ implementation (include screenshots with explanations) screenshot of imported files for problem set up


table of results from running from changing the hyperparameters.

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot33.png)


change the train/test ratio and compare your findings with original 

changing the model train test ratio to 50/50 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot15.png)

results these changes did affect the model output. the test accuracy went down. and the output array changed as well 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot16.png)

Change the number of layers in the model by adding a layer and dropping a layer

added a layer 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot17.png)

rebuilt model and some results. accuracy is less than the original 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot18.png)

reuslts from model with added layer 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot19.png)

removing a layer from the model 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot20.png)

rebuild the model and model accuracy is the same as the original model 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot21.png)

output array 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot22.png)




Change the dropout ratio in the model and compare results with 

changing the drop out rate 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot23.png)

rebuild model and accuracy is the same as the original 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot25.png)

output array 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot24.png)


Reduce the sampling of negative and neutral tweets and train the model again

change the negative and neutral rate 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot29.png)

graphs after changing  rates 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot28.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot30.png)


results from rebuilding model this model accuracy is better than the original 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot31.png)

output array from model 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot32.png)




Change the batch size and report the difference in model performance if any.  

changin batch size moving it to 100 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot26.png)

resutls 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot27.png)



screen shots of initial set up 


![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot1.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot2.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot3.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot4.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot5.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot6.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot7.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot8.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot9.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot10.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot11.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot12.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot13.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-10/screenshots/ScreenShot14.png)




