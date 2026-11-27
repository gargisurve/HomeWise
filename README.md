# HomeWise — An ML-Based hHousehold Product Expiry Monitoring & Wastage Risk Prediction System.

HomeWise is a web-based household product management system designed to help users keep track of product expiry dates, receive timely email reminders, and reduce avoidable household wastage.

The system addresses a common problem in households: products are often forgotten not because they are no longer needed, but because their expiry information and physical presence gradually disappear from everyday attention.

HomeWise combines centralized product tracking, automated email notifications, monthly usage and wastage reports, and machine learning-based wastage risk classification to help households manage their products more effectively.

**Track Smart. Use in Time. Waste Less.**

## Problem Statement

Household products often go unused and eventually expire due to a combination of everyday circumstances:

- **Expiry information gets discarded:** Expiry dates are frequently printed on outer packaging or boxes that may be thrown away after a product is opened, making it difficult to recall the product's expiry date later.
- **Printed dates become unreadable:** Dates printed or inked directly onto product containers may fade, smudge, or become difficult to read over time.
- **Products become out of sight:** Items stored inside closed cabinets, drawers, refrigerators, storage boxes, or other enclosed spaces can easily be forgotten. When products are no longer visible during everyday routines, their presence and approaching expiry dates may go unnoticed.
- **Lack of centralized tracking:** Households generally do not have a single place to monitor the expiry dates of products belonging to different categories.
- **Missed consumption opportunities:** Without timely reminders, products that could have been used before expiry may eventually go to waste.

HomeWise addresses these challenges through a centralized digital inventory that maintains product information independently of physical packaging and provides automated reminders before expiry.

## Objectives

- Maintain a centralized record of household products and their expiry dates.
- Reduce dependence on physical packaging and printed expiry information.
- Help users keep track of products stored in enclosed or less frequently accessed spaces.
- Send automated email reminders before products expire.
- Generate monthly email reports summarizing household product usage and wastage.
- Estimate product wastage risk using machine learning.
- Encourage timely product consumption and responsible household management.

## Key Features

### 1. Household Product Management

- User registration, authentication, and individual profiles.
- Record products across multiple household categories.
- Store product names, categories, quantities, purchase dates, expiry dates, and storage conditions.
- Maintain product records in a centralized database.
- Organize household inventory for easier monitoring.

### 2. Expiry Date Tracking

- Maintain digital records of product expiry dates.
- Calculate the number of days remaining until expiry.
- Identify products approaching their expiry dates.
- Reduce dependence on dates printed on physical packaging.
- Help users monitor products that may otherwise remain forgotten in storage.

### 3. Automated Email Reminders

- Send email notifications before registered products reach their expiry dates.
- Alert users about products that require timely attention.
- Help users plan consumption before products expire.
- Reduce the possibility of overlooking products stored away from everyday view.

### 4. Monthly Household Reports

- Generate periodic email summaries of household product records.
- Provide an overview of products consumed and products wasted.
- Summarize household inventory and expiry-related activity.
- Help users review their consumption and wastage patterns over time.

### 5. Machine Learning-Based Wastage Risk Prediction

- Uses an XGBoost classification model to estimate product wastage risk.
- Classifies products into Low, Medium, and High risk categories.
- Considers relevant product, household, quantity, and expiry-related attributes.
- Supports early identification of products that may require attention.

### 6. Household Inventory Monitoring

- Provides a consolidated view of recorded products.
- Helps users identify products that are approaching expiry.
- Combines expiry tracking and ML-based risk classification to support better inventory management.

## Machine Learning Methodology

HomeWise incorporates supervised machine learning to estimate the likelihood of household products being wasted.

The workflow includes:

1. **Data Preparation:** Organizing product, household, storage, quantity, and expiry-related attributes.
2. **Exploratory Data Analysis:** Examining feature distributions, relationships, and wastage patterns.
3. **Feature Processing:** Preparing numerical and categorical variables for model training.
4. **Model Development:** Training and comparing Logistic Regression, Decision Tree, Random Forest, and XGBoost classifiers.
5. **Model Evaluation:** Comparing classification performance using accuracy, F1-score, and other evaluation metrics.
6. **Model Selection:** Selecting XGBoost as the final classification model based on the comparative evaluation.
7. **Application Integration:** Integrating the trained model into the web application to estimate product wastage risk.

## Technology Stack

- **Python** — Application development and machine learning.
- **Flask** — Web application framework.
- **MySQL** — Database management and product record storage.
- **XGBoost** — Wastage risk classification.
- **Scikit-learn** — Model development and evaluation.
- **Pandas & NumPy** — Data manipulation and preprocessing.
- **Matplotlib & Seaborn** — Exploratory data analysis and visualization.
- **HTML, CSS & JavaScript** — Web interface development.
- **Google OAuth** — User authentication, where configured.
- **Email Integration** — Automated expiry reminders and monthly reports.

## Societal Impact

HomeWise aims to address everyday household wastage through better product visibility, organized record-keeping, and timely communication.

By maintaining digital expiry records, users are less dependent on physical packaging and printed dates. Automated email reminders help bring forgotten products back to their attention, while monthly reports encourage awareness of household consumption and wastage patterns.

The project demonstrates how web technologies and machine learning can be combined to promote more organized, conscious, and responsible household management.

## Limitations

- Wastage risk predictions depend on the quality and representativeness of the available training data.
- Actual product usability and safety cannot be determined solely through expiry tracking or ML predictions.
- Email notifications depend on correct user email configuration and successful delivery.
- Monthly consumption and wastage summaries depend on users maintaining accurate product status records.
- Real-world model performance requires further validation using representative household data.

## Future Scope

- Incorporate real-world household usage data to improve model generalization.
- Introduce more detailed consumption pattern analysis.
- Improve reminder scheduling and notification customization.
- Expand monthly reports with household-level wastage trends and summaries.
- Introduce household sharing and collaborative inventory management.
- Explore additional analytics for identifying recurring wastage patterns.
- Improve model performance through continuous evaluation and data refinement.

## Author

**Gargi Ashish Surve**
