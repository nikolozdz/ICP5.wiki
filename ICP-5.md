# ICP 5 - Linear Regression

***

## Task 1 - Cleaning up Data
[Code for TASK 1](https://github.com/nikolozdz/ICP5/blob/master/Task%202.py)
### In this task we had to figure out the outliers and clean up the data, I directly plotted the data 
### ScreenShot below - With outliers.
![](https://github.com/nikolozdz/ICP5/blob/master/documentation/Task%201%20-%20With%20Outliers.png?raw=true)

### After looking at this picture outliers are when the Garage area is less than 100 (ex 0 area has many different values so I chose the garage areas 111<garage area<999 and it looks cleaner)
### ScreenShot below - without outliers.
![](https://github.com/nikolozdz/ICP5/blob/master/documentation/Task%201%20-%20Without%20Outliers.png?raw=true)


***

## Task 2 - R squared and RMSE - multiple linear regression

[Code for TASK 2](https://github.com/nikolozdz/ICP5/blob/master/Task%202.py)

### In this task we had to figure out the correlation between each feature, I also plotted a correlation table.
### ScreenShot below.
![](https://github.com/nikolozdz/ICP5/blob/master/documentation/Task%202%20-%20correlation%20Table.png?raw=true)

### I wrote a script to figure out the top 3 which are alcohol, sulphates, and citric acid. Then I tried to clean up data by removing NaN values but there was none. Then I created a multiple linear regression model and trained it 1/3 test data 2/3 train data. I got R squared 1 and RMSE a very small number.
### ScreenShot below.
![](https://github.com/nikolozdz/ICP5/blob/master/documentation/Task%202%20-%20All%20results%20Together.png?raw=true)


***

# Summary 

## In this task I learned about Linear Regression models.