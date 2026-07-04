<div align="center">

![Typing SVG](https://readme-typing-svg.demolab.com/?lines=🧠+Human+Response+Prediction;Machine+Learning+with+Orange+Data+Mining;&center=true&width=700&height=80&size=28&weight=700&color=378ADD&pause=1000)

</div>

---

## 📌 Overview

**Human Response Prediction** is a machine learning project that predicts whether a customer will respond to a marketing campaign using demographic and behavioral data. The project is built entirely using **Orange Data Mining** and covers the full ML pipeline — from data preprocessing to model evaluation and prediction.

> Customer Personality Analysis helps a business better understand its customers and modify products according to the specific needs, behaviors, and concerns of different customer segments — instead of spending money marketing to every customer, a company can target only the most likely to respond.

## 🗂️ Dataset

**Source:** [Customer Personality Analysis — Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

**Type:** Structured text data (Excel/CSV)

### Dataset Attributes

| Attribute | Description |
|-----------|-------------|
| `ID` | Customer's unique identifier |
| `Year_Birth` | Customer's birth year |
| `Education` | Customer's education level |
| `Marital_Status` | Customer's marital status |
| `Income` | Customer's yearly household income |
| `Kidhome` | Number of children in household |
| `Teenhome` | Number of teenagers in household |
| `Dt_Customer` | Date of customer enrollment |
| `Recency` | Days since customer's last purchase |
| `Complain` | 1 if complained in last 2 years, 0 otherwise |

**Target Balance:**
- ❌ NO response: 43.55%
- ✅ YES response: 56.55%
---

## ⚙️ Project Pipeline
---
## 📊 Part 1: CSV Data Processing

### 1️⃣ Data Analysis

**Distribution**
- Used to check target balance in the dataset

**Feature Statistics**
- Displays mean, median, mode for all features
- Detects missing values and dataset issues

**Correlations**
- Values range from -1 to 1
- \> +0.7 or < -0.7 = strong correlation
- 0 = no relation

**Free Viz**
- Analyzes the most effective features on the target
- Arrow length = feature impact strength
- Most impactful feature in this dataset: **Z_CostContact**

---

### 2️⃣ Data Preprocessing

**Impute** — Handles missing values
| Method | Description |
|--------|-------------|
| Don't Impute | Missing values left as-is *(used in this project)* |
| Average / Most Frequent | Numeric → average, Categorical → most frequent |
| Fixed Value | User-defined value |
| Model Based | Simple Tree model predicts missing values |
| Random Values | Random value from feature range |

**Preprocess** — Normalizes all numeric features to a 0–1 range for better model accuracy

**Outliers** — Removes abnormal records to improve prediction accuracy
- Inliers: normal records only
- Outliers: abnormal records only

**Data Sampler** — Splits dataset into:
- 🟦 **80% Sample** → used for training
- 🟨 **20% Remaining** → used for testing & prediction

---

### 3️⃣ Data Modelling

Multiple models were trained and compared using the **Test and Score** widget:

| Model | Result |
|-------|--------|
| ✅ **Neural Network** | **Highest CA** ← Selected |
| Logistic Regression | — |
| Decision Tree | — |
| Naive Bayes | — |

> If two models have the same CA, compare **Precision** → then **AUC**

**Confusion Matrix Results:**

$$\text{Accuracy} = \frac{244 + 195}{564} = 0.78 \ (78\%)$$

- ✅ Correctly predicted NO as NO → classified
- ❌ Predicted NO but actually YES → misclassified

---

### 4️⃣ Data Prediction

- Saved the Neural Network model
- Loaded a **new 10-row dataset** (no target field)
- Connected: `File` + `Load Model` → `Predictions widget`
- Output: predicted response (YES/NO) for each new customer

---

## 🖼️ Part 2: Image Processing

**Image Dataset:** [Chest CT-Scan Images — Kaggle](https://www.kaggle.com/datasets/mohamedhanyyy/chest-ctscan-images)

### Training Phase
1. Import images using **Import Images** widget
2. Convert images to numerical features via **Image Embedding**
3. Train models and compare using **Test and Score**
4. Best model: **Neural Network** (highest CA)
5. Evaluate with **Confusion Matrix**
6. Save the Neural Network model

### Testing Phase
1. Import test images using **Import Images** widget
2. Convert via **Image Embedding**
3. Load saved Neural Network model via **Load Model**
4. Connect both to **Predictions** widget
5. View results in **Image Grid** widget with Neural Network labels

> All embedders work online except the **local embedder**, which works offline. Orange auto-switches if no internet is detected.

---

## 🛠️ Tools & Technologies

![Orange](https://img.shields.io/badge/Orange_Data_Mining-FA8231?style=for-the-badge&logoColor=white)
![Neural Network](https://img.shields.io/badge/Neural_Network-7F77DD?style=for-the-badge&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

---

> *"Turning data into decisions."*
