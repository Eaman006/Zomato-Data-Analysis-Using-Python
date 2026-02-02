# 🍱 Zomato Data Analysis Project

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-779fa1?style=for-the-badge&logo=python&logoColor=white)

> **An Exploratory Data Analysis (EDA) project diving deep into Zomato restaurant data to uncover insights about dining patterns, customer preferences, and business metrics.**

---

## 📊 Project Overview

This project utilizes Python libraries to clean, process, and visualize a dataset of Zomato restaurants. The goal is to understand the factors affecting restaurant ratings, popularity, and the relationship between services (like online ordering) and customer engagement.

### 🚀 Key Insights & Features
* **Data Cleaning:** Handling raw data, fixing rating formats (removing denominators), and managing null values.
* **Restaurant Categories:** Analysis of the most popular types of restaurants (Buffet, Cafes, etc.).
* **Rating Analysis:** Investigating how votes and ratings correlate with different restaurant types.
* **Cost vs. Service:** Heatmaps and visualizations to understand the cost dynamics for two people.

---

## 🛠️ Tech Stack

<details>
<summary><strong>Click to see libraries used</strong></summary>

| Library | Purpose |
| :--- | :--- |
| **Pandas** | Data manipulation and dataframe creation |
| **NumPy** | Numerical operations and handling arrays |
| **Matplotlib** | Basic plotting and graph customization |
| **Seaborn** | Advanced statistical data visualization (Heatmaps, Countplots) |

</details>

---

## 📸 Analysis Sneak Peek

Here are some of the key analysis steps performed in the notebook:

### 1. Data Cleaning
We transformed the `rate` column to numerical values for accurate analysis:
```python
def handleRate(value):
    value = str(value).split('/')
    value = value[0]
    return float(value)

dataframe['rate'] = dataframe['rate'].apply(handleRate)
