#  Implementation Of Multivariate-Linear-Regression

## Aim 
To write a python program to implement multivariate linear regression and predict the output.

## Equipments Required 
 1. Hardware – PCs
 2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm 

Step 1: Import the required libraries such as Pandas and Linear Regression from Scikit-learn.

Step 2: Load the dataset from the CSV file using pd.read_csv().

Step 3: Select the independent variables (Volume and Weight) as input features and the dependent variable (CO2) as the target output.

Step 4: Create a Linear Regression model and train it using the fit() method with the selected features and target values.

Step 5: Display the regression coefficients and intercept, then predict the CO2 emission value for the given input data using the predict() method.

## Program 
~~~
''' 
Program to QR decomposition using the Gram-Schmidt method
Developed by: ANISE KINSELLA A
RegisterNumber: 212225040021
'''

import pandas as pd
from sklearn import linear_model
df= pd.read_csv("car (1).csv")
x= df[["Volume","Weight"]]
y= df["CO2"]
regression = linear_model.LinearRegression()
regression.fit(x,y)
print(regression.coef_)
print(regression.intercept_)
print("Predicted value:",regression.predict([[3300,1300]]))
~~~

## Output 
![alt text](image.png)

## Result 
Thus the multivariate linear regression is implemented and predicted the output using python program.