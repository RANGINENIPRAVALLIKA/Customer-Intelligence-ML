# Customer Intelligence & Purchase Behavior Prediction System

An end-to-end Machine Learning project that analyzes customer purchasing behavior, segments customers based on their shopping patterns, and predicts the likelihood of repeat purchases within the next 90 days.

The project combines **Customer Analytics, K-Means Clustering, and Predictive Machine Learning** to generate actionable business insights and support data-driven marketing decisions.

---

## Project Overview

Understanding customer purchasing behavior is essential for businesses to improve customer retention, increase revenue, and develop effective marketing strategies.

This project uses historical retail transaction data to:

- Analyze customer purchasing patterns.
- Segment customers based on Recency, Frequency, and Monetary value (RFM).
- Identify high-value and less-engaged customers.
- Predict whether a customer is likely to make a repeat purchase within 90 days.
- Generate customer-level marketing recommendations.

## Business Problem

Businesses often struggle to identify valuable customers and predict which customers are likely to return.

This system addresses the problem using Machine Learning by analyzing historical transactions and generating customer-level insights that can help businesses:

- Improve customer retention.
- Identify valuable customer segments.
- Develop targeted marketing campaigns.
- Reduce customer inactivity.
- Make data-driven business decisions.

## Dataset

**Dataset:** Online Retail II

**Source:** UCI Machine Learning Repository (Kaggle dataset mirror)

**Dataset Link:** https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci

The dataset contains retail transaction records from December 2009 to December 2011.

Important features include:

| Feature | Description |
|---|---|
| Invoice | Transaction invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Transaction date and time |
| Price | Unit price |
| Customer ID | Customer identification number |
| Country | Customer's country |

**Data preprocessing results:**
- Original records: 1,067,371
- Cleaned records: 779,425
- Unique customers after cleaning: 5,878
- Unique products after cleaning: 4,631

The cleaning process removes duplicate records, missing customer IDs, cancelled invoices, non-positive quantities, and invalid prices.

## Technologies Used

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Development Environment:** Google Colab
- **Model Serialization:** Joblib
- **Version Control:** Git and GitHub

## Project Workflow

### 1. Data Collection
Collected the Online Retail II dataset and loaded the transaction records into Google Colab.

### 2. Exploratory Data Analysis (EDA)
Performed exploratory analysis to understand:
- Customer purchasing patterns.
- Product sales distribution.
- Monthly revenue trends.
- Missing values and duplicate records.
- Cancelled transactions and negative quantities.

### 3. Data Cleaning and Preprocessing
- Removed duplicate transactions.
- Handled missing customer information.
- Excluded cancelled invoices and invalid transactions.
- Converted customer IDs into appropriate data types.
- Created a revenue feature using Quantity × Price.

### 4. RFM Analysis
Developed customer-level RFM metrics:

- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Number of distinct invoices associated with the customer.
- **Monetary:** Total amount spent by the customer.

### 5. Customer Segmentation using K-Means
Applied K-Means clustering to group customers based on their purchasing behavior.

Steps included:
- Log transformation to reduce skewness.
- Feature standardization.
- Elbow method and silhouette score analysis.
- Customer cluster profiling.

### 6. Repeat Purchase Prediction
Developed a binary classification model to predict whether a customer will make another purchase within the next 90 days.

Historical customer features were used to create the prediction target from subsequent transactions.

### 7. Model Training and Evaluation

Two Machine Learning algorithms were implemented:

**Logistic Regression**
- Baseline classification algorithm.
- Used standardized customer features.
- Applied class weighting to handle potential class imbalance.

**Random Forest Classifier**
- Ensemble learning algorithm.
- Used multiple decision trees for classification.
- Applied class weighting to address class imbalance.

Model evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

### 8. Customer Intelligence and Recommendations

Generated customer-level predictions and initial marketing recommendations based on predicted repeat-purchase probabilities.

Examples:
- Loyalty rewards and exclusive offers.
- Personalized product recommendations.
- Customer re-engagement campaigns.

## Project Outputs

The project generates:

- Customer RFM analysis.
- Customer segmentation results.
- Repeat-purchase predictions.
- Model performance comparison.
- Feature importance analysis.
- Customer-level marketing recommendations.
- Customer intelligence visualizations.

