# 🏠 Real Estate Market Segmentation using K-Means & Geospatial Analysis

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow?logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Folium](https://img.shields.io/badge/Folium-Maps-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📌 Project Overview

This project focuses on applying **Machine Learning and Geospatial Analysis** to real-world real estate data. Using the **K-Means clustering algorithm**, we segment housing markets into meaningful groups based on **pricing and geographic coordinates (latitude & longitude)**.

The segmented regions are then visualized on an **interactive map**, enabling businesses, investors, and urban planners to make **data-driven decisions**.

---

## 🎯 Problem Statement

Real estate markets are complex and vary significantly across regions. Businesses often struggle to:

* Identify high-demand areas
* Understand pricing distribution
* Plan expansion strategies effectively

This project solves the problem by:

* Automatically grouping properties into clusters
* Highlighting spatial patterns in pricing
* Providing visual insights using maps

---

## 🚀 Objectives

* 📊 Analyze multivariate real estate data
* 🌍 Incorporate spatial (geo-coordinate) analysis
* 🤖 Apply unsupervised ML (K-Means clustering)
* 🗺️ Visualize segmented markets interactively
* 📈 Support business expansion planning

---

## 🧠 Key Features

* ✔ Data Cleaning & Preprocessing
* ✔ Feature Engineering
* ✔ K-Means Clustering
* ✔ Elbow Method for optimal K
* ✔ Cluster Visualization (Scatter Plot)
* ✔ Interactive Map using Folium
* ✔ Optimized for large datasets

---

## 🛠️ Tech Stack

| Category         | Tools Used          |
| ---------------- | ------------------- |
| Programming      | Python 🐍           |
| Data Processing  | Pandas, NumPy       |
| Machine Learning | Scikit-learn        |
| Visualization    | Matplotlib, Seaborn |
| Mapping          | Folium              |
| Environment      | Google Colab        |

---

## 📂 Dataset

* **Source:** Airbnb Open Data (Kaggle)
* **Type:** Multivariate real estate dataset

### 📊 Features Used:

* Price 💰
* Latitude 🌍
* Longitude 📍

---

## ⚙️ Methodology

### 🔹 1. Data Collection

* Dataset downloaded from Kaggle
* Loaded into Google Colab

---

### 🔹 2. Data Preprocessing

* Removed null values
* Cleaned price column (removed `$`, commas)
* Converted data into numeric format

---

### 🔹 3. Feature Selection

Selected features:

* Price
* Latitude
* Longitude

---

### 🔹 4. Feature Scaling

Standardized data using:

* **StandardScaler**

Purpose:

* Ensures equal importance of all features
* Improves clustering accuracy

---

### 🔹 5. Model Building (K-Means)

K-Means clustering groups properties based on similarity.

**Steps:**

1. Choose number of clusters (K)
2. Assign points to nearest centroid
3. Update centroids iteratively
4. Repeat until convergence

---

### 🔹 6. Elbow Method

Used to determine optimal number of clusters.

📉 The “elbow point” indicates best K value.

---

## 📊 Clustering Visualization

Clusters represent:

<img width="692" height="431" alt="Screenshot 2026-07-25 194319" src="https://github.com/user-attachments/assets/0ef2a937-a698-41b0-aa23-d93293f08224" />

* 🔴 Premium zones (high price)
* 🔵 Mid-range housing
* 🟢 Budget areas
* 🟣 Emerging regions

---

## 🗺️ Interactive Map Output

<img width="837" height="428" alt="image" src="https://github.com/user-attachments/assets/695ff498-2ee7-4f9f-af90-e2b11de7037a" />


* Each marker = property
* Color = cluster group
* Popup = cluster + price

---

## 📈 Results & Insights

* Successfully segmented housing markets into distinct clusters
* Identified geographical pricing trends
* Enabled intuitive understanding via map visualization

💡 Example Insight:

> Certain clusters indicate high-value regions concentrated around central urban areas.

---

## 🧩 Project Workflow Diagram

---

## 💻 How to Run the Project

### 🔹 Step 1: Clone Repository

```bash
git clone https://github.com/your-username/real-estate-clustering.git
cd real-estate-clustering
```

### 🔹 Step 2: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn folium
```

### 🔹 Step 3: Run Notebook

* Open in Google Colab / Jupyter
* Upload dataset
* Run all cells

---

## 📁 Project Structure

```
📦 Real-Estate-Clustering
 ┣ 📜 README.md
 ┣ 📊 Airbnb_Open_Data.csv
 ┣ 📓 real_estate_clustering.ipynb
 ┗ 📁 outputs
     ┣ 📊 plots
     ┗ 🗺️ maps
```

---

## 🔥 Future Enhancements

* 🌡️ Heatmap visualization
* 🤖 DBSCAN clustering (better spatial grouping)
* 📈 Price prediction using regression
* 🌍 Real-time data integration

---


---

## 👨‍💻 Author

**Lakshiya S S**
🎓 BCA Student
💡 Aspiring Data Scientist

---

## ⭐ Acknowledgements

* Kaggle for dataset
* Scikit-learn for ML tools
* Folium for geospatial visualization

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 🌟 Conclusion

This project demonstrates how **Machine Learning + Geospatial Intelligence** can transform raw real estate data into **actionable insights**, making it highly valuable for business strategy and urban planning.

---
