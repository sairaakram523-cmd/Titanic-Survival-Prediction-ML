# Titanic Survival Prediction using Machine Learning

## 📌 Project Overview
This project focuses on building a machine learning model to predict whether a passenger survived the Titanic disaster. The prediction is based on key passenger attributes such as age, gender, passenger class, fare, and port of embarkation.

The project demonstrates the complete machine learning workflow including data cleaning, preprocessing, exploratory data analysis (EDA), model training, and performance evaluation.

---

## 📂 Dataset
- **Dataset Name:** Titanic Dataset  
- **File:** `titanic.csv`  
- **Description:** Contains information about passengers including demographics, ticket details, and survival status.

---

## 🛠 Technologies & Libraries Used
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 🔄 Project Workflow

1. **Data Loading**
   - Loaded the Titanic dataset using Pandas.

2. **Data Cleaning & Preprocessing**
   - Removed unnecessary columns (e.g., `Cabin`)
   - Handled missing values in `Age` and `Embarked`
   - Encoded categorical variables (`Sex`, `Embarked`)
   - Scaled numerical features for better model performance

3. **Exploratory Data Analysis (EDA)**
   - Survival analysis by:
     - Gender
     - Passenger class
     - Age
     - Fare
     - Embarked port
     - Family relationships (`SibSp`, `Parch`)

4. **Model Training**
   - Used **Logistic Regression** for binary classification
   - Split data into training and testing sets
   - Applied feature scaling using `StandardScaler`

5. **Model Evaluation**
   - Accuracy score
   - Confusion matrix
   - Classification report

---

## 📊 Model Performance
- **Algorithm Used:** Logistic Regression
- **Accuracy Achieved:** ~78% – 82%

---

## ▶️ How to Run This Project

1. Clone the repository:
   ```bash
   git clone https://github.com/sairaakram523-cmd/Titanic-Survival-Prediction-ML.git
   ```

2. Navigate to the project folder:
   ```bash
   cd Titanic-Survival-Prediction-ML
   ```

3. Open and run the Jupyter Notebook:
   ```bash
   jupyter notebook Titanic_Survival_Prediction_using_Machine_Learning.ipynb
   ```

---

## 🧠 Key Insights
- Female passengers had a higher survival rate.
- Higher passenger classes had better survival chances.
- Higher fare values were associated with higher survival probability.

---

## 🏁 Conclusion
This project demonstrates the application of machine learning techniques on real-world data to predict outcomes and gain insights. Logistic Regression proved to be an effective baseline model for this classification task.

---

## 📬 Submission Information
This project was completed as part of an internship task submission for **Arch Technologies**.

---

## 👤 Author
Saira Akram