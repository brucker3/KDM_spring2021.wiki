a. Description of the ICP

This ICP was to use time-series data to build and run an RNN or LTSM model. and then report back on the finding. and how well the model predictions are. 


b. Objectives

Find time-series data:
the data set I found was time-series stock data (AADR) DORSEY WRIGHT ADR ETF  

This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).     


 
c. Design/ implementation (include screenshots with explanations) screenshot of imported files for problem set up

loading in the sotck data set 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot.png)

loading in all necessary libraries 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot1.png)

the output of text file to make sure it was read into Colab correctly 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot2.png)

building and running tokenization function 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot3.png)

set up to convert chars to ints

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot4.png)

output total number of characters 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot5.png)

total pattern output 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot6.png)

set up model 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot7.png)

set up training data set for model 

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot9.png)


running model 


![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot8.png)

model final prediction output

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot10.png)

trying other ways to read the prediction results.

![](https://github.com/brucker3/KDM_spring2021/blob/main/ICP/ICP-12/screenshots/screenshot11.png)



d. video link

https://www.youtube.com/watch?v=lpmBtkzowAg

e. Conclusion

This ICP was prettying interesting but also very challenging. This is my first time using an RNN or LSTM model so I'm not familiar with how they work. I was able to find a good time-series dataset and I got the model to build and run without too many issues. my epoch loss scores were ranged from 1.4-2.2 so I thought that was a pretty good score. when it comes to comparing the predictions things got a bit more confusing. While I was able to output the predictions. I could not find any meaningful way to compare them to the original set to see how close they were. I tried several different ways of outputting the results but could not find an easily readable format.   



