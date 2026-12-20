![Devansh Sharma · Data science and machine learning · ThermoCast historical seven-day forecast error](assets/profile-banner.svg)

[LinkedIn](https://www.linkedin.com/in/devansh-sharma-2913692a4) · [LeetCode](https://leetcode.com/u/DS_130706/) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/devansh3cin) · [HackerRank](https://www.hackerrank.com/profile/devansh130706)

I’m studying Computer Science & Engineering (IoT) at SKIT Jaipur and looking for **data science, analytics and ML internships**.

In ThermoCast, I started with a simple question. Can a model beat a forecast that just repeats the last known temperature?

## Selected projects

### [ThermoCast](https://github.com/Devansh23-maker/ML_73-London-Temperature-Prediction) · Forecasting London temperatures

I compared forecasts for **1, 3 and 7 days ahead** across **3,650 historical dates per horizon**.

- At seven days, linear regression cut mean absolute error from **2.82 °C to 2.19 °C** against the repeat-last-temperature baseline. That’s **22.4% lower error**.
- At one day, the same comparison was much closer at **1.44 °C vs 1.37 °C**. Adding a tiny Ridge penalty made virtually no difference.
- These are historical experiments. The dashboard serves a separately evaluated Ridge model.

[Dashboard](https://thermocast-v2.streamlit.app/) · [Results CSV](https://github.com/Devansh23-maker/ML_73-London-Temperature-Prediction/blob/main/reports/v3.2/summary.csv) · [Research notes](https://github.com/Devansh23-maker/ML_73-London-Temperature-Prediction/blob/main/docs/v3.2-report.md)

### [IndiaPulse](https://github.com/Devansh23-maker/IndiaPulse-Project) · Do fuel prices move with inflation in India?

I compared monthly changes in fuel prices and the consumer price index, then shifted fuel prices back three months to check for a delayed relationship.

- The correlation was **0.024** in the same month and **−0.095** with a **3-month lag**. Both showed little linear association in this sample.
- The **6-month moving averages** of the price levels looked much more closely related (**r = 0.741**). That comparison measures shared trends and tells us little about whether a fuel price jump predicts next month’s inflation.

[View the analysis notebook](https://github.com/Devansh23-maker/IndiaPulse-Project/blob/main/New%20folder/IndiaPulse.ipynb)

### [ColdChain Monitor](https://github.com/Devansh23-maker/ColdChain-Monitor) · Refrigerated fleet monitoring

During my internship at **Yotuh Energy**, I worked on the frontend, MySQL database and SQL reporting for a team project.

- The dashboard tracks **3 signals** per vehicle — temperature, humidity and door status.
- Our **8-table MySQL schema** links sensor readings, vehicle-specific limits and alerts. A fleet operator can trace a threshold violation back to a vehicle and its reading history.

## Tools I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-32688A?style=flat-square&logo=mysql&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-28518A?style=flat-square&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-AA510A?style=flat-square&logo=scikit-learn&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-007E72?style=flat-square&logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-B63840?style=flat-square&logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1264AC?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-BA3D21?style=flat-square&logo=git&logoColor=white)

I use Matplotlib and Seaborn for charts, pytest for testing and GitHub Actions for CI.

[SQL practice](https://github.com/Devansh23-maker/sql-learning-journey) · [Python data libraries](https://github.com/Devansh23-maker/data-science-libraries) · [DSA in Python](https://github.com/Devansh23-maker/-100-Days-of-DSA-Challenge)