## Project Structure

```text
Customer-Intelligence-ML/
│
├── Customer_Intelligence_Prediction.ipynb
├── README.md
│
├── random_forest_model.pkl
├── kmeans_model.pkl
├── rfm_scaler.pkl
├── prediction_scaler.pkl
├── model_features.pkl
│
├── customer_predictions.csv
├── model_comparison.csv
└── customer_segment_summary.csv
```

*The exact folder structure may vary depending on how the exported files are organized.*

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/Customer-Intelligence-ML.git
```

2. Navigate to the project directory:

```bash
cd Customer-Intelligence-ML
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

4. Open the Jupyter Notebook or upload it to Google Colab.

5. Download the dataset from Kaggle and upload the CSV file when prompted by the notebook.

6. Execute the notebook cells sequentially to reproduce the analysis and model development.

## Model Evaluation

The project compares Logistic Regression and Random Forest using multiple classification metrics.

The evaluation results are available in:

`model_comparison.csv`

The project uses a historical snapshot with a 90-day future outcome window and a random train-test split among customers. This provides an initial prototype evaluation; it is not an independent future-period validation.

## Business Applications

This system can support:

- E-commerce customer analytics.
- Retail customer segmentation.
- Customer retention strategies.
- Targeted marketing campaigns.
- Repeat-purchase analysis.
- Customer relationship management (CRM).

## Future Enhancements

- Develop an interactive dashboard using Streamlit.
- Implement more advanced customer segmentation techniques.
- Improve prediction performance through hyperparameter tuning.
- Perform chronological validation on multiple historical customer snapshots.
- Add customer lifetime value prediction.
- Integrate real-time customer transaction data.
- Deploy the prediction model as a REST API.

## Author

**Rangineni Pravallika**

B.Tech – Artificial Intelligence and Machine Learning

Anurag University, Hyderabad

GitHub: https://github.com/RANGINENIPRAVALLIKA


---

## 📊 Project Visualizations

### 1. Monthly Revenue Trend
![Monthly Revenue Trend](01_monthly_revenue.png)

### 2. RFM Customer Distribution
![RFM Distribution](02_rfm_distribution.png)

### 3. Customer Segmentation Using K-Means
![Customer Segmentation](03_customer_segmentation.png)

### 4. RFM Cluster Comparison
![Cluster Comparison](04_cluster_comparison.png)

### 5. 90-Day Repeat Purchase Distribution
![Repeat Purchase Distribution](05_repeat_purchase_distribution.png)

### 6. Model Performance Comparison
![Model Comparison](06_model_comparison.png)

### 7. Random Forest Feature Importance
![Feature Importance](07_feature_importance.png)

*This project was developed as an applied Machine Learning project focused on customer analytics, customer segmentation, and predictive purchase behavior.*

## 📈 Chronological Model Validation

To evaluate how well the models generalize to future customer behavior, chronological validation was implemented instead of relying only on a random train-test split.

**Validation approach:**
- Training customer history: Up to March 31, 2011.
- Training target window: Following 90 days.
- Validation customer history: Up to June 30, 2011.
- Validation target window: Following 90 days.
- Validation period: July 1 – September 28, 2011.

### Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 73.95% | 59.84% | 71.39% | 65.11% | 81.22% |
| Random Forest | 77.54% | 70.19% | 59.15% | 64.20% | 81.09% |

### Key Findings

- Random Forest achieved the highest accuracy and precision.
- Logistic Regression achieved higher recall, F1-score and ROC-AUC.
- Logistic Regression identified a greater proportion of actual repeat purchasers.
- The results demonstrate the value of evaluating customer predictions on a later time period.

### Dashboard

![Customer Intelligence Dashboard](customer_intelligence_dashboard.png)

### Validation Artifacts

The `chronological_validation` folder contains:
- Customer-level prediction results.
- Validation audit dataset.
- Model comparison results.
- Trained Logistic Regression and Random Forest models.
- Feature scaler and model feature names.

**Note:** This is a single chronological holdout evaluation. Further testing across multiple time periods is recommended before real-world deployment.
