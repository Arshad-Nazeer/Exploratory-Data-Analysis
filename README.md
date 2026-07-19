# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

An Exploratory Data Analysis (EDA) project on the famous **Titanic Dataset** using **Python**, **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**. The objective is to understand the dataset, identify patterns, detect missing values and outliers, and derive meaningful insights before building machine learning models.

---

## 📌 Project Overview

This notebook walks through the complete EDA process including:

- Data loading and inspection
- Data quality assessment
- Univariate analysis
- Bivariate analysis
- Correlation analysis
- Missing value analysis
- Outlier detection
- Feature engineering ideas
- Key observations and conclusions

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📂 Dataset

The project uses the **Titanic Dataset**, containing passenger information such as:

- Passenger Class
- Age
- Gender
- Fare
- Cabin
- Embarked Port
- Number of Siblings/Spouses
- Number of Parents/Children
- Survival Status

---

## 📊 Exploratory Analysis Performed

### Data Inspection

- Dataset shape
- Data types
- Missing values
- Duplicate checking
- Statistical summary

---

### Univariate Analysis

#### Numerical Features

- Age Distribution
- Fare Distribution
- Histograms
- KDE Plots
- Boxplots
- Outlier Detection
- Skewness Analysis

#### Categorical Features

- Survival Distribution
- Passenger Class Distribution
- Gender Distribution
- Embarked Distribution
- SibSp Distribution
- Parch Distribution

Visualizations include:

- Count Plots
- Pie Charts
- Bar Charts

---

### Bivariate Analysis

Relationships explored between:

- Survival vs Passenger Class
- Survival vs Age
- Survival vs Gender
- Survival vs Embarked
- Deck vs Survival
- Deck vs Passenger Class

Techniques used:

- Crosstabs
- Heatmaps
- KDE Comparisons
- Stacked Bar Charts

---

### Correlation Analysis

- Correlation Matrix
- Heatmap
- Pairplot

---

## 🔍 Major Insights

Some important observations from the analysis include:

- First-class passengers had significantly higher survival rates.
- Third-class passengers experienced the highest mortality.
- Female passengers survived at a much higher rate than males.
- Children generally had better survival chances.
- The **Age** feature is approximately normally distributed but contains around **20% missing values**.
- The **Fare** feature is highly positively skewed and contains several outliers.
- Fare represents **group fare rather than individual fare**, suggesting an opportunity for feature engineering.
- **SibSp** and **Parch** can be combined into a new **Family Size** feature.
- An additional **Is Alone** feature can improve future predictive models.
- Mixed features such as **Name**, **Ticket**, and **Cabin** require further feature engineering for extracting useful information.

---

## 📈 Visualizations Used

- Histograms
- KDE Plots
- Boxplots
- Count Plots
- Pie Charts
- Heatmaps
- Pairplots
- Stacked Bar Charts

---

## 💡 Feature Engineering Ideas

Potential improvements identified during EDA:

- Create **Family Size** from `SibSp + Parch`
- Create **Is Alone** feature
- Calculate **Individual Fare**
- Extract titles from passenger names
- Extract deck information from cabin numbers
- Process ticket information for additional insights

---

## 📁 Project Structure

```
Titanic-EDA/
│
├── Exploratory Data Analysis.ipynb
├── train.csv
├── test.csv
├── titanic_dataset.csv
└── README.md
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/Titanic-EDA.git
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

3. Launch Jupyter Notebook

```bash
jupyter notebook
```

4. Open:

```
Exploratory Data Analysis.ipynb
```

---

## 🎯 Learning Outcomes

This project demonstrates:

- Practical data exploration techniques
- Understanding feature distributions
- Detecting missing values and outliers
- Statistical summarization
- Effective data visualization
- Generating feature engineering ideas
- Drawing meaningful business insights before machine learning

---

## ⭐ Future Improvements

- Data Cleaning
- Feature Engineering
- Feature Selection
- Machine Learning Model Building
- Model Evaluation
- Hyperparameter Tuning

---

## 📜 License

This project is created for educational and learning purposes.