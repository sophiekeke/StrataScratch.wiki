https://codesignal.com/blog/interview-prep/30-data-science-interview-questions-basic-to-senior-level/#pandas

Data cleaning with pandas
Question: Given a pandas DataFrame df with columns ‘Date’, ‘Sales’, and ‘Customer_Rating’, write a Python code snippet to clean this DataFrame. Assume there are missing values in ‘Customer_Rating’ and duplicate rows across all columns. Remove duplicates and replace missing values in ‘Customer_Rating’ with the average rating.



import pandas as pd

df = df.drop_duplicates()

df['Customer_Rating'] = df['Customer_Rating'].fillna(df['Customer_Rating'].mean())


Advanced data manipulation with pandas
Question: You have a pandas DataFrame df containing three years of hourly sales data with columns ‘Date_Time’ (datetime) and ‘Sales’ (float). Write a Python code snippet to resample this data to a weekly format and compute the total sales and average sales per week.”

import pandas as pd

df['Date_Time'] = pd.to_datetime(df['Date_Time'])

df.resample('W').agg(total_sales=('Sales','sum'),
average_sales=('Sales','mean'))

