# What Drives the Price of a Car?

## Project Overview

This project analyzes 426,000 used car listings from Kaggle to identify the key factors that drive vehicle prices. Using advanced machine learning techniques, we built predictive models achieving **84.7% accuracy** and developed actionable recommendations for a used car dealership to optimize their inventory and pricing strategies.

**Course**: UC Berkeley Professional Certificate in Machine Learning and AI
**Module**: Practical Application Assignment 11.1
**Dataset**: 426K used car listings (reduced from 3M original dataset)

---

## 📊 Key Findings

### Top Price Drivers

1. **Vehicle Age (43% importance)**
   - Newer vehicles command significantly higher prices
   - Non-linear depreciation (cars lose value faster when new)
   - Optimal inventory: 1-5 years old

2. **Mileage (13% importance)**
   - Lower odometer readings increase value substantially
   - Sweet spot: Under 50,000 miles
   - Impact is stronger on newer vehicles

3. **Drive Type & Manufacturer (7-10% combined)**
   - 4WD/AWD vehicles command premiums
   - Premium brands retain value better
   - Brand reputation interacts with condition and mileage

### Model Performance

- **Best Model**: Random Forest Regressor
- **Accuracy**: R² = 0.847 (84.7% of price variance explained)
- **Prediction Error**: $3,035 average (MAE)
- **Improvement**: 35% more accurate than linear models

---

## 💼 Business Recommendations

### 1. Inventory Strategy
- **Target**: 1-5 year old vehicles with <50,000 miles
- **Avoid**: Vehicles over 10 years old (unless specialty/classic)
- **Why**: Maximum value retention and profit margins

### 2. Brand Focus
- **High-Value Brands**: BMW, Mercedes, Lexus, Honda, Toyota
- **Action**: Increase allocation of premium brands in inventory

### 3. Acquisition Criteria
- **Minimum Condition**: "Good" or better
- **Consider**: Reconditioning fair-condition vehicles to "good"
- **Opportunity**: "Excellent" condition vehicles can command 15-20% higher prices

### 4. Vehicle Type Mix
- **Premium Types**: Trucks, SUVs (higher margins)
- **Competitive Types**: Sedans (lower margins but steady demand)

### 5. Pricing Implementation
- **Tool**: Deploy Random Forest model for accurate pricing
- **Benefit**: Competitive pricing while maintaining margins

---

## 📁 Project Structure

```
practical_application_II_starter/
│
├── prompt_II.ipynb           # Main Jupyter notebook with complete analysis
├── README.md                 # This file - project summary
│
└── images/
    ├── kurt.jpeg            # Header image
    └── crisp.png            # CRISP-DM framework diagram
```

**Note**: The dataset (`vehicles.csv`) is not included in this repository due to file size limitations (>100MB). All analysis results, visualizations, and outputs are embedded in the Jupyter notebook for viewing.

---

## 🔬 Methodology (CRISP-DM Framework)

### 1. Business Understanding
- Defined problem: Identify key drivers of used car prices
- Stakeholder: Used car dealership
- Goal: Optimize inventory and pricing strategies

### 2. Data Understanding
- Loaded 426K car listings
- Explored 18 features (year, mileage, manufacturer, condition, etc.)
- Identified data quality issues (missing values, outliers)

### 3. Data Preparation
- Removed outliers (prices <$500 or >$200K, years outside 1990-2022)
- Handled missing values (filled categorical with "unknown")
- Feature engineering (created "age" feature)
- Reduced cardinality (top 20 manufacturers, grouped rest as "other")
- Final dataset: ~380K records, 12 features

### 4. Modeling
Built and compared 4 regression models:
- **Linear Regression** (baseline): R² = 0.626
- **Ridge Regression** (regularized): R² = 0.626
- **Lasso Regression** (feature selection): R² = 0.626
- **Random Forest** (ensemble): R² = 0.847 🏆

All models used:
- 80/20 train-test split
- Cross-validation (3-5 folds)
- Hyperparameter tuning (Grid Search)
- StandardScaler for numeric features
- OneHotEncoder for categorical features

### 5. Evaluation
- Random Forest significantly outperformed linear models (+35%)
- Feature importance analysis revealed age/year as dominant factor
- Model successfully captures non-linear depreciation patterns
- Achieves production-ready accuracy ($3,035 average error)

### 6. Deployment
- Developed executive summary with 5 actionable recommendations
- Created implementation roadmap (Week 1, Month 1, Ongoing)
- Identified high-value vehicle profiles for acquisition

---

## 🚀 Technologies Used

- **Python 3.8+**
- **Libraries**:
  - `pandas` - Data manipulation
  - `numpy` - Numerical operations
  - `scikit-learn` - Machine learning models
  - `matplotlib` & `seaborn` - Visualization
- **Notebook Environment**: Jupyter / Google Colab
- **Models**: Linear Regression, Ridge, Lasso, Random Forest

---

## 📊 Results Summary

| Model | R² Score | RMSE | MAE |
|-------|----------|------|-----|
| Linear Regression | 0.626 | $8,412 | $4,847 |
| Ridge Regression | 0.626 | $8,413 | $4,847 |
| Lasso Regression | 0.626 | $8,413 | $4,847 |
| **Random Forest** | **0.847** | **$5,382** | **$3,035** |

**Winner**: Random Forest (35% improvement over linear models)

---

## 📈 Feature Importance (Top 10)

1. **Age** (23.77%) - Vehicle age in years
2. **Year** (19.48%) - Manufacturing year
3. **Odometer** (13.16%) - Mileage reading
4. **Drive Type: FWD** (7.39%)
5. **Fuel: Gas** (5.07%)
6. **Cylinders: 8** (4.77%)
7. **Cylinders: 4** (2.86%)
8. **Drive: Unknown** (1.50%)
9. **Condition: Good** (1.05%)
10. **Fuel: Other** (1.04%)

**Combined**: Age/Year accounts for 43.25% of price determination!

---

## 🎓 Learning Outcomes

1. **Applied CRISP-DM framework** to real-world business problem
2. **Performed comprehensive EDA** with 426K records
3. **Engineered features** and handled missing data effectively
4. **Built and compared multiple models** with cross-validation
5. **Interpreted model results** for non-technical stakeholders
6. **Developed actionable business recommendations** from data insights

---

## 📝 Key Insights

### Why Random Forest Won
1. **Non-linear depreciation**: Captures accelerating value loss in early years
2. **Feature interactions**: Models combinations (e.g., luxury brand + low miles)
3. **Robustness**: Handles outliers and complex patterns better
4. **Automatic feature selection**: Focuses on important features, ignores noise

### Business Impact
- **Better inventory decisions**: Focus on high-value vehicle profiles
- **Competitive pricing**: Data-driven prices attract buyers while maintaining margins
- **Reduced risk**: Avoid low-value vehicle acquisitions
- **Improved margins**: Stock vehicles with best value retention

---

## 🔗 Links

- **Jupyter Notebook**: [prompt_II.ipynb](./prompt_II.ipynb)
- **Dataset Source**: [Kaggle - Used Cars Dataset](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)
- **CRISP-DM Reference**: Standard process for data mining projects

---

## 👤 Author

**Eva Zhang**
UC Berkeley Professional Certificate in Machine Learning and AI
Practical Application Assignment 11.1

---

## 📄 License

This project is for educational purposes as part of the UC Berkeley ML/AI program.

---

## 🙏 Acknowledgments

- UC Berkeley Professional Programs
- Kaggle for the used cars dataset
- Course instructors and TAs

---

**Last Updated**: November 2024
