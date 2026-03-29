# Titanic: Exploratory Data Analysis & Feature Engineering

> **Project Objective:** To perform an in-depth Exploratory Data Analysis (EDA) on the classic Titanic dataset, utilizing feature engineering and statistical visualizations to uncover the demographic factors that most significantly impacted passenger survival rates.

## Project Overview
This repository contains a comprehensive data analysis project that goes beyond basic plotting. It demonstrates practical feature engineering—such as parsing raw text strings to extract passenger titles (e.g., parsing "Countess" or "Col" into rare categories) and aggregating siblings/parents to calculate total family size. The analysis uses these engineered features to visualize actionable insights regarding the "Women and Children First" protocol and class-based survival advantages.

**A full summary of the analytical findings is available in the included PDF Analysis Report.**

## Dataset
* **Source:** [Titanic Passenger Manifest](https://raw.githubusercontent.com/aimanalidata/Exploratory-Data-Analysis-EDA-on-Titanic-Dataset/refs/heads/main/train.csv) (Fetched programmatically via raw URL)
* **Target Variable:** `Survived` (Binary: 0 or 1)
* **Key Engineered Features:** `Title` (Extracted from Name), `FamilySize`

## Repository Structure
* **`Titanic_Survival_Analysis_Report.pdf`**: The formal documentation detailing the insights drawn from the demographic visualizations.
* **`Titanic_EDA_and_Feature_Engineering.ipynb`**: The core Jupyter Notebook containing the data cleaning, feature engineering, and Seaborn visualization pipeline.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas (String extraction, grouping, mapping)
* **Statistical Visualization:** Seaborn (`countplot`, `kdeplot`, `barplot`), Matplotlib

## How to Run the Notebook

### Run in Cloud (Recommended)
You can view and execute the code instantly in your browser via Google Colab. The dataset is fetched programmatically via the raw URL, so no local CSV uploads are required.
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronanpatrick/eda-titanic-dataset/blob/main/Titanic_EDA_and_Feature_Engineering.ipynb)

### Run Locally
1. Clone this repository: `git clone https://github.com/ronanpatrick/titanic-eda-analysis.git`
2. Install the required libraries: `pip install pandas matplotlib seaborn`
3. Open the `.ipynb` file in Jupyter Notebook or VS Code and execute the cells.
