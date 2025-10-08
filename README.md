# lung-cancer-detection
Data Inspection and Cleaning

Libraries: The script imports standard data science libraries: pandas for data manipulation, and seaborn and matplotlib.pyplot for visualization.


Data Loading: A dataset named 'survey lung cancer (1).csv' is loaded into a DataFrame called df.


Dimensions: The DataFrame contains 309 entries (rows) and 16 columns.



Data Types: Most columns are of type int64 (14 columns), with two columns, GENDER and LUNG CANCER, being of type object (string/categorical).


Missing Values: All 16 columns have 309 non-null counts, suggesting there are no missing values in the dataset.

Descriptive Statistics: For the numerical columns (which are mostly coded as 1 or 2), the mean values are around 1.5 to 1.67. The AGE column shows a mean of approximately 62.67 years, ranging from a minimum of 21 to a maximum of 87.

Exploratory Data Analysis (EDA)

Lung Cancer Distribution: A count plot for the target variable LUNG CANCER shows a significant class imbalance:




YES: Approximately 270 cases.




NO: Approximately 39 cases.



Gender Distribution: A count plot for GENDER shows a nearly equal distribution, with slightly more males:


Male (M): 162 individuals.


Female (F): 147 individuals.


Age Distribution: A histogram of AGE shows a distribution that is somewhat centered around 50-70 years, with the highest count of individuals in the 50-70 range.



Feature Correlation (Attempted): An attempt was made to generate a sns.pairplot(df), but the operation was interrupted, likely due to a large computation time for 16 variables (resulting in a KeyboardInterrupt error).


Specific Symptom Visualization: A bar plot was generated to compare ANXIETY against WHEEZING. A count plot also compared ALCOHOL CONSUMING broken down by GENDER.


Model Preparation and Errors

Feature and Target Split: The data was split into features (X) by dropping the  
′
 LUNG_CANCER 
′
  column and the target (y) as the  
′
 LUNG_CANCER 
′
  column.


Label Encoding: The LUNG_CANCER target column, which is an object type (YES/NO), was converted to numerical values (1/0) using LabelEncoder.




Train-Test Split: The data was split into training and testing sets (X_train,X_test,y_train,y_test) using a 20% test size (test_size=0.2) and a fixed random state (random_state=42).


Initial Model Attempt (Support Vector Classifier - SVC):

An SVC model was initialized and trained.


The model fit failed when an attempt was made to apply StandardScaler on the features, resulting in a ValueError: "could not convert string to float: 'M'".



Conclusion from Error: This error indicates that the GENDER column (which contains 'M' and 'F') was still included in the feature set (X) and had not been converted to a numerical format (like 0 and 1) before the machine learning model training or scaling was attempted. The features (X) still contained a column of type object.



Next Model Step: After the error, the script suggests a new step for svm.SVC(kernel='linear') was attempted.
