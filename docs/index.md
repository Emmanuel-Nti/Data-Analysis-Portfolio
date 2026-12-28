<meta property="og:title" content="{{ site.linkedin_title }}" />

### 🎯 Featured Focus Areas of my Projects

- Customer Journey & Growth: Funnel performance, cohort analysis, retention, and customer behavior.  
- Product & Market Insights: Product performance, market trends, and opportunity identification.
- Data Modeling & Experimentation: Analytical data models, KPI definition, and A/A/B testing.

Explore the projects below to discover the analytical approaches, key findings, and recommendations.

---

# 📌 Project: The Growth Analytics Pipeline: From Data Modeling to Insights
An end-to-end growth analytics project using Python, DuckDB and dbt to load and transform raw data into analytical marts, define key growth metrics, and generate insights across acquisition, conversion, revenue, and product engagement for a fictional SaaS platform helping organizations manage workplaces and optimize office space usage.

<p align ="center">
   <img src = "image/01_porject_overview.png" width="1000">
 </p>

## Project Resources

📘 [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/OfficePulse_Growth_Analytics_Project/blob/master/officepulse/notebooks/officepulse_growth_analysis.ipynb?v=4) &nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp; ✴️ [Interactive dbt Documentation](https://growth-analytics-dbt-docs.netlify.app/#!/overview)


## Software and Tools

![](https://img.shields.io/badge/Python-SQL-informational?style=flat&color=2bbc8a) ![](https://img.shields.io/badge/dbt-DuckDB-informational?style=flat&color=2bbc8a) ![](https://img.shields.io/badge/Pandas-Plotly-informational?style=flat&color=2bbc8a) ![](https://img.shields.io/badge/Jupyter-Notebook-informational?style=flat&color=2bbc8a)

## 5 Key Growth Metrics

![](https://img.shields.io/badge/Paid_ROAS-(Cohort_ROAS)-informational?style=flat&color=2bbc8a) ![](https://img.shields.io/badge/Cost_per-Won_Opportunity-informational?style=flat&color=2bbc8a) ![](https://img.shields.io/badge/Lead_to-Opportunity_Rate-informational?style=flat&color=2bbc8a) ![](https://img.shields.io/badge/Opportunity-Win_Rate-informational?style=flat&color=2bbc8a) ![](https://img.shields.io/badge/Won-Revenue-informational?style=flat&color=2bbc8a)

## 📊 Insights
💡 Marketing investment remained relatively stable across acquisition cohorts, providing a stable baseline for evaluating downstream performance. Despite this, Won Revenue and Paid ROAS varied considerably, while Cost per Won Opportunity peaked in April and May when ROAS was lowest and declined in higher-ROAS cohorts, highlighting substantial differences in acquisition efficiency.
  <p align ="center">
   <img src = "image/cohort_performance.PNG" width="850">
 </p>

💡 Opportunity Win Rate exhibited a similar pattern, suggesting that cohorts with stronger opportunity conversion generally generated higher Won Revenue and marketing efficiency.
<p align ="center">
   <img src = "image/cohort_conversion.PNG">
 </p>

💡 The Display channel consistently achieved the strongest acquisition efficiency, outperforming Paid Search and Paid Social.
<p align ="center">
   <img src = "image/channel_efficiency.PNG" width="850">
 </p>
 
💡 Display's strong channel performance was supported by consistently high-performing campaigns.
<p align ="center">
   <img src = "image/campaign_efficiency.PNG" width="850">
 </p>
 
💡 Lead-to-opportunity conversion emerged as the primary bottleneck across acquisition channels.
<p align ="center">
   <img src = "image/Channel_conversion.PNG" width="850">
 </p>
 
💡 Monthly active users increased overall, while active companies remained relatively stable throughout the reporting period.
<p align ="center">
   <img src = "image/active_users.PNG" width="850">
</p>
 

## 🎯 Recommendations and Data Limitations

 <p align ="center">
   <img src = "image/recommendation.png" width="900">
</p>

  <p align ="center">
   <img src = "image/limitation.png" width="900">
  </p> 

# 📌 Project: Customer Churn Prediction and Retention Strategy
Analyzed gym customer data to predict churn, identify high-risk customer segments, and develop data-driven retention strategies.

## [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/customer_churn_prediction_and_retention_strategy/blob/master/customer_churn_nti.ipynb)

## Software and Tools
![](https://img.shields.io/badge/Python-Pandas-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Numpy-Seaborn-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scikit_learn-Matplotlib-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scipy-Scikit_plot-informational?style=flat&color=2bbc8a)

## 🔍 Exploratory Insights
#### Cluster of Customers
Customers can be optimally classified into 5 clusters
<p align="center">
   <img src="image/Cover_nti_v1.PNG?v=19" 
        alt="Customer Clusters" 
        width="800" 
        height="500" 
       >
</p>

#### Churn Prediction 
In the validation sample, targeting the top 40% of customers ranked by predicted churn risk captured approximately 95% of observed churners.
 <p align ="center">
   <img src = "image/cummulative gains_v1.PNG" width="800" 
     height="500">
 </p>
 
#### 📊 General Findings
- Contract structure is strongly associated with churn: customers on short-term (1-month) contracts show very high churn (>70%), while customers on long-term (12-month) contracts have substantially lower churn (<5%).
- Acquisition channels differ in customer retention: partner-company and referral-based customers demonstrate lower churn, suggesting stronger retention among these customer segments.
- Geographic proximity is associated with retention, with customers living farther from the gym exhibiting higher churn.
- Churn is higher among newer and younger customers, highlighting potential weaknesses in early-stage engagement and onboarding.
- In the validation sample, the model's cumulative gains analysis indicates that the top 40% of customers ranked by predicted churn risk captured approximately 95% of observed churners.

#### 🎯 Recommendations
- Prioritize retention interventions for the top 40% of customers identified as high risk, using targeted outreach and personalized engagement strategies.
- Test incentives or bundled offerings that encourage longer-term contracts, and measure whether they improve retention before scaling them.
- Evaluate acquisition channels using both observed retention and acquisition costs; partner and referral channels showed lower churn in this dataset, but their relative customer lifetime value was not established.
- Test early lifecycle interventions, including improved onboarding and targeted communication, to determine whether they improve retention among newer customers.
- Use churn predictions to support retention prioritization while monitoring model performance and validating predictions against actual customer outcomes.
  

# 📌 Project: A/A/B Test to Inform Business Decisions
Analyzed app user behavior and conducted an A/A/B test to evaluate product performance and support data-informed business decisions.

## [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/aab_testing/blob/master/AAB_testing.ipynb)

## Software and Tools
![](https://img.shields.io/badge/Python-Pandas-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Numpy-Seaborn-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Plotly-Matplotlib-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scipy-Datetime-informational?style=flat&color=2bbc8a)

## 🔍 Exploratory Insights
#### User Distribution by Group
All groups were present at all times for the test.
 <p align ="center">
   <img src = "image/group distribution.PNG" width="850" 
     height="450">
 </p>
 
#### User Behaviour
The funnel shows stages of customers' behavior on the app. The group sizes at each stage indicate the data was split approximately equally.
<p align ="center">
   <img src = "image/customerjourney.png">
 </p>
 
#### 📊 General Findings
- User distributions were broadly comparable across the experiment groups, and all groups were represented throughout the test period.
- User funnel analysis shows the largest drop-off occurs early in the journey (main screen → offer stage, ~38%), identifying a key friction point in initial user engagement.
- End-to-end conversion is approximately 47%, indicating that a substantial proportion of users who enter the funnel complete the tracked journey.
- Tutorial events had lower participation than the main-screen stage; because the tutorial is a separate event rather than a sequential funnel stage, this difference alone does not establish that the tutorial caused funnel drop-off or reduced conversion.
- The A/A test found no statistically significant difference between groups A1 and A2, providing no evidence of a difference in their measured outcomes.
- The A/B test also found no statistically significant difference between groups A and B. The results therefore do not provide sufficient statistical evidence that the tested change improved conversion.

#### 🎯 Recommendations
- Do not roll out the tested change based on the current experimental evidence, as a statistically significant improvement over the control group was not established.
- Investigate the early funnel drop-off (main screen → offer) to identify usability issues and opportunities to improve initial engagement.
- Examine tutorial engagement separately and test whether tutorial use is associated with subsequent conversion before changing or simplifying the experience.
- Design follow-up experiments targeting specific funnel stages to isolate and address conversion bottlenecks.
- If further testing is warranted, define the commercially meaningful effect in advance and calculate the sample size needed to detect it.


# 📌 Project: Business Metrics of Yandex Afisha
Analyzed Yandex Afisha's business and marketing metrics to evaluate customer acquisition, engagement, retention, and marketing efficiency, and identify opportunities to optimize marketing expenditure.
 
## [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/Business-Metrics-of-Yandex-Afisha/blob/master/cohorts_analysis.ipynb) 

## Software and Tools
![](https://img.shields.io/badge/Python-Pandas-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Numpy-Seaborn-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Plotly-Matplotlib-informational?style=flat&color=2bbc8a)

## 🔍 Exploratory Insights
#### Daily Visits to Yandex Afisha
The highest number of visits to the Yandex Afesha app was on Black Friday (24.11.2017). March 31, 2018, was a popular holiday plus observances Worldwide - a holiday can adversely impact visits to Yandex Afisha but black friday stimulated visits.
<p align ="center">
   <img src = "image/daily visitss.png" width="1000" 
     height="450">
 </p>
 
####  User Retention by Cohort
The June 2017 cohort had the highest retention rate as of month 11. By the first month (month 1), all cohorts had retention rates of less than 10%. 
<p align ="center">
   <img src = "image/retention.png" width="950" 
     height="550">
 </p>
 
 
#### Lifetime Value (LTV) Cohort Analysis
The June 2017 cohort had the longest duration of LTV; contributed the longest time. However, the September 2017 cohort had the highest LTV. 
June 2018 cohort had the least LTV.
<p align ="center">
   <img src = "image/ltv.png" width="950" 
     height="550">
 </p>
 
 
#### Customer Acquisition Cost (CAC) Cohort Analysis
CAC per cohort shows uniform but d for each cohort. The August 2017 cohort had the highest cost in a given month while the May 2018 cohort had the least.
<p align ="center">
   <img src = "image/cac.png" width="950" 
     height="550">
 </p>
 
 
#### Return on Marketing Investment (ROMI) Cohort Analysis
The September 2017 cohort had the highest return on investments, followed by the June 2017 cohort. 
May 2018 cohort had the lowest return on investments. No cohort has recouped 100% of investments.
<p align ="center">
   <img src = "image/romis.png" width="950" 
     height="550">
 </p>

#### 📊 General Findings
- The app maintained a relatively stable user base of approximately 23K monthly active users, with daily traffic reaching its highest level on Black Friday (24.11.2017), highlighting the influence of major commercial events on user activity.
- User engagement was relatively shallow, with sessions averaging approximately one per day and lasting around 60 seconds, suggesting opportunities to improve engagement depth.
- Customer retention was low across all acquisition cohorts, with fewer than 10% of users returning by the first month, indicating challenges in sustaining engagement beyond initial visits.
- The June 2017 cohort recorded the highest retention by month 11, demonstrating stronger long-term retention compared with other cohorts.
- Lifetime value varied across acquisition cohorts: the September 2017 cohort recorded the highest LTV, while the June 2018 cohort had the lowest. The June 2017 cohort demonstrated the longest observed LTV contribution period.
- Customer acquisition costs varied across cohorts, with August 2017 recording the highest monthly acquisition cost and May 2018 the lowest.
- Marketing efficiency differed across cohorts: September 2017 achieved the highest ROMI, followed by June 2017, while May 2018 recorded the lowest return. No cohort recovered 100% of its marketing investment within the observed period.

#### 🎯 Recommendations
- Prioritize marketing investment toward acquisition cohorts demonstrating stronger LTV and ROMI, while investigating the factors behind weaker-performing cohorts.
- Test onboarding improvements, personalized recommendations, and lifecycle re-engagement campaigns to determine which interventions improve early-stage retention.
- Investigate the retention patterns of stronger-performing cohorts, particularly June 2017, to identify customer behaviours that could inform retention strategies.
- Test enhancements to in-app discovery, relevant event recommendations, reminders, and curated experiences, measuring their effect on engagement.
- Monitor cohort-level CAC, LTV, and ROMI to assess acquisition quality and guide marketing budget allocation.
- Evaluate CAC payback over longer observation periods before increasing acquisition investment, given that none of the observed cohorts had fully recovered marketing costs.



# 📌 Project: Product Range Analysis
Analyzed historical transaction data from an online household goods store for the period 29/11/2018 to 07/12/2019 to evaluate product performance, purchasing patterns, and opportunities for product assortment optimization.
## [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/Product-Range-Analysis/blob/master/product_range_capstone.ipynb) 

## Software and Tools
![](https://img.shields.io/badge/Python-MS_PowerPoint-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Pandas-Numpy-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scikit_learn-Collections-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scipy-Scikit_plot-informational?style=flat&color=2bbc8a)  
![](https://img.shields.io/badge/Itertools-Matplotlib-informational?style=flat&color=2bbc8a)

## 🔍 Exploratory Insights
#### Product Categorization Model
A near-perfect model was built to categorize the products.
<p align ="center">
   <img src = "image/model.PNG" width="900" 
     height="600">
 </p>

#### Products in Additional Assortment
About 99% of the products were sold together with others.
<p align ="center">
   <img src = "image/product.PNG">
 </p>

#### 📊 General Findings
- Product prices vary considerably, with the highest recorded unit price at approximately £38,970 and an average unit price of approximately £4.60, reflecting a wide range of product price points.
- Large-volume invoices include invoice 573585 with 1,113 products; the top ten invoices highlight the importance of distinguishing bulk transactions from regular purchasing behaviour.
- Kitchenware is the most frequently purchased category, while plants and accessories record comparatively lower purchase volumes, indicating differences in category-level demand.
- Monthly order volumes increased by approximately 121% between December 2018 and November 2019, with revenue higher from August to November; this is an observed pattern over the available period, not sufficient by itself to establish recurring seasonality.
- Regency Cakestand 3 Tier and Paper Craft Little Birdie were the highest revenue-generating products, contributing approximately £174,200 and £168,469 respectively. Home Decorations recorded the highest average revenue per unit, at approximately £23.
- Approximately 99.7% of products were purchased as part of additional assortments, indicating substantial opportunities to analyse complementary purchasing behaviour and cross-selling patterns.
- Certain product combinations occurred frequently, including combinations of Jumbo Bags and related variants, while Kitchenware appeared most frequently in additional assortments (~152,610 occurrences).

#### 🎯 Recommendations
- Use co-purchase patterns to identify complementary products for potential recommendations, then pilot the recommendations and measure their incremental effect on basket size and cross-selling.
- Evaluate high-revenue product categories by considering their contribution to revenue, purchase frequency, and profitability before increasing marketing investment.
- Investigate lower-volume categories such as plants and accessories to identify opportunities for assortment optimization and targeted promotions.
- Use the observed monthly purchasing pattern when planning inventory and promotions, and validate recurring seasonality with data from additional years.
- Review the approximately 180 cancellations recorded for Regency Cakestand 3 Tier and compare them with order volume before concluding whether its cancellation rate is unusually high; investigate potential product, fulfilment, or customer-experience issues.
- Where customer-type information is available, distinguish wholesale and regular customers when evaluating product demand and purchasing behaviour to avoid misleading conclusions from bulk orders.
  


# 📌 Project: A/B Test for an International Online Store
I have received an analytical task from an international online store. I have to launch an A/B test and give insights into changes related to the introduction of an improved recommendation system.

## [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/ab_test_for_an_international_online_store/blob/master/ab_test_for_international_store.ipynb)

## Software and Tools
![](https://img.shields.io/badge/Python-Pandas-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Numpy-Seaborn-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scipy-Plotly-informational?style=flat&color=2bbc8a) 

## 🔍 Exploratory Insights
#### Customer Journey
<p align ="center">
   <img src = "image/Customer Journey.png">
 </p>
 
#### Revenue From Each Group
Cumulative revenue from Group A exceeds Group B
 <p align ="center">
   <img src = "image/newplot.png">
 </p>
 
#### 📊 General Findings
- EU participants represented approximately 23% of new users in the test population by 21 December 2020; this describes the sample composition but does not, by itself, establish that the results are representative of EU customers.
- User behavior shows clear drop-offs: ~66% of users proceed from login to product page, and only ~50% of those proceed to purchase, while ~15% purchase without adding items to the cart.
- Overall conversion rate across the test is ~33.3%.
- The maximum order value is ~$500, the minimum ~$5, with a mean of ~$23.88 (SD ~72.22), indicating a wide variance in purchase sizes.
- The purchase-event comparison between groups A and B was statistically significant at the unadjusted 5% level (p = 0.020), while the other tested events did not show statistically significant differences. If the four event tests are treated as one family, a simple Bonferroni correction would use a 0.0125 threshold, which the purchase result would not meet.
- The analysis also identified overlapping user records across groups or test runs; these records need to be investigated to determine whether they reflect conflicting group assignments or participation across separate tests.

#### 🎯 Recommendations
- The cumulative revenue chart shows higher total revenue for Group A than Group B, but raw group totals do not account for differences in group size and do not establish that the recommendation-system change caused the difference.
- Confirm which group received the improved recommendation system and investigate the overlapping user records to determine whether they reflect conflicting group assignments or participation across separate tests. Account for any confirmed assignment issues before interpreting the results, and compare the pre-defined primary metric using per-user outcomes, effect size, and confidence intervals before making a rollout decision.
- Do not make a rollout decision based solely on the observed revenue difference or unadjusted significance result. Account for multiple comparisons and resolve or appropriately handle any confirmed assignment conflicts; if a valid analysis shows that the treatment reduces the pre-defined primary metric, retain the control experience or redesign the change and test it again.
 

# 📌 Project: Predicting Credit Card Approvals
Built an automatic credit card approval predictor using machine learning techniques.
 
## [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/credit_cards_approvals_prediction/blob/master/Predicting_credit_cards.ipynb)

## Software and Tools
![](https://img.shields.io/badge/Python-MS_Excel-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Pandas-Numpy-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scikit_learn-Matplotlib-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Seaborn-Scikit_plot-informational?style=flat&color=2bbc8a) 

## 🔍 Exploratory Insights
#### Decile Analysis
The decile analysis shows that the top 10% of customers have about an 80% probability that their credit cards would be approved.
Customers in deciles 1-6 have more than a 50% chance that their credit cards would be approved. 
Customers in deciles 7-10 have less than a 50 % chance of getting their credit cards approved.
<p align ="center">
   <img src = "image/image.PNG">
 </p>
 
#### 📊 General Findings
- Over 50% of credit card applications in the dataset were approved; smaller debt amounts were associated with higher historical approval rates.
- Applicants were predominantly aged 20–40, who also had higher historical approval rates; applicants over 60 were less represented and had lower approval rates in the dataset.
- Male applicants submitted more applications than female applicants, reflecting differences in application patterns within the dataset.
- The predictive model achieved approximately 88% accuracy on the evaluated data, while the top decile had an estimated approval probability of approximately 80%.
- Deciles 1–6 had predicted approval probabilities above 50%, while deciles 7–10 had predicted probabilities below 50%.

#### 🎯 Recommendations
- Treat the model as a prototype for predicting historical application approval outcomes, not as a standalone system for approving or rejecting credit applications.
- Evaluate the model using a confusion matrix, precision, recall, specificity, ROC-AUC, and PR-AUC, alongside class-distribution and baseline comparisons; accuracy alone is not sufficient to establish model performance.
- Assess probability calibration and select decision thresholds using independent validation data, considering the potential costs of false approvals and false rejections before any operational use.
- Do not interpret predicted approval probability as a measure of an applicant's ability to repay or default risk; those outcomes require separate modelling using relevant repayment data.
- Examine model performance and potential disparities across demographic groups, and assess fairness, explainability, and applicable regulatory requirements before using predictions to inform credit decisions.


# 📌 Project: Video Games Sales Analysis 
I analyzed video game sales data to identify patterns that determine whether a game succeeds or not.
## [Detailed Analysis Notebook](https://nbviewer.org/github/Emmanuel-Nti/video_games_sales_analysis/blob/master/Video_Games_Sales_Analysis_Nti.ipynb) 

## Software and Tools
![](https://img.shields.io/badge/Python-Pandas-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Numpy-Seaborn-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scipy-Requests-informational?style=flat&color=2bbc8a)  

## 🔍 Exploratory Insights
#### Number of Games Released in a Year
The number of games released in a year peaked in 2008 and significantly started falling in 2010.
<p align ="center">
   <img src = "image/lollypop.PNG">
 </p>

#### Platform Sales (2010–2016)
PS3 and X360 recorded the highest cumulative sales among the platforms analyzed from 2010 onwards. Platform sales varied across regions, highlighting differences in market preferences.
<p align ="center">
   <img src = "image/platforms.PNG" >
 </p>
 
#### 📊 General Findings
- Game releases expanded substantially from the mid-1990s, with more than 100 games released annually between 1994 and 2016. The number of releases peaked in 2008 and declined from 2010 onwards.
- The average observed platform sales duration was approximately eight years in the dataset, while Atari 2600 had the longest recorded span at 35 years. These figures reflect observed historical data rather than a fixed platform lifecycle.
- From 2010 onwards, PS3 and X360 recorded the highest cumulative sales overall among the platforms analyzed.
- Regional platform preferences differed: X360 led sales in North America, followed by PS3; PS3 led in Europe, followed by X360; and Nintendo 3DS led in Japan, followed by PS3.
- Average sales per game varied across platforms and remained below approximately $1 million. PS4 had the highest average sales per title at approximately $0.80 million, while GBA had the lowest at approximately $0.05 million.
- Action generated the highest cumulative sales by genre, at approximately $700 million, while Shooter recorded the highest average sales per game. Puzzle was among the lowest-performing genres by sales.
- Regional genre preferences varied: Action and Shooter led sales in Europe and North America, while Role-Playing and Action were the leading genres in Japan.
- For PS3, X360, XOne, and PS4, critic scores showed positive and statistically significant correlations with game sales. User scores showed positive or negligible correlations that were not statistically significant in the reported tests. These relationships indicate association, not causation.
- Average sales varied across ESRB rating categories and regions. Mature-rated games recorded the highest average sales in Europe and North America, while Everyone-rated games recorded the highest average sales in Japan. These descriptive differences do not establish that ratings caused differences in sales.
- The comparison of average user ratings between Xbox One and PC found no statistically significant difference (p = 0.9115). This does not establish that the average ratings were identical.
- The comparison of average user ratings between Action and Sports genres found a statistically significant difference (p = 0.0015).

#### 🎯 Recommendations
- For the historical 2017 planning context, use regional platform sales patterns to guide marketing allocation: PS3 and X360 in Europe and North America, and Nintendo 3DS and PS3 in Japan.
- Consider regional genre preferences when planning game portfolios and marketing campaigns, distinguishing Action's stronger cumulative sales from Shooter's higher average sales per game.
- Incorporate professional critic scores as one of several indicators when evaluating potential game performance, while recognizing that the observed correlation with sales does not establish a causal relationship.
- Use regional sales differences across ESRB rating categories as a descriptive input for market segmentation, without assuming that ratings directly determine sales performance.
- Monitor platform and genre sales trends when planning marketing investment, and refresh the historical data before applying these findings to periods beyond the original 2017 planning context.



