# Snapdeal Market Basket Analysis with Python

## 1. Project Overview

This project analyzes customer purchasing behaviour using Python to understand shopping preferences, product category selections, browsing patterns, cart abandonment, customer satisfaction, and personalized recommendation preferences.

It also applies customer segmentation techniques to identify different customer groups and derive actionable business insights.

**Interactive Dashboard:** 
[Open Snapdeal Customer Insights Dashboard](https://syeda-varisha.github.io/Snapdeal-Market-Basket-Analysis/snapdeal_customer_insights_dashboard.html)

## 2. Objectives

- Analyze customer purchasing patterns and preferences.
- Identify popular product categories and category combinations.
- Explore purchasing behaviour across customer demographics.
- Segment customers based on purchasing behaviour and satisfaction.
- Understand browsing patterns and cart abandonment factors.
- Evaluate customer feedback on personalized recommendations.
- Provide data-driven recommendations to improve customer engagement.

## 3. Dataset Description

The project uses the Snapdeal customer behaviour dataset provided for the assignment.

| Dataset Details | Value |
|---|---:|
| Original Records | 800 |
| Original Columns | 24 |
| Records Retained After Cleaning | 689 |
| Records Excluded | 111 |
| Final Missing Values | 0 |

**Dataset Features:**
- Customer demographics: Age and Gender.
- Purchase frequency and selected product categories.
- Browsing frequency and product search methods.
- Add-to-cart and cart completion behaviour.
- Cart abandonment factors.
- Customer reviews and recommendation preferences.
- Shopping satisfaction and improvement areas.

## 4. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 5. Project Workflow

1. Data Cleaning and Preparation
2. Descriptive Customer Behaviour Analysis
3. Customer Segmentation and Profiling
4. Recommendation and Review Insights
5. Data Visualization and Dashboard Development
6. Business Recommendations

## 6. Key Analysis & Findings

**Customer Demographics**
- Average customer age: 40.72 years.
- Customer age range: 12–67 years.
- Gender distribution was relatively balanced across the four recorded categories.

**Purchase Behaviour**
- 21.3% of customers reported purchasing multiple times a week.
- Clothing & Fashion was the most selected category, with 403 selections.
- Beauty & Personal Care followed with 353 selections.
- Others recorded 346 selections.

**Browsing & Cart Abandonment**
- 26.1% cited finding a better price elsewhere as a cart abandonment factor.
- 24.5% cited high shipping costs.
- 26.1% browsed products a few times a month.

**Customer Satisfaction**
- Average shopping satisfaction: 3.00/5.
- Average rating accuracy: 3.00/5.

**Personalized Recommendations**
- 35.41% reported not engaging with personalized recommendations.
- 38.03% showed high recommendation trust.
- 41.36% showed low recommendation trust.
- Pearson correlation between recommendation helpfulness and shopping satisfaction: 0.0321.

## 7. Customer Segmentation

### Behaviour-Based Customer Profiles

| Customer Segment | Customers | Share |
|---|---:|---:|
| At-Risk Customers | 429 | 62.26% |
| Occasional Shoppers | 155 | 22.50% |
| Frequent Buyers | 105 | 15.24% |

### K-Means Clustering

K-Means clustering was applied using four survey-based features: shopping satisfaction, recommendation helpfulness, personalized recommendation rating, and rating accuracy.

- Number of clusters selected: 6
- Highest silhouette score: 0.2102
- Largest cluster: Moderately Satisfied, Low Trust (135 customers; 19.59%).
- Highly Satisfied Customers: 127 (18.43%), with an average satisfaction score of 4.45/5.
- Dissatisfied Customers: 103 (14.95%), with an average satisfaction score of 1.83/5.

## 8. Business Recommendations

- **Improve Pricing Competitiveness:** Review pricing and promotional offers, as 26.1% cited better prices elsewhere.
- **Optimize Shipping Costs:** Introduce shipping offers and transparent delivery charges to address the 24.5% citing high shipping costs.
- **Strengthen Customer Retention:** Focus on the 62.26% classified as at-risk through targeted offers and improved shopping experiences.
- **Improve Recommendations:** Focus on relevance and personalization, as 35.41% do not engage with recommendations.
- **Build Customer Loyalty:** Offer loyalty rewards and exclusive promotions to frequent buyers.

## 9. Limitations

- The dataset contains customer survey responses rather than product-level transaction records.
- Product category combinations represent reported customer preferences, not verified products purchased together in individual orders.
- Traditional transaction-level Market Basket Analysis and association rule mining, such as Apriori, could not be performed with the available data.
- Repeat purchases and customer loyalty over time cannot be independently verified.
- The K-Means silhouette score of 0.2102 indicates limited separation between clusters, so the segments should be interpreted as exploratory.
- 111 records with age below 12 were excluded during data cleaning.

## 10. Conclusion

This project provides insights into customer purchasing behaviour, product category preferences, browsing patterns, cart abandonment, shopping satisfaction, and recommendation engagement.

Customer segmentation highlights opportunities to improve retention and personalize marketing strategies. The findings also identify pricing, shipping costs, and recommendation relevance as areas for improvement.

The analysis demonstrates how Python-based data analysis and visualization can support more informed customer experience and marketing decisions.
