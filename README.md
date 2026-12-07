# Implementation-of-Decision-Tree-Regressor-Model-for-Predicting-the-Salary-of-the-Employee

## AIM:
To write a program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm

1. Import the required libraries such as Pandas and RandomForestClassifier.
2. Create a dataset containing temperature, humidity and weather conditions.
3. Separate the input features and target variable.
4. Train the Random Forest Classifier using the dataset.
5. Predict the weather condition and display the output. 

## Program:
```
/*
Program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.
Developed by: ABINITHI H
RegisterNumber: 212225240003 
*/
import pandas as pd
from sklearn.ensemble import RandomForestClassifier

# Create dataset
data = {
    'Temperature': [25, 30, 20, 35, 28, 22, 32, 18, 27, 33],
    'Humidity': [80, 60, 90, 40, 70, 85, 50, 95, 75, 45],
    'Weather': ['Rainy', 'Sunny', 'Rainy', 'Sunny', 'Cloudy',
                'Rainy', 'Sunny', 'Rainy', 'Cloudy', 'Sunny']
}

df = pd.DataFrame(data)

print("Weather Dataset:")
print(df)

# Input and output
X = df[['Temperature', 'Humidity']]
y = df['Weather']

# Create Random Forest model
model = RandomForestClassifier(n_estimators=100, random_state=42)

# Train the model
model.fit(X, y)

print("\nModel Training Completed Successfully")

# Predict weather
new_data = pd.DataFrame({
    'Temperature': [29],
    'Humidity': [65]
})

prediction = model.predict(new_data)

print("\nTemperature: 29")
print("Humidity: 65")
print("Predicted Weather:", prediction[0])


```

## Output:
<img width="635" height="427" alt="image" src="https://github.com/user-attachments/assets/22b77ede-33d7-48ca-80f0-d5058b76781d" />



## Result:
Thus the program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee is written and verified using python programming.
