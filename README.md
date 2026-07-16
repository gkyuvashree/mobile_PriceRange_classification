#  Mobile Price Range Prediction using Machine Learning

Mobile phones are available in different price segments based on their specifications such as **RAM, battery capacity, processor speed, camera quality, and display features**.


##  Project Overview

This project uses **Machine Learning classification algorithms** to predict the **price range of a mobile phone** based on its technical specifications.

The model classifies mobile phones into four price categories:

| Price Range | Category |
|-------------|----------|
| 0 | Low Cost |
| 1 | Medium Cost |
| 2 | High Cost |
| 3 | Premium Cost |

The goal of this project is to build a model that can automatically estimate a mobile phone's price category using its hardware features.

---

#  Objectives

- Analyze mobile phone specifications using Exploratory Data Analysis (EDA)
- Clean and preprocess the dataset
- Handle unrealistic feature values
- Identify important features affecting mobile prices
- Train classification models
- Compare model performances
- Optimize the best model using Hyperparameter Tuning
- Predict price categories for new mobile specifications

---

#  Dataset Information

Dataset contains **2000 mobile phone records** with **20 input features** and **1 target variable**.

### Features:

| Feature | Description |
|---------|-------------|
| battery_power | Battery capacity in mAh |
| blue | Bluetooth availability |
| clock_speed | Processor speed |
| dual_sim | Dual SIM support |
| fc | Front camera megapixels |
| four_g | 4G support |
| int_memory | Internal storage |
| m_dep | Mobile depth |
| mobile_wt | Weight of mobile |
| n_cores | Number of processor cores |
| pc | Primary camera megapixels |
| px_height | Pixel resolution height |
| px_width | Pixel resolution width |
| ram | RAM size |
| sc_h | Screen height |
| sc_w | Screen width |
| talk_time | Battery talk time |
| three_g | 3G support |
| touch_screen | Touchscreen availability |
| wifi | WiFi support |

### Target Variable:

```
price_range
```

Classes:

```
0 → Low Price
1 → Medium Price
2 → High Price
3 → Very High Price
```

---

#  Technologies Used

## Programming Language
- Python

## Libraries

- Pandas → Data manipulation
- NumPy → Numerical operations
- Matplotlib → Visualization
- Seaborn → Data visualization
- Scikit-learn → Machine Learning models

---

#  Machine Learning Workflow


```
Dataset Loading
        |
        ▼
Data Understanding
        |
        ▼
Data Cleaning
        |
        ▼
Handling Invalid Values
        |
        ▼
Exploratory Data Analysis
        |
        ▼
Feature & Target Separation
        |
        ▼
Train-Test Split
        |
        ▼
Model Training
        |
        ▼
Model Evaluation
        |
        ▼
Hyperparameter Optimization
        |
        ▼
Price Range Prediction
```

---

#  Data Cleaning & Preprocessing

## Handling Unrealistic Values

During data analysis, some features contained unrealistic values:

### Pixel Height

Original:

```
Minimum = 0
Maximum = 1960
```

Zero pixel height is not realistic.

Solution:

Applied clipping:

```python
px_height = 64 to 4440
```


### Screen Width

Some phones had:

```
sc_w = 0
```

which is unrealistic.

Solution:

Adjusted values:

```python
sc_w = 3.3 to 13.3
```

After cleaning:

✅ No missing values  
✅ No duplicate rows  
✅ Valid feature ranges maintained

---

#  Exploratory Data Analysis (EDA)

Performed analysis using:

- Distribution plots
- Correlation heatmap
- Feature relationship analysis
- Boxplots

### Important Observations:

- RAM has the strongest relationship with price category.
- Battery power also influences mobile pricing.
- Higher RAM generally belongs to premium price categories.

---

#  Machine Learning Models

## 1. Decision Tree Classifier

A Decision Tree learns decision rules from mobile specifications.

### Performance:

```
Accuracy: 83.25%
```

---

## 2. Random Forest Classifier

Random Forest combines multiple decision trees to improve prediction accuracy.

Parameters:

```python
n_estimators = 250
max_depth = 7
min_samples_split = 10
min_samples_leaf = 4
```

Performance:

```
Accuracy: 85.5%
```

---

## 3. Random Forest with Hyperparameter Tuning

Used:

```
GridSearchCV
```

to find the best combination of parameters.

Best Parameters:

```python
{
'n_estimators':200,
'max_depth':10,
'max_features':'sqrt',
'min_samples_leaf':1,
'min_samples_split':2
}
```

Final Performance:

```
Accuracy: 88.75%
```

---

#  Model Comparison

| Model | Accuracy |
|-------|----------|
| Decision Tree | 83.25% |
| Random Forest | 85.50% |
| Tuned Random Forest |  88.75% |

The optimized Random Forest model achieved the best performance.

---

#  Feature Importance

The model identified the most influential features:

| Rank | Feature |
|------|---------|
| 1 | RAM |
| 2 | Battery Power |
| 3 | Pixel Width |
| 4 | Pixel Height |
| 5 | Mobile Weight |


### Key Insight:

RAM is the most important factor in determining mobile price category.

---

#  Model Evaluation

Evaluation metrics used:

- Accuracy Score
- Confusion Matrix
- Classification Report

Metrics:

- Precision
- Recall
- F1-score

---

#  Prediction Example

The trained model can predict price categories for new mobile specifications.

Example:

Input:

```
RAM: 3500 MB
Battery: 1500 mAh
Processor cores: 8
```

Prediction:

```
Price Range: 3 (Premium Category)
```

---

#  Project Structure

```
Mobile-Price-Prediction/
│
├── data/
│   ├── train.csv
│   └── test.csv
│
├── notebooks/
│   └── mobile_price_prediction.ipynb
│
├── submission.csv
│
├── README.md
│
└── requirements.txt
```

---

#  How to Run This Project

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/mobile-price-prediction.git
```

## 2. Install Required Libraries

```bash
pip install -r requirements.txt
```

## 3. Run Notebook

Open:

```
mobile_price_prediction.ipynb
```

Run all cells.

---

#  Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```



---

#  Key Learnings

Through this project:

✅ Learned complete ML workflow  
✅ Performed data cleaning and EDA  
✅ Understood feature importance  
✅ Compared multiple classification algorithms  
✅ Applied hyperparameter optimization  
✅ Built an end-to-end prediction system  

---


⭐ If you found this project useful, consider giving it a star!
