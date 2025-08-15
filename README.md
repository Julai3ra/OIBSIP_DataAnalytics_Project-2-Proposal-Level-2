# Wine Quality Prediction

## Dataset
The dataset is sourced from [Kaggle: Wine Quality Dataset](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset).  
It contains various chemical attributes of wines such as fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol, and the target variable `quality`. The dataset also includes an `Id` column.


## Objective
The main goal of this project is to **predict the quality of wine** based on its chemical characteristics using machine learning classifiers. This helps in understanding which chemical features impact wine quality the most.


## Steps Performed
1. **Data Loading & Exploration**: Loaded the dataset, checked for missing values, duplicates, and basic statistics.  
2. **Data Preprocessing**:
   - Dropped the `Id` column.
   - Converted numeric `quality` into categorical labels: `low`, `medium`, `high`.
3. **Feature Selection & Splitting**: Separated features (X) and target (y), performed train-test split (80-20), and scaled features for certain models.
4. **Model Training**:
   - Random Forest Classifier
   - Stochastic Gradient Descent (SGD) Classifier
   - Support Vector Classifier (SVC)
5. **Evaluation**:
   - Accuracy scores, classification reports, confusion matrices.
   - Compared model performances using a bar plot.
   - Visualized feature importance from Random Forest.
6. **Visualization & Analysis**: Explored relationships between chemical features and wine quality.


## Insights
- **Random Forest** achieved the highest accuracy among the three models.  
- Features such as **alcohol, volatile acidity, and sulphates** strongly influence wine quality.  
- Lower acidity and higher alcohol content generally correspond to higher wine ratings.  
- The dataset is skewed towards medium-quality wines; extreme quality wines are fewer.


## Recommendations
1. Use **Random Forest** as the default model for wine quality prediction.  
2. Collect more samples of very low and very high-quality wines for balanced classification.  
3. Apply hyperparameter tuning (e.g., GridSearchCV) for SVC and SGD to improve their performance.  
4. Implement a pipeline with scaling and feature selection for deployment in production.


## Tools Used
- **Programming Language:** Python  
- **Libraries:** Pandas, Numpy, Matplotlib, Seaborn, Scikit-learn  
- **Environment:** Google Colab


## Outcome
- Successfully trained and compared three classification models for wine quality prediction.  
- Random Forest performed best with high accuracy.  
- Provided insights on feature importance and actionable recommendations for wine quality improvement.

