# 🌍 Global Development Cluster Analysis & Prediction

## 📌 Project Overview
This project focuses on analyzing and clustering countries based on socio-economic and development indicators such as GDP, life expectancy, internet usage, and health expenditure.  
Using unsupervised machine learning techniques, countries are grouped into meaningful clusters to understand global development patterns.

The project also includes an end-to-end machine learning pipeline and a deployed Streamlit web application for real-time cluster prediction.

---

## 🎯 Objectives
- Perform Exploratory Data Analysis (EDA)
- Identify relationships between socio-economic indicators
- Apply Principal Component Analysis (PCA) for dimensionality reduction
- Build clustering models (K-Means, Hierarchical, DBSCAN)
- Evaluate model performance using Silhouette Score
- Deploy model using Streamlit for real-time predictions

---

## 📊 Dataset
- Contains **100+ countries**
- Features include:
  - GDP
  - Life Expectancy
  - Internet Usage
  - Infant Mortality
  - Health Expenditure
- Data is preprocessed and cleaned before modeling

---

## 🔍 Exploratory Data Analysis (EDA)
- Analyzed feature distributions using histograms
- Identified outliers using boxplots
- Performed correlation analysis using heatmaps
- Observed relationships:
  - GDP ↑ → Life Expectancy ↑
  - GDP ↑ → Infant Mortality ↓

---

## ⚙️ Feature Engineering
- Handled missing values and cleaned dataset
- Applied **StandardScaler** for feature scaling
- Selected relevant features to reduce noise
- Prepared dataset for PCA and clustering

---

## 🧠 Dimensionality Reduction (PCA)
- Applied **Principal Component Analysis**
- Reduced features to **4 principal components**
- Retained **~90% variance**
- Improved clustering performance and visualization

---

## 🤖 Model Building

### Clustering Algorithms Used:
- **K-Means Clustering**
- **Hierarchical Clustering**
- **DBSCAN**

### 🔹 K-Means:
- Optimal clusters selected using **Elbow Method (K=4)**
- Best performing model

### 🔹 Hierarchical:
- Used dendrogram for cluster visualization

### 🔹 DBSCAN:
- Detected noise and outliers

---

## 📈 Model Evaluation
- Metric used: **Silhouette Score**
- K-Means achieved score of **~0.36**
- Selected as best model due to better cluster separation

---

## 📊 Cluster Insights
- Cluster 0 → Developing countries  
- Cluster 1 → Emerging economies  
- Cluster 2 → Developed countries  
- Cluster 3 → Outliers  

---

## 🚀 Model Deployment
- Built using **Streamlit**
- Features:
  - User inputs country indicators
  - Model predicts cluster in real-time
- End-to-end pipeline:
- Input → Scaling → PCA → Clustering → Output
---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Streamlit  

---

## 📌 Key Results
- Successfully clustered countries based on development indicators
- Achieved **~0.36 Silhouette Score using K-Means**
- Built an **interactive web application**
- Demonstrated end-to-end ML workflow

---

## 📷 Sample Visualizations
(Add your project images here: heatmap, PCA plot, clustering plots)

---

## 🔗 Project Links
- GitHub Repo: https://github.com/your-username/project-name  
- Live App: https://your-streamlit-link  

---

## 👨‍💻 Author
**Prince Soni**  
📧 soniprince1408@gmail.com  
🔗 LinkedIn: https://linkedin.com/in/princesoni781  

---

## 📌 Conclusion
This project demonstrates how machine learning can be used to segment countries and uncover meaningful insights into global development, enabling better decision-making and analysis.
