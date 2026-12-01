<img src="./banner.svg" alt="Basanth Periyapatna Roopa Kumar, AI engineering and data science, San Jose" width="100%">

# Basanth Periyapatna Roopa Kumar

I work in AI engineering and applied data science. At **SJSU Research Foundation**, I work on
wildfire risk assessment from aerial imagery. I previously interned on the **NASA Ames Research
Center** FireSage program and worked in data and backend engineering.

My projects span data ingestion, model development, and evaluation. In my wildfire and forecasting
work, I pay particular attention to how the data is split, where predictions fail, and whether
the reported confidence is justified.

Find case studies, research write-ups, and technical notes in my [portfolio](https://basanthyajman.com).
[Resume](https://basanthyajman.com/resume) ·
[Career map](https://basanthyajman.com/map) ·
[Root-cause notes](https://basanthyajman.com/writing)

<br>

## Featured projects

| Project | What I built or studied | Evidence |
| --- | --- | --- |
| **Professor in a Box** | CS tutoring capstone with document retrieval, LoRA-adapted models, and streaming inference. The repo explains how we measured grounding and where fine-tuning changed benchmark scores. | [Write-up](https://basanthyajman.com/publication/personalized-education-agent) · [Code](https://github.com/BasanthPR/DATA-298-Team-2-Personalized-Education-Agent) |
| **FireSense: Multispectral Deep Learning** | Landsat-8 active-fire segmentation with ResNet34 U-Net, spectral attention, soft labels, and temperature scaling. The repo links segmentation and calibration results to their original experiments. | [Write-up](https://basanthyajman.com/publication/firesense-fire-detection) · [Code](https://github.com/BasanthPR/firesense-wildfire-segmentation) |
| **Pandemic hospitalization risk** | Peer-reviewed study of XGBoost on CDC records and a separate chest X-ray workflow. The repo documents the tabular code, stored metrics, and research prototype. | [Paper](https://doi.org/10.3390/a18120730) · [Code](https://github.com/BasanthPR/pandemic-hospitalization-risk-pipeline) |
| **Multimodal cancer pathology** | Compared image and clinical-note classifiers and explored retrieval-grounded evidence captioning. | [Research write-up](https://basanthyajman.com/publication/multimodal-cancer-pathology) |
| **Knowledge graph traffic forecasting** | Combined road, incident, and traffic relationships with graph embeddings and regression models for Bay Area traffic. | [Research write-up](https://basanthyajman.com/publication/knowledge-graph-traffic) |
| **FireSage property data** | Enriched Home Ignition Zone workbooks with construction-year candidates and reviewable Excel output. | [Code](https://github.com/BasanthPR/hiz-property-year-built-enrichment) |

## More engineering work

| Project | What it covers | Evidence |
| --- | --- | --- |
| **Cognivi** | Multimodal stroke screening prototype built at TreeHacks 2026. I designed the service architecture, video ingestion, and the evidence-grounded inference flow. | [Case study](https://basanthyajman.com/case-study/cognivi) · [Devpost](https://devpost.com/software/cognivi-quick-accurate-stroke-detection-under-10) |
| **F1 Prediction Engine** | Three pre-race forecasts show how the model changed from Melbourne’s first ensemble to Shanghai’s Sprint inputs and Suzuka’s practice-stint and strategy models. The repos compare each saved forecast with the official result. | [Case study](https://basanthyajman.com/case-study/f1-predictor) · [Australia](https://github.com/BasanthPR/2026-australian-gp-prediction) · [China](https://github.com/BasanthPR/2026-chinese-gp-prediction) · [Japan](https://github.com/BasanthPR/2026-japanese-gp-prediction) |
| **Ride-hailing simulation** | React and Express coursework covering authenticated ride requests, MongoDB persistence, route visualization, and rule-based fare simulation. | [Code and local checks](https://github.com/BasanthPR/ride-hailing-simulation) |
| **Retail conversion forecasting** | Daily conversion time series with a chronological holdout, plus a SQL sales analytics exercise and Tableau storyboard. The historical random forest run and local rerun both round to 0.52 percentage points RMSE. | [Code and results](https://github.com/BasanthPR/retail-conversion-forecasting-sql) |
| **Chennai property valuation** | Rebuilt the evaluation to remove target leakage and compare a median baseline, ridge regression, and a random forest on 1,405 later sales. | [Code and results](https://github.com/BasanthPR/chennai-property-price-modeling) |

## Root-cause notes

These notes cover model calibration, race forecasting, and a video ingestion failure.

| Note | Before | After |
|---|---|---|
| [A wildfire model that was confident and wrong](https://basanthyajman.com/blog/rca-firesense-overconfident-probabilities) | Expected Calibration Error 0.19 | **0.026**, mean IoU unchanged |
| [Why my F1 model gave Hamilton 2.5%](https://basanthyajman.com/blog/rca-f1-hamilton-underrated) | Australia: 2.5% win probability from P7, finished P4 | China: 21.2% win probability from P3, finished P3 |
| [Video ingestion before inference](https://basanthyajman.com/blog/cognivi-video-ingestion-system-design) | Intermittent WebM decode failures | Uploads normalized before inference |

<br>

For applied AI and ML engineering, the tutoring and wildfire work show retrieval, model adaptation, inference, and evaluation. For data science and analytics engineering, the public health, retail conversion, and Chennai property projects show how I frame a target, prepare data, choose an evaluation method, and read the results. My backend work covers data ingestion, service boundaries, and failure handling.

## Project index

The public repositories below are listed in a fixed order so project links stay in the same place as repositories change.

<details>
<summary>Browse all 32 repositories</summary>

1. [GitHub profile and portfolio](https://github.com/BasanthPR/BasanthPR)
2. [Pandemic hospitalization risk analysis](https://github.com/BasanthPR/pandemic-hospitalization-risk-pipeline)
3. [FireSense wildfire segmentation](https://github.com/BasanthPR/firesense-wildfire-segmentation)
4. [Professor in a Box](https://github.com/BasanthPR/DATA-298-Team-2-Personalized-Education-Agent)
5. [Data engineering take-home](https://github.com/BasanthPR/BasanthPR_TakeHomeProject)
6. [2026 Japanese Grand Prix prediction](https://github.com/BasanthPR/2026-japanese-gp-prediction)
7. [2026 Chinese Grand Prix prediction](https://github.com/BasanthPR/2026-chinese-gp-prediction)
8. [2026 Australian Grand Prix prediction](https://github.com/BasanthPR/2026-australian-gp-prediction)
9. [OpenCareer](https://github.com/BasanthPR/OpenCareer)
10. [HIZ property built-year retrieval](https://github.com/BasanthPR/hiz-property-year-built-enrichment)
11. [Distributed systems course project](https://github.com/BasanthPR/DATA236_Project_Group8)
12. [Ride-hailing simulation](https://github.com/BasanthPR/ride-hailing-simulation)
13. [RideSwift interface](https://github.com/BasanthPR/ride-swift-ui)
14. [Iris model serving and MLOps](https://github.com/BasanthPR/MLOps_Iris_Pipeline)
15. [Food delivery course project](https://github.com/BasanthPR/UberEats)
16. [Breast cancer risk analysis pipeline (fork)](https://github.com/BasanthPR/Big-Data-Pipeline-for-Multi-Source-Breast-Cancer-Risk-Analysis)
17. [AWS VPC flow logs parser](https://github.com/BasanthPR/AWS-VPC-Flow-Logs-Parser)
18. [Seasonal patterns in aging and mental health (fork)](https://github.com/BasanthPR/Seasonal-Variation-in-Aging-Associated-Health-Measures-Alzheimers-and-Mental-Health-Patterns)
19. [Auto insurance churn analysis (fork)](https://github.com/BasanthPR/Data-Driven-Strategies-for-Reducing-Customer-Churn-in-Auto-Insurance)
20. [Airflow, Snowflake, and dbt (fork)](https://github.com/BasanthPR/Airflow-Snowflake-DBT)
21. [Residential Property Valuation | Chennai-house-price-prediction](https://github.com/BasanthPR/chennai-property-price-modeling)
22. [Retail Conversion Forecasting and SQL Analytics](https://github.com/BasanthPR/retail-conversion-forecasting-sql)
23. [Rice Grain Counting and Defect Classification](https://github.com/BasanthPR/rice-grain-counting-defect-classification)
24. [Multilingual Translation and English Spelling Correction](https://github.com/BasanthPR/multilingual-translation-spell-correction)
25. [Supervised Classification with scikit-learn](https://github.com/BasanthPR/scikit-learn-classification-notebooks)
26. [Applied Linear Regression Case Studies](https://github.com/BasanthPR/applied-linear-regression-case-studies)
27. [User Adoption Modeling from Login Events](https://github.com/BasanthPR/user-adoption-modeling)
28. [Student Performance Analytics with pandas](https://github.com/BasanthPR/student-performance-analytics)
29. [pandas Data Wrangling Exercises](https://github.com/BasanthPR/pandas-data-wrangling-exercises)
30. [NumPy Array Computing Exercises](https://github.com/BasanthPR/numpy-array-computing-exercises)
31. [Python Registration and Login Exercise](https://github.com/BasanthPR/python-registration-login-exercise)
32. [Pie Shop Storefront](https://github.com/BasanthPR/pie-shop-storefront)

</details>

## Research

Selected research and graduate project write-ups.

| Paper | Venue | Status |
|---|---|---|
| A Big Data Pipeline Approach for Predicting Real-Time Pandemic Hospitalization Risk | *Algorithms* (MDPI), 2025 | Peer-reviewed · [10.3390/a18120730](https://doi.org/10.3390/a18120730) |
| Professor in a Box: Personalized CS Tutoring via Fine-Tuned Models | SJSU · DATA 298B capstone, 2026 | [Final report](https://github.com/BasanthPR/DATA-298-Team-2-Personalized-Education-Agent/blob/main/docs/Final_Report.pdf) · [Write-up](https://basanthyajman.com/publication/personalized-education-agent) |
| FireSense: Multispectral Fire Detection with Channel Attention | SJSU · DATA 255, 2025 | [Write-up](https://basanthyajman.com/publication/firesense-fire-detection) |
| A Multimodal Generative AI Framework for Cancer Pathology Classification | SJSU · Applied Data Science, 2025 | [Write-up](https://basanthyajman.com/publication/multimodal-cancer-pathology) |
| Knowledge Graph-Enhanced Traffic Optimization | SJSU · DATA 266, 2025 | [Write-up](https://basanthyajman.com/publication/knowledge-graph-traffic) |

<br>

## Experience

| | Role | When |
|---|---|---|
| **SJSU Research Foundation** | Graduate Research Assistant, AI & Wildfire Science | Jan 2025 – present |
| **NASA Ames Research Center** | Research Scientist Intern, FireSage Program | Jun 2025 – Aug 2025 |
| **AtkinsRéalis** | Data & Software Engineer | Apr 2023 – Jun 2024 |
| **6D Technologies** | Backend / Data Operations Engineer | Sep 2021 – Sep 2022 |

M.S. Applied Data Science, San Jose State University. Three years of industry engineering and roughly two years of applied research.

<br>

## What I work with

**LLM and AI systems**: retrieval-augmented generation, fine-tuning adapters, knowledge graphs for
grounding, multi-model benchmarking, vision-language models.
*Used in:* Professor in a Box, Cognivi, the wildfire compliance work.

**Machine learning and statistics**: PyTorch, XGBoost, Monte Carlo simulation, Bayesian inference,
probability calibration, channel attention.
*Used in:* FireSense, the F1 engine, the pandemic risk paper.

**Data and platform**: Python, SQL, Apache Kafka, Apache Spark, PostgreSQL, Azure, AWS, Docker.
*Used in:* the pandemic streaming pipeline, AtkinsRéalis, 6D Technologies.

**Vision and geospatial**: segmentation, object detection, multispectral and UAV imagery,
parcel-level geospatial joins.
*Used in:* FireSense, the NASA Ames FireSage work.

<br>

## Elsewhere

[Portfolio](https://basanthyajman.com) · [Writing](https://basanthyajman.com/writing) ·
[LinkedIn](https://www.linkedin.com/in/basanth-p-r/) · [Email](mailto:basanthpr11@gmail.com)
