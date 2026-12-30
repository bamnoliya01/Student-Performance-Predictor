\# Student Performance Predictor



\## Project Overview

Student Performance Predictor is a Machine Learning project that predicts a student's writing score based on their math and reading scores using Linear Regression.



\## Dataset

The project uses the Students Performance in Exams dataset.



Features:

\- Math Score

\- Reading Score



Target:

\- Writing Score



\## Technologies Used

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Streamlit

\- Joblib

\- Jupyter Notebook



\## Machine Learning Model

\- Algorithm: Linear Regression

\- Training Samples: 800

\- Testing Samples: 200



\## Model Evaluation

\- Mean Absolute Error (MAE): 3.838

\- Mean Squared Error (MSE): 23.665

\- R² Score: 0.9018



The model explains approximately 90.18% of the variation in writing scores on the test dataset.



\## Project Structure

\- `Stud\_mark\_pred.ipynb` - Data analysis and model training

\- `StudentsPerformance.csv` - Dataset

\- `app.py` - Streamlit web application

\- `student\_performance\_model.pkl` - Saved trained model

\- `.gitignore` - Git ignored files



\## How to Run the Project



1\. Clone this repository:



&#x20;  ```bash

&#x20;  git clone https://github.com/bamnoliya01/Student-Performance-Predictor.git

&#x20;  ```



2\. Install the required libraries:



&#x20;  ```bash

&#x20;  pip install pandas numpy matplotlib seaborn scikit-learn streamlit joblib

&#x20;  ```



3\. Run the Streamlit application:



&#x20;  ```bash

&#x20;  streamlit run app.py

&#x20;  ```



\## Author

GitHub: https://github.com/bamnoliya01

## Application Screenshots

### Student Performance Predictor App

![Student Performance Predictor](s_m_pred.png)

### Prediction Output

![Prediction Output](stud_mark_pred.png)

