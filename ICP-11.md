a. Description of the ICP

This ICP is focused on using the CNN model on image data. Like many other ICP, we take the original notebook and learn about the model. then we modify it to learn more about the model. For this ICP the task is to re-run the CNN model on a different image dataset. 

b. Objectives

re-run the CNN model with a new image data set and report back on 
1 accuracy of the model
When running the model without changing any other Hyperparameters the accuracy of the epoch started low at .76 but slowly started moving up by epoch 8 it was at .90 and went all the way as high as .92.

When running the model with modified Hyperparameters I changed the epoch from 30 to 40 and num_filters from 8 to 15. this did affect the accuracy of the model somewhat. the first epoch had roughly the same accuracy. But by the end of the training, the accuracy was at .94 I don't think adding more epochs would have helped the model at this point to get even better accuracy other Hyperparameters would need to be changed. 


2 Describe the Data set
This is a dataset of 60,000 28x28 grayscale images of 10 fashion categories, along with a test set of 10,000 images. This dataset can be used as a drop-in replacement for MNIST. The class labels are

3 Hyperparameters that you have used. 
One of the hyperparameters I changes was the epochs I changed the epoch from 30 to 40. 
The other Hyperparameters I changed was the num_filters from 8 to 15 


4 Any other observation that you have made
what I found most surprising about this ICP especially compared to the last one was. how much easier my model ran. 
on both CPU and GPU. I assumed using image data with a CNN would have crashed the CPU but it did not. 
 


c. Design/ implementation (include screenshots with explanations) screenshot of imported files for problem set up


importing libraries and uploading a new data set from tensor flow for the CNN model. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot1.png)

screenshots from the original build I kept all the  Hyperparameters for this run 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot2.png)

This image dataset was also taken from TensorFlow. so all the image sizes were the same at 28 x 28 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot5.png)

running the model with 30 epochs 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot3.png)

final output array 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot4.png)


adding to num_filters going from 8 to 15 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot6.png)

running model with added epochs and num_filters
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot7.png)

last set of epochs running for the modified model.
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot8.png)

the final output array is still the same as the original build. 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot9.png)


d. video link

https://youtu.be/5904p0cl2Cg



e. Conclusion

For my first time using a CNN model, this was a pretty interesting ICP. I also don't have a lot of experience working with image data. seeing how the model build works and runs was interesting and modifying the hyperparameters for better results gave me a better understanding. I was surprised that I was able to get the model to run well with both CPU and GPU I originally assumed It would crash with the CPU but it did not. 


