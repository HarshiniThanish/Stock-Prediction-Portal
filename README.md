A machine learning–based Stock Price Prediction Portal built using historical stock data (last 100 days) fetched from Yahoo Finance (yfinance). The project trains a deep learning model using Keras to predict future stock prices and evaluates performance using standard regression metrics.



**Features**

Fetches real-time historical stock data using yfinance

Uses past 100 days of closing prices for prediction

Data preprocessing with NumPy and Pandas

Deep Learning model built using Keras (TensorFlow backend)

Visualizations using Matplotlib

Model evaluation using MSE, RMSE, and R² score



**Tech Stack**

Python 3

yfinance – stock market data

NumPy – numerical computations

Pandas – data handling

Matplotlib – visualization

Keras (TensorFlow) – deep learning model

Scikit-learn – evaluation metrics

**Model Evaluation**

The model was evaluated on test data using the following metrics:

Metric	Value
Mean Squared Error (MSE)	20.04
Root Mean Squared Error (RMSE)	4.47
R² Score	0.9829

**Interpretation**
Low MSE & RMSE indicate small prediction errors

R² ≈ 0.98 means the model explains ~98% of the variance in stock prices

Overall, the model performs very well on historical data

**Workflow**

Fetch historical stock prices using yfinance

Select last 100 days as input features

Normalize data

Train deep learning model using Keras

Predict stock prices

Evaluate model using regression metrics

Visualize actual vs predicted prices


**Disclaimer**

This project is not intended for real financial trading. Stock markets are highly volatile, and predictions are for educational purposes only.


**Learning Source**

This project was implemented by following and understanding YouTube tutorials, then customized and extended for learning purposes.

**Author**

HarshiniThanish

**Acknowledgements**

Yahoo Finance

TensorFlow & Keras

Open-source Python community

Educational YouTube creators

Feel free to ⭐ the repository if you find it useful!
