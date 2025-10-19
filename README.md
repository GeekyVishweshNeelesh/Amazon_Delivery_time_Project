# 🚚 Delivery Time Prediction using Machine Learning

## 📘 Project Overview
This project focuses on predicting **delivery time** based on real-world operational, environmental, and agent-related factors. The goal is to improve logistics efficiency by building a machine learning model that accurately estimates delivery durations under varying traffic, weather, and location conditions. The dataset includes details such as agent age, rating, store/drop locations, traffic density, weather, and vehicle type — all influencing delivery time.

## 🎯 Objectives
- Perform **Exploratory Data Analysis (EDA)** to identify key factors affecting delivery time.  
- Handle **missing values**, **outliers**, and **feature correlation** effectively.  
- Engineer new features such as **distance**, **order timing**, and **weekday effects**.  
- Select the most relevant features to **reduce overfitting**.  
- Apply and compare **Machine Learning models** to predict delivery time.  
- Use **statistical testing** to support insights (ANOVA, correlation tests).

## 🧠 Machine Learning Workflow
1. **Import & Inspect Dataset**  
2. **Data Preprocessing**  
   - Missing Value Handling (Median & Mode Imputation)  
   - Outlier Detection & Capping (IQR Method)  
   - Encoding Categorical Columns (Label + One-Hot Encoding)  
3. **Feature Engineering**  
   - Create Distance and Time-based Features  
   - Drop Redundant or Correlated Columns  
4. **Feature Selection**  
   - Variance Threshold Filtering  
   - Correlation Analysis (|r| > 0.85)  
   - Recursive Feature Elimination (RFE) using Random Forest  
5. **Data Transformation & Scaling**  
   - Log Transformation for Skewed Variables  
   - Standardization using `StandardScaler`  
6. **Model Building & Evaluation**  
   - Linear Regression (baseline)  
   - Random Forest Regressor (main model)  
   - Gradient Boosting Regressor (advanced model)  
7. **Statistical Hypothesis Testing**  
   - ANOVA (Traffic vs Delivery Time)  
   - ANOVA (Weather vs Delivery Time)  
   - Correlation (Agent Rating vs Delivery Time)  
8. **Visualization & Insights**

## 📊 Dataset Description
| Column | Description |
|--------|-------------|
| Order_ID | Unique identifier for each order |
| Agent_Age | Age of the delivery agent |
| Agent_Rating | Average customer rating of the agent |
| Store_Latitude / Longitude | Geographic location of the store. |
| Drop_Latitude / Longitude | Geographic location of the delivery address |
| Order_Date / Order_Time | Date and Time when the order was placed |
| Pickup_Time | Time when the delivery agent picked the order. | 
| Weather | Weather condition (Clear, Rainy, Foggy, etc.) |
| Traffic | Traffic condition (Low, Medium, High, Jam) |
| Vehicle | Type of vehicle used |
| Area | Delivery area (Urban, Semi-Urban, Rural) |
| Category | Delivery category/type |
| Delivery_Time | Target variable (minutes) |

## 🧩 Technologies Used
- **Language:** Python 3.x  
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`  
- **Statistical Testing:** ANOVA, Levene’s Test, Kruskal–Wallis, Pearson/Spearman Correlation  
- **Machine Learning Models:** Linear Regression, Random Forest, Gradient Boosting  
- **Visualization:** Matplotlib, Seaborn  


## 📈 Results & Insights

- Distance and Traffic were the strongest predictors of delivery time.

- Weather conditions like rain and fog significantly increased delivery duration.

- Agent Rating had a mild negative correlation with delivery time (better ratings → faster deliveries).

- Feature engineering and outlier handling improved accuracy and reduced skewness.

- Gradient Boosting Regressor outperformed the baseline Linear Regression with better R² and lower RMSE.



## 🧮 Model Summary

| **Model Name**              | **Purpose**                    | **Algorithm Type** | **Key Advantages** |
|-----------------------------|--------------------------------|--------------------|--------------------|
| **Linear Regression**       | Baseline model for comparison  | Statistical Model  | Simple, interpretable, good for linear relationships |
| **Random Forest Regressor** | Main predictive model          | Ensemble (Bagging) | Handles non-linearity, robust to overfitting, provides feature importance |
| **Gradient Boosting Regressor** | Advanced model for performance improvement | Ensemble (Boosting) | Sequentially reduces errors, improves accuracy, handles complex patterns |

---

## 🧪 Statistical Hypothesis Tests

| **Test Performed** | **Research Objective** | **Statistical Method Used** | **Result / Interpretation** |
|---------------------|------------------------|------------------------------|------------------------------|
| **Traffic vs Delivery Time** | To test if delivery time differs under various traffic levels | One-Way ANOVA | p < 0.05 → Significant difference in mean delivery times across traffic conditions |
| **Weather vs Delivery Time** | To test if weather conditions affect delivery duration | One-Way ANOVA | p < 0.05 → Weather significantly impacts delivery time |
| **Agent Rating vs Delivery Time** | To check if agent rating correlates with delivery time | Pearson & Spearman Correlation | Weak negative correlation → Higher-rated agents deliver faster |





## 🧮 Key Features After Selection

- Agent_Rating

- Traffic

- Weather

- Distance_km

- Order_Hour

- Order_Weekday

- Area_Urban

- Vehicle_Bike

## 📊 Visualizations

- Correlation Heatmap

- Pair Plot of Numerical Features

- Strip Plot (Weather vs Delivery Time)

- Line Plot (Traffic vs Delivery Time)

- Box Plot (Before and After Outlier Treatment)

   
   
