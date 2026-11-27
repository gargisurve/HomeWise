# HomeWise — Smart Expiry & Wastage Tracker

HomeWise is a machine learning-based web application designed to help households manage product expiry dates and reduce avoidable wastage.

The system allows users to maintain records of household products across categories such as food and beverages, skincare, cosmetics, medicines, household cleaning, personal care, baby care, and pet care.

HomeWise combines product expiry tracking with an XGBoost classification model to estimate wastage risk, helping users identify products that may require timely attention.

**Track Smart. Use in Time. Waste Less.**

## Problem Statement

Households purchase products with varying expiry dates, storage requirements, and usage patterns. Without an organized tracking mechanism, products may remain unused until they expire or become unsuitable for use.

HomeWise addresses this problem through a centralized product tracking system supported by machine learning-based wastage risk classification.

## Objectives

- Provide a centralized platform for recording household products.
- Monitor product purchase and expiry dates.
- Estimate product wastage risk using machine learning.
- Classify products into Low, Medium, and High risk categories.
- Help users identify products that require timely attention.
- Encourage responsible household consumption and reduce avoidable wastage.

## Key Features

### 1. Household Product Management
- Maintain records of household products.
- Organize products across multiple categories.
- Store relevant product, purchase, expiry, and storage information.

### 2. Expiry Tracking
- Calculate days remaining until product expiry.
- Monitor products approaching their expiry dates.
- Provide a structured overview of household inventory.

### 3. Machine Learning-Based Wastage Risk Prediction
- Uses an XGBoost classification model.
- Estimates wastage risk across three categories: Low, Medium, and High.
- Uses product and household-related attributes for classification.

### 4. Risk Monitoring
- Helps identify products with elevated wastage risk.
- Supports prioritization of products requiring attention.
- Combines expiry information with ML-based risk estimates.

### 5. User Interface
- Web-based application developed using Flask.
- MySQL database for persistent data storage.
- Household-oriented interface for managing and monitoring products.

## Machine Learning Methodology

The machine learning component uses supervised classification to estimate household product wastage risk.

The workflow includes:

1. **Dataset Generation:** Created a synthetic dataset containing 5,000 household product records.
2. **Data Preprocessing:** Prepared categorical and numerical features for model development.
3. **Exploratory Data Analysis:** Examined feature distributions, relationships, and wastage risk patterns.
4. **Model Development:** Trained and compared Logistic Regression, Decision Tree, Random Forest, and XGBoost classifiers.
5. **Model Evaluation:** Compared models using classification metrics, including accuracy and F1-score.
6. **Model Selection:** Selected XGBoost as the final classification model.

## Model Performance

The XGBoost classifier achieved the following results on the synthetic dataset:

| Metric | Score |
|---|---:|
| Accuracy | 91.10% |
| Weighted F1-score | 91.12% |

The model predicts three wastage risk categories:

- Low Risk
- Medium Risk
- High Risk

**Note:** These results were obtained using synthetic data and do not establish real-world predictive performance. Independent validation using representative household usage data is required before practical deployment.

## Technology Stack

- **Python** — Application development and machine learning.
- **Flask** — Web application framework.
- **MySQL** — Database management.
- **Pandas & NumPy** — Data manipulation and preprocessing.
- **Scikit-learn** — Machine learning and model evaluation.
- **XGBoost** — Wastage risk classification.
- **Matplotlib & Seaborn** — Exploratory data analysis and visualization.
- **Google Colab** — Model development and experimentation.

## Dataset

The project uses a synthetic dataset containing 5,000 household product records for machine learning development and evaluation.

The dataset includes attributes related to:

- Household and product information.
- Product categories.
- Storage conditions.
- Purchase and expiry dates.
- Days since purchase and days to expiry.
- Household composition.
- Quantity purchased.
- Wastage risk classification and outcome indicators.

The synthetic dataset provides a controlled environment for model experimentation. Its limitations must be considered when interpreting model performance.

## Societal Impact

HomeWise aims to encourage responsible consumption and reduce avoidable household wastage and financial loss.

By combining expiry tracking with machine learning-based risk estimation, the system helps households organize product information, identify items requiring attention, and make more informed consumption decisions.

## Limitations

- The initial ML dataset is synthetic and may not fully represent real household consumption patterns.
- Model performance depends on the quality and representativeness of training data.
- Wastage risk estimates are classifications, not guarantees that a product will be wasted.
- Actual product usability and safety cannot be determined solely through expiry tracking or ML predictions.
- Real-world validation is required to assess the model's effectiveness.

## Future Scope

- Incorporate real-world household usage data to improve model generalization.
- Evaluate model performance using independently collected datasets.
- Improve personalized expiry notifications and reminders.
- Introduce automated monthly household wastage reports.
- Expand analytics to examine household consumption and wastage patterns.
- Explore improved risk estimation using additional product and usage information.

## Author

**Gargi Ashish Surve**
