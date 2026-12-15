![Online marketing dashboard for Taunus Bike Leasing: marketing results per channel on one page. Six BigQuery SQL scripts build one main model and three side models, and a scheduled pipeline runs them. The right side shows page 1 of the real Looker Studio dashboard](docs/hero-banner.png)

<h1 align="center">Online Marketing Performance Dashboard</h1>

I built a real-time KPI dashboard on Google Cloud Platform that guides a bike leasing company's online marketing decisions. One main data model and three side models keep the dashboard fast, and a scheduled BigQuery pipeline keeps it up to date.

## Project overview

> A bike leasing company wants a real-time KPI-dashboard guiding their online marketing decisions with clear and crisp information about different marketing campaigns and their performance. 

### Tech stack

* Google Cloud Platform:
  * Cloud Storage
  * Data Transfer
  * BigQuery
  * Looker Studio
  * *Big feature*: BigQuery Canvas

### Deliverables

- [SQL code](Code)
- [Looker dashboard](https://lookerstudio.google.com/reporting/60f91f12-d01b-43f3-ab8b-10b002e50b7f/page/p_vq8b41cvud)

*The final product, page 1*
![dashboard page one](Images/dashboard_1.png)

### Multiple data models for better performance

I followed best practices for designing data models that give high-performance dashboards and fit the business needs best. In short, one main data model answers the majority of questions, which address business performance over time. Three side models each answer highly specific questions. Separating the three side models allows better aggregation of each model, which results in better dashboard performance.

### BigQuery's pipeline feature

The pipeline feature of BigQuery is a great way to support your work visually. You still do the hard work in SQL, as usual. But the pipeline connects the different scripts and gives you a visual representation of what is going on. Best of all, the scripts run dependently: a script only starts if the previous scripts have run successfully. You can also run scripts in parallel. I scheduled the whole pipeline.

![pipeline](Images/pipeline.png)

## Skills built

* Created four separate **data models** (one main model and three side models) that suit the different business questions, and cleaned and transformed the data
* Applied **best practices** to a three-layer data model (stage, integration, consumer)
* Engineered **features** for basic marketing analytics, such as conversion rate and ROAS
* Designed and built a **clean, interactive dashboard**
* Learned a **new tech stack**: Google Cloud Platform with BigQuery and Looker

## My takeaway

Using Google Cloud Platform for the first time was an eye opener for me. It is exciting to work in such a productive environment. Everything is refined for usability, and I love it. After a couple of days of working with it, everything feels natural. Three aspects stand out.

### Six SQL commands that I use every day

* `CREATE OR REPLACE`: for smooth development cycles.
* `UNNEST`: to handle nested data.
* `QUALIFY`: to filter window functions without messy subqueries.
* `_TABLE_SUFFIX`: to cut query costs on sharded (wildcard) tables.
* `SAFE.`: to make your data pipelines error-proof.
* `IF()`: for fast conditional logic.

Read my [article](https://www.linkedin.com/pulse/stop-writing-slow-sql-6-bigquery-functions-change-weber-mba-bsc-mleue) on LinkedIn about it.

### Looker Studio is underrated

I started learning Tableau in Jan 2025. Since then I have created dashboards that help leaders make better decisions. Tableau is a great tool, and people write a lot about it. One downside: it has a very steep learning curve, and there are few templates for KPI visualization. Dashboard design takes practice and time.

Looker Studio, on the other hand, is easy to work with. It feels like you can design a multiple-page dashboard in seconds. I enjoy the free placement of elements, the workflow and the UI. It lacks the customizability of Tableau, but it will fulfill most of your daily BI requirements.

### BigQuery's data canvas makes EDA easy

Think of the data canvas as a Miro-style canvas. You place code boxes on it, written in SQL or Python, to analyze datasets. You can start with SQL, then continue visualizing with Python or with simple, Looker-style built-in vizzes. This makes EDA and collaboration in teams easy.

![data canvas](Images/data_canvas.png)

<br><br>Let me know what you think and connect on [Linkedin](https://www.linkedin.com/in/thorweber)
