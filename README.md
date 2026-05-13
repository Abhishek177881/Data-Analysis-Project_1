

# 🏬 Zudio Palghar Store Location Market Feasibility Analysis

## 📖 Overview

This repository contains an end-to-end retail analytics project built during a college **Industrial Skill Development Program**, in collaboration with visiting industry experts and faculty mentors.  
The project designs a **data-driven site selection framework** to identify the most profitable locations for new **Zudio** stores in Palghar District using large-scale, real customer survey data.

***

## 📂 Project Portfolio

| #  | Module / Notebook Section                   | Focus Area                          | Key Techniques / Outputs                          |
|----|---------------------------------------------|-------------------------------------|---------------------------------------------------|
| 01 | **Data Loading & Validation**               | Data engineering                    | Multi-CSV load, folder checks, schema validation  |
| 02 | **Data Cleaning & Preprocessing**           | Data quality                        | T/F→1/0, missing value handling, de-duplication   |
| 03 | **Exploratory Data Analysis (EDA)**         | Understanding data                  | Location & category analysis, summary charts      |
| 04 | **KPI Calculation & Location Ranking**      | Business metrics                    | Composite KPIs, weighted final score, ranking     |
| 05 | **Statistical Analysis & Correlations**     | Insights & relationships            | Correlations, category performance, gaps          |
| 06 | **Visualization Dashboard (15+ Charts)**    | Management-ready visuals            | Bar, scatter, bubble, radar, heatmaps, trends     |
| 07 | **Business Recommendations & Playbook**     | Strategy and decision-making        | Launch strategy, monitoring metrics, lessons      |
| 08 | **Advanced Analytical Insights**            | Future expansion & modelling        | Regression ideas, prediction model features       |
| 09 | **Comprehensive QA Summary (35 Q&A)**       | Training & assessment               | Auto-answers to structured interview questions    |

***

## 🧩 Business Problem & Context

- **Client:** Zudio (Tata Trent fashion brand) – potential expansion in Palghar District, Maharashtra.  
- **Objective:** Use door-to-door survey data to find **top store launch locations** and build a repeatable feasibility analysis framework for future expansions.  
- **Field Setup:**  
  - A marketing research company was hired to conduct the survey.  
  - **25 trained field agents** collected responses across **8 target sub-locations**: Virar, Vasai, Boisar, Palghar, Dahanu, Tarapur, Kelva, Saphale.  
  - Each location contributed roughly **4800–6500 responses**, resulting in a combined dataset of **~50,000+ records** (93,250 rows before de-duplication).  

**Key Business Questions:**  

1. Where should Zudio open its first store in Palghar?  
2. Which locations should be considered as secondary / backup options?  
3. How do awareness, competition, demand, and youth density impact store success?  
4. How can this framework be reused for future districts and marketing campaigns?

***

## 🗂 Data & Survey Design

### Survey Structure

- **Entities captured:** location, category (house, shop, school, college), survey date, mobile number, agent ID.  
- **Questions:** 12 **True/False** questions (Q1–Q12) on:  
  - Brand awareness (Zudio / Tata Trent).  
  - Local vs. outside-Palghar shopping behavior.  
  - Existing large retail stores (competition).  
  - Preference for affordable trendy brands.  
  - Footfall and nearby institutions (colleges/schools).  
  - Festival shopping, fashion awareness, and visit intent to a new Zudio store.  

### Raw Files

- Multiple CSVs such as:  
  - `zudiosurveyvirar.csv`, `zudiosurveyvasai.csv`, …, `zudiosurveysaphale.csv`.  
  - A combined `zudiopalgharcombined.csv` file.  

***

## 🧹 Data Cleaning & Feature Engineering

### 1. Data Loading & Validation

- Checks whether the `data/` folder exists and lists all CSV files.  
- Two modes:  
  - Load **specific expected files** per location.  
  - Load **all CSVs** in the folder if naming is different.  
- Adds a `sourcefile` column, then vertically concatenates all DataFrames.  

### 2. Preprocessing (`cleanandpreprocessdata`)

- Converts all T/F survey responses to numeric: **True → 1, False → 0**.  
- Handles missing values:  
  - Categorical → filled with **mode** (or “Unknown” if needed).  
  - Numeric → filled with **median**.  
- Removes duplicate entries using **mobile number** as a unique respondent identifier.  
- Standardizes string fields: trims spaces and title-cases `location` and `category`.  
- Converts `surveydate` to a proper datetime type.  

### 3. Derived Columns

- `totalpositive` – count of “Yes” (1) across all 12 questions.  
- `awarenessscore` – Q1 (Zudio/Tata Trent awareness).  
- `purchaseintent` – Q11 (visit/buy intent).  
- `demandpotential` – mean of Q5, Q6, Q12 (affordable brands, footfall, demand).  
- `highpotential` – flag for respondents with **≥ 8 positive responses**.  

***

## 📊 KPIs, Analytics & Insights

### 1. KPI Calculation & Location Ranking (`calculatekpis`)

For each location, the notebook computes:

- **AwarenessIndex** = mean(Q1) × 100  
- **PurchaseIntentIndex** = mean(Q11) × 100  
- **MarketSaturationIndex** = mean(Q4) × 100 (existing big stores)  
- **DemandPotentialIndex** = mean(Q5, Q6, Q12) × 100  
- **YouthDensity** = % of respondents from “College” category  
- **ConversionProbability** = % of respondents with `totalpositive ≥ 8`  
- **MarketGap** = \((1 - \text{mean}(Q4)) × 100\) – inverse of saturation, higher = more opportunity  

