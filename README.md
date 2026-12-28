![Devansh Sharma · Data science and machine learning · ThermoCast historical seven-day forecast error](assets/profile-banner.svg)

[LinkedIn](https://www.linkedin.com/in/devansh-sharma-2913692a4) · [LeetCode](https://leetcode.com/u/DS_130706/) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/devansh3cin) · [HackerRank](https://www.hackerrank.com/profile/devansh130706)

I study Computer Science & Engineering (IoT) at **SKIT Jaipur**. I’m looking for internships in **data analytics, data science or machine learning**.

## ⭐ Featured projects

<table>
<tr><td width="100%">

### 📦 [MarketPulse](https://github.com/Devansh23-maker/MARKETPULSE) · E-commerce operations intelligence

An end-to-end analytics project using Olist's Brazilian marketplace data: **99,441 orders**, including **6,534 late deliveries** (6.77% of eligible deliveries). The question: which sellers should an operations team review when capacity is limited?

- **1,281 vs 796 late orders covered** by a simple late-volume rule versus a weighted seller score, with the same **25 seller-review slots per window** across seven historical purchase windows.
- Reconciled **8,034 Power BI measure values across 618 groups** against the SQL/Python workflow; built a five-page Power BI report and Excel decision scenarios.
- A calibrated order-level ML model achieved **4.77% average precision vs 5.49%** for a seller-history baseline. The evidence did not justify deploying the model.
- **Stack** · PostgreSQL · SQL · Python · pandas · Excel · Power BI · DAX · scikit-learn

[Interactive historical demo](https://marketpulse-operations-intelligence.aheadcargo2048.chatgpt.site) · [Executive brief](https://github.com/Devansh23-maker/MARKETPULSE/blob/main/reports/executive/brief.md) · [Evidence audit](https://github.com/Devansh23-maker/MARKETPULSE/blob/main/reports/audit/core.md) · [Model card](https://github.com/Devansh23-maker/MARKETPULSE/blob/main/reports/model-card.md)

*Published v1.0.0. Historical replay, not measured operational savings; native Power BI artifacts require local inputs.*

</td></tr>
<tr><td>

### 🌡️ [ThermoCast](https://github.com/Devansh23-maker/ML_73-London-Temperature-Prediction) · Forecasting London temperatures

Can a model beat a forecast that simply repeats the last observed temperature? I compared **1-, 3- and 7-day forecasts** across **10,950 historical horizon-date targets** (3,650 per horizon).

- At seven days, linear regression cut mean absolute error from **2.82 °C to 2.19 °C** compared with persistence — **22.4% lower error**.
- The separately evaluated V2 Ridge model achieved **1.3785 °C MAE**, a **4.08% improvement** over persistence in historical walk-forward validation.
- The V4.2 research pipeline separates prospective forecasts from historical evaluation; **110 automated tests passed** in the documented 20 Dec 2026 CI run.
- **Stack** · Python · scikit-learn · FastAPI · Streamlit · Docker · pytest · GitHub Actions

[Dashboard](https://thermocast-v2.streamlit.app/) · [Historical results](https://github.com/Devansh23-maker/ML_73-London-Temperature-Prediction/blob/main/reports/v3.2/summary.csv) · [Research notes](https://github.com/Devansh23-maker/ML_73-London-Temperature-Prediction/blob/main/docs/v3.2-report.md) · [CI](https://github.com/Devansh23-maker/ML_73-London-Temperature-Prediction/actions)

*Historical performance is not a claim about future forecast accuracy.*

</td></tr>
<tr><td>

### 🧪 [HAWS](https://github.com/Devansh23-maker/HAWS) · Electronics reliability simulation

A Team GeoResQ project exploring simulated electronics telemetry and anomaly visualization. The public v1.1.0 preview is a browser-based educational demonstration.

- Replay **1,800 archived synthetic observations** across **6 scenarios** and inspect how recorded scores and alerts change with simulated conditions.
- Explore a **22-mesh 3D enclosure concept** and six pages covering simulation, analytics, validation, architecture and CAD.
- **Stack** · Python · scikit-learn · FastAPI (private research workflow) · Next.js · React · TypeScript · Three.js

[Interactive preview](https://devansh23-maker.github.io/HAWS/preview/) · [Validation](https://devansh23-maker.github.io/HAWS/preview/validation/) · [3D CAD explorer](https://devansh23-maker.github.io/HAWS/preview/cad/)

*Team project; archived synthetic results only. No connected hardware, online Python backend or field validation in the public preview.*

</td></tr>
<tr><td>

### ❄️ [ColdChain Monitor](https://github.com/Devansh23-maker/ColdChain-Monitor) · Refrigerated fleet monitoring

During my internship at **Yotuh Energy**, I worked on the frontend, MySQL database and SQL reporting for a team project.

- The dashboard tracks **3 signals** per vehicle — temperature, humidity and door status.
- Our **8-table MySQL schema** links sensor readings, vehicle-specific limits and alerts so an operator can trace a threshold violation back to the vehicle and reading history.
- **Stack** · JavaScript · Node.js · Express · MySQL · ESP32

[Original team repository](https://github.com/aaravbharadwaj01/coldchain_monitor)

</td></tr>
</table>

## 🛠️ Tools I use

**Data and business intelligence**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-2563EB?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-32688A?style=flat-square&logo=mysql&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-28518A?style=flat-square&logo=numpy&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-EAB308?style=flat-square&logoColor=black) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)

**ML, applications and engineering**

![scikit-learn](https://img.shields.io/badge/scikit--learn-AA510A?style=flat-square&logo=scikit-learn&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-007E72?style=flat-square&logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-B63840?style=flat-square&logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1264AC?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-BA3D21?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

Also using DAX for BI measures, Matplotlib and Seaborn for visualization, and pytest for reproducible testing.

## 🧩 Coding practice

[SQL practice](https://github.com/Devansh23-maker/sql-learning-journey) · [Python data libraries](https://github.com/Devansh23-maker/data-science-libraries) · [DSA in Python](https://github.com/Devansh23-maker/-100-Days-of-DSA-Challenge)

## 📊 GitHub analytics

<p align="center">
  <img width="480" src="https://github-readme-stats.vercel.app/api?username=Devansh23-maker&amp;show_icons=true&amp;theme=midnight-purple&amp;hide_border=true" alt="GitHub statistics"/>
  <br/>
  <img width="480" src="https://github-readme-streak-stats.herokuapp.com/?user=Devansh23-maker&amp;theme=midnight-purple&amp;hide_border=true" alt="Contribution streak"/>
  <br/>
  <img width="480" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Devansh23-maker&amp;layout=compact&amp;theme=midnight-purple&amp;hide_border=true" alt="Most used repository languages"/>
</p>
