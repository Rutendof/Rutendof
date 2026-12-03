<div align="center">

<img src="assets/cover.svg" alt="Field notes of Rutendo Simango: data scientist, machine learning engineer and software developer from Harare, Zimbabwe" width="100%" />

**[I · Specimens](#specimens)** &nbsp;&nbsp; **[II · Instruments](#instruments)** &nbsp;&nbsp; **[III · Method](#method)** &nbsp;&nbsp; **[IV · Correspondence](#correspondence)**

</div>

<br />

> I am a data scientist and software developer. I started as a data analyst and now build the whole chain: the data pipeline, the model, the API and the screen a person actually uses. These are my working notes: what each project looked at, how it was built, and where it falls short.

<img src="assets/ledger.svg" alt="Observations: 1.44 million food-price records validated, 129 thousand camera-trap sequences triaged, 20.6 thousand leaf images in 15 conditions, 568 thousand card transactions compared" width="100%" />

<br />

<img src="assets/ch1.svg" alt="I. Specimens" width="100%" />

<a id="specimens"></a>

<table>
<tr>
<td width="42%" valign="top"><a href="https://github.com/Rutendof/Nexora"><img src="assets/nexora.png" alt="Nexora operations dashboard" /></a></td>
<td width="58%" valign="top">

**PLATE I**

### [Nexora](https://github.com/Rutendof/Nexora) &nbsp;·&nbsp; [live demo](https://nexora-one-khaki.vercel.app)
*Requests arrive, are triaged, routed and assigned, and the numbers flag themselves when they move.*

**Habitat** &nbsp;a demo workspace of 429 requests<br />
**Method** &nbsp;rule-based triage, balanced assignment, role-based access, a workflow state machine, anomaly detection<br />
**Caveat** &nbsp;the demo data is synthetic.

`FastAPI` `PostgreSQL` `Next.js` `TypeScript`

</td>
</tr>
<tr>
<td width="58%" valign="top">

**PLATE II**

### [MarketLens](https://github.com/Rutendof/marketlens)
*Food prices from public sources, checked before anyone reads a chart.*

**Habitat** &nbsp;886,061 FAOSTAT and 555,050 WFP price records<br />
**Method** &nbsp;validated imports with quality reports, a price-history API, an analysis dashboard<br />
**Caveat** &nbsp;gaps in the source series are shown on the charts, not smoothed over.

`FastAPI` `PostgreSQL` `Next.js` `Power BI`

</td>
<td width="42%" valign="top"><a href="https://github.com/Rutendof/marketlens"><img src="assets/marketlens.png" alt="MarketLens food price overview" /></a></td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/Rutendof/faunavision"><img src="assets/faunavision.png" alt="Infrared camera-trap photo of a rhinoceros" /></a></td>
<td width="58%" valign="top">

**PLATE III**

### [FaunaVision](https://github.com/Rutendof/faunavision)
*Is it a white rhino or a black rhino? Recognising lookalike Southern African species from camera-trap photos.*

**Habitat** &nbsp;Snapshot Safari camera traps, tested on three reserves never seen in training<br />
**Method** &nbsp;a detector that drops empty frames, a DINOv2 baseline, contrastive explanations, an ONNX inference API<br />
**Caveat** &nbsp;the baseline tells white from black rhino apart only 55% of the time (29 test images).

`PyTorch` `ONNX` `FastAPI`

</td>
</tr>
<tr>
<td width="58%" valign="top">

**PLATE IV**

### [Inventory Management System](https://github.com/Rutendof/Inventory-Management-system)
*Products, stock and profit in one place.*

**Habitat** &nbsp;product lists imported from CSV<br />
**Method** &nbsp;bulk import, low-stock alerts, live profit tracking<br />
**Caveat** &nbsp;the login screen is a demo and products are held in memory.

`FastAPI` `React` `pandas`

</td>
<td width="42%" valign="top"><a href="https://github.com/Rutendof/Inventory-Management-system"><img src="assets/inventory.png" alt="Inventory dashboard with revenue, profit and stock alerts" /></a></td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/Rutendof/Credit-Card-Fraud-Detection"><img src="assets/fraud.png" alt="Credit card fraud detection web form" /></a></td>
<td width="58%" valign="top">

**PLATE V**

### [Credit Card Fraud Detection](https://github.com/Rutendof/Credit-Card-Fraud-Detection)
*Four classifiers compared, with a web form to try the model.*

**Habitat** &nbsp;568,630 card transactions<br />
**Method** &nbsp;logistic regression, random forest, XGBoost and an ensemble, a Flask form, a Power BI report<br />
**Caveat** &nbsp;the data is balanced and clean, so near-perfect scores say little about real-world fraud.

`scikit-learn` `XGBoost` `Flask` `Power BI`

</td>
</tr>
<tr>
<td width="58%" valign="top">

**PLATE VI**

### [Customer Purchase Analysis](https://github.com/Rutendof/Customer-Analysis)
*Who buys, what they buy and when.*

**Habitat** &nbsp;the Chinook sample music-store database<br />
**Method** &nbsp;SQL queries on customers, genres, seasons and revenue by country, visualised in Power BI<br />
**Caveat** &nbsp;it is a sample database, not a real business.

`MySQL` `Power BI`

</td>
<td width="42%" valign="top"><a href="https://github.com/Rutendof/Customer-Analysis"><img src="assets/customer.png" alt="Power BI dashboard of customer purchases" /></a></td>
</tr>
</table>

<br />

<img src="assets/ch2.svg" alt="II. Instruments" width="100%" />

<a id="instruments"></a>

| | |
|:--|:--|
| *Languages* | Python, TypeScript, JavaScript, SQL |
| *Data and BI* | pandas, Power BI, DAX, Excel, MySQL, PostgreSQL |
| *Machine learning* | scikit-learn, XGBoost, TensorFlow, PyTorch, ONNX |
| *Back end* | FastAPI, Flask, SQLAlchemy |
| *Front end* | React, Next.js, Tailwind CSS |
| *Practice* | Git, pull requests, automated tests, Docker |

<br />

<img src="assets/ch3.svg" alt="III. Method" width="100%" />

<a id="method"></a>

1. **Test on data the model has not seen**, then quote the headline number.
2. **Write the caveat down.** Every plate above has one, and so does every README.
3. **Explain it plainly** first, with the technical detail underneath.
4. **Ship in small, reviewed changes.**

<br />

<img src="assets/ch4.svg" alt="IV. Correspondence" width="100%" />

<a id="correspondence"></a>

<div align="center">

**[rutendo-simango-portfolio.vercel.app](https://rutendo-simango-portfolio.vercel.app/)**

<br />

<img src="assets/end-notes.svg" alt="" width="100%" />

</div>
