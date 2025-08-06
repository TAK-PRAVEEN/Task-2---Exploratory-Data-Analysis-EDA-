# Exploratory Data Analysis (EDA) on Titanic Dataset

---

**1. What is the purpose of EDA?**

Exploratory Data Analysis (EDA) is a crucial step in the data science process. Its primary purpose is to summarize, visualize, and understand the main characteristics of a dataset. EDA helps us to:
- Gain Insights: Uncover underlying patterns, relationships, and trends in the data.
- Identify Problems: Detect anomalies, outliers, and errors that might impact subsequent analysis or modeling.
- Formulate Hypotheses: Generate new questions or hypotheses about the data that can be tested later.
- Select Features: Determine which variables are most relevant for a particular task.
- Guide Modeling: Inform the choice of appropriate statistical models or machine learning algorithms.
In essence, EDA is the detective work of data science, where you get to know your data before you try to build anything with it.

---

**2. How do boxplots help in understanding a dataset?**

A boxplot, also known as a box-and-whisker plot, is a standardized way of displaying the distribution of a numerical dataset based on a five-number summary:
- Minimum: The lowest data point (excluding outliers).
- First Quartile ( $$Q_1$$ ): The 25th percentile of the data.
- Median ( $$Q_2$$ ): The 50th percentile of the data.
- Third Quartile ( $$Q_3$$ ): The 75th percentile of the data.
- Maximum: The highest data point (excluding outliers).

Boxplots are excellent for:
- Identifying Outliers: Individual data points that fall far outside the whiskers are flagged as potential outliers.
- Understanding Skewness: If the median is not in the center of the box, it indicates skewness. A longer whisker on one side also suggests a skewed distribution.
- Comparing Distributions: You can easily compare the spread and central tendency of multiple datasets by plotting their boxplots side-by-side.
  
---

**3. What is correlation and why is it useful?**

Correlation is a statistical measure that describes the strength and direction of a linear relationship between two variables. It is typically represented by the correlation coefficient, which ranges from -1 to +1.
- Positive Correlation (+1): As one variable increases, the other also tends to increase.
- Negative Correlation (-1): As one variable increases, the other tends to decrease.
- No Correlation (0): There is no linear relationship between the variables.

Correlation is useful because it helps us to:
- Understand Relationships: Quickly grasp how variables are interconnected.
- Feature Selection: Identify features that are highly correlated with the target variable, which are often good candidates for a model.
- Identify Redundancy: Spot highly correlated features that might be redundant, which can lead to problems like multicollinearity.
  
---

**4. How do you detect skewness in data?**

Skewness is a measure of the asymmetry of a probability distribution. A distribution can be:
- Symmetric: The two sides of the distribution are mirror images (e.g., a normal distribution).
- Right-Skewed (Positive Skewness): The tail of the distribution extends to the right. The mean is greater than the median.
- Left-Skewed (Negative Skewness): The tail of the distribution extends to the left. The mean is less than the median.

You can detect skewness using several methods:
- Histograms: A visual inspection of a histogram is the most common way to spot skewness.
- Boxplots: As mentioned earlier, the position of the median in the box and the length of the whiskers can indicate skewness.
- Numerical Measures: Calculate the skewness coefficient. A value of 0 indicates no skewness, while positive and negative values indicate right and left skewness, respectively.

Mean vs. Median: In a skewed distribution, the mean is pulled in the direction of the skew. So, if mean > median, it's right-skewed; if mean < median, it's left-skewed.
  
---

**5. What is multicollinearity?**

Multicollinearity is a phenomenon in regression analysis where two or more predictor variables in a model are highly correlated. This means one variable can be linearly predicted from the others with a high degree of accuracy.

Multicollinearity is a problem because it:
- Makes Interpretation Difficult: It becomes hard to determine the individual effect of each predictor on the response variable.
- Increases Variance: It can lead to large changes in the estimated coefficients of the model, making the model unstable and less reliable.
- Leads to Insignificant p-values: It can cause a predictor to have an insignificant p-value even though it is a strong predictor of the response variable.
  
---

**6. What tools do you use for EDA?**

For EDA, I primarily use:
- Python:
  + Pandas: For data manipulation, cleaning, and transformation.
  + Matplotlib, Seaborn, and Plotly: For creating a wide range of static and interactive visualizations (histograms, scatter plots, boxplots, heatmaps, etc.).
  + NumPy: For numerical operations and statistical calculations.
  
---

**7. Can you explain a time when EDA helped you find a problem?**

In a project focused on predicting customer churn for a telecommunications company, I performed an EDA. The dataset contained customer demographics, usage data, and a "Churn" flag.

During the EDA, I created a histogram of the Monthly_Charges variable and noticed a bimodal distribution. Upon closer inspection and cross-referencing with other variables, I discovered that one peak of the distribution corresponded to customers on a new promotional plan, while the other peak was for customers on older, more expensive plans.

Further analysis revealed that customers on the older, more expensive plans had a significantly higher churn rate. This finding was a critical insight that wouldn't have been obvious without the visualization. It led us to:
- Hypothesize a new problem: The company's old pricing structure was a major driver of churn.
- Inform feature engineering: We created a new categorical feature to differentiate between customers on old vs. new plans.
- Recommend a business solution: The company could run targeted campaigns to migrate high-risk customers from old plans to new ones, thus potentially reducing churn.

This example shows how EDA can go beyond just understanding data and directly inform business strategy.
  
---

**8. What is the role of visualization in ML?**

Visualization plays a vital role throughout the machine learning workflow, not just during EDA.
- During EDA: As mentioned, visualizations like histograms, scatter plots, and boxplots help us understand data distributions, find relationships, and detect outliers. This is crucial for feature selection and pre-processing.
  + Model Training and Evaluation: Visualizations help us to:
  + Monitor training progress: Plotting the training and validation loss/accuracy curves over epochs.
- Evaluate model performance: Creating confusion matrices to visualize classification results or residual plots to check for patterns in regression errors.
- Model Interpretation: Visualizations are key to explaining why a model made a certain prediction. For example, using heatmaps to show which pixels a computer vision model focused on, or plotting feature importance scores to understand which variables a model deemed most significant.
- Communicating Results: Visualizations are essential for communicating complex findings to stakeholders who may not have a technical background. A well-designed chart can convey a message far more effectively than a table of numbers.
  
---
