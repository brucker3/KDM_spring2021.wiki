a. Description of the ICP

This ICP is focused on using the CNN model on image data. Like many other ICP, we take the original notebook and learn about the model. then we modify it to learn more about the model. For this ICP the task is to re-run the CNN model on a different image dataset. 

b. Objectives

re-run the CNN model with a new image data set and report back on 
1 accuracy of the model

2 Describe the Data set
This is a dataset of 60,000 28x28 grayscale images of 10 fashion categories, along with a test set of 10,000 images. This dataset can be used as a drop-in replacement for MNIST. The class labels are

3 Hyperparameters that you have used 
one of the hyperparameters I changes was the epochs I changed it from 30 to 40. 

4 Any other observation that you have made
what I found most surprising about this ICP especially compared to the last one was. how much easier my model ran. 
on both CPU and GPU. I assumed using image data with a CNN would have crashed the CPU but it did not. 
Also After reading thru more TensorFlow documentation. they have a lot of really nice tools. 


c. Design/ implementation (include screenshots with explanations) screenshot of imported files for problem set up


importing libraries and uploading a new data set from tensor flow for the CNN model. 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot1.png)

screenshots from the original build I kept all the  Hyperparameters for this run 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot2.png)

This image dataset was also taken from tensorflow. so all the image sizes were the same at 28 x 28 
![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot5.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot3.png)

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-11/screenshots/screenshot4.png)

d. video link



e. Conclusion