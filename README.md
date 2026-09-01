# Social Media Analytics Platform
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter%20Notebook-%E2%9C%94-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-1.x-150458?logo=pandas&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-Geospatial-139C5A)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)
![Twitter API](https://img.shields.io/badge/Twitter_API-565656)
![Git](https://img.shields.io/badge/Git-2.49.0-F05032?logo=git&logoColor=white)

This project analyzes global user engagement patterns by focusing on [Greta Thunberg](https://x.com/GretaThunberg)'s Twitter followers, leveraging data from the Twitter API and Python for data processing and analysis.

## Features
- Developed a data analytics pipeline to collect and process Twitter user data from two countries.
- Analyzed geographic distribution, user biographies, and posting behavior of followers.
- Identified socio-cultural and geographic trends within follower groups, uncovering regional engagement styles and community structures.

## Architecture

<table>
  <tr>
    <td valign="top">
<pre style="margin: 0;">
  BATCH DATA PIPELINE
───────────────────────
+---------------------+
|   Social Media API  |
+---------------------+
         |
         v
+---------------------+
|  Data Ingestion     |
+---------------------+
         |
         v
+---------------------+
|  Raw Data Storage   |
+---------------------+
         |
         v
+---------------------+
|   Preprocessing &   |    now            
|        EDA          |   ------
+---------------------+
         |
         v
+---------------------+
|   Trend Detection   |
|                     |
+---------------------+
         |
         v
+---------------------+
|   Reporting & Viz   |
|                     |
+---------------------+

</pre>
    </td>
    <td valign="top">
<pre style="margin: 0;">
         REAL-TIME DATA PIPELINE
────────────────────────────────────────
        +-------------------------+
        | Streaming API / Webhook |
        +-------------------------+
                    |
                    v
      +------------------------------+
      |  Stream Ingestion Engine     |
      +------------------------------+
                    |
                    v
          +-----------------------+
          | Message Queue System  |
          |  (Kafka / RabbitMQ)   |
          +-----------------------+
                    |
                    v
next    +-------------------------+
----->  |  Stream Processing Uni  |
        +-------------------------+
                    |
                    v
+-----------------------------------------+
|           Real-time Data Store          |
| (ElasticSearch / MongoDB / TimescaleDB) |
+-----------------------------------------+
                    |
                    v
+------------------------------------------+
|          Real-Time Dashboards            |
| (Kibana / Grafana / Custom Python Dash)  |
+------------------------------------------+
</pre>
    </td>
  </tr>
</table>

## Project Report

[The full report is available via Overleaf](https://www.overleaf.com/read/wnxznwscwkdx#afb93a)
