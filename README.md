# Netflix Movies & TV Shows: End-to-End EDA & Feature Engineering

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-orange.svg)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualizations-red.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualizations-lightgrey.svg)
![NumPy](https://img.shields.io/badge/NumPy-Data%20Computation-blue.svg)

## 📌 Project Overview
This project delivers a comprehensive Exploratory Data Analysis (EDA) and Feature Engineering pipeline using the global Netflix content library dataset. 

https://www.kaggle.com/datasets/shivamb/netflix-shows


The objective:
1. Netflix's content addition patterns
2. Country-level production dominance
3. Trends
4. Genre structures

---

## 🛠️ Project Architecture & Pipeline

### Task 1 & 2: Data Cleaning & Preprocessing
* Handled missing values within critical structural segments such as 'director', 'cast', etc.
* Unstructured text strings casted to unified data types.
* Eliminated duplicates.
  
### Task 3 & 4: Exploratory Data Visualisations
* **Content Split Analysis:** Investigating the platform ratio between Movies and TV Shows.
* **Geographical Dominance:** Mapping the Top 10 content-producing nations.
* **Platform Evolution Timeline:** An area-filled trend plot showing content scaling dynamics from 2008 onwards.
* **Runtime Distributions:** A combined Histogram / KDE curve tracking exact movie lengths.

### Task 5 & 6: Feature Engineering & Outlier Management
* **Feature Extraction:** Extracted information from unified data, like director, cast and year_added.
* **Outlier Filtering:** Implemented the mathematical **Interquartile Range (IQR) Method** to isolate and cleanly purge anomalous movie runtimes that would skew future predictive models.

---

## 📊 Key Insights Captured

* **The Production Spike:** Content additions grew exponentially between 2016 and 2019, with movies consistently outstripping TV shows before reaching a stabilised distribution gap in recent years.

---

## 💻 How to Run This Project Locally

To review or interact with the notebook code on your machine, follow these steps:

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/netflix-data-analysis.git](https://github.com/YOUR_USERNAME/netflix-data-analysis.git)
   cd netflix-data-analysis