A **weighted FinalScore** is then computed:

- 25% AwarenessIndex  
- 25% PurchaseIntentIndex  
- 20% DemandPotentialIndex  
- 20% MarketGap  
- 10% YouthDensity  

The locations are sorted and assigned ranks based on FinalScore.  
Result snapshot: Virar ranks #1, Boisar #2, followed by Vasai, Palghar, Saphale, Kelva, Tarapur, and Dahanu.

### 2. Exploratory Data Analysis (`performeda`)

- Total responses per location and total locations surveyed.  
- Average record count per location.  
- Distribution of categories (house, shop, school, college).  
- Visuals:  
  - Bar chart – responses by location.  
  - Pie / stacked bar – category participation.  

### 3. Statistical Analysis (`performstatisticalanalysis`)

- Correlation between **awareness (Q1)** and **purchase intent (Q11)**, quantifying how brand awareness drives intent.  
- Average awareness vs. purchase intent and the **gap** in percentage points.  
- Category-wise performance (awareness, intent, total positive) highlighting **colleges** as the best-performing segment.  
- Correlation heatmap of all survey questions to detect redundant or strongly related items.  
- Reasons for “high awareness but low purchase intent” summarised as competition, price sensitivity, perception, assortment mismatch, and location inconvenience.  

### 4. Visualization Dashboard (`createvisualizationdashboard`)

Generates a **multi-chart management dashboard** with 15+ visualizations:

- Top locations by FinalScore (horizontal bar).  
- Awareness vs. purchase intent scatter (colored by FinalScore).  
- Market Gap vs. Demand Potential bubble chart (bubble size = FinalScore, color = YouthDensity).  
- Stacked bar: category distribution by location.  
- KPI radar chart for top 3 locations.  
- Conversion Probability by location.  
- Daily response trend, top field agents, question-wise positive rate.  
- Market saturation vs. market gap.  
- Category-wise metrics.  
- KPI correlation heatmap.  
- Final “Top 5 recommended locations” chart with **primary, secondary, and backup** labels.  

### 5. Business Recommendations (`generatebusinessrecommendations`)

Key outcomes for decision-makers:

- **Top launch locations:**  
  - **Virar** – Primary launch location.  
  - **Boisar** – Secondary / backup launch location.  
- **Why Virar?**  
  - Highest brand awareness.  
  - Strong purchase intent.  
  - Large market gap (lower competition).  
  - High demand potential and good youth density.  
- **Footfall impact on strategy:** influences store size, staffing, inventory, and pricing/marketing intensity.  
- **Post-launch monitoring:** footfall, conversion rate, average ticket size, customer satisfaction, repeat customers, sales per sq. ft, and local market share.  
- **Marketing guidance:** focus on high-awareness/low-conversion pockets, youth-heavy areas, festival seasons, and price-sensitive segments using targeted campaigns and digital channels.  
- **Lessons:** combined KPI scoring, local gap analysis, youth density focus, awareness vs. intent reality, and integrated data practices.  

### 6. Advanced Analytics (`advancedanalyticalinsights`)

- Proposes **regression models** to predict store performance from survey metrics and identify key drivers of purchase intent.  
- Suggests feature sets for **location prediction models** (awareness, intent, saturation, demand potential, youth density, competition, shopping patterns, festival preferences).  
- Describes field data challenges and methods to ensure agent reliability (training, QA checks, cross-verification).  
- Outlines technical implementation: Python + pandas, seaborn/matplotlib, automated scripts, and Power BI integration via CSV/API.  

### 7. Training & Assessment (`comprehensiveqasummary`)

- Includes **35 structured Q&A** covering objectives, data design, KPIs, graphs, modelling ideas, implementation tools, and lessons for future launches.  
- Designed as an internal **interview/training sheet** to quickly evaluate understanding of the project.  

***

## 💻 Tech Stack

- **Language:** Python 3  
- **Data Manipulation:** pandas, numpy  
- **Visualization:** matplotlib, seaborn  
- **Environment:** Jupyter / Google Colab notebook with a **simple CLI-style function selector** (`simplefunctionselector`) to run each module or the full pipeline.  
- **BI & Reporting (Suggested):** Power BI dashboards via CSV or API connections with scheduled refresh.  

***

## 🚀 Getting Started

1. **Clone / Download:**
   - Place the notebook and supporting files in your workspace.  
   - Create a `data/` directory and add all survey CSV files (`zudiosurvey*.csv`, `zudiopalgharcombined.csv`).  

2. **Install Dependencies (example):**
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. **Run the Notebook:**
   - Execute the import and function definition cells.  
   - Run:
     ```python
     simplefunctionselector()
     ```
     to open the interactive menu and choose which analysis module to execute.  

4. **Recommended Flow:**
   - Load data → Clean & preprocess → EDA → KPI calculation → Statistical analysis → Dashboard → Business recommendations → Advanced insights → QA summary.  

***

## 👨‍🏫 Acknowledgements

- **Program:** Developed as part of a **College Industrial Skill Development Program**, focused on building real-world **retail analytics and data science** skills using industry-style workflows.  
- **Industry Mentors & Faculty:** Guided the design of KPIs, dashboards, and recommendation logic to align with practical store-location decision-making processes.  
- **Field Teams:** Marketing research agency and 25 field agents for large-scale door-to-door data collection in Palghar.
