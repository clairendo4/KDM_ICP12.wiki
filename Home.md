**Welcome to the KDM_ICP12 wiki!**

***
**ICP Tasks**
*  For this ICP we used a text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.
* Find a time series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and make predictions (for example predicting the stocks for that company).
* This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).

***

**WHAT I HAVE LEARNED IN THIS ICP**

***

After completing CNN and some hands on we now focused on Recurrent Neural Networks where i learned that the take the previous output or hidden states as inputs. RNN's are good for sequential data and for our ICP, we will be using sequential data. Also we learned long short term memory networks(LSTM) which is an improvement over RNN

***
**INTRODUCTION**

***

In this ICP, We will perform time-series and forecasting modelling on a tesla stock dataset. time series forecasting models are the models that are capable to predict future values based on previously observed values. we will observe previous values and predict what the values will be in the future

***

**DATASET**

***
I GOT MY DATASET FROM https://www.kaggle.com/faressayah/stock-market-analysis-prediction-using-lstm/?select=Tesla.csv+-+Tesla.csv.csv
The subject matter of this dataset explores Tesla's stock price from its initial public offering (IPO) to yesterday.
Within the dataset one will encounter the following:
* The date - "Date"``
* The opening price of the stock - "Open"``
* The high price of that day - "High"``
* The low price of that day - "Low"``
* The closed price of that day - "Close"``
* The amount of stocks traded during that day - "Volume"``
* The stock's closing price that has been amended to include any distributions/corporate actions that occurs before next days open - "Adj[usted] Close"``

***

**IMPLEMENTATION**

***
IMPORTING THE LIBRARIES NEEDED FOR THIS TASK AND NOTICE WE READ THE DATASET
![](https://github.com/clairendo4/KDM_ICP12/blob/main/SCREENSHOT/1.png)
VIEWING THE TOP 10 ROWS OF OUR DATASET
![](https://github.com/clairendo4/KDM_ICP12/blob/main/SCREENSHOT/2.png)
splitting the data into training and test sets which helps prevent overfitting and helps investigate the generalization ability of our model.
and performing feature scaling. used a dropout ratio of 0.2 with 4LSTM layers and and output layer
![](https://github.com/clairendo4/KDM_ICP12/blob/main/SCREENSHOT/3.png)
TRAINING OUR MODEL , WE USED ADAM  OPTIMIZER AND MEAN_SQUARED_ERROR
![](https://github.com/clairendo4/KDM_ICP12/blob/main/SCREENSHOT/4.png)
GETTING THE PREDICTED STOCK PRICE
![](https://github.com/clairendo4/KDM_ICP12/blob/main/SCREENSHOT/5.png)
VISUALIZING RESULTS
![](https://github.com/clairendo4/KDM_ICP12/blob/main/SCREENSHOT/6.png)
![](https://github.com/clairendo4/KDM_ICP12/blob/main/SCREENSHOT/7.png)
**OBSERVATION**
***
I observed that early 2020 there was a rise in tesla stock prices up until around the month of ferbuary where we noticed a significant drop and it starts rising steadily and hasn't dropped yet. the model prediction was very good for the past 
**CHALLENGES**

***
I DID NOT FACE ANY CHALLENGES WITH THIS ICP
***
**VIDEO LINK**
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=7f1c8e17-4f15-4c2c-930d-ad17002e2394