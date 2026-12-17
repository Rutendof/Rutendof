<div align="center">

<img src="assets/hero-v2.svg" alt="Rutendo Simango: data scientist, ML engineer and software developer" width="100%" />

<br />

![Degree](https://img.shields.io/badge/BSc_Hons-Data_Science-0B7FB0?style=for-the-badge&labelColor=0F172A)
![Experience](https://img.shields.io/badge/Experience-3%2B_Years-1E3A8A?style=for-the-badge&labelColor=0F172A)
![Records](https://img.shields.io/badge/Records_Validated-1.44M-17ADE4?style=for-the-badge&labelColor=0F172A)
![Models](https://img.shields.io/badge/Focus-Data_%C2%B7_ML_%C2%B7_Software-1D4ED8?style=for-the-badge&labelColor=0F172A)

**[🛠 What I do](#-what-i-do)** · **[🚀 Projects](#-featured-projects)** · **[🛤 Journey](#-the-journey)** · **[🔨 Build Log](#-the-build-log)** · **[🧰 Stack](#-toolbelt)** · **[📞 Contact](#-get-in-touch)**

</div>

<br />

> [!NOTE]
> I'm **Rutendo Simango**, a **data scientist and software developer**. I build the whole chain: the data pipeline, the model, the API and the screen a person actually uses. I started as a data analyst, I like real-world data, from food prices to wildlife, and every project I publish says plainly where it falls short.

<img src="assets/rule.svg" alt="" width="100%" />

## 🛠 What I do

```mermaid
flowchart TD
    ME(["RUTENDO SIMANGO<br/>Data · ML · Software"])

    ME --> D["Data & Analytics<br/>SQL · Excel · Power BI"]
    ME --> M["Machine Learning<br/>Vision · Prediction · Explainability"]
    ME --> S["Software Engineering<br/>APIs · Web apps · Databases"]

    D --> D1["Pipelines with data-quality checks"]
    D --> D2["Dashboards and reports"]
    M --> M1["CNNs and fine-tuned vision models"]
    M --> M2["Model comparison and calibration"]
    S --> S1["FastAPI and Next.js platforms"]
    S --> S2["Role-based access and workflows"]

    classDef core fill:#0F172A,stroke:#17ADE4,stroke-width:3px,color:#F8FAFC
    classDef data fill:#17ADE4,stroke:#17ADE4,color:#0F172A
    classDef ml   fill:#1D4ED8,stroke:#1D4ED8,color:#FFFFFF
    classDef soft fill:#0B0B0F,stroke:#0B0B0F,color:#FFFFFF
    classDef leaf fill:#1E293B,stroke:#475569,color:#E2E8F0

    class ME core
    class D data
    class M ml
    class S soft
    class D1,D2,M1,M2,S1,S2 leaf
```

<br />

### ![Data](https://img.shields.io/badge/01-Data_Foundations-0B7FB0?style=for-the-badge&labelColor=0F172A)

Records are only useful once someone has checked them.

* 📥 **Validated imports**: quality reports and clear rules instead of silent failures
* 🧮 **SQL and spreadsheet analysis** of customers, sales and seasonality
* 📊 **Dashboards** in Power BI and Excel that start from the business question

![SQL](https://img.shields.io/badge/SQL-0B7FB0?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-0B7FB0?style=flat-square&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-0B7FB0?style=flat-square&logo=powerbi&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0B7FB0?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-0B7FB0?style=flat-square&logo=microsoftexcel&logoColor=white)

<br />

### ![ML](https://img.shields.io/badge/02-Machine_Learning-1D4ED8?style=for-the-badge&labelColor=0F172A)

Models I can explain, tested on data they have not seen.

* 👁 **Computer vision**: a custom CNN for leaf diseases, and lookalike wildlife species from camera-trap photos
* ⚖️ **Honest evaluation**: held-out test sets, calibration, and a clear note when a dataset is too easy
* 🧩 **Prediction models** for fraud and player value, with their limits written down

![Python](https://img.shields.io/badge/Python-1D4ED8?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1D4ED8?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-1D4ED8?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1D4ED8?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1D4ED8?style=flat-square)

<br />

### ![Software](https://img.shields.io/badge/03-Product_Engineering-0B0B0F?style=for-the-badge&labelColor=0F172A)

Software that other people can open and use.

* ⚙️ **APIs and back ends** in FastAPI and Flask, backed by PostgreSQL
* 🖥 **Web apps** in React and Next.js with TypeScript and Tailwind
* 🔐 **Role-based access, workflow state machines and anomaly detection** in an operations platform

![FastAPI](https://img.shields.io/badge/FastAPI-0B0B0F?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-0B0B0F?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-0B0B0F?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-0B0B0F?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0B0B0F?style=flat-square&logo=postgresql&logoColor=white)

<img src="assets/rule.svg" alt="" width="100%" />

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://rutendo-simango-portfolio.vercel.app/case-study/19"><img src="assets/nzira.png" alt="Nzira console: eight learned lines and 27 stops, with route questions answered by text" /></a>

**[Nzira](https://rutendo-simango-portfolio.vercel.app/case-study/19)** · private repository<br />
Learns a minibus network from phone GPS traces alone: lines, stops, ride times and a text-message journey planner. Built and scored on simulated data, where it finds 27 of 27 stops.<br />
![Stage](https://img.shields.io/badge/Stage-Model-1D4ED8?style=flat-square) ![Stack](https://img.shields.io/badge/FastAPI_·_NumPy-0F172A?style=flat-square)

</td>
<td width="50%" valign="top">

<a href="https://github.com/Rutendof/Nexora"><img src="assets/nexora.png" alt="Nexora operations dashboard" /></a>

**[Nexora](https://github.com/Rutendof/Nexora)** · [live demo](https://nexora-one-khaki.vercel.app)<br />
Requests are triaged, routed and assigned as they arrive, with role-based access, a workflow state machine and anomaly detection.<br />
![Stage](https://img.shields.io/badge/Stage-Interface-0B0B0F?style=flat-square) ![Stack](https://img.shields.io/badge/FastAPI_·_Next.js-0F172A?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Rutendof/marketlens"><img src="assets/marketlens.png" alt="MarketLens food price overview" /></a>

**[MarketLens](https://github.com/Rutendof/marketlens)**<br />
Food prices from FAOSTAT and WFP: 886,061 and 555,050 records validated, with quality reports, an API and a dashboard.<br />
![Stage](https://img.shields.io/badge/Stage-Validate-0B7FB0?style=flat-square) ![Stack](https://img.shields.io/badge/FastAPI_·_PostgreSQL-0F172A?style=flat-square)

</td>
<td width="50%" valign="top">

<a href="https://github.com/Rutendof/faunavision"><img src="assets/faunavision.png" alt="Infrared camera-trap photo of a rhinoceros" /></a>

**[FaunaVision](https://github.com/Rutendof/faunavision)**<br />
Telling lookalike wildlife species apart from camera-trap photos, tested on reserves the model never saw.<br />
![Stage](https://img.shields.io/badge/Stage-Model-1D4ED8?style=flat-square) ![Stack](https://img.shields.io/badge/PyTorch_·_ONNX-0F172A?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Rutendof/Inventory-Management-system"><img src="assets/inventory.png" alt="Inventory dashboard with revenue, profit and stock alerts" /></a>

**[Inventory Management System](https://github.com/Rutendof/Inventory-Management-system)**<br />
Products, CSV bulk import, low-stock alerts and live profit tracking in one dashboard.<br />
![Stage](https://img.shields.io/badge/Stage-Interface-0B0B0F?style=flat-square) ![Stack](https://img.shields.io/badge/FastAPI_·_React-0F172A?style=flat-square)

</td>
<td width="50%" valign="top">

<a href="https://github.com/Rutendof/Credit-Card-Fraud-Detection"><img src="assets/fraud.png" alt="Credit card fraud detection web form" /></a>

**[Credit Card Fraud Detection](https://github.com/Rutendof/Credit-Card-Fraud-Detection)**<br />
Four classifiers compared on 568,630 transactions, with a web form and a Power BI report. The write-up is upfront that the dataset is easy.<br />
![Stage](https://img.shields.io/badge/Stage-Model-1D4ED8?style=flat-square) ![Stack](https://img.shields.io/badge/scikit--learn_·_Flask-0F172A?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Rutendof/Customer-Analysis"><img src="assets/customer.png" alt="Power BI dashboard of customer purchases" /></a>

**[Customer Purchase Analysis](https://github.com/Rutendof/Customer-Analysis)**<br />
SQL questions about a music store's customers, genres and revenue by country, answered in Power BI.<br />
![Stage](https://img.shields.io/badge/Stage-Validate-0B7FB0?style=flat-square) ![Stack](https://img.shields.io/badge/MySQL_·_Power_BI-0F172A?style=flat-square)

</td>
<td width="50%" valign="top">

<a href="https://github.com/Rutendof/tree-species-detection"><img src="assets/treespecies.png" alt="Tree Species Detection app showing a species outlook map" /></a>

**[Tree Species Detection](https://github.com/Rutendof/tree-species-detection)** · [live demo](https://tree-species-detection.vercel.app)<br />
Identifies 20 Southern African trees from a leaf or bark photo and shows which will still thrive at any point on a map in 2050.<br />
![Stage](https://img.shields.io/badge/Stage-Model-1D4ED8?style=flat-square) ![Stack](https://img.shields.io/badge/Python_·_React-0F172A?style=flat-square)

</td>
</tr>
</table>

<img src="assets/rule.svg" alt="" width="100%" />

## 🛤 The Journey

```mermaid
flowchart LR
    Y1["2023<br/>Data analyst<br/>SQL · reporting"] --> Y2["2024<br/>Freelance developer<br/>full-stack builds"]
    Y2 --> Y3["2026<br/>Software developer<br/>web platforms"]
    Y3 --> Y4["NOW<br/>Data + ML + software<br/>end to end"]

    classDef a fill:#17ADE4,stroke:#17ADE4,color:#0F172A
    classDef b fill:#60A5FA,stroke:#60A5FA,color:#0F172A
    classDef c fill:#0B0B0F,stroke:#0B0B0F,color:#FFFFFF
    classDef d fill:#0F172A,stroke:#17ADE4,stroke-width:2px,color:#F8FAFC
    class Y1 a
    class Y2 b
    class Y3 c
    class Y4 d
```

<img src="assets/rule.svg" alt="" width="100%" />

## 🔨 The Build Log

Every square is a day I shipped something. Public work only; most of my client and private projects do not show up here.

<div align="center">

<img src="https://ghchart.rshah.org/1D4ED8/Rutendof" alt="Rutendo's contribution calendar" width="100%" />

<br />

<img src="https://streak-stats.demolab.com/?user=Rutendof&background=0F172A&ring=1D4ED8&fire=17ADE4&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=17ADE4&sideLabels=17ADE4&dates=94A3B8&border=1E293B&hide_border=false" alt="Commit streak and total contributions" />

</div>

<br />

<img src="assets/rule.svg" alt="" width="100%" />

## 🧰 Toolbelt

**Languages**<br />
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

**Back end and data stores**<br />
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Front end**<br />
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Data and machine learning**<br />
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189AB4?style=for-the-badge)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

**Practice**<br />
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pull requests](https://img.shields.io/badge/Pull_Requests-1D4ED8?style=for-the-badge)
![Automated tests](https://img.shields.io/badge/Automated_Tests-22C55E?style=for-the-badge)

<img src="assets/rule.svg" alt="" width="100%" />

## 🤝 How I Work

<table>
<tr>
<td width="50%" valign="top">

**✅ Limits, in writing**<br />
Every README says where the project falls short: easy datasets, small samples, prototypes.

</td>
<td width="50%" valign="top">

**🧪 Held-out results first**<br />
Models are tested on data they have not seen, and that is the number I quote.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🗣 Plain language up front**<br />
A non-technical reader should understand the summary before the detail begins.

</td>
<td width="50%" valign="top">

**🔁 Small, reviewed changes**<br />
Work goes through pull requests, in pieces that are easy to read.

</td>
</tr>
</table>


<img src="assets/rule.svg" alt="" width="100%" />

## 📞 Get in Touch

<div align="center">

[![Repositories](https://img.shields.io/badge/GitHub-All_repositories-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rutendof?tab=repositories) &nbsp;
[![Portfolio](https://img.shields.io/badge/Portfolio-rutendo--simango--portfolio.vercel.app-0B0B0F?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0F172A)](https://rutendo-simango-portfolio.vercel.app/)

<br />

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:0B0B0F,100:1D4ED8&section=footer" alt="" />

</div>
