# Snapdeal Customer Behaviour & Segmentation Analysis | Python

## Project Overview

This project focuses on analysing customer behaviour, shopping preferences, satisfaction levels, and purchasing patterns using Python. The objective is to understand customer segments, identify areas of dissatisfaction, and generate actionable business recommendations for Snapdeal.

Originally undertaken as a Market Basket Analysis assignment, the project was adapted to customer behaviour and segmentation analysis based on the available survey dataset.

## Dashboard

Explore the interactive Snapdeal Customer Insights Dashboard:

[Open Snapdeal Customer Insights Dashboard](https://syeda-varisha.github.io/Snapdeal-Market-Basket-Analysis/snapdeal_customer_insights_dashboard.html)

## Project Objectives

- Analyse customer demographics and shopping behaviour.
- Understand shopping frequency and category preferences.
- Identify factors contributing to cart abandonment.
- Analyse customer satisfaction and recommendation trust.
- Perform customer segmentation using K-Means clustering.
- Develop actionable business recommendations.

## Dataset Description

The analysis was performed using a customer survey dataset containing 800 records and 24 columns.

The dataset includes information related to:
- Customer demographics
- Shopping frequency and preferences
- Product category selections
- Cart abandonment reasons
- Shopping satisfaction
- Personalized recommendations and customer feedback

After data cleaning and removing 111 records with age values below 12, 689 records were retained for analysis.

**Note:** The dataset contains survey responses rather than actual transaction-level purchase records. Therefore, the project focuses on customer behaviour and segmentation rather than actual product association rule mining.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Plotly
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Customer shopping behaviour analysis
5. Customer segmentation using K-Means clustering
6. Customer satisfaction and recommendation analysis
7. Data visualization and dashboard development
8. Business insights and recommendations

## Key Analysis & Findings

- **Shopping Frequency:** 147 customers (21.3%) reported shopping multiple times a week.
- **Popular Categories:** Clothing & Fashion received 403 selections, followed by Beauty & Personal Care with 353 selections.
- **Cart Abandonment:** Better prices elsewhere (180 responses) and high shipping costs (169 responses) were the leading reasons for cart abandonment.
- **Customer Satisfaction:** Average shopping satisfaction was 3.00 out of 5.
- **Recommendation Trust:** Only 38.03% of customers showed high trust in personalized recommendations.
- **Recommendation Effectiveness:** The correlation between recommendation helpfulness and shopping satisfaction was very weak (0.0321).

## Customer Segmentation

K-Means clustering was used to segment customers based on their shopping behaviour and other relevant characteristics.

The analysis identified three broad customer segments:

| Customer Segment | Customers | Percentage |
|---|---:|---:|
| At-Risk | 429 | 62.26% |
| Occasional | 155 | 22.50% |
| Frequent | 105 | 15.24% |

A separate six-cluster K-Means analysis achieved a silhouette score of 0.2102.

The largest cluster consisted of Moderately Satisfied, Low Trust customers, with 135 customers (19.59%).

## Business Recommendations

- Offer competitive pricing and targeted discounts to reduce cart abandonment.
- Review shipping charges and introduce free-shipping incentives where feasible.
- Improve personalized recommendations based on customer preferences.
- Focus on retaining at-risk customers through targeted engagement campaigns.
- Improve the overall shopping experience using customer feedback.

## Dashboard

Explore the interactive Snapdeal Customer Insights Dashboard:

[Open Snapdeal Customer Insights Dashboard](https://syeda-varisha.github.io/Snapdeal-Market-Basket-Analysis/snapdeal_customer_insights_dashboard.html)

## Dataset Disclaimer

The dataset used in this project is not included in this repository due to data ownership and redistribution considerations.

The dataset was obtained from an external publicly available source. I do not own the original dataset or claim ownership of the data. All rights and ownership of the original dataset remain with its respective owner.

However, the data cleaning, analysis, customer segmentation, visualizations, dashboard development, and overall project implementation were carried out by me as part of this project.

## Limitations

- The dataset is based on survey responses and does not contain actual transaction-level purchase records.
- The analysis reflects the information available in the dataset.
- Customer preferences and reported behaviour may not always represent actual purchasing behaviour.
- Actual product-level market basket analysis and association rule mining could not be performed due to the absence of transaction-level data.

## Conclusion

This project provided insights into customer shopping behaviour, satisfaction, preferences, and segmentation. The findings highlight opportunities to improve customer retention, reduce cart abandonment, and enhance the overall shopping experience.

The project demonstrates the practical application of Python, data analysis, machine learning, and dashboard development to derive meaningful business insights.
