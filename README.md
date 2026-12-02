# Introduction
The project aimed at developing a model that predicts the insurance cost of a customer. The historical data used to train the model contained the age, sex, bmi, smoking status, family size and region. 

# Purpose
Predicting insurance costs can help companies estimate risk, support premium pricing, plan budgets, and make more informed decisions. A model like this should also be checked for accuracy and fairness across customer groups.

# Strategy
The features containing boolean data type were converted to numerical data type and region containing four unique values were One-Hot encoded into numerical features. The resulting data was splited into train and test samples after the target feature is identified.

# Model training
LinearRegressor and RandomForestRegression models were used to fit the data. The numerical features were fitted before and after scaling to see the model performance.

# Output
The RandomFoestRegression model generally performed slightly better than the LinearRegresor. With scaling of the training data improved the performance of the model from 80% to 88%.

# Author
Dereje W. Mekonnen
E-mail: derewor@gmail.com
