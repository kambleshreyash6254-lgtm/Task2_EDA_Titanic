# Task 2: Exploratory Data Analysis (EDA)
Elevate Labs – AI & ML Internship

## Dataset
Titanic Dataset (891 rows, 12 columns)

## What I Did
1. Generated summary statistics (mean, median, std, skewness)
2. Plotted histograms and boxplots for numeric features
3. Created a correlation heatmap and a pairplot
4. Studied survival patterns by Sex, Pclass and Embarked
5. Made an interactive Plotly histogram of Age by survival

## Key Findings
- Fare is heavily right-skewed with a few very high values
- Age is roughly bell-shaped, mostly between 20 and 40 years
- Females survived far more than males
- 1st class passengers survived more than 3rd class
- Children under about 10 had a higher survival rate
- Pclass and Fare are negatively correlated
- Age and Cabin have missing values

## Tools
Python, Pandas, Matplotlib, Seaborn, Plotly

## Author
Shreyash Kamble

## Interview Questions

**1. What is the purpose of EDA?**
EDA is about getting to know the data before building any model. It helps me understand the distribution of each feature, find missing values and outliers, see how features relate to each other, and decide what cleaning or feature work is needed.

**2. How do boxplots help in understanding a dataset?**
A boxplot shows the median, the spread of the middle 50% of the data (the box), and the outliers (the dots). It quickly tells me how spread out a feature is, whether it is skewed, and which values are unusually high or low. It is also useful for comparing groups side by side.

**3. What is correlation and why is it useful?**
Correlation measures how strongly two numeric features move together, from -1 to +1. A value near +1 means they increase together, near -1 means one goes up as the other goes down, and near 0 means there is little linear relationship. It helps me pick useful features and spot features that carry the same information.

**4. How do you detect skewness in data?**
I look at the histogram to see if the tail is longer on one side, and I check the skewness value with df.skew(). Close to 0 means roughly symmetric, a large positive value means right-skewed, and a large negative value means left-skewed. In the Titanic data, Fare is strongly right-skewed.

**5. What is multicollinearity?**
It happens when two or more input features are highly correlated with each other. This makes it hard for models like linear regression to decide which feature is responsible for the effect, and it makes the coefficients unstable. I can detect it with a correlation matrix or VIF, and fix it by dropping or combining features.

**6. What tools do you use for EDA?**
Pandas for summary statistics and data handling, Matplotlib and Seaborn for histograms, boxplots, heatmaps and pairplots, and Plotly for interactive charts. In this task I used all four.

**7. Can you explain a time when EDA helped you find a problem?**
In this task, EDA showed that Age had missing values, Cabin was mostly empty, and Fare was heavily skewed with extreme outliers. Without looking at the data first, I would not have known that these columns needed cleaning before training a model.

**8. What is the role of visualization in ML?**
Visualization helps me understand patterns that numbers alone hide, such as skewness, outliers and relationships between features. It guides decisions about preprocessing and feature selection, and later it helps in explaining model results to other people.
