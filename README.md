# AeroFit Treadmill Customer Profile Analysis

## Overview

This project analyzes customer characteristics for AeroFit treadmill products to help the market research team understand buyer profiles. By investigating differences in customer demographics across treadmill models, AeroFit can enhance product recommendations and tailor marketing strategies to boost sales.

## Objectives

- Create descriptive analytics profiles for customers of different AeroFit treadmill models.
- Develop two-way contingency tables showing the relationship between treadmill products and customer characteristics.
- Calculate marginal and conditional probabilities for these characteristics.
- Provide actionable insights and business recommendations based on the data analysis.

## Dataset Description

The data used includes:

- **Treadmill Models:** KP281, KP481, KP781, and others.
- **Customer Characteristics:**  
  - Income Bracket (e.g., < $35,000, $35,000-$45,000, $45,000-$60,000, $60,000-$85,000, > $85,000)  
  - Age Group (e.g., 20-40 years, others)  
  - Fitness Level (1 to 5 scale)  
  - Usage (miles per week)  
  - Education (years)

## Analysis Approach

1. **Two-Way Contingency Tables:**  
   For each pair of treadmill model and customer characteristic, frequency tables were constructed to summarize customer counts by category.

2. **Probability Computations:**  
   - **Marginal probabilities** determine the overall likelihood of customers belonging to specific treadmill models or characteristic categories.  
   - **Conditional probabilities** assess the likelihood of a characteristic given a treadmill model or vice versa, showing strong associations.

3. **Visualizations:**  
   Bar charts and heatmaps highlight distribution patterns and correlations across customer characteristics and treadmill products.

## Key Findings

- **Model KP281** is the best-selling product accounting for **44.0% of all treadmill sales**.
- Most treadmill customers have incomes between **$45,000 and $80,000**, with **83%** earning between **$35,000 and $85,000**.
- Only **8%** of customers with incomes below **$35,000** purchase treadmills, indicating a market opportunity.
- The majority (**88%**) of treadmill buyers are aged **20 to 40 years**.
- Fitness level strongly correlates with treadmill usage (miles per week); customers at fitness levels 4 and 5 buy **high-end models (KP781)** and run over **150 miles weekly**.
- KP781 is exclusively purchased by customers with **more than 20 years of education** and income over **$85,000**.

## Business Insights and Recommendations

- KP281 and KP481 should be positioned as **affordable models** aimed at customers with incomes between **$45,000 and $60,000**.
- KP781 is a **premium model** and should be marketed toward **high-income, highly educated fitness enthusiasts** who use treadmills extensively.
- AeroFit should **explore marketing strategies to attract customers earning less than $35,000** to expand its market reach.
- Marketing should focus on key demographics: young adults aged 20-40 with mid-range incomes for affordable models, and older, affluent, highly educated, sporty customers for premium models.

## How to Reproduce

1. Load customer and treadmill sales data.
2. Construct contingency tables between treadmill models and customer characteristics.
3. Calculate marginal and conditional probabilities from the frequency data.
4. Visualize distributions and correlations using bar charts and heatmaps.
5. Analyze and interpret results to derive actionable business recommendations.

## Tools and Libraries Used

- Python (Pandas, NumPy)
- Data visualization with Matplotlib and Seaborn

---

This project helps AeroFit tailor its product recommendations and marketing campaigns effectively by understanding its diverse treadmill customer base.

