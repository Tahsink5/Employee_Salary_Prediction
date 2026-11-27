
                              Employee Salary Prediction Using ANN

<img width="1046" height="668" alt="Screenshot 2026-11-27 182019" src="https://github.com/user-attachments/assets/45caaa69-fc7e-4e5a-8bb5-286cc4386279" />

Project Overview:

This project predicts employee salaries using an Artificial Neural Network (ANN). Job-related data was collected through web scraping, processed using data cleaning and feature engineering techniques, and used to train a salary prediction model. The model estimates employee salaries based on factors such as job role, experience, skills, education, company size, and location.

Objectives:

•	Collect job-related data through web scraping.
•	Clean and preprocess the collected data.
•	Perform Exploratory Data Analysis (EDA).
•	Apply feature engineering techniques.
•	Build and train an Artificial Neural Network (ANN).
•	Evaluate model performance.
•	Develop a Streamlit application for salary prediction.

Technologies Used:

•	Python
•	Pandas
•	NumPy
•	Matplotlib
•	Seaborn
•	Scikit-Learn
•	TensorFlow / Keras
•	Joblib
•	Streamlit
•	Requests

Dataset Features:

The dataset contains the following features:
•	Job Title
•	Skills
•	Location
•	Experience
•	Education
•	Company Size
•	Employment Type
•	Salary

Additional engineered features:

•	Skill Count
•	Experience Years
•	Education Rank
•	Remote Work Indicator

Data Processing:

The project includes the following stages:
Web Scraping
Job-related data was collected from the RemoteOK API.

Data Cleaning:

•	Missing values were handled.
•	Duplicate records were removed.
•	Data types were standardized.

Feature Engineering:
New features were created to improve prediction accuracy, including Skill Count, Experience Years, Education Rank, and Remote Work Indicator.

Exploratory Data Analysis:

The dataset was analyzed to understand salary trends and feature relationships.

Key findings include:
•	Most salaries fall between $80,000 and $150,000.
•	Senior employees earn higher salaries than Mid-Level and Entry-Level employees.
•	Machine Learning Engineers receive the highest median salaries.
•	Experience has the strongest positive relationship with salary.

ANN Model:

The salary prediction model was developed using an Artificial Neural Network (ANN).

Model Architecture:

•	Dense Layer (128 Neurons)
•	Dropout Layer (20%)
•	Dense Layer (64 Neurons)
•	Dense Layer (32 Neurons)
•	Output Layer (1 Neuron)
The Sequential architecture was used because the layers follow a simple layer-by-layer structure. Dense layers help the model learn relationships between employee characteristics and salary, while the Dropout layer helps reduce overfitting.

Dataset Split:

•	Training Records: 432
•	Testing Records: 108
Training and testing data were split using an 80:20 ratio.

Model Performance:

The final ANN model achieved:
•	MAE: 8,475.91
•	MSE: 123,525,137.11
•	RMSE: 11,114.19
•	R² Score: 0.9104
These results indicate that the model explains approximately 91% of the variation in employee salaries and provides highly accurate salary predictions.

Streamlit Application:

A Streamlit web application was developed to provide an interactive interface where users can:
•	Enter employee information
•	Predict salaries instantly
•	View dataset information
•	Interact with the trained ANN model

Project Structure:

•	1_scraper.py – Web scraping and data collection
•	2_data_pipeline.py – Data cleaning, preprocessing, and feature engineering
•	3_app.py – Streamlit application
•	salary_prediction_ann.ipynb – ANN model development and training
•	data/ – Dataset files
•	models/ – Saved ANN model and preprocessing files

Conclusion:

This project successfully developed an Employee Salary Prediction System using an Artificial Neural Network. Through web scraping, data preprocessing, feature engineering, and deep learning, the model achieved an R² score of 0.9104, demonstrating excellent prediction performance. The results show that employee salaries can be effectively predicted using job-related and employee-specific characteristics.

